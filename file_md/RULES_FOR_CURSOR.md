# RULES_FOR_CURSOR.md — Aturan Wajib untuk Cursor AI

> Baca file ini PERTAMA sebelum menyentuh kode apapun.
> Aturan ini dibuat oleh Software Architect (Claude) atas instruksi Owner (Ryan) dan CEO (Mavex).

---

## Identitas Project

- **Nama game:** Mavex Monster Game
- **Platform:** Roblox Studio (Luau)
- **Phase:** Alpha v1
- **Tujuan alpha:** Validasi satu pertanyaan: *"Apakah player mau menangkap monster kedua?"*

---

## Aturan Scope (WAJIB DIPATUHI)

### ✅ BOLEH dibangun:
1. Monster Spawn
2. Capture System
3. Monster Inventory
4. Summon Monster
5. Mount System
6. Save Data
7. Rarity / Mutation System

### ❌ DILARANG KERAS ditambahkan:
- Battle / combat system
- PvP (player vs player)
- Trading
- Breeding
- Guild / clan
- Crafting
- Marketplace / shop
- Skill tree
- Quest system kompleks
- Monetization / Robux

**Jika ada ide bagus di luar scope:** Catat di `IDEAS_BACKLOG.md`, jangan implementasi sekarang.

---

## Aturan Kode

### 1. Server-Authoritative (NON-NEGOTIABLE)
```
❌ SALAH: Client roll rarity, kirim hasil ke server
✅ BENAR: Client kirim request, server roll rarity, server kirim hasil ke client
```

Semua logika game (capture chance, rarity roll, inventory write, mount validation) hanya boleh dieksekusi di server.

### 2. Nama Fungsi Tidak Boleh Diubah
Semua nama fungsi di `CODE_SKELETONS.md` sudah final. Modul lain depend on nama ini.
```
❌ SALAH: InventoryService.AddToCollection()
✅ BENAR: InventoryService.AddMonster()
```

### 3. Selalu Gunakan pcall untuk DataStore
```lua
❌ SALAH: playerStore:SetAsync(key, data)
✅ BENAR: local ok, err = pcall(function() playerStore:SetAsync(key, data) end)
```

### 4. Jangan Simpan Instance ke DataStore
```lua
❌ SALAH: profile.character = player.Character
✅ BENAR: profile.monsters = { ... }  -- hanya string, number, boolean, table
```

### 5. Require di Atas File
```lua
✅ BENAR: letakkan semua require() di baris pertama, sebelum fungsi apapun
```

### 6. Tidak Ada ModuleScript di Workspace
Semua ModuleScript harus di `ReplicatedStorage/Modules` atau `ServerScriptService`.

---

## Aturan Keamanan

- **Jangan pernah trust data dari client** selain string dan number sederhana
- **Selalu validasi jarak** sebelum proses capture
- **monsterId dibuat server**, bukan diterima dari client
- **Rate limit** semua request: max 1 RequestCapture per 2 detik per player
- **Cek ownership** sebelum summon, mount, atau release monster

---

## Workflow Implementasi

1. Ikuti `IMPLEMENTATION_PLAN.md` hari per hari — **jangan lompat**
2. Setiap hari harus bisa ditest di Roblox Studio sebelum lanjut
3. Gunakan `CODE_SKELETONS.md` sebagai template — jangan tulis dari nol
4. Jika ada error, fix dulu sebelum lanjut ke hari berikutnya
5. Jika ada ambiguitas arsitektur, tanya ke Claude (Software Architect) bukan improvisasi

---

## Cara Komunikasi dengan Architect (Claude)

Jika Cursor menemukan:
- Keputusan arsitektur yang tidak jelas → tanya: *"Claude, di [file X] saya perlu keputusan tentang [Y]"*
- Bug yang memerlukan perubahan arsitektur → tanya dulu sebelum ubah
- Ide fitur baru → catat di `IDEAS_BACKLOG.md`, jangan implementasi

---

## Checklist Sebelum Commit

Sebelum setiap commit, pastikan:
- [ ] Tidak ada error merah di Roblox Studio Output
- [ ] Semua kode baru di server-side sudah ada validasi input
- [ ] Tidak ada fitur di luar scope alpha v1
- [ ] Nama fungsi sesuai `CODE_SKELETONS.md`
- [ ] DataStore operations dibungkus pcall

---

## File Structure Summary

```
mavex-monster-game/
├── README.md                ← Baca ini PERTAMA
├── ARCHITECTURE.md          ← Folder structure & sistem
├── DATA_MODEL.md            ← Struktur data
├── REMOTE_EVENTS.md         ← Komunikasi client-server
├── IMPLEMENTATION_PLAN.md   ← Jadwal 7 hari
├── CODE_SKELETONS.md        ← Template kode semua modul
├── RULES_FOR_CURSOR.md      ← File ini
└── IDEAS_BACKLOG.md         ← (buat sendiri jika ada ide)
```
