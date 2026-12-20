# Skenario God MCP

Remote MCP server agar AI mana pun milik pemilik bisa membaca/mengubah tweak world
building game tani Skenario Ladang Incarnation (editor `/god`).

- Pola: Cloudflare Worker, OAuth 2.1 + DCR untuk AI client apa pun (persetujuan
  wajib kata sandi pemilik), Bearer pemilik untuk AI CLI apa pun.
- Tweak disimpan di KV (`TWEAK_KV`), versi + waktu ubah tercatat, plus
  history snapshot sebelum simpan (maks 20) untuk `list_versions` /
  `rollback_version` / `preview_changes` / `apply_changes`.
- Halaman `/god` menarik/mendorong tweak lewat `GET/PUT /api/tweak`
  (Bearer pemilik, CORS hanya `https://kj564.github.io` + localhost),
  lalu menyimpannya ke localStorage yang dibaca game. Game melapor error
  runtime lewat `POST /api/errors` (Bearer pemilik, log KV maks 50).
- Tools tweak (13): `get_tweak`, `get_world_building`, `set_names`,
  `set_district`, `set_building`, `set_npc`, `set_zone`, `set_crop_price`,
  `set_market_hours`, `set_world_options`, `export_tweak`,
  `import_tweak`, `reset_tweak`.
- Tools editor setara Godot atas `tweak.worldOverride` (map 64x48;
  node maks 200, tile maks 1000, collision maks 200, quest maks 32,
  event maks 64; teks bersih, tanpa kode arbitrer): `list_versions`,
  `rollback_version`, `preview_changes`, `apply_changes`,
  `get_scene_tree`, `get_node`, `create_node`, `update_node`,
  `move_node`, `delete_node`, `duplicate_node`, `paint_tile`,
  `paint_rect`, `place_decoration`, `set_collision`, `remove_collision`,
  `set_npc_route`, `set_quest`, `delete_quest`, `set_dialog_tree`,
  `set_event`, `delete_event`, `validate_world`, `simulate_path`
  (BFS hindari collision solid + tile air), `report_game_error`,
  `get_game_errors`, `export_world`, `import_world`.
  Total 41 tools. Semua input disanitasi/di-clamp; mutasi yang membuat
  referensi quest/dialog/event rusak ditolak utuh.

## Deploy (sekali, oleh pemilik)

```sh
cd ~/workspace/projects/skenario-god-mcp
npx wrangler login
npx wrangler kv namespace create OAUTH_KV   # salin id ke wrangler.jsonc
npx wrangler kv namespace create TWEAK_KV   # salin id ke wrangler.jsonc
npx wrangler secret put OWNER_PASSWORD      # kata sandi persetujuan OAuth
npx wrangler secret put MCP_BEARER_TOKEN    # token AI CLI + sinkron /god
npx wrangler deploy
```

Hasilnya URL `https://skenario-god-mcp.<subdomain>.workers.dev/mcp`.
Isi URL + token itu di panel **🔌 MCP** pada halaman `/god`,
dan daftarkan URL yang sama sebagai custom connector di AI client mana pun.

Jangan pernah menaruh kata sandi/token di repo atau chat.
