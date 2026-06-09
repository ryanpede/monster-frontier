# ARCHITECTURE.md — Struktur Folder & Sistem

> Dibuat oleh: Claude (Software Architect)
> Untuk: Cursor AI (implementasi)

---

## Folder Structure Roblox Studio

```
game/
├── ReplicatedStorage/
│   ├── Modules/
│   │   ├── MonsterConfig.lua        ← Data semua species monster
│   │   └── MutationService.lua      ← Logic rarity roll (shared read-only)
│   ├── RemoteEvents/
│   │   ├── RequestCapture
│   │   ├── RequestSummon
│   │   ├── RequestMount
│   │   ├── RequestDismount
│   │   ├── RequestRelease
│   │   ├── CaptureResult
│   │   ├── InventoryUpdate
│   │   ├── SummonResult
│   │   ├── MountResult
│   │   └── SpawnMonster
│   └── RemoteFunctions/
│       ├── GetInventory
│       └── GetMonsterInfo
│
├── ServerScriptService/
│   ├── GameManager.server.lua       ← Entry point server
│   ├── SpawnService.lua             ← Spawn monster di world
│   ├── CaptureService.lua           ← Validasi & proses capture
│   ├── InventoryService.lua         ← CRUD koleksi monster player
│   ├── MountService.lua             ← Equip & ride monster
│   └── DataService.lua              ← Save/load data ke DataStore
│
├── StarterPlayer/
│   └── StarterPlayerScripts/
│       ├── ClientController.client.lua  ← Input handling & request
│       └── UIController.client.lua      ← Semua UI logic
│
├── StarterGui/
│   ├── MonsterInventoryUI           ← Grid koleksi monster
│   ├── CaptureUI                    ← Animasi & feedback capture
│   └── MountHUD                     ← Status monster yang di-mount
│
├── Workspace/
│   ├── Map/                         ← Environment & terrain
│   ├── SpawnZones/                  ← Folder untuk zone spawn monster
│   └── MonsterFolder/               ← Monster yang aktif di world
│
└── ServerStorage/
    ├── MonsterModels/               ← Model 3D semua monster
    └── Templates/                   ← Template objek reusable
```

---

## Deskripsi Setiap Modul

### MonsterConfig.lua (ReplicatedStorage/Modules)
- **Tujuan:** Data definition semua species monster
- **Isi:** Table dengan semua stats, rarity weight, mutation list per species
- **Diakses oleh:** SpawnService, CaptureService, MutationService, UIController
- **Aturan:** READ ONLY — tidak boleh dimodifikasi saat runtime

### SpawnService.lua (ServerScriptService)
- **Tujuan:** Spawn monster di zona tertentu secara periodik
- **Logika:** Cek jumlah monster aktif per zona → spawn jika kurang dari max
- **Trigger:** Loop timer setiap 30 detik
- **Output:** Model monster di Workspace/MonsterFolder + UID unik

### CaptureService.lua (ServerScriptService)
- **Tujuan:** Memproses request tangkap monster dari client
- **Validasi wajib:**
  1. Apakah monster UID valid & masih hidup di world?
  2. Apakah player dalam jarak capture (≤ 20 studs)?
  3. Apakah inventory player belum penuh (< 100)?
- **Logika:** Roll capture chance → Roll rarity → Roll mutation → Tambah ke inventory
- **PENTING:** Semua roll dilakukan SERVER SIDE

### InventoryService.lua (ServerScriptService)
- **Tujuan:** Kelola koleksi monster milik player
- **Fungsi:** AddMonster, RemoveMonster, GetMonsters, GetMonsterById
- **Integrasi:** Dipanggil CaptureService (add) dan MountService (get)

### MountService.lua (ServerScriptService)
- **Tujuan:** Player menunggangi monster yang sudah ditangkap
- **Logika:** Summon model monster → Weld ke HumanoidRootPart player
- **State:** isMounted disimpan di DataService

### DataService.lua (ServerScriptService)
- **Tujuan:** Persistent save/load data player
- **Pola:** Load saat PlayerAdded, Save saat PlayerRemoving + auto-save tiap 5 menit
- **PENTING:** Gunakan pcall untuk semua operasi DataStore

### MutationService.lua (ReplicatedStorage/Modules)
- **Tujuan:** Roll rarity dan mutation untuk monster yang baru ditangkap
- **Input:** species string
- **Output:** { rarity, mutation }
- **PENTING:** Dipanggil hanya dari server (CaptureService)

### UIController.client.lua (StarterPlayerScripts)
- **Tujuan:** Kelola semua tampilan UI berdasarkan event dari server
- **Mendengarkan:** CaptureResult, InventoryUpdate, MountResult
- **Aturan:** TIDAK BOLEH kirim RemoteEvent langsung — hanya lewat ClientController

### ClientController.client.lua (StarterPlayerScripts)
- **Tujuan:** Handle input player, kirim request ke server
- **Mendengarkan:** Input keyboard/click player
- **Mengirim:** RequestCapture, RequestMount, RequestSummon, dll

---

## Aturan Arsitektur Utama

1. **Server authoritative** — Semua keputusan game dibuat di server
2. **Client hanya display** — Client hanya tampilkan hasil, tidak hitung apapun
3. **Satu tanggung jawab** — Setiap module punya satu job, tidak campur
4. **Require di atas** — Semua require() ditulis di baris pertama module
5. **Tidak ada ModuleScript di Workspace** — Semua modul di ReplicatedStorage atau ServerScriptService
