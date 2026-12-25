# Academic Article Converter Pro — Plugin v2.2

## Ini apa?
Plugin portabel resmi-format Agent Plugins yang membundel Skill Academic Article Converter v2.0. Paket ini hanya berisi Skill; tidak membutuhkan server atau akun layanan eksternal.

## Cara distribusi yang tersedia

### A. Instalasi pribadi/lokal (ChatGPT desktop)
1. Ekstrak ZIP.
2. Simpan folder plugin pada folder lokal yang dapat diakses aplikasi ChatGPT desktop/Codex.
3. Tambahkan folder tersebut sebagai sumber marketplace lokal menggunakan file `.agents/plugins/marketplace.json`.
4. Restart aplikasi desktop, buka Plugins Directory, lalu pasang dari marketplace lokal.
5. Ulangi pada perangkat/akun lain jika ingin instalasi terpisah.

Catatan: metode marketplace lokal membutuhkan aplikasi desktop dan akses ke folder lokal. ZIP bukan tautan web yang otomatis memasang plugin pada akun lain.

### B. Distribusi lewat GitHub marketplace
1. Unggah isi folder plugin ini ke repositori GitHub.
2. Buat marketplace JSON yang menunjuk ke folder plugin.
3. Bagikan URL repositori/marketplace kepada pengguna.
4. Pengguna menambahkan marketplace tersebut dari aplikasi desktop yang mendukung plugin.

### C. Direktori publik ChatGPT
Untuk satu link publik yang bisa dibuka pengguna, plugin perlu diajukan dan disetujui melalui proses publikasi OpenAI. Paket ZIP sendiri belum menjadi listing publik dan belum memiliki URL pemasangan publik.

## Isi
- `plugin.json`: manifest portabel Agent Plugins di root.
- `skills/academic-article-converter/SKILL.md`: Skill utama.
- Tidak ada MCP server, hosting, database, atau pembayaran di paket ini.

## Batasan
Plugin ini mengemas instruksi akademik. Kemampuan browsing, file analysis, dan pembuatan dokumen bergantung pada tools yang tersedia di akun dan permukaan ChatGPT pengguna.
