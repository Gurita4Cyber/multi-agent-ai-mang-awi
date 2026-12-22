# 🤖 Multi Agent AI Mang Awi

Satu aplikasi Android untuk login dan chat ke semua AI — **tanpa API key**.

Dibuat oleh **Mang Awi (Firman Nabawi)** · 🌐 [awicodes.com](https://awicodes.com/) · ☕ [Traktir kopi di Saweria](https://saweria.co/mangawi)

## ⬇️ Download

Unduh APK terbaru di halaman **[Releases](https://github.com/Gurita4Cyber/multi-agent-ai-mang-awi/releases)**,
lalu install di HP Android kamu. Install versi baru menimpa versi lama —
data dan login kamu tetap aman. Mulai v1.6 aplikasi juga otomatis
memberi tahu kalau ada update baru dan mengarahkan ke halaman download.

## ✨ Fitur

- **16 AI dalam satu aplikasi** — ChatGPT, Gemini, Muse AI, Claude,
  Copilot, Meta AI, Grok, DeepSeek, Perplexity, Qwen, Kimi, Mistral,
  Poe, LMArena, You.com, dan HuggingChat, lengkap dengan ikon brand
  masing-masing.
- **Login saja, tanpa API key** — kamu login langsung ke situs resmi
  tiap AI di dalam aplikasi (WebView); sesi login tersimpan di aplikasi.
- **Duplikat dengan akun berbeda** — AI yang sama bisa ditambahkan
  berkali-kali (misalnya "Gemini 2", "Muse AI 2") dan tiap duplikat
  punya ruang login sendiri, jadi bisa memakai akun yang berbeda-beda
  (maksimal 8 duplikat terisolasi, Android 9+).
- **Ubah nama kartu** — tahan kartu lalu lepas tanpa menggeser,
  pilih "Ubah Nama" (misalnya "Muse AI 1", "Muse AI 2", atau nama
  akunmu). Kosongkan nama untuk kembali ke nama bawaan.
- **Layar Batas Token** — info referensi batas pemakaian tiap AI.
- **Info / Tentang** — info pembuat, versi aplikasi, dan tautan.
- **Sisip gambar/file** — tombol "+" di chat AI membuka pemilih
  galeri/file dan kamera, jadi bisa melampirkan gambar ke AI.
- **Peringatan update** — aplikasi mengecek versi terbaru di GitHub
  Releases saat dibuka dan mendesak download bila ada versi baru.

## 🔐 Disclaimer

- Aplikasi ini hanya membuka situs resmi tiap AI di dalam WebView.
  Kamu login dengan akunmu sendiri langsung ke layanan tersebut.
- Aplikasi **tidak menyimpan kata sandi, token, atau API key**;
  sesi login disimpan oleh WebView Android di perangkatmu.
- Layanan AI di dalamnya adalah milik perusahaan masing-masing
  (OpenAI, Google, Meta, Anthropic, dll.) dan tunduk pada syarat
  layanan mereka. Aplikasi ini tidak berafiliasi dengan mereka.
- Login Google kadang ditolak di dalam WebView (paling sering di
  Gemini) — gunakan tombol "Buka di Chrome" di layar chat bila itu
  terjadi.

## 🛠️ Teknis

- Package: `id.mangawi.multiagentai` · minSdk 24 · targetSdk 34
- Versi saat ini: **v2.0** (versionCode 11)
- Build manual tanpa Gradle lewat `build.sh`
  (aapt2 → kotlinc → d8 → zipalign → apksigner).

---

*by Mang Awi AI* ☕
