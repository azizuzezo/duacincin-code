<p align="center"><img src=".github/assets/readme/header.svg" alt="DuaCincin Code" width="900"></p>

<p align="center">
  <a href="https://www.npmjs.com/package/duacincin-code"><img alt="npm" src="https://img.shields.io/npm/v/duacincin-code?style=flat-square&color=eed49a"></a>
  <a href="LICENSE"><img alt="Lisensi MIT" src="https://img.shields.io/badge/lisensi-MIT-d9bfe3?style=flat-square"></a>
  <img alt="Linux, macOS, Windows" src="https://img.shields.io/badge/platform-Linux%20%7C%20macOS%20%7C%20Windows-4a4060?style=flat-square">
</p>

<p align="center"><b>DuaCincin Code</b> adalah coding agent di terminal. Kamu tulis tugasnya, ia membaca, mengubah, dan menjalankan kode di proyekmu.<br>
Proyek ini pengembangan dari <a href="https://github.com/anomalyco/opencode">OpenCode</a>.</p>

<p align="center"><img src=".github/assets/readme/demo.gif" alt="Demo: menambah akun lewat /akun, akun pertama kena limit, akun kedua menjawab, lalu membuka daftar model dan saldo" width="780"></p>

<p align="center"><sub>Rekaman TUI asli. Codex dan Antigravity di rekaman ini memakai program tiruan dan data contoh.</sub></p>

## Isi

[Pasang](#pasang) · [Fitur](#fitur) · [Multi-akun](#multi-akun) · [Tombol](#tombol-dan-perintah) · [Lisensi](#lisensi-dan-asal-kode)

## Pasang

```sh
npm install -g duacincin-code
cd folder-proyek-kamu
dccode
```

Ketik `/sambung` untuk menyambungkan penyedia (atau `/akun` untuk akun DuaCincin V2), lalu `/model` untuk memilih model.

## Fitur

- 🇮🇩 **Bahasa Indonesia** sebagai bawaan, Inggris lewat `/bahasa`.
- 🔌 **Banyak penyedia:** V2 (login Google lewat `/akun`), HowToFix, API key sendiri, endpoint kompatibel OpenAI (Base URL sendiri).
- 🤝 **Agen yang sudah kamu pasang:** Claude Code, Codex, dan Antigravity muncul di `/model` dan memakai login-nya masing-masing.
- 🔁 **Multi-akun dengan pindah otomatis** saat kena limit, diatur lewat `/akun`.
- 📊 **`/saldo`:** credit, limit paket, dan waktu reset dalam satu tempat.
- 🧭 **Dua mode:** *Bangun* untuk mengerjakan, *Rencana* untuk menyusun rencana dulu.

<table>
  <tr>
    <td width="50%"><img src=".github/assets/readme/home.png" alt="Layar awal"><br><sub>Layar awal dengan menu cepat</sub></td>
    <td width="50%"><img src=".github/assets/readme/model.png" alt="Daftar model"><br><sub>Model Codex dan Antigravity di <code>/model</code></sub></td>
  </tr>
</table>

## Penyedia sendiri

Lewat `/sambung` (atau `/connect`):

- **HowToFix:** isi API key HowToFix. Daftar model mengikuti paket key itu.
- **Custom (API + Base URL):** untuk layanan lain yang kompatibel OpenAI. Isi API key dan Base URL, misalnya `https://contoh.com/v1`. Alamat `http` hanya diterima untuk komputer sendiri (`localhost`).

Daftar `/sambung` hanya memuat penyedia yang umum dipakai. Penyedia lain tetap bisa dipasang lewat config. Akun DuaCincin V2 masuk dan diatur lewat `/akun`.

## Multi-akun

> Butuh versi **0.1.5** atau lebih baru. Perbarui dengan `npm install -g duacincin-code@latest`.

<p align="center"><img src=".github/assets/readme/pindah-akun.svg" alt="Akun 1 kena limit, akun 2 menjawab" width="900"></p>

### Cara kerjanya

- Satu akun = satu folder. Daftar foldernya kamu tulis di `configDir`.
- Saat akun aktif menolak karena limit, permintaan diulang di akun berikutnya.
- Akun yang terakhir berhasil dipakai lebih dulu pada permintaan berikutnya.
- **Pekerjaan tidak diulang:** kalau akun sudah sempat menjawab atau menjalankan perintah, DuaCincin Code berhenti dan menampilkan galat limitnya.
- Galat selain limit tidak membuat akun berpindah.
- Akun Codex atau Antigravity yang belum login dilewati.

| Penyedia | Folder akun utama | Sistem |
|---|---|---|
| Claude Code (`claude-agent`) | `~/.claude` | Linux, macOS, Windows |
| Codex (`codex-agent`) | `~/.codex` | Linux, macOS, Windows |
| Antigravity (`antigravity-agent`) | `~/.gemini` | akun tambahan **hanya Linux** |

### 1. Tambah akun lewat `/akun`

Di dalam `dccode`, ketik `/akun` (atau `/accounts`), pilih **+ Tambah akun** di bawah agennya, beri nama, lalu login. Layar DC Code minggir dan login asli dari CLI-nya yang tampil. Setelah berhasil, akunnya langsung masuk daftar, tanpa mengedit config dan tanpa restart. `Ctrl+C` membatalkan login.

<p align="center"><img src=".github/assets/readme/akun.png" alt="Dialog /akun dengan dua akun Codex" width="780"></p>

Supaya tidak otomatis masuk ke akun yang sama, buka halaman login di jendela privat browser.

Di `/akun` kamu juga bisa login ulang atau mengeluarkan akun dari daftar. Folder dan login-nya tetap ada di komputer.

### 2. Atau atur manual

<details>
<summary>Login lewat terminal dan isi config sendiri</summary>

```sh
# Claude Code
env CLAUDE_CONFIG_DIR=$HOME/.claude-akun2 claude auth login

# Codex (foldernya harus sudah ada)
mkdir -p $HOME/.codex-akun2
env CODEX_HOME=$HOME/.codex-akun2 codex login

# Antigravity (Linux)
env DBUS_SESSION_BUS_ADDRESS=unix:path=/nonexistent agy --gemini_dir=$HOME/.agy-akun2 login --no-browser
```

Lalu di `~/.config/dccode/dccode.json` (atau `.jsonc`), gabungkan dengan isi yang sudah ada:

```json
{
  "providers": {
    "claude-agent":      { "settings": { "configDir": ["~/.claude", "~/.claude-akun2"] } },
    "codex-agent":       { "settings": { "configDir": ["~/.codex",  "~/.codex-akun2"] } },
    "antigravity-agent": { "settings": { "configDir": ["~/.gemini", "~/.agy-akun2"] } }
  }
}
```

</details>

Urutan di daftar adalah urutan pindah.

### 3. Pakai

Buka `dccode`, pilih model lewat `/model`, lalu bekerja seperti biasa.

Pemberitahuan pindah akun ada di blok **thought** (klik `+ 1 thought`):

<p align="center"><img src=".github/assets/readme/pindah-akun.png" alt="Pemberitahuan pindah akun" width="780"></p>

`/saldo` menampilkan tiap akun Codex dan Antigravity beserta sisa limitnya:

<p align="center"><img src=".github/assets/readme/saldo.png" alt="Saldo per akun" width="780"></p>

### Batasan yang perlu diketahui

- Daftar model Codex dan Antigravity diambil dari akun utama.
- Sisa limit Claude Code hanya tampil setelah ada balasan, dan belum dipisah per akun di `/saldo`.
- Untuk akun tambahan Antigravity, keyring diputus supaya login-nya tersimpan di foldernya sendiri. Perintah yang dijalankan Antigravity pada akun itu juga tidak bisa mengakses keyring. Cara ini memakai opsi `--gemini_dir` yang tidak tercantum di bantuan resmi, jadi bisa berubah.
- Tool delegasi `codex` dan `antigravity` belum ikut berpindah akun.

> [!WARNING]
> Bergantian akun langganan untuk melewati limit bisa melanggar ketentuan layanan penyedia, dan akun bisa dibatasi atau diblokir. Baca ketentuannya dulu, pakai hanya akun milikmu sendiri, dan jangan berbagi akun.

## Tombol dan perintah

| Tombol | Perintah | Fungsi |
|---|---|---|
| `ctrl+k` | | menu perintah |
| `alt+m` | `/model` | pilih model |
| `shift+tab` | `/agen` | ganti Bangun / Rencana |
| `alt+u` | `/saldo` | saldo dan pemakaian |
| | `/akun` | akun DuaCincin V2 dan akun agen |
| `f1` | `/bantuan` | semua tombol |

## Lisensi dan asal kode

DuaCincin Code adalah pengembangan dari [OpenCode](https://github.com/anomalyco/opencode). Lisensi MIT, lihat [LICENSE](LICENSE).

Claude Code, Codex, dan Antigravity adalah produk milik pembuatnya masing-masing. Proyek ini tidak berafiliasi dengan mereka.

## Update

DuaCincin Code memeriksa versi baru di npm secara berkala. Kalau ada, muncul pemberitahuan di layar; ketik `/update` untuk memasang, atau jalankan `dccode upgrade`. Untuk mematikan pemeriksaan, isi `"update": "disable"` di `~/.config/dccode/dccode.jsonc`.

## Status Discord

Kalau aplikasi Discord desktop sedang terbuka, profil Anda menampilkan bahwa Anda memakai DuaCincin Code: sedang bekerja atau menunggu, nama model, dan lamanya. Nama folder proyek, isi percakapan, dan kode **tidak** dikirim. Ketik `/discord` untuk mematikan atau menyalakan. Untuk ikut menampilkan nama folder:

```json
{ "discord": { "project": true } }
```
