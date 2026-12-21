# ⚡ Git Puller Portable

Upload file lokal langsung ke GitHub tanpa `git clone` dan tanpa install Git.
*Upload local files straight to GitHub — no `git clone`, no Git installation required.*

---

## 🇮🇩 Bahasa Indonesia

### 📌 Tentang

**Git Puller** adalah aplikasi GUI Windows berbasis Python dan CustomTkinter untuk mengunggah file dari laptop langsung ke repository GitHub publik maupun private lewat **GitHub Contents API**. Tidak perlu `git clone`, tidak perlu setup SSH, dan tidak perlu install Git.

Tampilannya memakai gaya **Windows 11 Dark** yang minimalis dengan titlebar gelap, sudut membulat via `dwmapi`, log berfont `Consolas`, serta animasi hover dan klik halus di setiap tombol.

### ✨ Fitur Utama

| Fitur | Keterangan |
| :--- | :--- |
| 🔑 Login PAT | Masuk memakai GitHub Personal Access Token dengan scope `repo` tanpa SSH |
| 📂 Publik & Private | Otomatis memuat hingga 100 repo owner, collaborator, dan organisasi |
| 🗂️ Pilih File Lokal | Scan isi folder otomatis sambil melewati `.git`, atau tambah file satuan lewat `+ File Lokal` |
| ✅ Siapkan File | Cek ulang daftar file yang dicentang sebelum dikirim ke GitHub |
| 🚀 Upload & Commit | Buat file baru atau update file lama secara otomatis lewat `sha` di default branch |
| 🪟 Portable `.exe` | Langsung jalankan `GitPuller-Portable.exe` tanpa install Python atau Git |

### 🧭 Cara Pakai

**Opsi 1 — Versi Portable `.exe`**
1. Buka tab **Releases** di sisi kanan halaman repository ini.
2. Download **`GitPuller-Portable.exe`** dari rilis terbaru.
3. Klik dua kali file tersebut untuk langsung membuka aplikasi.

**Opsi 2 — Dari Source Code**
```cmd
pip install customtkinter
python git_puller.py
```

### 📝 Alur Penggunaan

1. **Login Token** — Klik `Buat Token di GitHub`, paste token berformat `ghp_xxxxxxxxxxxx`, lalu klik `Hubungkan & Lanjut →`. Scope `repo` sudah otomatis tercentang di halaman token GitHub.
2. **Pilih Repo & Folder** — Pilih repository tujuan dari dropdown, lalu pilih folder lokal lewat `Browse`. Klik `Refresh` kalau daftar repo perlu dimuat ulang.
3. **Pilih File** — Centang file yang mau diunggah, klik `Muat Ulang` untuk scan ulang, atau `+ File Lokal` untuk memilih file tertentu.
4. **Siapkan & Commit** — Klik `Siapkan File` untuk cek daftar pilihan, isi `Pesan commit -m "..."`, lalu klik `Upload & Commit`.
5. **Ganti Akun** — Gunakan tombol `← Ganti Token` di kanan atas kapan saja.

### ❓ FAQ Singkat

- **Wajib install Git?** Tidak, semua proses langsung dikirim lewat HTTP dan JSON menggunakan `urllib` bawaan Python ke GitHub REST API.
- **Token disimpan di laptop?** Tidak, token hanya disimpan sementara di memori selama aplikasi dibuka.
- **Bisa buat file besar atau video?** Karena memakai Contents API dengan payload `base64` JSON, aplikasi ini paling cocok untuk kode sumber, teks, dan aset berukuran kecil.

---

## 🇬🇧 English

### 📌 About

**Git Puller** is a lightweight Windows GUI app built with Python and CustomTkinter for uploading local files directly to public or private GitHub repositories via the **GitHub Contents API** — no `git clone`, no SSH setup, and no Git installation needed.

It features a minimal **Windows 11 Dark** look with a native dark titlebar, rounded corners via `dwmapi`, a `Consolas` monospace log box, and subtle hover and press button animations.

### ✨ Key Features

| Feature | Description |
| :--- | :--- |
| 🔑 PAT Sign-In | Connect with a GitHub Personal Access Token using the `repo` scope, no SSH needed |
| 📂 Public & Private Repos | Loads up to 100 owner, collaborator, and organization repositories |
| 🗂️ Selective File Picker | Recursively scans a folder while skipping `.git`, or adds files via `+ File Lokal` |
| ✅ Stage Preview | Review checked files with `Siapkan File` before uploading |
| 🚀 Upload & Commit | Creates new files or updates existing ones automatically via `sha` on the default branch |
| 🪟 Portable `.exe` | Run `GitPuller-Portable.exe` directly without Python or Git installed |

### 🧭 Usage

**Option 1 — Portable Executable `.exe`**
1. Open the **Releases** tab on the right side of this repository.
2. Download **`GitPuller-Portable.exe`** from the latest release.
3. Double-click to launch immediately.

**Option 2 — Run from Source**
```cmd
pip install customtkinter
python git_puller.py
```

### 📝 Workflow

1. **Authenticate** — Click `Buat Token di GitHub`, paste your `ghp_xxxxxxxxxxxx` token, then click `Hubungkan & Lanjut →`. The `repo` scope is pre-selected on GitHub.
2. **Pick Repo & Folder** — Select a repository from the dropdown and pick your local folder via `Browse`. Click `Refresh` whenever the repo list needs reloading.
3. **Select Files** — Check the files you want to upload, click `Muat Ulang` to re-scan, or `+ File Lokal` to add individual files.
4. **Preview & Commit** — Click `Siapkan File` to review your selection, fill in `Pesan commit -m "..."`, then click `Upload & Commit`.
5. **Switch Account** — Use `← Ganti Token` at the top right anytime.

### ❓ Quick FAQ

- **Do I need Git installed?** No, every request goes directly to the GitHub REST API via Python's built-in `urllib`.
- **Is my token saved to disk?** No, the token stays in memory only while the app is open.
- **What about large files or videos?** Since it uploads JSON `base64` payloads via the Contents API, it works best for source code, text files, and smaller assets.

---

## ⚠️ Catatan / Notes

- 🔐 **Keamanan / Security:** Jangan pernah membagikan atau mengunggah Personal Access Token ke repository publik.
- 🧱 **Tech Stack:** Python 3, CustomTkinter, GitHub REST & Contents API.
- 👤 **Author:** Adhipratama Jayawastu — [GitHub @adhigans3](https://github.com/adhigans3) · [Instagram @adhipp](https://instagram.com/adhipp)