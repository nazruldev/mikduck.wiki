# Connect MikroTik

mikduck memakai **RouterOS API** (bukan Winbox GUI).

## 1. Aktifkan API di router

Winbox / Terminal:

```text
/ip service
set api disabled=no port=8728
```

Atau: **IP → Services** → pastikan **api** enabled.

- Port default: **8728**
- Opsional: batasi `address` hanya ke IP PC yang menjalankan mikduck

## 2. User API

Buat user dengan hak yang cukup untuk hotspot:

```text
/user
add name=mikduck group=full password="******"
```

Untuk produksi, lebih aman pakai group terbatas (bukan `full`).

## 3. Cek jaringan dari PC

PowerShell (Windows):

```powershell
Test-NetConnection <IP-ROUTER> -Port 8728
```

Linux:

```bash
ping <IP-ROUTER>
nc -vz <IP-ROUTER> 8728
```

## 4. Di aplikasi mikduck

1. Login app
2. Tambah router: **host (IP)**, **port** (`8728`), **user**, **password** API
3. Connect → masuk Dashboard

## Multi-router

Simpan beberapa router, lalu switch dari UI.

## Keamanan

- Jangan expose API ke internet publik tanpa VPN / firewall ketat
- Pakai password kuat
- Prefer LAN atau VPN

## Demo tanpa router

https://nazruldev.github.io/mikduck/demo.html
