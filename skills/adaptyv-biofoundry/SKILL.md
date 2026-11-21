---
name: adaptyv-biofoundry
description: "How to call AdaptyvBioFoundryAgent's tools to read Foundry targets, experiments and results."
---

# Calling AdaptyvBioFoundryAgent

This skill says how to call the AdaptyvBioFoundryAgent extension's tools. For the method itself, use the BAAM skill `structural-biology`.

## Tools

- `adaptyv_status`: shows which targets are configured, their routes and which settings are present. It never shows a value and makes no network call.
- `adaptyv_get`: reads from a target. It sends `GET`, or `POST` on routes declared as reads, and is marked read only, so Biorouter's Smart approval runs it without asking.
- `adaptyv_write`: changes data on a declared write route. It is marked destructive, so Biorouter asks you before every call.

## Targets

| Target | Base URL | Credential | Reads | Writes |
| --- | --- | --- | --- | --- |
| `foundry` | `https://devs.adaptyvbio.com/api/v1` | `ADAPTYV_API_KEY` (bearer) | GET `/**`, POST `/experiments/cost-estimate` | POST `/experiments`, PATCH `/experiments/*`, POST `/experiments/*/submit`, POST `/experiments/*/quote/confirm`, POST `/sequences`, POST `/targets/request-custom` |

## Rules

- Call `adaptyv_status` first. It shows which targets are configured and which
  settings are missing, without showing any value.
- Pass `path` relative to the target's base URL, for example `/info/health`. Put
  query values in `query`, not in the path.
- A full URL is accepted only on the target's own host. The extension refuses any
  other host, so do not try to reach other services through it.
- Never put a credential in a tool argument. The extension attaches it.
- `adaptyv_write` changes data. Use it only for what the person asked for; Biorouter asks them to approve every call.
