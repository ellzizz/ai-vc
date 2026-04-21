# 🌟 Nova AI — AI Virtual Character Project

Project Python untuk membuat karakter virtual AI yang bisa:
- **Ngobrol** dengan streaming real-time
- **Nyebut nama** kamu secara natural sesuai mood
- **Berbicara** via Text-to-Speech
- **Bergerak** di VTube Studio (ekspresi + lip sync)
- **Baca chat** dari YouTube/TikTok/Twitch live streaming

---

## 📦 Isi Project

| File/Folder | Deskripsi | Untuk Apa |
|-------------|-----------|-----------|
| **`nova_chat.py`** | Chat terminal simpel | Testing cepat, prototype |
| **`nova_vtube.py`** | Chat + VTube Studio | VTuber dengan karakter bergerak |
| **`stream_nova/`** | Streaming platform | YouTube/TikTok/Twitch live |
| **`ai_virtual_character/`** | Versi lengkap | NLP, emosi, memori, STT |

---

## 🚀 Quick Start (5 Menit)

### 1. Install Python

Download dari https://python.org/downloads (minimal Python 3.10)

**Windows:** Centang **"Add Python to PATH"** saat install.

Verifikasi:
```bash
python --version
```

### 2. Install Dependencies

Buka terminal di folder project ini, lalu:

```bash
python -m pip install -r requirements.txt
```

**Catatan Windows:** Gunakan `python -m pip install ...` bukan `pip install ...`

### 3. Setup API Key

Buat file `.env` di folder root project:

```bash
# Windows PowerShell
copy .env.example .env

# macOS/Linux
cp .env.example .env
```

Edit file `.env`, isi:
```
OPENROUTER_API_KEY=sk-or-v1-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
OPENROUTER_MODEL=openai/gpt-oss-120b:free
```

**Cara dapat API key gratis:**
1. Buka https://openrouter.ai
2. Sign Up (gratis)
3. Dashboard → Keys → Create Key
4. Copy key, paste ke `.env`

### 4. Jalankan

**Chat terminal simpel:**
```bash
python nova_chat.py
```

**Chat + VTube Studio:**
```bash
python nova_vtube.py
```

**Streaming platform:**
```bash
python stream_nova/main.py
```

---

## 📖 Tutorial Lengkap

### A. nova_chat.py — Chat Terminal Prototype

**Untuk apa:** Testing cepat, ngobrol dengan Nova di terminal.

**Cara pakai:**
1. Pastikan `.env` sudah ada dan terisi
2. Jalankan: `python nova_chat.py`
3. Masukkan nama kamu
4. Ngobrol bebas, Nova akan:
   - Streaming jawaban real-time
   - Sebut nama kamu secara natural
   - Ucapkan semua responnya via TTS
5. Ketik `/quit` untuk keluar

**Dependencies minimal:**
```bash
python -m pip install openai python-dotenv colorama pyttsx3
```

---

### B. nova_vtube.py — Chat + VTube Studio

**Untuk apa:** VTuber dengan karakter yang bergerak, ekspresi, dan lip sync.

**Setup VTube Studio:**

1. **Aktifkan Plugin API:**
   ```
   VTube Studio → Settings (⚙️) → Plugins
   → Centang "Allow Plugins"
   → Port: 8001 (default)
   ```

2. **Buat Expressions** (sesuai nama di file):
   ```
   VTube Studio → Expressions → New Expression
   Buat dengan nama:
   - Nova_Happy
   - Nova_Excited
   - Nova_Sad
   - Nova_Angry
   - Nova_Surprised
   - Nova_Thinking
   - Nova_Neutral
   ```

3. **Buat Hotkeys** (opsional, untuk animasi):
   ```
   VTube Studio → Hotkeys → New Hotkey
   Buat dengan nama:
   - Nova_Nod (angguk)
   - Nova_Wave (lambaikan tangan)
   - Nova_Jump (loncat)
   - Nova_Idle (idle animation)
   ```

**Cara pakai:**
1. Buka VTube Studio, load model kamu
2. Pastikan Plugin API aktif (lihat setup di atas)
3. Jalankan: `python nova_vtube.py`
4. Saat pertama kali, VTube Studio akan minta izin → klik **Allow**
5. Masukkan nama kamu
6. Ngobrol — karakter akan:
   - Ganti ekspresi sesuai emosi (happy/sad/excited/dll)
   - Lip sync saat berbicara
   - Trigger animasi (nod/jump/shake)
   - Reset ke neutral setelah selesai

**Perintah:**
- `/vts` — lihat daftar hotkey & expression di model aktif
- `/reconnect` — reconnect ke VTube Studio
- `/quit` — keluar

**Jika nama expression berbeda:**

Edit bagian `VTS_EXPRESSIONS` dan `VTS_HOTKEYS` di atas file `nova_vtube.py`.
Jalankan `/vts` untuk lihat nama yang tersedia di model kamu.

**Dependencies:**
```bash
python -m pip install openai python-dotenv colorama pyttsx3 websockets
```

---

### C. stream_nova/ — Streaming Platform

**Untuk apa:** Nova baca chat dari YouTube/TikTok/Twitch live, balas otomatis dengan AI + TTS + OBS overlay.

**Lihat tutorial lengkap:** [stream_nova/README.md](stream_nova/README.md)

**Quick start:**
```bash
# Install platform yang kamu pakai
python -m pip install pytchat        # YouTube
python -m pip install TikTokLive     # TikTok
python -m pip install twitchio       # Twitch

# Jalankan
python stream_nova/main.py
```

**Setup OBS Overlay:**
1. OBS → Sources → + → Browser
2. URL: `http://localhost:7860`
3. Width: 720, Height: 300
4. Posisikan di bagian bawah layar

---

### D. ai_virtual_character/ — Versi Lengkap

**Untuk apa:** Sistem lengkap dengan NLP, emosi, memori, STT (input suara).

**Cara pakai:**
```bash
python main.py
```

Pilih karakter (Sakura/Ryo/Luna atau custom), backend AI, TTS, dan STT.

**Fitur:**
- NLP pipeline (intent, sentiment, entity extraction)
- Sistem emosi dinamis
- Memori percakapan (bisa simpan/load)
- Input suara via mikrofon (Google STT / Whisper)
- 3 karakter preset dengan kepribadian berbeda

---

## 🔧 Troubleshooting

### pip tidak dikenali

**Windows:** Gunakan `python -m pip install ...` bukan `pip install ...`

### OPENROUTER_API_KEY tidak ditemukan

- Pastikan file `.env` ada di folder root (sejajar dengan `nova_chat.py`)
- Pastikan tidak ada spasi di sekitar tanda `=`
- Pastikan API key benar (diawali `sk-or-v1-`)

### TTS tidak bersuara

- Cek volume komputer tidak mute
- Test manual:
  ```python
  import pyttsx3
  e = pyttsx3.init()
  e.say("Test suara")
  e.runAndWait()
  ```
- Jika gagal, install edge-tts: `python -m pip install edge-tts`

### VTube Studio tidak terhubung (nova_vtube.py)

- Pastikan VTube Studio sudah berjalan
- Pastikan Plugin API aktif: Settings → Plugins → Allow Plugins
- Pastikan port 8001 tidak dipakai aplikasi lain
- Coba reconnect dengan perintah `/reconnect`

### Error saat install pyaudio

pyaudio butuh Visual C++ Build Tools. Gunakan sounddevice sebagai alternatif:
```bash
python -m pip install sounddevice soundfile numpy
```

### Model error: "halo is not a valid model ID"

Ada proses Python lama yang masih berjalan. Tutup terminal, buka terminal baru, jalankan ulang.

---

## 📁 Struktur Project

```
.
├── nova_chat.py              # Chat terminal simpel (prototype)
├── nova_vtube.py             # Chat + VTube Studio integration
├── requirements.txt          # Dependencies semua project
├── .env                      # API keys (buat sendiri dari .env.example)
├── .env.example              # Template .env
│
├── stream_nova/              # Streaming platform (YT/TikTok/Twitch)
│   ├── main.py               # Entry point
│   ├── nova_core.py          # AI + TTS engine
│   ├── chat_readers.py       # Platform chat readers
│   ├── overlay_server.py     # OBS overlay web server
│   ├── requirements.txt      # Dependencies stream_nova
│   └── README.md             # Tutorial lengkap streaming
│
└── ai_virtual_character/     # Versi lengkap dengan NLP
    ├── main.py               # Entry point
    ├── character/            # Personality, emotion, memory
    ├── core/                 # AI engine, TTS, character engine
    ├── nlp/                  # Text analyzer, speech input
    └── ui/                   # CLI interface
```

---

## 🎯 Pilih Mana?

| Kebutuhan | Pakai File Ini |
|-----------|----------------|
| Testing cepat, ngobrol di terminal | `nova_chat.py` |
| VTuber dengan karakter bergerak | `nova_vtube.py` |
| Streaming YouTube/TikTok/Twitch | `stream_nova/main.py` |
| Sistem lengkap dengan NLP & emosi | `main.py` (ai_virtual_character) |

---

## 🔑 API Key Gratis

**OpenRouter** (direkomendasikan):
- Daftar: https://openrouter.ai
- Gratis, banyak model tersedia
- Model gratis: `openai/gpt-oss-120b:free`, `meta-llama/llama-3.1-8b-instruct:free`

**OpenAI** (opsional):
- Daftar: https://platform.openai.com
- Berbayar, tapi kualitas terbaik
- Model: `gpt-4o-mini`, `gpt-4o`

---

## 📝 Lisensi

Project ini untuk pembelajaran dan penggunaan pribadi.
