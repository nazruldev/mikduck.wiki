# Troubleshooting

## Tidak bisa connect ke router

1. API enabled? Port benar? → [Connect MikroTik](https://github.com/nazruldev/mikduck/wiki/Connect-MikroTik)
2. Tes `Test-NetConnection` / `nc` ke IP:port
3. User/password API benar
4. Firewall router / PC memblokir?
5. RouterOS sibuk / API overload?

## Windows SmartScreen

Build mungkin belum code-sign. Pilih **More info → Run anyway** jika unduhan dari Releases resmi `nazruldev/mikduck`.

## AppImage tidak jalan

```bash
sudo apt install -y libfuse2
chmod +x mikduck-*.AppImage
./mikduck-*.AppImage
```

## `.deb` dependency error

```bash
sudo apt-get install -f
sudo dpkg -i mikduck_*_amd64.deb
```

## Printer tidak muncul

- Install driver di OS
- Restart mikduck
- Cek Settings → Print

## Update tidak muncul

- Channel Preference = **stable** tidak melihat prerelease
- Cek internet ke github.com
- Bandingkan versi app dengan Releases

## Bantuan lain

- FAQ: https://nazruldev.github.io/mikduck/faq.html
- Issues: https://github.com/nazruldev/mikduck/issues
- Discussions: https://github.com/nazruldev/mikduck/discussions
