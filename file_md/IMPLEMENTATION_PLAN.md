# IMPLEMENTATION_PLAN.md — Phase-Based Implementation

> Dibuat oleh: Claude (Software Architect)
> Untuk: Cursor AI (implementasi)

---

## Prinsip Implementasi

- **Tidak ada target hari** — selesaikan satu phase dulu, baru lanjut
- **Setiap phase harus bisa ditest** di Roblox Studio sebelum lanjut ke phase berikutnya
- **Jangan lompat phase** — setiap phase adalah fondasi phase berikutnya
- Jika ada bug, fix dulu sebelum lanjut

---

## Phase 1 — Player Bisa Masuk & Berdiri di Map

**Goal:** Game bisa dibuka, player spawn, tidak ada error.

**Selesai kalau:**
- [ ] Player bisa join game
- [ ] Player muncul di map (bisa berjalan, loncat)
- [ ] Tidak ada error merah di Output
- [ ] Folder struktur Workspace sudah ada: `Map/`, `SpawnZones/`, `MonsterFolder/`

**File yang dibuat Cursor:**
- Workspace setup (terrain / baseplate)
- `ServerScriptService/GameManager.server.lua` (kosong dulu, hanya print "Game started")

> ✅ Test: Join → player spawn → bisa jalan → tidak ada error → **lanjut Phase 2**

---

## Phase 2 — Monster Muncul di World

**Goal:** Monster terlihat di map, player bisa lihat dan mendekati.

**Selesai kalau:**
- [ ] Minimal 1 monster model muncul di map saat game start
- [ ] Monster ada di folder `Workspace/MonsterFolder/`
- [ ] Monster punya UID di Name-nya
- [ ] Monster hilang otomatis setelah beberapa menit

**File yang dibuat Cursor:**
- `ReplicatedStorage/Modules/MonsterConfig.lua` (minimal 2-3 species)
- `ServerStorage/MonsterModels/` (model placeholder boleh pakai Part dulu)
- `ServerScriptService/SpawnService.lua`

> ✅ Test: Join → tunggu sebentar → monster muncul di map → bisa didekati → **lanjut Phase 3**

---

## Phase 3 — Player Bisa Menangkap Monster

**Goal:** Player dekati monster, tekan tombol, monster tertangkap.

**Selesai kalau:**
- [ ] Player tekan E dekat monster → muncul feedback (boleh teks di Output dulu)
- [ ] Monster hilang dari world setelah ditangkap
- [ ] Rarity & mutation sudah diroll di server
- [ ] Anti-exploit sudah ada: validasi jarak, rate limit, roll di server

**File yang dibuat Cursor:**
- Semua `RemoteEvents` & `RemoteFunctions` di ReplicatedStorage
- `ReplicatedStorage/Modules/MutationService.lua`
- `ServerScriptService/CaptureService.lua`
- `StarterPlayerScripts/ClientController.client.lua` (input E saja dulu)

> ✅ Test: Dekati monster → tekan E → monster hilang → Output print hasil rarity → **lanjut Phase 4**

---

## Phase 4 — Inventory Tersimpan & Bisa Dilihat

**Goal:** Monster yang ditangkap tersimpan dan tampil di UI.

**Selesai kalau:**
- [ ] Monster hasil tangkapan masuk inventory
- [ ] Ada UI inventory sederhana (list / grid)
- [ ] Data tersimpan ke DataStore — setelah rejoin monster masih ada
- [ ] Inventory update otomatis setelah capture

**File yang dibuat Cursor:**
- `ServerScriptService/InventoryService.lua`
- `ServerScriptService/DataService.lua`
- `StarterGui/MonsterInventoryUI`
- `StarterPlayerScripts/UIController.client.lua`

> ✅ Test: Tangkap monster → buka inventory → tampil → leave → rejoin → masih ada → **lanjut Phase 5**

---

## Phase 5 — Summon Monster ke World

**Goal:** Player panggil monster dari inventory, monster muncul di dunia.

**Selesai kalau:**
- [ ] Tombol "Summon" di inventory UI berfungsi
- [ ] Monster muncul di depan player
- [ ] Hanya bisa summon 1 monster sekaligus
- [ ] Monster mengikuti player

**File yang dibuat/diupdate Cursor:**
- `ServerScriptService/MountService.lua` (bagian summon)
- Update `StarterGui/MonsterInventoryUI` (tambah tombol Summon)

> ✅ Test: Buka inventory → klik Summon → monster muncul → ikut player → **lanjut Phase 6**

---

## Phase 6 — Mount System

**Goal:** Player bisa naik monster, speed berubah, bisa turun.

**Selesai kalau:**
- [ ] Tombol "Mount" berfungsi setelah monster di-summon
- [ ] Player naik monster (weld ke karakter)
- [ ] WalkSpeed berubah sesuai species
- [ ] HUD tampil nama & rarity monster yang sedang di-mount
- [ ] Tombol "Dismount" berfungsi

**File yang dibuat/diupdate Cursor:**
- Update `ServerScriptService/MountService.lua`
- `StarterGui/MountHUD`

> ✅ Test: Summon → Mount → naik monster → speed beda → Dismount → kembali normal → **lanjut Phase 7**

---

## Phase 7 — Polish & Stabilisasi

**Goal:** Game stabil, data aman, siap ditest oleh orang lain.

**Selesai kalau:**
- [ ] Auto-save setiap 5 menit berjalan
- [ ] Semua DataStore operation pakai pcall
- [ ] Tidak ada error merah saat normal gameplay
- [ ] Edge case tertangani: inventory penuh, monster sudah pergi, dll

> ✅ Test semua phase dari awal sampai akhir tanpa error → **Alpha v1 DONE**

---

## Alpha v1 Selesai Kalau

Satu pertanyaan ini bisa dijawab setelah playtesting:

> **"Apakah player mau menangkap monster kedua?"**

Kalau jawabannya **ya** → loop bekerja → lanjut ke beta planning bersama Mavex & Ryan.
