# AdaptyvBioFoundryAgent

MCP adapter for Adaptyv-style protein engineering design-build-test workflows, sequence libraries, experiment metadata, and result retrieval with guarded API calls.

This BioRouter extension is distributed as a BRXT bundle and licensed under Apache-2.0. Use it to inspect sequence libraries, plan experiment submissions, fetch result metadata, and keep wet-lab API calls provenance-first.

## Tools

- `get_adaptyvbiofoundryagent_status`
- `list_adaptyvbiofoundryagent_api_targets`
- `call_adaptyvbiofoundryagent_api`
- `plan_adaptyvbiofoundryagent_command`
- `run_adaptyvbiofoundryagent_command`
- `summarize_adaptyvbiofoundryagent_resource`

HTTP mutation methods are blocked unless the caller supplies `allow_mutation=true` after explicit user approval. Local command execution is disabled by default because the allowlist is empty; if commands are added later, `run_adaptyvbiofoundryagent_command` still requires `allow_execute=true`.

## Install

```bash
biorouter extension install adaptyvbiofoundryagent.brxt
```

## License

Apache-2.0.
