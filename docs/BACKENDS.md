# tapstone-game — outside backends

Tiered backlog of every outside source or service this project talks to (rule: every project with outside sources keeps this file).
Status: live · planned · idea. Account/plan: what it needs. Caveats: rights/terms. Token: the credential the call needs (name the vault item or the kind, never a value). Token-less by: a route that needs no credential, or "unclear".

| tier | backend | what for | account / plan | caveats | status | Token | Token-less by |
|---|---|---|---|---|---|---|---|
| real API | GitHub Gists API (api.github.com/gists/<id>) | runtime config for the Roblox server: the table URL and codes | GitHub account; plan unclear | the gist id is a secret the operator sets (roblox/src/server/Main.server.luau:7) | live (roblox/src/shared/TableConfig.luau:40; roblox/src/server/Main.server.luau:7) | the secret gist id, set by the operator; not in the repo | unclear (the config JSON can also be given directly, roblox/src/shared/TableConfig.luau:40-41) |
| vendor | Cloudflare quick tunnel (*.trycloudflare.com) | the arena server reached by the Roblox game and the playtest tools | no account named; the tunnel hostname is set per run | the hostname is set by the operator for each run (roblox/src/server/Main.server.luau:12; roblox/tools/set-config.py:4) | live (roblox/src/shared/ArenaApi.luau:69) | none named | unclear |
| vendor | Roblox platform (game host) | the game the Roblox server and client run in | Roblox account; plan unclear | rights and terms unclear | unclear | unclear (Roblox login is not named in the repo) | unclear |
| real API | Hugging Face model hub (huggingface.co) | keyword-spotting model files fetched by the web XR tool | none named (public downloads) | licence per model file unclear; dev-time tool, not device runtime | live (rust/tapstone-web/www/xr/tools/fetch_kws.mjs:47, :123) | none named | yes (public downloads, no credential named) |
| real API | npm registry (registry.npmjs.org) | sherpa-onnx tarball fetched by the keyword-spotting tool; npm packages for the web XR build | none named (public registry) | dev-time only, not runtime | live (rust/tapstone-web/www/xr/tools/fetch_kws.mjs:55; rust/tapstone-web/www/xr/package-lock.json:30) | none named | yes |
| feed | raw.githubusercontent.com (luau-lsp globalTypes) | Luau type definitions downloaded by the typecheck script | none named (public GitHub raw files) | dev-time only, not runtime | live (roblox/tools/typecheck.sh:11) | none named | yes |

## Where this came from

- Gist config fetch: `roblox/src/shared/TableConfig.luau:40` (gist API answer), `roblox/src/server/Main.server.luau:7` (api.github.com/gists/<id>, a secret gist the launcher reads).
- Tunnel: `roblox/src/server/Main.server.luau:12` (ArenaUrl, a trycloudflare tunnel); `roblox/src/shared/ArenaApi.luau:69`; `roblox/tools/set-config.py:4`, `roblox/tools/set-config.py:5`.
- Roblox: `roblox/src/server/Main.server.luau` and the `roblox/` tree (the game host itself); `CLAUDE.md:13` names the Roblox remote seat design.
- Hugging Face: `rust/tapstone-web/www/xr/tools/fetch_kws.mjs:47` (`const HF = 'https://huggingface.co'`), fetched at `:123`.
- npm: `rust/tapstone-web/www/xr/tools/fetch_kws.mjs:55` (sherpa-onnx tarball); `rust/tapstone-web/www/xr/package-lock.json:30`.
- luau-lsp: `roblox/tools/typecheck.sh:11`.

Skeleton written 2026-12-10 from the repo's own files only; unclear cells are for the owner.
