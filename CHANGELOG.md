# Changelog

## 5.0.7

- Honor explicit project IDs when resolving credentials. Check the bound project in stats and send `expected_project` with each write, including retries.
- Distinguish tools advertised by the current connection from tools available on demand.
- Pass the write receipt's revision as `expected_revision` to read or inspect a specific document. A pinned read with an unconfirmed revision returns no text, including on older servers.

## 5.0.6

- Pass the optional `evidence_id` to `snipara_get_chunk` to retrieve a cited chunk from the expected document revision.
- Pass the optional `path` to `snipara_index_health` to inspect indexing progress for one document.
- Both arguments require a hosted server that supports them. Existing calls can omit them.

## 5.0.5

- Memory scope descriptions no longer announce a `project` default. When `scope` is omitted, an integrator client key that passes `external_user_id` writes and recalls at `user` scope, and anyone else at `project` scope; integrator client keys cannot use `scope=team`. The hosted server has behaved this way since 2026-12-17.
- `expected_project` is described as a check to send with every write: the Snipara project, or the GitHub owner/repo, of the repository whose files the work changes, not the repository of the current folder.
- Tool descriptions only: no tool, argument or forwarding change.

## 5.0.4

- `snipara_remember` and `snipara_remember_if_novel` accept `space`: for a key limited to several spaces, the id or slug of the one to store the memory in. Without it the memory lands in the key's first space; a space outside the key's spaces is refused. Callers with no space limit ignore it.
- The hosted server has offered this since 2026-12-13.

## 5.0.3

- Add `snipara_visibility` and `snipara_visibility_suggest` to the tool contract. Project admins set who outside the project may read documents and memories (PUBLIC, SHARED or CONFIDENTIAL, the default), by hand or with rules; agents suggest levels, closing applies at once and opening waits for an admin.
- `snipara_remember` and `snipara_remember_if_novel` accept `visibility`, `origin` and `counterpart_id`. A memory with `origin: external` records what an outside party said: it is stored as a confidential candidate for review and returned with `trusted: false`.
- The hosted server has offered these since 2026-12-09.

## 5.0.2

- The 35 project write tools accept an optional `expected_project`: the slug or ID of the project you mean to write to. If the connection is bound to another project, the server refuses the call and nothing is written. The client forwards the argument on every write and reports a refusal as an error, never as a stored result.
- `snipara_inject` and `snipara_clear_context` keep the local session context when the server refuses the call.
- README brought up to date: the 12-tool default surface, the current `snipara_*` names, and no Orchestrator.

## 5.0.1

- Add `snipara_delete_document` to the tool contract. The hosted server has offered it since 2026-11-27: it deletes one document by path, with its chunks and vectors, and only from the project of the caller's key. The package did not list it, so stdio clients could not call it.

## 5.0.0

- Move to version 2 of the MCP Python SDK (`mcp>=2.3.0,<3`). The stdio server answers MCP 2026-07-28 clients as well as the handshake versions up to 2025-11-25. An environment that also needs `mcp<2` keeps 4.0.4.
- Arguments of listed tools are still checked against their schema; the SDK no longer does it. The check adds a direct dependency on `jsonschema`.
- Tool metadata is sent as `_meta`, as MCP defines it. It was sent as `meta`, which clients ignore.
- Remove the `multi_project_query` helper. It called the project endpoint, which does not serve team-wide queries, so it always failed. Use `POST /v1/team/{team_slug}/mcp`.

## 4.0.4

- Regenerated tool contract: `minimum_change_evidence` describes its check object once instead of eleven times, which takes `snipara_context_query` from 6,806 to 1,796 tokens and `snipara_code_impact` from 6,040 to 1,030. The accepted fields are unchanged; the hosted server bounds and filters them. `snipara_remember_if_novel` takes `include_metadata`: the hosted server answers with a compact receipt unless it is true.

## 4.0.3

- Regenerated tool contract: `snipara_remember_if_novel` takes `supersedes`, the memories the new one replaces; they are marked superseded when it is stored.

## 4.0.2

- Regenerated tool contract: `snipara_help` no longer lists `orchestrator` among `runtimes`. Orchestrator was folded into Companion; the hosted server reports a declared `orchestrator` as retired.

## 4.0.1

- Regenerated tool contract: `include_all_tiers` of `snipara_context_query` is documented as deprecated (every tier is searched).

## 4.0.0

- Remove swarm and hierarchical-task tool wrappers, dispatch branches and public tool definitions, including legacy rlm*task*\* queue aliases.
- Forward memory sources and expose the retained memory lifecycle tools in the regenerated contract.
- Migration: remove calls to deleted swarm, htask and queue tools; rediscover the supported tool contract before updating clients.
