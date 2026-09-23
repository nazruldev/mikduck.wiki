# System Requirements

## PC / laptop (aplikasi mikduck)

**Minimum**

- OS: Windows 10 (64-bit) atau Ubuntu 20.04+ / Debian 11+ (amd64)
- CPU: 2 core x64
- RAM: 4 GB
- Disk: ~500 MB bebas
- Layar: 1280×720
- Jaringan: bisa mencapai IP MikroTik (port API)

**Disarankan**

- Windows 11 atau Ubuntu 22.04+
- RAM 8 GB
- Layar 1440×900+

### Windows

- Windows 10 / 11 **x64**
- Hak install (Setup) atau folder writable (Portable)
- Opsional: printer thermal untuk cetak voucher

### Linux

- Distro **amd64** (x86_64)
- AppImage: biasanya butuh FUSE / `libfuse2`
- Paket `.deb`: Debian / Ubuntu dan turunan apt

> Build resmi Releases: **Windows x64** + **Linux amd64**.

## Router MikroTik

- RouterOS v6 / v7 yang mendukung **API**
- Service **api** aktif (biasanya port **8728**)
- User API dengan hak hotspot yang dibutuhkan
- Firewall mengizinkan PC mikduck → IP:port API

Tanpa API aktif, mikduck tidak bisa connect.

## Printer (opsional)

- Thermal 58/80 mm atau printer A4
- Driver OS harus terpasang
- Di app: Settings → Print

## Tidak diperlukan

- PHP / Apache / Nginx
- Database server eksternal
- Docker (untuk app desktop)

## Lisensi

AGPL-3.0 — lihat https://github.com/nazruldev/mikduck/blob/master/LICENSE
