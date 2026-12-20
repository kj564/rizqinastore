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
  Total 53 tools. Semua input disanitasi/di-clamp; mutasi yang membuat
  referensi quest/dialog/event rusak ditolak utuh.


- Tools file penuh (12, v1.2.0): `list_files`, `read_file`,
  `search_files`, `preview_patch`, `patch_file`, `write_file`,
  `create_file`, `delete_file`, `validate_file`, `list_file_versions`,
  `rollback_file`, `deploy_files`. AI mana pun bisa membaca/mengedit
  semua file teks `game-tani/` + `god-mcp/` repo kj564/rizqinastore
  (termasuk patch index.html besar). Edit masuk overlay berversi di KV
  (staged, snapshot history maks 10/file, rollback bisa dibatalkan);
  `deploy_files` commit staged ke GitHub main agar Pages/Builds deploy
  otomatis. Deploy butuh secret `GITHUB_TOKEN` (fine-grained PAT khusus
  repo ini, Contents read/write) ditambah pemilik di dashboard
  Cloudflare; tanpa itu perubahan tetap staged dan dilaporkan jujur.
  Batas: hanya dua prefix path itu, file teks saja, `.env`/secret
  ditolak dan konten berpola secret ditolak, server tidak menjalankan
  kode, write utuh maks ~900 ribu karakter (file besar via patch).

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

## v1.3.0 sprite + edit langsung terpakai
- 12 tools sprite: `sprite_create/list/get/draw/palette/layer/frame/
  transform/preview/export/place/delete`. Canvas indexed maks 128x128,
  layer maks 16, frame maks 32, batch draw (pixel/line/rect/ellipse/
  polygon/flood/grid/outline/mirror), preview PNG, export JSON+PNG
  dataUrl ke `game-tani/sprites/`, place sebagai node beranimasi.
- Edit file: patch/write/create/delete otomatis deploy ke GitHub bila
  secret `GITHUB_TOKEN` ada; tanpa token hasil staged langsung bisa
  dimainkan di `/game` pada Worker ini (overlay index.html).

## v1.4.0 hasil REA Godot MCP (grup A/B)
- 6 tools baru (total 71), pola saja tanpa kode repo lain/kode arbitrer:
  `map_render_ascii` (ASCII ala DjinnFoundry), `tile_flood_fill`
  (atomik, maxCells, dry_run), `map_generate` seeded
  village/forest/path mode preview/apply ke worldOverride,
  `batch_mutate` atomik maks 64 ops + dry_run (pola RQL IvanMurzak),
  `map_preview_png` screenshot skematik (bukan render game asli),
  `sprite_qa` provenance + QA `unreviewed|needs_review` tidak pernah
  approved (pola MCPBytes; `sprite_create` menerima source/seed,
  prompt tidak disimpan, `sprite_export` menyertakan QA).
- Auth OAuth/Bearer, versi/history/rollback, batas node/tile/collision
  tetap sama; mutasi gagal satu = tidak ada yang tersimpan.

## v1.5.0 tileset stitching/grid packing
- 3 tools baru (total 74): `tileset_pack` (stitch sprite MCP yang ada
  atau daftar `spriteIds` jadi atlas: layout `grid` cell seragam /
  `shelf` rak rapat, `frames=all|first`, padding + extrude tepi
  anti-bleeding, power-of-two, metadata JSON rect + `pixelSha256`
  per tile, preview PNG, simpan KV + overlay
  `game-tani/tilesets/<id>.json`), `tileset_unpack` (atlas kembali
  jadi sprite: frame/durasi/palet sumber dipulihkan, piksel komposit
  identik, `prefix`/`overwrite` eksplisit), `tileset_validate`
  (overlap isi+slot, bleeding extrude/gutter/latar, POT, metadata,
  piksel round-trip hash + rekonstruksi 0 piksel beda; sumber id
  KV/overlay atau `tilesetJson` utuh). Atlas maks 1024x1024,
  tile maks 256.
