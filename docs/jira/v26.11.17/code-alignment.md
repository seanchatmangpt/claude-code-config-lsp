# code-alignment — claude-code-config-lsp v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/claude-code-config-lsp`
- Branch at generation: main
- HEAD: 04944437ab6e7d02a9f9b9d47887bc86bd7b13ad
- Tracked files: 310
- Tracked docs markdown: 97

## Build manifests (tracked at the commit above)
- `Cargo.toml`
- `ggen.toml`
- `CLAUDE.md`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 11
- `.chatmangpt`: 1
- `.cicd`: 1
- `.claude`: 8
- `.claude-plugin`: 3
- `.ggen`: 30
- `.praxis`: 1
- `docs`: 98
- `hooks`: 1
- `praxis`: 3
- `praxis-retrofit`: 2
- `schema`: 1
- `scripts`: 3
- `sparql`: 11
- `src`: 46
- `tests`: 90

## Prior doc waves
- `docs/jira/v26.9.19`
- `docs/jira/v26.11.3`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/claude-code-config-lsp
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
