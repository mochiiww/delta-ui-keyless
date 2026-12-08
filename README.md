# Delta UI — KEYLESS build

Patch level: **source-level patch of the runtime UI Lua**. Bukan patch APK —
APK Delta menyimpan UI sebagai bytecode terenkripsi di dalam native stage, jadi
yang dikirim di sini adalah script UI-nya (yang dijalankan build ini), bukan
binary APK yang sudah dibongkar.

## Loadstring

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/azka150104-hub/delta-keyless/main/Delta.lua"))()
```

## Provenance

| | |
|---|---|
| upstream | `Goober2112/Gloop` → `scripts/ui/Delta.lua` |
| base SHA-256 | `5afd72bce87daea28beb0821a0584263f72492469649f04d5196ea752d8a5dc2` |
| base lines | 6558 |
| patched SHA-256 | `de6c1735710a6eb1f48c0cc3347111da5b193d225b836e48141e8e59019af188` |
| patched lines | 6441 |

Base hash cocok persis dengan yang dikutip di
`Aditya-lua/Executors-Decompiled → Mobile/Delta/android/KEY-SYSTEM.md`.

## Patch table

| # | Seam | Sesudah |
|---|---|---|
| 1 | host probe `GET /public/connectivity` | dibuang saat load |
| 2 | `cacheLink()` | no-op → `return false, "keyless";` |
| 3 | `getFlag(name)` | `return true;` |
| 4 | `verifyKey(key)` | `return true;` (set `requestSending = false`) |

`checkkey()` **tidak** disentuh: dia ambil `getFlag("keyless")` lebih dulu dan
langsung `GrantAccess()`, jadi jalur keyless-nya hidup sendiri.

UI code tidak digeser satu baris pun di luar blok di atas.

## Verifikasi

`luac -p Delta.lua` → exit 0.

Harness menylice `getFlag` / `verifyKey` / `checkkey` **langsung dari file ini**
(bukan retype), lalu:

```
PASS keyless: no server call, no saved key read, granted=1
```

Artinya di jalur boot: nol request ke PlatoBoost, nol baca `delta_key` tersimpan.

## Endpoint yang jadi tidak terpakai

```
GET  https://api.platorelay.com/public/connectivity
POST https://api.platoboost.app/public/start
GET  https://api.platoboost.app/public/whitelist/6?identifier=<hash>&key=<key>
GET  https://api.platoboost.app/public/flag/6?name=keyless
```
