# Invoice Ninja v5 Skill

**Author:** Evan De Los Santos
**Version:** 1.4.0
**License:** MIT

## Overview

Hermes Agent skill for managing Invoice Ninja v5 via its REST API. Built from scratch to automate client management, time tracking, task logging, and invoicing.

## What It Solves

- **Time tracking** — log hours against tasks without manual entry
- **Consolidated invoicing** — aggregate multiple un-invoiced tasks into a single invoice
- **Error-proof workflows** — 9 documented API quirks and pitfalls with solutions
- **Automated billing** — cron job runs monthly to generate invoices from tracked time

## Key Features

- **Duration calculation from time_log timestamps** — Invoice Ninja's `duration` field returns 0; this skill calculates actual hours from timestamp arrays
- **Temp-file payloads** — complex JSON payloads written to temp files instead of shell variables to avoid escaping issues
- **Consolidated invoice workflow** — single POST with `line_items` array instead of per-task API calls
- **Stringified JSON handling** — properly builds the nested JSON-in-JSON `time_log` format the API requires

## Structure

| File | Purpose |
|---|---|
| `SKILL.md` | Full workflow documentation, endpoints, and pitfalls |
| `README.md` | This overview |

## API Pitfalls Documented

1. Mandatory `X-Requested-With: XMLHttpRequest` header
2. Hashed string IDs (not integers)
3. Cost vs. price fields for tasks/expenses
4. Stringified JSON time_log format
5. No blind retries on failures
6. Task selection filtering
7. Client deletion flags
8. Duration field always returns 0
9. Complex JSON payloads need temp files

## License

MIT
