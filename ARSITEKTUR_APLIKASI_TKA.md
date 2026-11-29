# Panduan Arsitektur & Skema Data Aplikasi TKA (Bank Soal, Authoring, dan Simulasi CBT)

Dokumen ini ditujukan bagi pengembang (*developer*), tim IT sekolah/dinas, maupun praktisi EdTech yang ingin membangun **aplikasi penyusunan soal (*authoring*), bank soal, atau simulasi CBT TKA** berbasis regulasi resmi (**Permendikdasmen No. 9 Tahun 2025** & **Kepmendikdasmen No. 56 Tahun 2026**) serta dataset kerangka asesmen di repositori ini.

---

## 1. Memanfaatkan Dataset Kerangka JSON

Repositori ini sudah menyediakan dataset kerangka asesmen terstruktur hasil ekstraksi dari Pusmendik pada folder `data/`:

| File | Cakupan | Kegunaan di Aplikasi |
| :--- | :--- | :--- |
| [data/kerangka_index.json](./data/kerangka_index.json) | Indeks 76 mapel (SD, SMP, SMA/SMK) | Mengisi *dropdown* pilih **Jenjang**, **Kategori** (Wajib/Pilihan), dan **Mata Pelajaran**. |
| [data/kerangka_sd.json](./data/kerangka_sd.json) | 2 mapel wajib SD | Mengambil `definisi`, `muatan`, `kompetensi`, dan `matriks_asesmen` jenjang SD. |
| [data/kerangka_smp.json](./data/kerangka_smp.json) | 2 mapel wajib SMP | Mengambil `definisi`, `muatan`, `kompetensi`, dan `matriks_asesmen` jenjang SMP. |
| [data/kerangka_sma.json](./data/kerangka_sma.json) | 72 mapel (Wajib + Pilihan SMA + SMK/MAK) | Mengambil `definisi`, `muatan`, `kompetensi`, dan `matriks_asesmen` jenjang SMA/SMK. |

**Contoh alur *cascading dropdown* pada form penyusunan soal guru:**
1. Guru memilih **Jenjang** (`SD` / `SMP` / `SMA`).
2. Aplikasi memuat daftar **Mata Pelajaran** dari `data/kerangka_index.json`.
3. Setelah mapel dipilih, aplikasi memuat detail **Elemen/Materi** & **Kompetensi** dari `data/kerangka_<jenjang>.json`.
4. Guru memilih **Level Kognitif** (`L1`, `L2`, `L3`) dan **Bentuk Soal** (`PG`, `PGK_MULTIPLE_RESPONSE`, `PGK_KATEGORI`), lalu menulis **Indikator** dan **Butir Soal**.

---

## 2. Arsitektur Entitas Data (ERD Konseptual)

```text
[kerangka_mapel] 1 ──── * [butir_soal] * ──── 1 [stimulus]
                              │
                              ├── * [opsi_jawaban]        (untuk PG & PGK >1 Jawaban)
                              ├── * [pernyataan_kategori] (untuk PGK Kategori)
                              └── * [riwayat_telaah]      (catatan penelaah & validator)
```

---

## 3. JSON Schema Butir Soal TKA (3 Bentuk Resmi)

Sesuai **Kepmendikdasmen No. 56 Tahun 2026 (Bab IV)**, aplikasi hanya perlu mendukung 3 tipe soal berikut:

### A. Pilihan Ganda (`PG`) — 1 Jawaban Benar

```json
{
  "id": "soal-sd-mat-001",
  "jenjang": "SD",
  "kategori_mapel": "Mata Pelajaran Wajib",
  "mapel_slug": "matematika",
  "elemen_materi": "Bilangan",
  "sub_elemen": "Bilangan Rasional",
  "level_kognitif": "L2",
  "indikator": "Disajikan konteks diskon harga barang di toko, murid dapat menghitung harga akhir dengan tepat.",
  "bentuk_soal": "PG",
  "stimulus": {
    "tipe": "teks_dan_gambar",
    "konten_html": "<p>Toko Buku Ceria memberikan diskon 10% untuk semua jenis buku...</p>",
    "sumber_referensi": "Dokumen Penulis (2026)"
  },
  "pertanyaan": "Harga buku gambar dan buku tulis setelah dikenakan diskon adalah ....",
  "opsi": [
    { "kode": "A", "teks": "Rp18.000,00", "benar": false },
    { "kode": "B", "teks": "Rp24.000,00", "benar": false },
    { "kode": "C", "teks": "Rp27.000,00", "benar": true },
    { "kode": "D", "teks": "Rp30.000,00", "benar": false }
  ],
  "pembahasan": "Harga awal Rp30.000,00 dikurangi diskon 10% (Rp3.000,00) = Rp27.000,00.",
  "status_telaah": "VALIDATED_PROVINSI"
}
```

### B. Pilihan Ganda Kompleks — Lebih dari Satu Jawaban Benar (`PGK_MULTIPLE_RESPONSE`)

```json
{
  "id": "soal-smp-mat-002",
  "jenjang": "SMP",
  "mapel_slug": "matematika",
  "level_kognitif": "L2",
  "bentuk_soal": "PGK_MULTIPLE_RESPONSE",
  "instruksi": "Pilihlah dua jawaban yang benar!",
  "pertanyaan": "Manakah pernyataan berikut yang benar terkait potongan harga tas tersebut?",
  "min_pilihan_benar": 2,
  "opsi": [
    { "kode": "A", "teks": "Besar potongan harga adalah Rp30.000,00.", "benar": true },
    { "kode": "B", "teks": "Harga setelah diskon adalah Rp125.000,00.", "benar": false },
    { "kode": "C", "teks": "Pembeli membayar 80% dari harga awal.", "benar": true },
    { "kode": "D", "teks": "Jika membeli 2 tas harus membayar Rp250.000,00.", "benar": false }
  ],
  "stimulus": { "tipe": "teks", "konten_html": "...", "sumber_referensi": "Dokumen Penulis" },
  "status_telaah": "DRAFT"
}
```

### C. Pilihan Ganda Kompleks — Kategori (`PGK_KATEGORI`)

```json
{
  "id": "soal-sma-fis-001",
  "jenjang": "SMA",
  "mapel_slug": "fisika",
  "level_kognitif": "L3",
  "bentuk_soal": "PGK_KATEGORI",
  "pertanyaan": "Berdasarkan grafik gerak lurus di atas, tentukan Benar atau Salah untuk setiap pernyataan berikut!",
  "label_kategori": ["Benar", "Salah"],
  "pernyataan": [
    { "kode": "1", "teks": "Benda mengalami percepatan konstan pada t = 0 s hingga t = 4 s.", "jawaban": "Benar" },
    { "kode": "2", "teks": "Benda berhenti pada t = 6 s.", "jawaban": "Salah" },
    { "kode": "3", "teks": "Jarak total yang ditempuh adalah 40 meter.", "jawaban": "Benar" }
  ],
  "stimulus": { "tipe": "gambar", "konten_html": "<img src='...' />", "sumber_referensi": "Buku Fisika SMA Kelas XI" },
  "status_telaah": "REVIEWED_KABKOTA"
}
```

---

## 4. Alur Status (*State Machine*) Aplikasi Authoring & Penjaminan Mutu

Mengacu pada **Bab V Kepmendikdasmen No. 56 Tahun 2026**, aplikasi penyusunan soal sebaiknya menerapkan alur persetujuan berjenjang:

```text
[DRAFT] ──(Ajukan)──► [SUBMITTED_KABKOTA] ──(Telaah)──► [REVIEWED_KABKOTA]
   ▲                          │                                 │
   │                    (Perlu Revisi)                     (Lolos Telaah)
   └──────────────────────────┴─────────────────────────────────▼
                                                       [VALIDATED_PROVINSI]
                                                                │
                                                          (Pemaketan)
                                                                ▼
                                                          [PACKAGED_CBT]
```

- **Role Pengguna yang Disarankan:**
  1. `PENULIS` (Guru penyusun soal): membuat draf indikator, stimulus, soal, kunci, dan referensi.
  2. `PENELAAH` (Tim telaah kab/kota): mengisi checklist materi, konstruksi, bahasa, dan etika; dapat mengembalikan soal ke `REVISION`.
  3. `PJ_MATERI` (Penanggung Jawab Materi provinsi — guru senior/dosen): melakukan *proofreading* akhir dan validasi (`VALIDATED_PROVINSI`).
  4. `ADMIN_PAKET`: menyusun paket paralel dan mengekspor ke sistem *delivery* CBT.

---

## 5. Aturan Bisnis Resmi untuk Modul Simulasi / CBT

Jika aplikasi Anda mencakup modul simulasi ujian (*delivery test*) dan pelaporan nilai, terapkan konstanta berikut sesuai **Bab VIII & Bab X Kepmendikdasmen No. 56 Tahun 2026**:

### A. Timer & Jadwal Sesi per Jenjang

| Jenjang | Mata Uji | Durasi Resmi |
| :--- | :--- | :--- |
| **SD/MI/sederajat** | Matematika & Numerasi | 75 menit |
| **SD/MI/sederajat** | Bahasa Indonesia & Literasi Membaca | 75 menit |
| **SMP/MTs/sederajat** | Matematika & Numerasi | 75 menit |
| **SMP/MTs/sederajat** | Bahasa Indonesia & Literasi Membaca | 75 menit |
| **SMA/MA & SMK/MAK** | Bahasa Indonesia & Literasi Membaca | 60 menit |
| **SMA/MA & SMK/MAK** | Bahasa Inggris | 50 menit |
| **SMA/MA & SMK/MAK** | Matematika & Numerasi | 70 menit |
| **SMA/MA & SMK/MAK** | Mata Pelajaran Pilihan 1 & 2 | Masing-masing 50 menit |

> Tambahkan sesi **Latihan (10 menit)** sebelum tes utama jika ingin meniru alur simulasi resmi, serta batasi pilihan **Mata Pelajaran Pilihan** sebanyak tepat **2 (dua)** mata pelajaran untuk jenjang SMA/MA/SMK/MAK.

### B. Skala Nilai, Pembulatan, dan Kategori Capaian

| Jenjang | Rentang Nilai | Format Desimal | Predikat Istimewa | Kategori Capaian |
| :--- | :--- | :--- | :--- | :--- |
| **SD/MI & SMP/MTs/sederajat** | `0,00` – `100,00` | 2 angka di belakang koma | `>= 95,00` per mata uji | Baik / Memadai / Kurang |
| **SMA/MA & SMK/MAK** | `200,00` – `800,00` | 2 angka di belakang koma | `>= 725,00` per mata uji | Baik / Memadai / Kurang |

---

## 6. Validasi Otomatis (*Guardrails*) pada Form Penulis Soal

Agar aplikasi membantu guru terhindar dari pelanggaran pedoman sebelum soal dikirim ke penelaah, tambahkan aturan validasi berikut pada sisi *frontend/backend*:

1. **Wajib Referensi (`Pelanggaran Ringan` jika kosong):** Tolak penyimpanan final jika `stimulus.sumber_referensi` kosong.
2. **Validasi Struktur PG:** Pastikan jumlah opsi minimal 4 (atau sesuai jenjang) dan tepat 1 opsi memiliki `benar: true`.
3. **Validasi Struktur PGK >1 Jawaban:** Pastikan minimal 2 opsi memiliki `benar: true` dan minimal 1 opsi `benar: false`.
4. **Validasi Struktur PGK Kategori:** Pastikan minimal 3 baris pernyataan dan setiap baris memiliki jawaban yang sesuai dengan `label_kategori`.
5. **Peringatan Konten (*Content Linter*):** Tampilkan peringatan (*warning*) jika teks soal terindikasi mengandung merek dagang/slogan iklan, atau mengingatkan guru agar tidak menggunakan nama tokoh yang masih hidup dan bebas dari bias SARA.
