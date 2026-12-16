# SpriteCanvas Skills & MCP Configs

Official agent skill and MCP setup files for [SpriteCanvas](https://spritecanvas.com?utm_source=github&utm_medium=repo_readme&utm_campaign=spritecanvas-skills), maintained by Arbnor Avarello (author of SpriteCanvas).

Connect your coding agent once to the remote Streamable HTTP MCP server at `https://spritecanvas.com/api/mcp` to design 2D game characters, generate animated sprite sheets with JSON atlases, compose 47-tile Blob autotile packs, and bake 2D normal maps directly from your editor.

## Quick start

### 1. Create a project API key

Open **Integrations** in the [SpriteCanvas app](https://spritecanvas.com/app/integrations?utm_source=github&utm_medium=repo_readme&utm_campaign=spritecanvas-skills) and create a key for one project. Pick **Read and write** if you want the agent to generate or export assets; read-only keys can inspect projects and prices but cannot submit jobs. The raw key is shown once.

Set it in your shell environment:

```bash
# macOS / Linux
export SPRITECANVAS_API_KEY="paste-your-key-here"
```

```powershell
# Windows PowerShell
$env:SPRITECANVAS_API_KEY="paste-your-key-here"
```

### 2. Connect your MCP client

**Claude Code (project file — recommended for shared repos)**

Copy [`configs/claude-code/.mcp.json`](configs/claude-code/.mcp.json) to your project root and restart Claude Code, then run `/mcp`. Because `.mcp.json` references `${SPRITECANVAS_API_KEY}`, no raw secret is written to the committed file.

**Claude Code (local user CLI shortcut)**

```bash
# macOS / Linux (local user config only — do not pass --scope project)
claude mcp add --transport http spritecanvas https://spritecanvas.com/api/mcp \
  --header "Authorization: Bearer $SPRITECANVAS_API_KEY"
```

```powershell
# Windows PowerShell (local user config only — do not pass --scope project)
claude mcp add --transport http spritecanvas https://spritecanvas.com/api/mcp `
  --header "Authorization: Bearer $env:SPRITECANVAS_API_KEY"
```

> Security note: the `claude mcp add` CLI commands expand your shell variable and store the resolved header in your local Claude config. Never combine `claude mcp add` with `--scope project` or commit that expanded secret. Use `configs/claude-code/.mcp.json` for project-level configs.

**Cursor**

Copy [`configs/cursor/mcp.json`](configs/cursor/mcp.json) to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global), then restart Cursor so it picks up `SPRITECANVAS_API_KEY`.

**Codex CLI**

Append [`configs/codex/config.toml`](configs/codex/config.toml) to `~/.codex/config.toml` and start a new Codex session in the shell where `SPRITECANVAS_API_KEY` is set.

> Note: Claude Desktop and claude.ai are not supported yet because the server uses Streamable HTTP with a custom `Authorization: Bearer` header. Any MCP client supporting Streamable HTTP and custom headers works.

### 3. Install the agent skill

Copy [`skills/spritecanvas-2d-assets/SKILL.md`](skills/spritecanvas-2d-assets/SKILL.md) into your agent's skills directory (for example `.claude/skills/spritecanvas-2d-assets/SKILL.md` or `.agents/skills/spritecanvas-2d-assets/SKILL.md`).

First test prompt:

```text
Use the SpriteCanvas MCP server. Check my credits with get_account and tell me the price first, then design a pixel art knight, show me the candidates, animate the one I pick walking east, and export the sprite sheet.
```

## Available Studio MCP tools

All 13 Studio tools run through the same server pipeline as the web app (9 lower-level `Advanced:` tools are also exposed for custom pipelines).

| Tool | Access | What it does |
| :--- | :---: | :--- |
| `get_account` | Read | Returns project scope, credit balance (`total`, `standard_only`, `paid`), and current generation prices. Call this before spending credits. |
| `list_characters` | Read | Lists project characters newest first, or inspects one character's adopted design and animation versions when `character_id` is passed. |
| `design_character` | Write | Creates a character and queues 1–4 candidate images (`side`, `top`, or `isometric`; `standard` or `high`). |
| `check_job_status` | Read | Lightweight single-row status poll returning `terminal` and recommended `poll_after_seconds` backoff. |
| `wait_for_job` | Read | Waits up to 25 seconds for a job and returns `version_id` plus signed download URLs (valid about 30 minutes) once finished. |
| `choose_design` | Write | Adopts one generated candidate image as the character's base design (free). |
| `animate_character` | Write | Queues a 5-second or 10-second animation (`idle`, `walk`, `run`, `jump`, `attack`, `hurt`, `death`, or custom description) in a chosen direction. |
| `export_animation` | Write | Cuts frames (2–32), removes background, and builds a PNG sprite sheet, JSON atlas, and ZIP. Re-call with `resume_token` while cutting/removing background, or poll `check_export` once `delivery_id` is returned. |
| `export_character_pack` | Write | Packs all exported animations of a character into one ZIP with `godot/character.tscn` and `godot/character.tres`. |
| `check_export` | Read | Polls a `delivery_id` from `export_animation` or `export_character_pack` until download URLs are ready. |
| `cancel_job` | Write | Cancels an unfinished job and releases its held credits. |
| `generate_autotile_pack` | Write | Generates a tileable orthogonal terrain material and deterministic `blob47` (47-tile) or `edge16` (16-tile) pack with paired normal map plus Godot 4 `.tres` and Tiled `.tsx` exports. |
| `make_normal_map` | Write | Bakes a deterministic 2D normal map (`godot4`, `unity_urp_2d`, `phaser3`, or `directx` preset) for an existing project asset version. Spends 0 credits on paid accounts. |

## Credits, exports, and guardrails

- **Welcome credits**: Eligible new accounts receive up to 30 welcome credits: 14 ready to use for 7 days (Standard quality only) and 16 that become available after any purchase (starting at $5 one-time) and then never expire. There are no daily free credits.
- **Generation rates**: Character designs cost 1 credit per candidate at Standard quality or 3 credits at High quality (default 4 candidates). Animations cost 10 credits per started 5-second block at Standard quality or 20 credits at High quality.
- **Credit packs**: $5 for 100 credits, $20 for 450 credits, or $60 for 1,500 credits. Pack credits never expire.
- **Exports and paid MCP tools**: Accounts that bought any credit pack or plan have no monthly export cap (PNG sheet, JSON atlas, GIF, MP4, ZIP, no watermark) and can run `export_animation`, `export_character_pack`, `generate_autotile_pack`, and `make_normal_map`. Free accounts created since 2026-11-17 cannot export.
- **Limits**: 60 tool calls per minute per API key. Credit-spending API-key tools (`design_character`, `animate_character`, `generate_autotile_pack`) enforce a concurrency cap of 2 active jobs and a 24-hour cap of 50 credits per key. Signed download links expire after about 30 minutes.
- **Engine verification**: Playback is verified in Godot 4, Phaser 3, and PixiJS 8; sheets also import into Unity 6.6 and 2022.2 with a free importer script.

## Free browser tools and CC0 packs (no signup)

If you only need browser post-processing or test sheets, these pages require no account:

- [2D Normal Map Generator](https://spritecanvas.com/tools/2d-normal-map/?utm_source=github&utm_medium=repo_readme&utm_campaign=spritecanvas-skills)
- [47-Tile Autotile Generator](https://spritecanvas.com/tileset-generator/?utm_source=github&utm_medium=repo_readme&utm_campaign=spritecanvas-skills)
- [Video to Sprite Sheet](https://spritecanvas.com/video-to-sprite-sheet/?utm_source=github&utm_medium=repo_readme&utm_campaign=spritecanvas-skills) · [Sprite Sheet Slicer](https://spritecanvas.com/sprite-sheet-slicer/?utm_source=github&utm_medium=repo_readme&utm_campaign=spritecanvas-skills) · [Sprite Sheet Maker](https://spritecanvas.com/sprite-sheet-maker/?utm_source=github&utm_medium=repo_readme&utm_campaign=spritecanvas-skills) · [GIF to Sprite Sheet](https://spritecanvas.com/gif-to-sprite-sheet/?utm_source=github&utm_medium=repo_readme&utm_campaign=spritecanvas-skills) · [Sprite Upscaler](https://spritecanvas.com/sprite-upscaler/?utm_source=github&utm_medium=repo_readme&utm_campaign=spritecanvas-skills)
- [17 Free CC0 Sprite Sheet Packs](https://spritecanvas.com/free-sprite-sheets/?utm_source=github&utm_medium=repo_readme&utm_campaign=spritecanvas-skills)

## Docs & support

- Client guides: [Claude Code](https://spritecanvas.com/claude/?utm_source=github&utm_medium=repo_readme&utm_campaign=spritecanvas-skills) · [Cursor](https://spritecanvas.com/cursor/?utm_source=github&utm_medium=repo_readme&utm_campaign=spritecanvas-skills) · [Codex CLI](https://spritecanvas.com/codex/?utm_source=github&utm_medium=repo_readme&utm_campaign=spritecanvas-skills) · [REST API & OpenAPI](https://spritecanvas.com/sprite-sheet-api/?utm_source=github&utm_medium=repo_readme&utm_campaign=spritecanvas-skills)
- Engine guides: [Godot 4](https://spritecanvas.com/docs/godot-sprite-sheet-animation/?utm_source=github&utm_medium=repo_readme&utm_campaign=spritecanvas-skills) · [Phaser 3](https://spritecanvas.com/docs/phaser-sprite-sheet-animation/?utm_source=github&utm_medium=repo_readme&utm_campaign=spritecanvas-skills)
- Questions or bug reports: [SpriteCanvas Discord](https://discord.gg/5WBjr3juz)

## License

MIT — see [LICENSE](LICENSE).
