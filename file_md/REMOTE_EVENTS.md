# REMOTE_EVENTS.md — Komunikasi Client ↔ Server

> Dibuat oleh: Claude (Software Architect)
> PENTING: Semua aksi game wajib server-authoritative

---

## Prinsip Komunikasi

```
CLIENT                          SERVER
  │                               │
  │── RequestCapture(uid, ball) ──▶│  ← Client hanya MINTA
  │                               │  ← Server VALIDASI
  │                               │  ← Server EKSEKUSI
  │◀── CaptureResult(ok, data) ───│  ← Server kasih HASIL
  │                               │
```

**Rule emas:** Client tidak pernah menulis data game sendiri. Semua lewat server.

---

## RemoteEvents (Client → Server)

Semua RemoteEvent ini ada di `ReplicatedStorage/RemoteEvents/`

### RequestCapture
- **Pengirim:** ClientController (client)
- **Penerima:** CaptureService (server)
- **Parameter:** `monsterUID: string, ballType: string`
- **Server wajib validasi:**
  - monsterUID ada di Workspace/MonsterFolder?
  - Jarak player ke monster ≤ 20 studs?
  - Inventory player < 100?
  - Player tidak sedang dalam capture animation?

### RequestSummon
- **Pengirim:** ClientController (client)
- **Penerima:** InventoryService/MountService (server)
- **Parameter:** `monsterId: string`
- **Server wajib validasi:**
  - monsterId ada di inventory player?

### RequestMount
- **Pengirim:** ClientController (client)
- **Penerima:** MountService (server)
- **Parameter:** `monsterId: string`
- **Server wajib validasi:**
  - monsterId ada di inventory player?
  - Monster sudah di-summon di world?
  - Player belum sedang mount?

### RequestDismount
- **Pengirim:** ClientController (client)
- **Penerima:** MountService (server)
- **Parameter:** *(tidak ada)*
- **Server validasi:** Player sedang mounted?

### RequestRelease
- **Pengirim:** ClientController (client)
- **Penerima:** InventoryService (server)
- **Parameter:** `monsterId: string`
- **Server validasi:**
  - monsterId ada di inventory?
  - Monster tidak sedang equipped/mounted?

---

## RemoteEvents (Server → Client)

### CaptureResult
- **Pengirim:** CaptureService (server)
- **Penerima:** UIController (client)
- **Parameter:** `success: boolean, monsterData: table | nil, reason: string | nil`
- **Contoh data monsterData:**
  ```lua
  { monsterId="Flamewolf_123_456", species="Flamewolf", rarity="Rare", mutation="Golden" }
  ```

### InventoryUpdate
- **Pengirim:** InventoryService (server)
- **Penerima:** UIController (client)
- **Parameter:** `monsters: table` — full inventory terbaru
- **Kapan dikirim:** Setiap kali ada perubahan inventory (capture, release)

### SummonResult
- **Pengirim:** MountService (server)
- **Penerima:** UIController + ClientController (client)
- **Parameter:** `success: boolean, position: Vector3 | nil`

### MountResult
- **Pengirim:** MountService (server)
- **Penerima:** UIController (client)
- **Parameter:** `success: boolean, isMounted: boolean`

### SpawnMonster (Server → All Clients)
- **Pengirim:** SpawnService (server)
- **Penerima:** ClientController semua client
- **Parameter:** `uid: string, species: string, position: Vector3`
- **Tujuan:** Kasih tau semua client ada monster baru spawn (untuk animasi/efek)

---

## RemoteFunctions (Client → Server, butuh return value)

### GetInventory
- **Pengirim:** UIController (client, saat buka inventory)
- **Penerima:** InventoryService (server)
- **Return:** `monsters: table` — copy inventory player
- **PENTING:** Return COPY data, bukan referensi langsung

### GetMonsterInfo
- **Pengirim:** UIController (client, saat hover monster)
- **Penerima:** InventoryService (server)
- **Parameter:** `monsterId: string`
- **Return:** `MonsterInstance table | nil`

---

## Anti-Exploit Checklist

Untuk Cursor: Implementasikan semua cek ini di server, TIDAK di client.

- [ ] Validasi jarak sebelum capture (magnitude check)
- [ ] Roll rarity di server, bukan client
- [ ] monsterId dibuat server, bukan diterima dari client
- [ ] Cek inventory ownership sebelum summon/mount/release
- [ ] Rate limit request capture (max 1 request per 2 detik per player)
- [ ] Jangan trust apapun yang datang dari client selain string/number sederhana

---

## Template Implementasi RemoteEvent (Server Side)

```lua
-- Di CaptureService.lua
local RequestCapture = ReplicatedStorage.RemoteEvents.RequestCapture
local CaptureResult  = ReplicatedStorage.RemoteEvents.CaptureResult

RequestCapture.OnServerEvent:Connect(function(player, monsterUID, ballType)
    -- 1. Validasi input type
    if type(monsterUID) ~= "string" then return end
    if type(ballType) ~= "string" then return end

    -- 2. Cari monster di world
    local monsterModel = workspace.MonsterFolder:FindFirstChild(monsterUID)
    if not monsterModel then
        CaptureResult:FireClient(player, false, nil, "Monster tidak ditemukan")
        return
    end

    -- 3. Validasi jarak
    local distance = (player.Character.HumanoidRootPart.Position
                      - monsterModel.PrimaryPart.Position).Magnitude
    if distance > 20 then
        CaptureResult:FireClient(player, false, nil, "Terlalu jauh")
        return
    end

    -- 4. Roll & proses (lihat CODE_SKELETONS.md)
    -- ...
end)
```
