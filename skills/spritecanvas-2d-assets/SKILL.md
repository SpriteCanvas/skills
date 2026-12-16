---
name: spritecanvas-2d-assets
description: Generate 2D game character sprite sheets, 47-tile Blob autotiles, and engine-ready 2D normal maps through the SpriteCanvas MCP server (https://spritecanvas.com/api/mcp). Use when a user asks to design or animate 2D game characters, build transparent PNG sprite sheets with JSON atlases or Godot 4 scenes, generate tileable 47-tile terrain packs, or bake 2D normal maps for Godot 4, Unity URP 2D, Phaser 3, or DirectX.
---

# SpriteCanvas 2D Game Assets Skill

Use this skill whenever the `spritecanvas` MCP server is connected (`https://spritecanvas.com/api/mcp`, Streamable HTTP with `Authorization: Bearer $SPRITECANVAS_API_KEY`).

## Hard Rules Before Spending Credits

1. **Always call `get_account` first.** Report the user's available credit balance (`standard_only` vs `paid`) and the exact credit cost of the planned step before calling any credit-spending tool (`design_character`, `animate_character`, `generate_autotile_pack`).
2. **Respect quality tier restrictions.** `standard_only` credits (welcome grants) only work with `quality: "standard"`. High quality (`quality: "high"`) requires paid credits.
3. **Never blind-retry credit-spending calls after a lost response.**
   - Always send a stable `request_id` on `design_character`, `animate_character`, and `generate_autotile_pack`.
   - If a `design_character` response is lost, **call `list_characters` first** to see whether the character was already created. Only retry `design_character` if you have both `character_id` and `draft_id` from an earlier response (pass them alongside the same `request_id`); if `draft_id` is unavailable, stop and ask the user before submitting again so you do not create and charge a duplicate character.
   - If an `animate_character` response is lost, check `list_characters` or `wait_for_job` before submitting again; retrying with the same `request_id` is refused rather than double-charged.
4. **Never commit raw API keys.** Always reference `SPRITECANVAS_API_KEY` from the shell environment (use `${SPRITECANVAS_API_KEY}` in `.mcp.json` or `bearer_token_env_var` in Codex config).
5. **Download assets immediately.** Signed download URLs expire after about 30 minutes. Fetch and save files into the user's game project directory right away.

## Workflow 1: Character Design -> Animation -> Sprite Sheet

1. **Inspect existing characters or price first**:
   - Call `get_account` to confirm balance and rates.
   - Call `list_characters` if the user wants to reuse an existing character.
2. **Design candidate images**:
   - Call `design_character` with `name`, `description`, optional `style`, `viewpoint` (`side`, `top`, or `isometric`), `quality` (`standard` or `high`), `candidates` (`1`–`4`, default `4`), and a stable `request_id`.
   - Wait for completion by polling `check_job_status` using its returned `poll_after_seconds`, then call `wait_for_job` once `terminal` is `true` to get candidate `version_id`s and preview `image_url`s.
   - Show the candidates to the user and wait for their choice.
3. **Adopt the chosen design**:
   - Call `choose_design` with `character_id` and the picked `version_id` (free, idempotent).
4. **Animate one action + direction**:
   - Call `animate_character` with `character_id`, `action` (`idle`, `walk`, `run`, `jump`, `attack`, `hurt`, `death`, or a custom action with `description`), `direction` (`east`, `west`, `south`, `north`; `top` and `isometric` also support diagonals), `duration_seconds` (`5` or `10`), `quality`, and `request_id`.
   - Poll `check_job_status` at the returned `poll_after_seconds` interval until `terminal` is `true`, then call `wait_for_job` once to obtain the animation `version_id`.
5. **Export sprite sheet or full Godot 4 character pack** (requires any credit pack or paid plan on accounts created since 2026-11-17):
   - Call `export_animation` with `character_id`, `version_id`, `frames` (`2`–`32`, default `8`), `columns` (`1`–`8`, default `4`), and `padding` (`0`–`16`, default `2`).
   - While `status` is `"processing"` and a `resume_token` is returned (frame cutting or background removal), re-call `export_animation` with the same arguments plus `resume_token`. Once a `delivery_id` is returned (file packaging), poll `check_export` with `delivery_id` until `status` is `"ready"`.
   - Save the returned PNG sprite sheet, JSON atlas, and ZIP into the project. Note that MCP exports skip manual browser edge cleanup, so inspect the transparent PNG edges for any background halo before shipping.
   - Once animations are exported, call `export_character_pack` to get one ZIP containing `animations/<action>_<direction>/` plus `godot/character.tscn` (`AnimatedSprite2D`) and `godot/character.tres` (`SpriteFrames`).

## Workflow 2: 47-Tile Blob or 16-Tile Autotile Pack

Requires any credit pack or paid plan (`402 EXPORT_FORMAT_PAID` on free workspaces).

1. Call `generate_autotile_pack` with:
   - `name` (max 120 chars), `description` (describe a tileable orthogonal top-down material with flat lighting)
   - `mode`: `"blob47"` (47-tile Blob for Godot corners+sides or Tiled Mixed) or `"edge16"` (16 cardinal edge tiles)
   - Optional `tile_size` (`16`, `32`, `64`, or `128`), `style_preset_id` (`painterly`, `anime`, `toy3d`, `pixel`, `comic`, `dark_painting`, or `auto`), `edge_style` (`pixel` or `smooth`), `outline_mode` (`none`, `hard`, `soft`), `edge_softness_px` (`0`–`8`), `seed`, `quality`, and `request_id`.
2. Poll `check_job_status` with `job_id` at `poll_after_seconds` (default 12s) until `terminal` is `true`.
3. Call `wait_for_job` once to retrieve signed download URLs for the tile atlas, paired normal map, Godot 4 `terrain.tres`, and Tiled `terrain.tsx`.

## Workflow 3: Deterministic 2D Normal Map Bake

Requires any credit pack or paid plan (`402 EXPORT_FORMAT_PAID` on free workspaces); **spends 0 credits**.

1. Obtain `asset_id` and `version_id` from `list_assets` / `get_asset_versions` (for characters, `character_id` is the `asset_id`; `version_id` also comes from `list_characters` or `wait_for_job`).
2. Call `make_normal_map` with `asset_id`, `version_id`, and `preset` (`"godot4"`, `"unity_urp_2d"`, `"phaser3"`, or `"directx"`).
   - Optional overrides: `mode` (`pixel` hard bevel or `smooth` dome), `bevel_radius` (`1`–`16`), `strength` (`0.2`–`8`), `detail_weight` (`0`–`0.35`), `invert_y` (boolean, defaults to `false`; set only if overriding the engine preset), and `cell_width` / `cell_height` (for multi-frame sheets).
3. If not immediately ready, poll `check_job_status` at `poll_after_seconds` (default 8s) until `terminal` is `true`, then call `make_normal_map` again with the same inputs to retrieve `normal_map_url` (valid 30 minutes; re-calling with the same inputs renews an expired link).

## Handling Errors & Guardrails

- **`API_KEY_READ_ONLY`**: Ask the user to create a Read and write key in `https://spritecanvas.com/app/integrations`.
- **`EXPORT_LIMIT` / `EXPORT_FORMAT_PAID`**: Report the server message verbatim. Exports, `generate_autotile_pack`, and `make_normal_map` require any credit pack (starting at $5 one-time) or paid plan.
- **`RATE_LIMITED`**: Wait 60 seconds (limit is 60 calls/min per key).
- **API key write caps**: Credit-spending API-key tools (`design_character`, `animate_character`, `generate_autotile_pack`) allow at most 2 concurrent active jobs and 50 credits per 24 hours per key.
- **Cancel stuck jobs**: Use `cancel_job` with `job_id` to release held credits on unfinished tasks.
