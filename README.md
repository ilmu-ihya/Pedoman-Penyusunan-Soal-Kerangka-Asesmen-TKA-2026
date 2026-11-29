# Pedoman Penyusunan Soal & Kerangka Asesmen TKA (SD, SMP, SMA/SMK)

Repositori ini berisi **panduan teknis penyusunan soal Tes Kemampuan Akademik (TKA)** untuk guru, **76 dokumen kerangka asesmen resmi** (SD, SMP, SMA/MA, dan SMK/MAK) dalam format Markdown dan JSON terstruktur, serta **panduan arsitektur data** untuk membangun aplikasi bank soal, *authoring*, maupun simulasi CBT TKA.

> **Landasan Regulasi:**
> - **Permendikdasmen Nomor 9 Tahun 2025** tentang Tes Kemampuan Akademik
> - **Kepmendikdasmen Nomor 56 Tahun 2026** tentang Pedoman Penyelenggaraan Tes Kemampuan Akademik dan Asesmen Nasional

---

## Untuk Guru & Tim Penyusun Soal

Mulai dari dokumen berikut untuk memahami kaidah penulisan soal, kode etik, template kartu soal, dan checklist telaah:

- **[TEKNIS_PENYUSUNAN_SOAL_TKA.md](./TEKNIS_PENYUSUNAN_SOAL_TKA.md)** — Panduan praktis penulisan indikator, stimulus, kaidah 3 bentuk soal TKA (PG, PGK >1 Jawaban Benar, PGK Kategori), larangan/kode etik, template kartu soal, dan instrumen telaah.
- **[kerangka/README.md](./kerangka/README.md)** — Indeks lengkap **76 kerangka asesmen** (Definisi, Muatan, Kompetensi, Matriks Asesmen, dan Contoh Soal):
  - **SD/MI/sederajat:** 2 mata pelajaran wajib (`kerangka/sd/`)
  - **SMP/MTs/sederajat:** 2 mata pelajaran wajib (`kerangka/smp/`)
  - **SMA/MA & SMK/MAK:** 3 mata pelajaran wajib (`kerangka/sma/wajib/`) + 69 mata pelajaran pilihan & kompetensi keahlian (`kerangka/sma/pilihan/`)

---

## Untuk Pengembang Aplikasi (Developer / Tim IT)

Gunakan dataset JSON dan skema data di bawah ini untuk membangun aplikasi Bank Soal, *Authoring* Soal Daerah, atau Simulasi CBT TKA:

- **[ARSITEKTUR_APLIKASI_TKA.md](./ARSITEKTUR_APLIKASI_TKA.md)** — Panduan arsitektur entitas data (ERD), JSON Schema untuk 3 bentuk soal TKA, *state machine* alur telaah & validasi berjenjang, konstanta durasi/penskoran resmi, dan aturan validasi otomatis.
- **Dataset JSON siap pakai (`data/`):**
  - [`data/kerangka_index.json`](./data/kerangka_index.json) — Indeks seluruh 76 mata pelajaran.
  - [`data/kerangka_sd.json`](./data/kerangka_sd.json) — Detail kerangka & matriks asesmen SD.
  - [`data/kerangka_smp.json`](./data/kerangka_smp.json) — Detail kerangka & matriks asesmen SMP.
  - [`data/kerangka_sma.json`](./data/kerangka_sma.json) — Detail kerangka & matriks asesmen SMA/SMK.

---

## Struktur Repositori

```text
.
├── README.md                         # Halaman utama repositori
├── TEKNIS_PENYUSUNAN_SOAL_TKA.md     # Panduan teknis guru (kaidah, kode etik, template, checklist)
├── ARSITEKTUR_APLIKASI_TKA.md        # Panduan developer (ERD, JSON Schema, alur authoring, aturan CBT)
├── kerangka/                         # 76 file kerangka asesmen format Markdown (.md)
│   ├── README.md
│   ├── sd/
│   ├── smp/
│   └── sma/
│       ├── wajib/
│       └── pilihan/
├── data/                             # Dataset JSON terstruktur siap konsumsi aplikasi
│   ├── kerangka_index.json
│   ├── kerangka_sd.json
│   ├── kerangka_smp.json
│   └── kerangka_sma.json
├── Permendikdasmen-no-9-tahun-2025.pdf
└── ilide.info-salinan-kepmendikdasmen-nomor-56-tahun-2026-tentang-pedoman-penyelenggaraan-tka--pr_66f0ca49a7811d8e98472965ce877f26.pdf
```
