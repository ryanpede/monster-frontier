# DATA_SAFETY.md — Keamanan & Backup Data Player

> Dibuat oleh: Claude (Software Architect)
> PRIORITAS TINGGI — Data player hilang = player berhenti main = game gagal
> Cursor WAJIB implementasi semua poin di file ini

---

## Prinsip Utama

> **"Lebih baik game error daripada data player hilang."**

Jika ada pilihan antara game crash vs data hilang — biarkan game crash.
Data player tidak boleh hilang dalam kondisi apapun.

---

## Lapisan Keamanan Data (3 Lapis)

### Lapis 1 — Auto-Save Berkala
```lua
-- Setiap 5 menit, save otomatis semua player yang online
-- Jangan tunggu PlayerRemoving saja — server bisa crash tiba-tiba
task.spawn(function()
    while true do
        task.wait(300) -- 5 menit
        for _, player in ipairs(Players:GetPlayers()) do
            local profile = activeProfiles[player.UserId]
            if profile then
                DataService.SaveProfile(player, profile)
            end
        end
    end
end)
```

### Lapis 2 — Save saat Player Leave
```lua
-- Selalu save saat player keluar game
Players.PlayerRemoving:Connect(function(player)
    local profile = activeProfiles[player.UserId]
    if profile then
        profile.monsters = InventoryService.GetMonsters(player)
        DataService.SaveProfile(player, profile)
    end
end)
```

### Lapis 3 — Save saat Server Shutdown
```lua
-- WAJIB: handle server shutdown (game update, restart server)
game:BindToClose(function()
    -- Beri waktu untuk save semua player
    local saveThreads = {}
    for _, player in ipairs(Players:GetPlayers()) do
        table.insert(saveThreads, task.spawn(function()
            local profile = activeProfiles[player.UserId]
            if profile then
                profile.monsters = InventoryService.GetMonsters(player)
                DataService.SaveProfile(player, profile)
            end
        end))
    end
    -- Tunggu semua selesai (max 25 detik — batas Roblox)
    task.wait(25)
end)
```

---

## Sistem Backup (DataStore Cadangan)

Gunakan **2 DataStore berbeda** — primary dan backup.

```lua
local primaryStore = DataStoreService:GetDataStore("MavexMonsterGame_v1")
local backupStore  = DataStoreService:GetDataStore("MavexMonsterGame_v1_BACKUP")

function DataService.SaveProfile(player, profile)
    local key = "player_" .. player.UserId

    -- Simpan ke primary
    local ok1, err1 = pcall(function()
        primaryStore:SetAsync(key, profile)
    end)

    -- Simpan ke backup (selalu, tidak peduli primary berhasil atau tidak)
    local ok2, err2 = pcall(function()
        backupStore:SetAsync(key, profile)
    end)

    if not ok1 then
        warn("[DataService] PRIMARY save gagal untuk " .. player.Name .. ": " .. tostring(err1))
    end
    if not ok2 then
        warn("[DataService] BACKUP save gagal untuk " .. player.Name .. ": " .. tostring(err2))
    end

    return ok1 or ok2 -- berhasil kalau salah satu sukses
end
```

---

## Load Data dengan Fallback

Jika primary gagal, otomatis coba backup:

```lua
function DataService.LoadProfile(player)
    local key = "player_" .. player.UserId

    -- Coba primary dulu
    local ok1, data = pcall(function()
        return primaryStore:GetAsync(key)
    end)

    if ok1 and data then
        return mergeWithDefault(data)
    end

    warn("[DataService] Primary load gagal untuk " .. player.Name .. " — coba backup...")

    -- Fallback ke backup
    local ok2, backupData = pcall(function()
        return backupStore:GetAsync(key)
    end)

    if ok2 and backupData then
        warn("[DataService] Berhasil load dari BACKUP untuk " .. player.Name)
        return mergeWithDefault(backupData)
    end

    -- Jika keduanya gagal, buat profil baru (jangan crash game)
    warn("[DataService] Semua load gagal untuk " .. player.Name .. " — buat profil baru")
    return createNewProfile(player)
end
```

---

## Proteksi Data Korup

Selalu validasi data sebelum dipakai:

```lua
local function isValidProfile(data)
    if type(data) ~= "table" then return false end
    if type(data.userId) ~= "string" then return false end
    if type(data.monsters) ~= "table" then return false end
    -- Validasi setiap monster
    for _, m in ipairs(data.monsters) do
        if type(m.monsterId) ~= "string" then return false end
        if type(m.species) ~= "string" then return false end
        if type(m.rarity) ~= "string" then return false end
    end
    return true
end

-- Gunakan di LoadProfile:
if ok1 and data and isValidProfile(data) then
    return mergeWithDefault(data)
else
    warn("[DataService] Data korup untuk " .. player.Name)
    -- Coba backup...
end
```

---

## Proteksi Overwrite Data Baru dengan Data Lama

Masalah umum: player join dari 2 device sekaligus → data lama overwrite data baru.

```lua
-- Tandai session aktif
local activeSessions = {}

Players.PlayerAdded:Connect(function(player)
    if activeSessions[player.UserId] then
        -- Player sudah ada session lain — kick untuk keamanan
        player:Kick("Akun sedang digunakan di tempat lain. Coba lagi.")
        return
    end
    activeSessions[player.UserId] = true
end)

Players.PlayerRemoving:Connect(function(player)
    activeSessions[player.UserId] = nil
end)
```

---

## Aturan Wajib untuk Cursor

- [ ] **WAJIB** semua DataStore operation pakai `pcall` — tidak ada pengecualian
- [ ] **WAJIB** implementasi `game:BindToClose()` untuk handle server shutdown
- [ ] **WAJIB** gunakan 2 DataStore (primary + backup)
- [ ] **WAJIB** validasi data setelah load sebelum dipakai
- [ ] **WAJIB** auto-save setiap 5 menit
- [ ] **WAJIB** save saat PlayerRemoving
- [ ] **DILARANG** overwrite data tanpa validasi
- [ ] **DILARANG** simpan Instance, Vector3, atau CFrame ke DataStore
- [ ] **DILARANG** skip save karena "nanti saja"

---

## Jika Data Player Hilang (Prosedur Darurat)

Jika ada laporan data hilang dari player:

1. Cek `backupStore` dengan key `"player_" .. userId`
2. Jika ada → restore manual dari backup
3. Log kejadian untuk investigasi
4. Lapor ke Ryan (Owner) dan Mavex (CEO)

---

## Checklist Sebelum Phase 4 Selesai

Sebelum lanjut ke Phase 5, pastikan:
- [ ] Tangkap monster → leave → rejoin → monster masih ada ✓
- [ ] Matikan server paksa (Stop di Studio) → restart → data masih ada ✓
- [ ] Cek kedua DataStore (primary & backup) isi datanya sama ✓
- [ ] Tidak ada error merah di Output saat save/load ✓
