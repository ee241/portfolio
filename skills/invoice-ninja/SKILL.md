---
name: invoice-ninja
description: Invoice Ninja v5 REST API via curl. Manage clients, invoices, quotes, projects, tasks, and payments for self-hosted instances.
version: 1.4.0
author: Evan De Los Santos
license: MIT
platforms: [linux, macos, windows]
prerequisites:
  env_vars: [INVOICE_NINJA_URL, INVOICE_NINJA_API_TOKEN]
  commands: [curl, python3]
metadata:
  hermes:
    tags: [InvoiceNinja, Invoicing, Billing, API, Productivity, TimeTracking]
    homepage: https://invoiceninja.github.io/docs/developer-guide
---

# Invoice Ninja v5 — API Reference

Manage Invoice Ninja v5 directly via `curl` using the `terminal` tool.

## Credentials

Env vars (loaded from `~/.hermes/.env`):
- `INVOICE_NINJA_URL` — base URL (e.g., `http://10.10.3.5:8035`)
- `INVOICE_NINJA_API_TOKEN` — API token for authentication

## ⚠️ Critical Rules & Pitfalls (READ FIRST)

1. **Mandatory Header:** You MUST include `X-Requested-With: XMLHttpRequest` in every request. Without it, the API returns HTML instead of JSON.
2. **Hashed IDs:** All IDs are hashed strings (e.g., `VolejRejNm`), never integers.
3. **Task & Expense Invoicing (Cost vs. Price):** When adding tasks (`type_id: "2"`) or expenses (`type_id: "3"`) to an invoice, you MUST use `cost` and `net_cost` instead of `price`. If you use `price`, the rate will show as $0.
4. **Time Log Format:** There is NO `/time_log` POST endpoint. Add time by updating a task's `time_log` field via `PUT /tasks/{id}`. The value must be a **stringified JSON array** (a JSON string containing JSON). Use Python to build it — shell escaping alone will fail with nested quotes.
5. **No Blind Retries:** If a `POST` fails, DO NOT retry with a different client ID. Fix the payload error first.
6. **Task Selection:** Never auto-assign time to a random existing task. Filter for un-invoiced tasks (`archived_at: 0`, `invoice_id: ""`) by description first. Create a new task if none match.
7. **Client Filtering:** Clients have an `is_deleted` flag. Only use clients where `is_deleted: false` unless specifically working with archived data.
8. **Duration is Always 0:** The task `duration` field always returns `0`. **Always calculate quantity from `time_log` timestamps:** `sum(entry[1] - entry[0]) / 3600` for hours.
9. **Use Temp Files for POST Payloads:** Write complex JSON to `/tmp/invoice_payload.json` and send with `-d @/tmp/invoice_payload.json` instead of shell variables to avoid escaping issues.

## Base Request Pattern

```bash
curl -s -X [METHOD] "$INVOICE_NINJA_URL/api/v1/[ENDPOINT]" \
  -H "X-API-Token: $INVOICE_NINJA_API_TOKEN" \
  -H "X-Requested-With: XMLHttpRequest" \
  -H "Content-Type: application/json" \
  -d '[PAYLOAD]'
```

---

## Workflow 1 — Log a Time Entry

Use when the user asks to log time, track hours, or record work done.

### Step 1: Find or Create a Task

List active (un-invoiced) tasks to see if one matches the work:

```bash
curl -s "$INVOICE_NINJA_URL/api/v1/tasks" \
  -H "X-API-Token: $INVOICE_NINJA_API_TOKEN" \
  -H "X-Requested-With: XMLHttpRequest"
```

Filter mentally for `is_deleted: false`, `archived_at: 0`, and matching `description`. If no match, create a new task:

```bash
curl -s -X POST "$INVOICE_NINJA_URL/api/v1/tasks" \
  -H "X-API-Token: $INVOICE_NINJA_API_TOKEN" \
  -H "X-Requested-With: XMLHttpRequest" \
  -H "Content-Type: application/json" \
  -d '{
    "client_id": "CLIENT_ID",
    "description": "Describe the work done",
    "rate": 150
  }'
```

Capture the returned `data.id` for the next step.

### Step 2: Add Time to the Task

Use Python to build the payload to avoid JSON-in-JSON escaping issues:

```bash
TASK_ID="..."
NOW=$(date +%s)
DURATION=2700  # 45 minutes in seconds
END_TS=$((NOW + DURATION))

PAYLOAD=$(python3 -c "
import json
time_log = json.dumps([[$NOW, $END_TS, 'Work description', True]])
print(json.dumps({'time_log': time_log}), end='')
")

curl -s -X PUT "$INVOICE_NINJA_URL/api/v1/tasks/$TASK_ID" \
  -H "X-API-Token: $INVOICE_NINJA_API_TOKEN" \
  -H "X-Requested-With: XMLHttpRequest" \
  -H "Content-Type: application/json" \
  -d "$PAYLOAD"
```

The `time_log` field is a string like:
`"[[1778527544,1778530244,\\\\"Work description\\\\",true]]"`

**Key fields in the response:**
- `time_log` — the stringified array of time entries
- `duration` — currently shows `0` (the API computes actual duration from timestamps)
- `date` — auto-populated from the first time entry

---

## Workflow 2 — Edit Task Description

Use when polishing task descriptions before invoicing.

```bash
curl -s -X PUT "$INVOICE_NINJA_URL/api/v1/tasks/{task_id}" \
  -H "X-API-Token: $INVOICE_NINJA_API_TOKEN" \
  -H "X-Requested-With: XMLHttpRequest" \
  -H "Content-Type: application/json" \
  -d '{"description": "Polished description here"}'
```

No need to delete and recreate — single PUT updates any field.

---

## Workflow 3 — Generate a Single Invoice from Multiple Tasks

Use when the user asks to create an invoice, bill a client, or generate an invoice from logged time. **Do not make a separate API call for each task.** Build one JSON array and make a single POST call.

### Step 1: Fetch Un-invoiced Tasks and Build Payload

**⚠️ The `duration` field always returns `0`. Calculate hours from `time_log` timestamps instead.**

```bash
curl -s "$INVOICE_NINJA_URL/api/v1/tasks?archived_at=0" \
  -H "X-API-Token: $INVOICE_NINJA_API_TOKEN" \
  -H "X-Requested-With: XMLHttpRequest" | python3 -c "
import sys, json, datetime
data = json.load(sys.stdin).get('data', [])

TARGET_CLIENT = 'CLIENT_ID'  # Replace with actual client ID

line_items = []
for task in data:
    if not task.get('is_deleted') and not task.get('invoice_id') and task.get('client_id') == TARGET_CLIENT:
        cost = float(task.get('rate', 0))
        # Calculate from time_log timestamps (duration field is always 0)
        time_log = json.loads(task.get('time_log', '[]'))
        total_seconds = sum(entry[1] - entry[0] for entry in time_log if len(entry) >= 2)
        quantity = round(total_seconds / 3600, 2)

        line_items.append({
            'type_id': '2',
            'task_id': task['id'],
            'notes': task.get('description', ''),
            'quantity': quantity,
            'cost': cost,
            'net_cost': round(quantity * cost, 2)
        })

invoice_payload = {
    'client_id': TARGET_CLIENT,
    'date': datetime.datetime.now().strftime('%Y-%m-%d'),
    'due_date': (datetime.datetime.now() + datetime.timedelta(days=30)).strftime('%Y-%m-%d'),
    'line_items': line_items
}

# Write to temp file — shell variables fail with complex JSON
with open('/tmp/invoice_payload.json', 'w') as f:
    json.dump(invoice_payload, f)
"
```

### Step 2: Create the Consolidated Invoice

```bash
curl -s -X POST "$INVOICE_NINJA_URL/api/v1/invoices" \
  -H "X-API-Token: $INVOICE_NINJA_API_TOKEN" \
  -H "X-Requested-With: XMLHttpRequest" \
  -H "Content-Type: application/json" \
  -d @/tmp/invoice_payload.json
```

### Step 3: Confirm and Report

Extract the invoice `number` and `amount` from the response.

**Key response fields:**
- `number` — the invoice number (e.g. `0012`)
- `amount` — total amount
- `invitations[0].link` — client portal view URL
- `invitations[0].key` — access key for the portal link

**Alternative:** If you just have a list of Task IDs and want the system to generate an invoice using default date values, use the bulk endpoint:
```bash
curl -s -X POST "$INVOICE_NINJA_URL/api/v1/tasks/bulk" \
  -H "X-API-Token: $INVOICE_NINJA_API_TOKEN" \
  -H "X-Requested-With: XMLHttpRequest" \
  -H "Content-Type: application/json" \
  -d '{"action": "invoice", "ids": ["TASK_1", "TASK_2"]}'
```

---

## Common Endpoints

| Action | Method | Endpoint |
|---|---|---|
| List clients | GET | `/clients` |
| Create task | POST | `/tasks` |
| Update task | PUT | `/tasks/{id}` |
| List tasks | GET | `/tasks?archived_at=0` |
| Create invoice | POST | `/invoices` |
| Bulk Actions | POST | `/tasks/bulk` (action: "invoice") |
| Send invoice | POST | `/invoices/{id}/send` |
| Mark paid | PUT | `/invoices/{id}` with `"status_id": "2"` |

---

## References

- `references/api-quirks.md` — Known API quirks, workarounds, and testing notes
