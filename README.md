# Adaptyv Biofoundry

A Biorouter extension for Adaptyv Foundry.

Read Adaptyv Foundry targets, sequences, experiments, quotes and results, and make writes that Biorouter asks you to approve. Your token goes only to devs.adaptyvbio.com.

Current version: **0.2.1**

This is a Biorouter extension (a `.brxt` bundle) built on the BRXT adapter kit
1.0.1. Install it from BAAM in Biorouter, or from a file:

```bash
biorouter extension install dist/adaptyvbiofoundryagent.brxt
```

## Tools

- `adaptyv_status`: shows which targets are configured, their routes and which settings are present. It never shows a value and makes no network call.
- `adaptyv_get`: reads from a target. It sends `GET`, or `POST` on routes declared as reads, and is marked read only, so Biorouter's Smart approval runs it without asking.
- `adaptyv_write`: changes data on a declared write route. It is marked destructive, so Biorouter asks you before every call.

## Targets

| Target | Base URL | Credential | Reads | Writes |
| --- | --- | --- | --- | --- |
| `foundry` | `https://devs.adaptyvbio.com/api/v1` | `ADAPTYV_API_KEY` (bearer) | GET `/**`, POST `/experiments/cost-estimate` | POST `/experiments`, PATCH `/experiments/*`, POST `/experiments/*/submit`, POST `/experiments/*/quote/confirm`, POST `/sequences`, POST `/targets/request-custom` |

## Settings

| Variable | Required | Secret | Purpose |
| --- | --- | --- | --- |
| `ADAPTYV_API_KEY` | yes | yes | Adaptyv Foundry API token from the Adaptyv portal |
| `ADAPTYV_LOG_LEVEL` | no | no | Logging level |

## How it protects your credentials

- Each credential is attached only to requests for its own target's host. A full URL
  that names another host, a path starting with `//`, plain `http` and a redirect to
  another host are all refused, so a prompt that names a URL cannot move a key off
  the service it belongs to.
- Reads use `GET`, or `POST` on the routes declared as reads. Writes go through a
  separate tool that Biorouter asks you to approve every time, and only to declared
  routes.
- The extension never runs a local command. Use Biorouter's Developer shell for that.
- Credential values never appear in tool results, error messages or logs.

## Develop and release

```bash
uv sync
uv run python -m unittest discover -s tests -v   # contract tests and leak suite
uv run python scripts/build_brxt.py               # writes dist/adaptyvbiofoundryagent.brxt and SHA256SUMS
uv run python scripts/version.py X.Y.Z            # moves every version string together
```

Push a tag `vX.Y.Z` equal to the manifest version to publish a release. The release
workflow refuses any other tag. Do not edit `src/adaptyvbiofoundryagent/_kit/` or `tests/kit_testing/`:
they are vendored from the kit in the Biorouter repository
(`scripts/brxt-adapter-kit/`, documented in `docs/extensions/brxt-adapter-kit.md`).

## Provenance and credits

Made by the Baranzini Lab (Wanjun Gu, UCSF).

Original work of the Baranzini Lab.

### Software credits

| Source | Version | Licence | Credit |
| --- | --- | --- | --- |
| [fastmcp](https://github.com/PrefectHQ/fastmcp) | 4.2.3 | Apache-2.0 | Prefect |
| [httpx](https://github.com/encode/httpx) | 0.28.1 | BSD-3-Clause | Encode OSS Ltd |
| [pydantic](https://github.com/pydantic/pydantic) | 2.13.4 | MIT | Pydantic Services Inc. and individual contributors |
| [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) | 2.3.0 | MIT | Anthropic, PBC |

Curated and organized by Wanjun Gu, Baranzini Lab, UCSF.

## License

Apache-2.0. See `LICENSE` and `NOTICE`.
