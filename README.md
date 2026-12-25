# AntiGap Video Downloader

Website unduh video publik dari YouTube, Instagram, Facebook, TikTok, dan X.

## DeployVera

- Build method: Dockerfile
- Branch: `deployvera-test`
- Port: `7860`
- Environment variable opsional: `COOKIES_TXT` hanya bila memang diperlukan dan jangan pernah commit cookies ke GitHub.

Paket gratis DeployVera kecil (512 MB RAM), jadi aplikasi dijalankan dengan 1 worker. Jangan menaikkan worker sebelum RAM server ditambah.
