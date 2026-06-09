# DATA_MODEL.md — Struktur Data Player & Monster

> Dibuat oleh: Claude (Software Architect)

---

## PlayerProfile (disimpan di DataStore)

```lua
PlayerProfile = {
    -- Identitas
    userId        = "string",         -- tostring(player.UserId)
    username      = "string",         -- player.Name

    -- State
    captureCount  = 0,                -- Total monster yang pernah ditangkap
    equippedMonster = nil,            -- monsterId string | nil
    isMounted     = false,            -- boolean

    -- Koleksi
    monsters      = {}                -- Array of MonsterInstance (lihat bawah)
}
```

---

## MonsterInstance (satu elemen dalam monsters[])

```lua
MonsterInstance = {
    monsterId    = "string",          -- UUID unik, dibuat server saat capture
                                      -- Format: species_timestamp_random
                                      -- Contoh: "Flamewolf_1717650000_4829"

    species      = "string",          -- Key dari MonsterConfig
                                      -- Contoh: "Flamewolf", "IceToad", "ShadowBear"

    rarity       = "string",          -- Enum: "Common" | "Rare" | "Epic" | "Legendary"

    mutation     = nil,               -- string | nil
                                      -- Contoh: "Golden", "Shadow", "Crystal", nil

    capturedAt   = 0,                 -- Unix timestamp (os.time()) saat ditangkap

    nickname     = nil,               -- string | nil — untuk future update, isi nil sekarang
}
```

---

## Contoh Data Lengkap

```lua
-- Contoh PlayerProfile yang sudah punya 2 monster
{
    userId        = "123456789",
    username      = "PlayerRyan",
    captureCount  = 2,
    equippedMonster = "Flamewolf_1717650000_4829",
    isMounted     = false,

    monsters = {
        [1] = {
            monsterId  = "Flamewolf_1717650000_4829",
            species    = "Flamewolf",
            rarity     = "Rare",
            mutation   = "Golden",
            capturedAt = 1717650000,
            nickname   = nil,
        },
        [2] = {
            monsterId  = "IceToad_1717650500_1293",
            species    = "IceToad",
            rarity     = "Common",
            mutation   = nil,
            capturedAt = 1717650500,
            nickname   = nil,
        },
    }
}
```

---

## Batasan Alpha v1

| Field | Batasan |
|---|---|
| monsters[] | Max 100 per player |
| monsterId | Harus unik secara global per player |
| rarity | Hanya 4 nilai: Common, Rare, Epic, Legendary |
| mutation | Boleh nil (tidak semua monster punya mutasi) |

---

## Cara Generate monsterId

```lua
-- Di CaptureService.lua (server only)
local function generateMonsterId(species)
    local timestamp = os.time()
    local random = math.random(1000, 9999)
    return species .. "_" .. timestamp .. "_" .. random
end
```

---

## Aturan Data

1. **Jangan simpan Vector3 atau Instance** ke DataStore — tidak bisa diserialisasi
2. **Semua data harus serializable** — string, number, boolean, table saja
3. **capturedAt wajib diisi** — digunakan untuk sorting inventory (terbaru di atas)
4. **monsterId tidak boleh diubah** setelah dibuat — ini primary key monster
5. **equippedMonster** harus selalu berupa monsterId yang ada di monsters[], atau nil
