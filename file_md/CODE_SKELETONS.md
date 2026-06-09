# CODE_SKELETONS.md — Template Kode Semua Modul

> Untuk Cursor: Gunakan ini sebagai starting point. Jangan ubah nama fungsi.
> Nama fungsi sudah disepakati dengan architect — semua modul lain depend on ini.

---

## MonsterConfig.lua

```lua
-- ReplicatedStorage/Modules/MonsterConfig.lua
-- READ ONLY - jangan modifikasi saat runtime

local MonsterConfig = {}

MonsterConfig.Species = {
    Flamewolf = {
        displayName  = "Flame Wolf",
        description  = "A wolf wreathed in fire.",
        modelName    = "FlamewolfModel",   -- nama di ServerStorage/MonsterModels
        walkSpeed    = 20,                 -- speed saat player mount
        jumpPower    = 60,
        captureRate  = 0.6,               -- 60% base capture chance
        rarityWeights = {
            Common    = 60,
            Rare      = 25,
            Epic      = 12,
            Legendary = 3,
        },
        mutations = { "Golden", "Shadow", "Crystal" },
        mutationChance = 0.15,            -- 15% chance ada mutasi (jika rarity >= Rare)
    },

    IceToad = {
        displayName  = "Ice Toad",
        description  = "A toad with icy blue skin.",
        modelName    = "IceToadModel",
        walkSpeed    = 14,
        jumpPower    = 80,
        captureRate  = 0.75,
        rarityWeights = {
            Common    = 65,
            Rare      = 22,
            Epic      = 10,
            Legendary = 3,
        },
        mutations = { "Golden", "Neon" },
        mutationChance = 0.12,
    },

    ShadowBear = {
        displayName  = "Shadow Bear",
        description  = "A massive bear made of shadow.",
        modelName    = "ShadowBearModel",
        walkSpeed    = 18,
        jumpPower    = 50,
        captureRate  = 0.4,
        rarityWeights = {
            Common    = 55,
            Rare      = 28,
            Epic      = 14,
            Legendary = 3,
        },
        mutations = { "Golden", "Blaze", "Crystal" },
        mutationChance = 0.20,
    },
}

-- Rarity color untuk UI
MonsterConfig.RarityColors = {
    Common    = Color3.fromRGB(180, 180, 180),
    Rare      = Color3.fromRGB(100, 180, 255),
    Epic      = Color3.fromRGB(180, 100, 255),
    Legendary = Color3.fromRGB(255, 200, 50),
}

function MonsterConfig.GetSpecies(speciesKey)
    return MonsterConfig.Species[speciesKey]
end

function MonsterConfig.GetAllSpeciesKeys()
    local keys = {}
    for k, _ in pairs(MonsterConfig.Species) do
        table.insert(keys, k)
    end
    return keys
end

return MonsterConfig
```

---

## MutationService.lua

```lua
-- ReplicatedStorage/Modules/MutationService.lua
-- Dipanggil dari server (CaptureService) saja

local MonsterConfig = require(script.Parent.MonsterConfig)

local MutationService = {}

-- Roll rarity berdasarkan weight species
function MutationService.RollRarity(speciesKey)
    local config = MonsterConfig.GetSpecies(speciesKey)
    if not config then return "Common" end

    local weights = config.rarityWeights
    local total = 0
    for _, w in pairs(weights) do total = total + w end

    local roll = math.random(1, total)
    local cumulative = 0

    -- Urutkan: Common → Rare → Epic → Legendary
    local order = { "Common", "Rare", "Epic", "Legendary" }
    for _, rarity in ipairs(order) do
        cumulative = cumulative + (weights[rarity] or 0)
        if roll <= cumulative then
            return rarity
        end
    end

    return "Common"
end

-- Roll mutation (hanya jika rarity >= Rare)
function MutationService.RollMutation(speciesKey, rarity)
    if rarity == "Common" then return nil end

    local config = MonsterConfig.GetSpecies(speciesKey)
    if not config or not config.mutations or #config.mutations == 0 then
        return nil
    end

    local chance = config.mutationChance or 0.15
    -- Legendary selalu dapat mutasi
    if rarity == "Legendary" then chance = 1.0 end

    if math.random() <= chance then
        local idx = math.random(1, #config.mutations)
        return config.mutations[idx]
    end

    return nil
end

return MutationService
```

---

## SpawnService.lua

```lua
-- ServerScriptService/SpawnService.lua

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local ServerStorage     = game:GetService("ServerStorage")
local RunService        = game:GetService("RunService")

local MonsterConfig = require(ReplicatedStorage.Modules.MonsterConfig)

local SpawnService = {}

local SPAWN_INTERVAL   = 30   -- detik antar spawn check
local MAX_PER_ZONE     = 5    -- max monster per zona
local MONSTER_LIFETIME = 180  -- monster hilang setelah 3 menit

local monsterFolder = workspace:WaitForChild("MonsterFolder")
local spawnZones    = workspace:WaitForChild("SpawnZones")

-- Generate UID unik untuk monster
local function generateUID(species)
    return species .. "_" .. os.time() .. "_" .. math.random(1000, 9999)
end

-- Spawn satu monster di posisi tertentu
local function spawnMonster(species, position)
    local config = MonsterConfig.GetSpecies(species)
    if not config then return end

    local modelTemplate = ServerStorage.MonsterModels:FindFirstChild(config.modelName)
    if not modelTemplate then
        -- Fallback: pakai Part sederhana jika model belum ada
        warn("Model tidak ditemukan untuk: " .. config.modelName .. " — pakai placeholder")
        local part = Instance.new("Part")
        part.Size = Vector3.new(4, 4, 4)
        part.Position = position
        part.Anchored = false
        part.Name = generateUID(species)
        part:SetAttribute("Species", species)
        part.Parent = monsterFolder

        -- Auto despawn
        game:GetService("Debris"):AddItem(part, MONSTER_LIFETIME)

        -- Broadcast ke semua client
        local spawnEvent = ReplicatedStorage.RemoteEvents.SpawnMonster
        spawnEvent:FireAllClients(part.Name, species, position)
        return
    end

    local model = modelTemplate:Clone()
    local uid   = generateUID(species)
    model.Name  = uid
    model:SetAttribute("Species", species)
    model.Parent = monsterFolder

    if model.PrimaryPart then
        model:SetPrimaryPartCFrame(CFrame.new(position))
    end

    -- Auto despawn
    game:GetService("Debris"):AddItem(model, MONSTER_LIFETIME)

    -- Broadcast
    local spawnEvent = ReplicatedStorage.RemoteEvents.SpawnMonster
    spawnEvent:FireAllClients(uid, species, position)
end

-- Loop utama spawn
function SpawnService.StartSpawnLoop()
    local allSpecies = MonsterConfig.GetAllSpeciesKeys()

    while true do
        -- Cek setiap zona
        for _, zone in ipairs(spawnZones:GetChildren()) do
            local currentCount = 0
            for _, m in ipairs(monsterFolder:GetChildren()) do
                -- Hitung monster yang berada di dalam zona (bounding box sederhana)
                if m:IsA("Model") or m:IsA("Part") then
                    currentCount = currentCount + 1
                end
            end

            -- Spawn jika kurang dari max
            if currentCount < MAX_PER_ZONE then
                local speciesKey = allSpecies[math.random(1, #allSpecies)]
                local zoneCFrame = zone:IsA("BasePart") and zone.CFrame or CFrame.new(0, 5, 0)
                -- Random offset dalam zona
                local offset = Vector3.new(
                    math.random(-20, 20),
                    0,
                    math.random(-20, 20)
                )
                spawnMonster(speciesKey, zoneCFrame.Position + offset)
            end
        end

        task.wait(SPAWN_INTERVAL)
    end
end

return SpawnService
```

---

## CaptureService.lua

```lua
-- ServerScriptService/CaptureService.lua

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Players           = game:GetService("Players")

local MonsterConfig    = require(ReplicatedStorage.Modules.MonsterConfig)
local MutationService  = require(ReplicatedStorage.Modules.MutationService)

-- Services di-require setelah file lain selesai
local InventoryService  -- akan di-require saat Init

local CaptureService = {}

local MAX_CAPTURE_DISTANCE = 20
local playerCooldowns = {}  -- rate limit per player

-- RemoteEvents
local RequestCapture = ReplicatedStorage.RemoteEvents.RequestCapture
local CaptureResult  = ReplicatedStorage.RemoteEvents.CaptureResult

local function generateMonsterId(species)
    return species .. "_" .. os.time() .. "_" .. math.random(1000, 9999)
end

local function isOnCooldown(player)
    local lastTime = playerCooldowns[player.UserId]
    if lastTime and (os.clock() - lastTime) < 2 then
        return true
    end
    return false
end

function CaptureService.Init(inventoryServiceRef)
    InventoryService = inventoryServiceRef

    RequestCapture.OnServerEvent:Connect(function(player, monsterUID, ballType)
        -- Validasi tipe input
        if type(monsterUID) ~= "string" then return end
        if type(ballType) ~= "string" then return end

        -- Rate limit
        if isOnCooldown(player) then return end
        playerCooldowns[player.UserId] = os.clock()

        -- Cari monster
        local monsterModel = workspace.MonsterFolder:FindFirstChild(monsterUID)
        if not monsterModel then
            CaptureResult:FireClient(player, false, nil, "Monster sudah pergi")
            return
        end

        -- Validasi jarak
        if not player.Character or not player.Character:FindFirstChild("HumanoidRootPart") then return end
        local playerPos  = player.Character.HumanoidRootPart.Position
        local monsterPos = monsterModel:IsA("Model")
            and monsterModel.PrimaryPart.Position
            or monsterModel.Position

        if (playerPos - monsterPos).Magnitude > MAX_CAPTURE_DISTANCE then
            CaptureResult:FireClient(player, false, nil, "Terlalu jauh")
            return
        end

        -- Cek inventory tidak penuh
        local currentMonsters = InventoryService.GetMonsters(player)
        if #currentMonsters >= 100 then
            CaptureResult:FireClient(player, false, nil, "Inventory penuh")
            return
        end

        -- Roll capture chance
        local species     = monsterModel:GetAttribute("Species") or "Flamewolf"
        local config      = MonsterConfig.GetSpecies(species)
        local captureRate = config and config.captureRate or 0.5

        if math.random() > captureRate then
            CaptureResult:FireClient(player, false, nil, "Monster kabur!")
            return
        end

        -- Roll rarity & mutation (SERVER SIDE)
        local rarity   = MutationService.RollRarity(species)
        local mutation = MutationService.RollMutation(species, rarity)

        -- Buat MonsterInstance
        local monsterData = {
            monsterId  = generateMonsterId(species),
            species    = species,
            rarity     = rarity,
            mutation   = mutation,
            capturedAt = os.time(),
            nickname   = nil,
        }

        -- Simpan ke inventory
        InventoryService.AddMonster(player, monsterData)

        -- Hapus dari world
        monsterModel:Destroy()

        -- Kirim hasil ke client
        CaptureResult:FireClient(player, true, monsterData, nil)
    end)
end

return CaptureService
```

---

## InventoryService.lua

```lua
-- ServerScriptService/InventoryService.lua

local ReplicatedStorage = game:GetService("ReplicatedStorage")

local InventoryService = {}

local InventoryUpdate = ReplicatedStorage.RemoteEvents.InventoryUpdate
local GetInventory    = ReplicatedStorage.RemoteFunctions.GetInventory
local GetMonsterInfo  = ReplicatedStorage.RemoteFunctions.GetMonsterInfo

-- Cache in-memory (DataService juga simpan ke disk)
local playerInventories = {}

function InventoryService.Init(dataServiceRef)
    -- Load inventory dari DataService saat player join
    GetInventory.OnServerInvoke = function(player)
        return InventoryService.GetMonsters(player)
    end

    GetMonsterInfo.OnServerInvoke = function(player, monsterId)
        if type(monsterId) ~= "string" then return nil end
        local monsters = InventoryService.GetMonsters(player)
        for _, m in ipairs(monsters) do
            if m.monsterId == monsterId then
                return m
            end
        end
        return nil
    end
end

function InventoryService.LoadFromData(player, monsters)
    playerInventories[player.UserId] = monsters or {}
end

function InventoryService.GetMonsters(player)
    return playerInventories[player.UserId] or {}
end

function InventoryService.AddMonster(player, monsterData)
    if not playerInventories[player.UserId] then
        playerInventories[player.UserId] = {}
    end

    table.insert(playerInventories[player.UserId], monsterData)

    -- Kirim update ke client
    InventoryUpdate:FireClient(player, playerInventories[player.UserId])
end

function InventoryService.RemoveMonster(player, monsterId)
    local inventory = playerInventories[player.UserId]
    if not inventory then return false end

    for i, m in ipairs(inventory) do
        if m.monsterId == monsterId then
            table.remove(inventory, i)
            InventoryUpdate:FireClient(player, inventory)
            return true
        end
    end
    return false
end

function InventoryService.Cleanup(player)
    playerInventories[player.UserId] = nil
end

return InventoryService
```

---

## DataService.lua

```lua
-- ServerScriptService/DataService.lua

local DataStoreService = game:GetService("DataStoreService")
local Players          = game:GetService("Players")

local DataService = {}

local playerStore = DataStoreService:GetDataStore("MavexMonsterGame_v1")

local DEFAULT_PROFILE = {
    userId          = "",
    username        = "",
    captureCount    = 0,
    equippedMonster = nil,
    isMounted       = false,
    monsters        = {},
}

local function deepCopy(original)
    local copy = {}
    for k, v in pairs(original) do
        if type(v) == "table" then
            copy[k] = deepCopy(v)
        else
            copy[k] = v
        end
    end
    return copy
end

function DataService.LoadProfile(player)
    local key     = "player_" .. player.UserId
    local success, data = pcall(function()
        return playerStore:GetAsync(key)
    end)

    if success and data then
        -- Merge dengan default untuk handle field baru
        local profile = deepCopy(DEFAULT_PROFILE)
        for k, v in pairs(data) do
            profile[k] = v
        end
        return profile
    else
        -- Data baru
        local profile    = deepCopy(DEFAULT_PROFILE)
        profile.userId   = tostring(player.UserId)
        profile.username = player.Name
        return profile
    end
end

function DataService.SaveProfile(player, profile)
    local key     = "player_" .. player.UserId
    local success, err = pcall(function()
        playerStore:SetAsync(key, profile)
    end)

    if not success then
        warn("Gagal save data untuk " .. player.Name .. ": " .. tostring(err))
    end

    return success
end

function DataService.StartAutoSave(player, getProfileCallback)
    task.spawn(function()
        while player.Parent do
            task.wait(300)  -- auto-save setiap 5 menit
            if player.Parent then
                local profile = getProfileCallback(player)
                if profile then
                    DataService.SaveProfile(player, profile)
                end
            end
        end
    end)
end

return DataService
```

---

## GameManager.server.lua

```lua
-- ServerScriptService/GameManager.server.lua
-- Entry point — inisialisasi semua service

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Players           = game:GetService("Players")

-- Require semua service
local DataService      = require(script.Parent.DataService)
local InventoryService = require(script.Parent.InventoryService)
local CaptureService   = require(script.Parent.CaptureService)
local MountService     = require(script.Parent.MountService)
local SpawnService     = require(script.Parent.SpawnService)

-- Simpan profile in-memory per player (untuk auto-save)
local activeProfiles = {}

-- Init services dengan dependency injection
InventoryService.Init(DataService)
CaptureService.Init(InventoryService)
MountService.Init(InventoryService, DataService)

-- Player join
Players.PlayerAdded:Connect(function(player)
    local profile = DataService.LoadProfile(player)
    activeProfiles[player.UserId] = profile

    -- Load inventory ke InventoryService
    InventoryService.LoadFromData(player, profile.monsters)

    -- Kirim inventory ke client (client mungkin sudah ready)
    task.delay(2, function()
        if player.Parent then
            local InventoryUpdate = ReplicatedStorage.RemoteEvents.InventoryUpdate
            InventoryUpdate:FireClient(player, profile.monsters)
        end
    end)

    -- Auto-save
    DataService.StartAutoSave(player, function(p)
        return activeProfiles[p.UserId]
    end)
end)

-- Player leave
Players.PlayerRemoving:Connect(function(player)
    local profile = activeProfiles[player.UserId]
    if profile then
        -- Update monsters dari inventory service sebelum save
        profile.monsters = InventoryService.GetMonsters(player)
        DataService.SaveProfile(player, profile)
    end

    InventoryService.Cleanup(player)
    activeProfiles[player.UserId] = nil
end)

-- Start spawn loop
task.spawn(function()
    SpawnService.StartSpawnLoop()
end)

print("[GameManager] Mavex Monster Game — Alpha v1 started!")
```
