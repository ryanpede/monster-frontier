# Mavex Monster Game — Roblox Alpha v1

> **Untuk Cursor AI:** Baca file ini PERTAMA sebelum menyentuh kode apapun.
> Semua keputusan arsitektur sudah didesain oleh Software Architect.
> Tugasmu adalah implementasi — jangan tambah fitur di luar scope alpha v1.

---

## Tim Project

| Role | Pihak |
|---|---|
| Owner | Ryan |
| CEO Project | Mavex (ChatGPT) |
| Software Architect | Claude |
| Programmer / Developer | Cursor AI |

---

## Apa game ini?

Game Roblox **creature-collecting** dengan core loop:

```
Explore → Hunt → Capture → Collect → Mount → Show Off → Explore Again
```

**Satu pertanyaan yang ingin dijawab di alpha v1:**
> *"Apakah player mau menangkap monster kedua?"*

Kalau jawabannya **ya** → loop bekerja → lanjut ke beta.

---

## Scope Alpha v1 — WAJIB DIPATUHI

### ✅ Yang HARUS dibangun:
1. Monster Spawn
2. Capture System
3. Monster Inventory
4. Summon Monster
5. Mount System
6. Save Data
7. Rarity / Mutation System

### ❌ Yang DILARANG ditambahkan:
- Battle system / combat
- PvP
- Trading antar player
- Breeding
- Guild / clan
- Crafting
- Marketplace
- Skill tree
- Quest system kompleks
- Monetization (belum waktunya)

---

## Navigasi Dokumentasi

| File | Isi |
|---|---|
| `README.md` | File ini — overview project |
| `ARCHITECTURE.md` | Folder structure & sistem lengkap |
| `DATA_MODEL.md` | Struktur data player & monster |
| `REMOTE_EVENTS.md` | Semua RemoteEvent & RemoteFunction |
| `IMPLEMENTATION_PLAN.md` | Jadwal 7 hari implementasi |
| `CODE_SKELETONS.md` | Skeleton kode semua modul |
| `RULES_FOR_CURSOR.md` | Aturan wajib untuk Cursor AI |

---

## Stack Teknis

- **Engine:** Roblox Studio (Luau)
- **Data persistence:** DataStoreService (via ProfileService pattern)
- **Komunikasi:** RemoteEvents + RemoteFunctions
- **Security model:** Server-authoritative — client hanya request, server yang eksekusi

---

## Quick Start untuk Cursor

1. Baca `RULES_FOR_CURSOR.md` dulu
2. Baca `ARCHITECTURE.md` untuk pahami struktur folder
3. Baca `DATA_MODEL.md` untuk pahami data
4. Baca `REMOTE_EVENTS.md` untuk pahami komunikasi
5. Ikuti `IMPLEMENTATION_PLAN.md` hari per hari
6. Gunakan `CODE_SKELETONS.md` sebagai template kode
