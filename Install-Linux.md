# Install Linux

Panduan install mikduck di **Linux amd64**.

## Unduh

Buka: https://github.com/nazruldev/mikduck/releases/latest

Pilih salah satu:

- **`mikduck-….AppImage`** — hampir semua distro desktop
- **`mikduck_…_amd64.deb`** — Debian / Ubuntu / Mint / Pop!_OS

## Cara A — AppImage

```bash
chmod +x mikduck-*.AppImage
./mikduck-*.AppImage
```

### Jika gagal (FUSE)

Ubuntu / Debian:

```bash
sudo apt update
sudo apt install -y libfuse2
```

Lalu jalankan AppImage lagi.

## Cara B — paket `.deb`

```bash
sudo apt update
sudo dpkg -i mikduck_*_amd64.deb
sudo apt-get install -f
```

Jalankan dari menu aplikasi atau perintah `mikduck`.

### Uninstall `.deb`

```bash
sudo apt remove mikduck
```

## Setelah install

1. Login aplikasi
2. Hubungkan router — [Connect MikroTik](https://github.com/nazruldev/mikduck/wiki/Connect-MikroTik)
3. Pastikan firewall mengizinkan keluar ke port API (default **8728/tcp**)

## Update

Unduh AppImage / `.deb` terbaru dari Releases, atau ikuti update di dalam app.

## Wayland

Jika window kosong/crash, coba sesi X11 atau:

```bash
ELECTRON_OZONE_PLATFORM_HINT=auto ./mikduck-*.AppImage
```

## Masalah?

Lihat [Troubleshooting](https://github.com/nazruldev/mikduck/wiki/Troubleshooting)
