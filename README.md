# ⚡ Git Puller Portable

Upload file lokal langsung ke GitHub tanpa `git clone` dan tanpa install Git.
*Upload local files straight to GitHub — no `git clone`, no Git installation required.*

---

## 🇮🇩 Bahasa Indonesia

### 📌 Tentang

**Git Puller** adalah aplikasi GUI Windows berbasis Python dan CustomTkinter untuk mengunggah file dari laptop langsung ke repository GitHub (publik maupun private) lewat **GitHub Contents API**. Tidak perlu `git clone`, tidak perlu setup SSH, dan tidak perlu install Git.

Tampilannya memakai gaya **Windows 11 Dark** yang minimalis dengan titlebar gelap, sudut membulat (`dwmapi`), log berfont `Consolas`, serta animasi hover dan klik halus di setiap tombol.

### ✨ Fitur Utama

| Fitur | Keterangan |
| :--- | :--- |
| 🔑 Login PAT | Masuk memakai GitHub Personal Access Token (scope `repo`) tanpa SSH |
| 📂 Publik & Private | Otomatis memuat hingga 100 repo owner, collaborator, dan organisasi |
| 🗂️ Pilih File Lokal | Scan isi folder otomatis (skip `.git`) atau tambah file satuan lewat `+ File Lokal` |
| ✅ Siapkan File | Cek ulang daftar file yang dicentang sebelum dikirim ke GitHub |
| 🚀 Upload & Commit | Buat file baru atau update file lama secara otomatis (`sha`) di default branch |
| 🪟 Portable `.exe` | Langsung jalankan `GitPuller-Portable.exe` tanpa install Python atau Git |

### 🧭 Cara Pakai

**Opsi 1 — Versi Portable (`.exe`)**
1. Buka tab **Releases** di sisi kanan halaman repository ini.
2. Download **`GitPuller-Portable.exe`** dari rilis terbaru.
3. Klik dua kali file tersebut untuk langsung membuka aplikasi.

**Opsi 2 — Dari Source Code**
```cmd
pip install customtkinter
python git_puller.py
```

### 📝 Alur Penggunaan

1. **Login Token** — Klik `Buat Token di GitHub` (scope `repo` otomatis tercentang), paste token (`ghp_xxxxxxxxxxxx`), lalu klik `Hubungkan & Lanjut →`.
2. **Pilih Repo & Folder** — Pilih repository tujuan dari dropdown (klik `Refresh` kalau perlu), lalu pilih folder lokal lewat `Browse`.
3. **Pilih File** — Centang file yang mau diunggah, klik `Muat Ulang` untuk scan ulang, atau `+ File Lokal` untuk memilih file tertentu.
4. **Siapkan & Commit** — Klik `Siapkan File` untuk cek daftar pilihan, isi `Pesan commit -m "..."`, lalu klik `Upload & Commit`.
5. **Ganti Akun** — Gunakan tombol `← Ganti Token` di kanan atas kapan saja.

### ❓ FAQ Singkat

- **Wajib install Git?** Tidak, semua proses langsung dikirim lewat HTTP/JSON (`urllib`) ke GitHub REST API.
- **Token disimpan di laptop?** Tidak, token hanya disimpan sementara di memori selama aplikasi dibuka.
- **Bisa buat file besar / video?** Karena memakai Contents API (`base64` JSON), paling cocok untuk kode sumber, teks, dan aset berukuran kecil.

---

## 🇬🇧 English

### 📌 About

**Git Puller** is a lightweight Windows GUI app built with Python and CustomTkinter for uploading local files directly to public or private GitHub repositories via the **GitHub Contents API** — no `git clone`, no SSH setup, and no Git installation needed.

It features a minimal **Windows 11 Dark** look with a native dark titlebar, rounded corners (`dwmapi`), a `Consolas` monospace log box, and subtle hover/press button animations.

### ✨ Key Features

| Feature | Description |
| :--- | :--- |
| 🔑 PAT Sign-In | Connect with a GitHub Personal Access Token (`repo` scope), no SSH needed |
| 📂 Public & Private Repos | Loads up to 100 owner, collaborator, and organization repositories |
| 🗂️ Selective File Picker | Recursively scans a folder (skipping `.git`) or adds files via `+ File Lokal` |
| ✅ Stage Preview | Review checked files with `Siapkan File` before uploading |
| 🚀 Upload & Commit | Creates new files or updates existing ones automatically (`sha`) on the default branch |
| 🪟 Portable `.exe` | Run `GitPuller-Portable.exe` directly without Python or Git installed |

### 🧭 Usage

**Option 1 — Portable Executable (`.exe`)**
1. Open the **Releases** tab on the right side of this repository.
2. Download **`GitPuller-Portable.exe`** from the latest release.
3. Double-click to launch immediately.

**Option 2 — Run from Source**
```cmd
pip install customtkinter
python git_puller.py
```

### 📝 Workflow

1. **Authenticate** — Click `Buat Token di GitHub` (`repo` scope pre-checked), paste your token (`ghp_xxxxxxxxxxxx`), then click `Hubungkan & Lanjut →`.
2. **Pick Repo & Folder** — Select a repository from the dropdown (click `Refresh` if needed) and pick your local folder via `Browse`.
3. **Select Files** — Check the files you want to upload, click `Muat Ulang` to re-scan, or `+ File Lokal` to add individual files.
4. **Preview & Commit** — Click `Siapkan File` to review your selection, fill in `Pesan commit -m "..."`, then click `Upload & Commit`.
5. **Switch Account** — Use `← Ganti Token` at the top right anytime.

### ❓ Quick FAQ

- **Do I need Git installed?** No, every request goes directly to the GitHub REST API via Python's built-in `urllib`.
- **Is my token saved to disk?** No, the token stays in memory only while the app is open.
- **What about large files or videos?** Since it uploads JSON/base64 payloads via the Contents API, it works best for source code, text files, and smaller assets.

---

## 📦 Build Portable EXE & Update

### 1. Install Dependencies
```cmd
python -m pip install customtkinter pyinstaller
```

Kalau logo masih berformat `.png`, convert dulu ke `.ico`:
```cmd
python -m pip install pillow
python -c "from PIL import Image; Image.open('logo.png').convert('RGBA').save('logo.ico', format='ICO', sizes=[(256,256),(128,128),(64,64),(48,48),(32,32),(16,16)])"
```

### 2. Build `.exe`
```cmd
python -m PyInstaller --onefile --noconsole --clean --icon=logo.ico --add-data "logo.ico;." --collect-all customtkinter --name "GitPuller-Portable" git_puller.py
```

Hasil build ada di `dist\GitPuller-Portable.exe`. Kalau aplikasi tidak mau kebuka tanpa pesan error, build ulang sementara tanpa `--noconsole` untuk melihat error di CMD.

### 3. Struktur Repository
```text
git_puller.py   # Source code utama / main script
logo.ico        # Ikon aplikasi / app & exe icon
README.md       # Dokumentasi / documentation
```

Folder `build/`, `dist/`, `__pycache__/`, dan file `*.spec` tidak perlu diunggah ke repo utama. Lampirkan `GitPuller-Portable.exe` di menu **Releases**.

### 4. Cara Update Versi
1. Edit dan tes `git_puller.py` lewat `python git_puller.py`.
2. Tutup aplikasi lama lalu build ulang `.exe` dengan perintah di atas.
3. Timpa `git_puller.py` di halaman utama repo.
4. Buat release baru di tab **Releases** (contoh tag `v1.1`) dan upload `GitPuller-Portable.exe` terbaru.

---

## ⚠️ Catatan / Notes

- 🔐 **Keamanan / Security:** Jangan pernah membagikan atau mengunggah Personal Access Token (PAT) ke repository publik.
- 🧱 **Tech Stack:** Python 3 (`os`, `sys`, `json`, `base64`, `urllib`, `webbrowser`, `tkinter`, `ctypes`), CustomTkinter, GitHub REST / Contents API, PyInstaller.
- 👤 **Author:** Adhipratama Jayawastu — [GitHub (@adhigans3)](https://github.com/adhigans3) · [Instagram (@adhipp)](https://instagram.com/adhipp)