# Ikhtisar OLAMIP

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

## Open Language‑Aligned Machine‑Interpretable Protocol

OLAMIP adalah standar terbuka yang memungkinkan situs web berkomunikasi secara jelas dan terarah dengan sistem AI. Alih-alih memaksa model bahasa besar (LLM) menebak makna dari HTML, CSS, dan JavaScript yang penuh gangguan, OLAMIP menyediakan representasi yang bersih, terstruktur, dan dapat diinterpretasikan oleh mesin dari konten terpenting di situs Anda.

Dokumen ini memberikan pengantar tingkat tinggi mengenai tujuan, filosofi, format file, dan model pembaruan OLAMIP.

---

## 1. Mengapa OLAMIP Dibuat

Situs web modern dibangun untuk browser, bukan untuk AI. Akibatnya, LLM kesulitan menghadapi:

* HTML yang berat dengan kode tata letak
* Konten yang dirender menggunakan JavaScript
* Menu navigasi, iklan, dan teks berulang (boilerplate)
* Halaman duplikat atau tidak relevan

LLM *sudah* merayapi situs Anda, tetapi mereka sering salah menafsirkannya. OLAMIP mengatasi hal ini dengan memberikan sistem AI apa yang benar-benar mereka butuhkan:

* File JSON ringan (`/olamip.json`)
* Ringkasan bersih yang dikurasi oleh manusia
* Metadata terstruktur
* URL kanonis (Canonical URLs)
* Hierarki yang jelas dari bagian (sections), subbagian (subsections), dan entri (entries)

Dengan mengadopsi OLAMIP, Anda memegang kendali atas bagaimana AI memahami dan merepresentasikan konten Anda.

---

## 2. Filosofi Inti: Ramah Manusia + Ramah Mesin

OLAMIP dirancang sebagai jembatan komunikasi antara manusia dan AI. Setiap bagian dari protokol harus:

| Prinsip | Ramah Manusia | Ramah Mesin |
| --- | --- | --- |
| Format File | Mudah ditulis dan divalidasi | JSON yang ketat dan dapat diprediksi |
| Nama Bidang | Intuitif dan jelas | Huruf kecil, sesuai skema |
| Ringkasan | Bahasa yang jelas dan selaras dengan merek | Singkat, faktual, kaya secara semantik |
| Sistem Prioritas | Label sederhana (`"high"`, `"medium"`, `"low"`) | Dapat dipetakan ke bobot peringkat |
| Dokumentasi | Panduan berbahasa sederhana | Skema JSON, aturan validator |
| Perkakas (Tooling) | Generator, plugin CMS | Alat CLI, parser, rangkaian pengujian |

* **Untuk manusia:** OLAMIP harus mudah diadopsi tanpa keahlian teknis yang mendalam.
* **Untuk mesin:** OLAMIP harus terstruktur, dapat diprediksi, dan tidak ambigu.

---

## 3. File OLAMIP (`/olamip.json`)

File OLAMIP adalah dokumen JSON terstruktur yang dihosting di:

`https://yourdomain.com/olamip.json`

File ini berisi:

* `protocol` — harus bernilai `"OLAMIP"`
* `version` — versi protokol
* `identity` — siapa Anda
* `content` — hierarki terstruktur situs Anda
* `metadata` — bahasa, pembaruan terakhir, dan bidang global lainnya

### 3.1 Tag Penemuan (Discovery Tags)

Untuk memastikan sistem AI dapat menemukan file OLAMIP Anda secara andal, sertakan kedua tag berikut:

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

Menggunakan keduanya memberikan redundansi, kompatibilitas, dan ketahanan untuk masa depan.

---

## 4. Struktur File

### 4.1 Objek Identitas (`identity`)

Menjelaskan situs web atau organisasi:

* `name` — wajib
* `type` — wajib
* `canonical_description` — wajib
* `canonical_context` — wajib
* `temporal_scope` — opsional
* `tags` — opsional

#### 4.1.1 Objek Konteks Kanonis (`canonical_context`)

Menentukan pokok bahasan situs, tujuan editorial, tingkat otoritas, audiens target, dan pengecualian konten.

* `statement` — wajib
* `epistemic_status` — wajib
* `intended_audience` — wajib
* `exclusions` — wajib

### 4.2 Objek Konten (`content`)

Berisi:

* Sebuah `overview` (ikhtisar)
* `sections` (bagian)
* `subsections` opsional (subbagian)
* `entries` (unit konten paling granular)

Ini mendukung kedalaman sarang (nesting) yang tidak terbatas.

### 4.3 Bagian (`sections`)

Sebuah Bagian mengelompokkan konten terkait. Bidang yang wajib meliputi:

* `title`
* `summary`
* `url`
* `section_type`

Bidang opsional meliputi:

* `policy` (`"allow"` atau `"forbid"`)
* `tags`
* `priority`
* `published`
* `language`
* `subsections`
* `entries`

**Pewarisan kebijakan (Policy inheritance):**\
Jika dihilangkan, kebijakan akan diwarisi dari node induk (ancestors). Nilai default adalah `"allow"`.

### 4.4 Entri (`entries`)

Entri merepresentasikan item konten individual seperti:

* Artikel blog
* Berita
* Produk
* Halaman dokumentasi
* Makalah penelitian
* Item media

Bidang wajib:

* `title`
* `summary`
* `url`
* `content_type`

Bidang opsional:

* `policy`, `tags`, `priority`, `published`, `language`, `temporal_scope`, `metadata`

URL wajib ada karena secara unik mengidentifikasi konten dan memungkinkan sistem AI memverifikasi, menghapus duplikasi, dan mereferensikan silang halaman.

---

## 5. Metadata dan Dukungan Bahasa

Objek metadata (`metadata`) dapat mencakup:

```json
{
  "last_updated": "2026-01-21",
  "language": "id",
  "source_url": "https://www.yourwebsite.com/",
  "copyright": "© 2026 Example"
}
```

### Dukungan Multibahasa

Bahasa dapat ditentukan di:

* Tingkat file
* Tingkat bagian
* Tingkat entri

Gunakan kode bahasa BCP‑47 (misalnya, `en`, `id`, `es`, `pt-BR`, `zh-CN`).

Ini membantu sistem AI:

* Memilih tokenizer yang tepat
* Menghindari pencampuran bahasa
* Meningkatkan akurasi pengambilan informasi (retrieval)
* Mengurangi halusinasi

---

## 6. Tag dan Prioritas

### 6.1 Tag (`tags`)

Tag memberikan petunjuk semantik yang ringan. Tag harus:

* Huruf kecil (lowercase)
* Satu kata
* Karakter ASCII
* Menggunakan tanda hubung untuk konsep multi-kata
* Konsisten di semua entri

Contoh:

| Konsep | Tag yang Valid |
| --- | --- |
| Los Angeles | `los-angeles` |
| Machine Learning | `machine-learning` |
| Data Science | `data-science` |

Tag membantu sistem AI mengelompokkan, memperjelas ambiguitas, dan mengambil konten dengan lebih akurat.

### 6.2 Prioritas (`priority`)

Nilai:

* `high` — konten unggulan (flagship)
* `medium` — default
* `low` — konten khusus (niche) atau usang

Gunakan `high` secara hemat (5–10% dari total entri).

---

## 7. Pembaruan Delta (`olamip-delta.json`)

Situs web terus berkembang. OLAMIP mendukung pembaruan inkremental melalui file pendamping opsional:

`/olamip-delta.json`

File ini hanya berisi:

* Entri yang ditambahkan
* Entri yang diperbarui
* URL yang dihapus

### 7.1 Mengapa Pembaruan Delta Penting

* Sistem AI tetap mutakhir tanpa memproses ulang seluruh file.
* Katalog besar tetap mudah dikelola.
* Pembaruan menyebar dengan cepat.
* Tidak ada perubahan yang terlewat.

### 7.2 Jendela Delta Bergulir (Direkomendasikan)

Simpan semua delta dari 7–30 hari terakhir dalam satu file.\
Sistem AI menerapkannya secara kronologis agar tetap tersinkronisasi.

### 7.3 File Delta Berversi (Alternatif)

Publikasikan file terpisah:

`/olamip-delta-2026-03-01.json`\
`/olamip-delta-2026-03-02.json`\
...

Ideal untuk situs bervolume tinggi (berita, e-commerce, dokumentasi).

### 7.4 Penemuan

Hanya file OLAMIP utama yang memerlukan tag `<link>` dan `<meta>`.\
Sistem AI secara otomatis mencari file delta di direktori yang sama.

---

## 8. OLAMIP vs Sitemap Tradisional

* Sitemap XML: "Ini adalah halaman-halaman saya."
* OLAMIP: "Ini adalah makna dari situs saya."

Sitemap mencantumkan daftar URL.\
OLAMIP menyediakan:

* Ringkasan
* Jenis konten
* Hierarki bagian
* Tag
* Metadata
* Prioritas
* Kebijakan ingesti (Ingestion policies)

Bersama dengan schema.org, OLAMIP memberikan pemahaman yang lengkap dan dikurasi manusia kepada sistem AI tentang situs Anda.

---

## 9. Pertanyaan yang Sering Diajukan (Ringkasan)

### Apakah OLAMIP mengekspos informasi pribadi?

Tidak. Protokol ini hanya merangkum konten yang tersedia untuk umum.

### Bisakah pesaing menggunakan file OLAMIP saya?

Tidak lebih dari apa yang sudah mereka gunakan dari halaman publik Anda.

### Seberapa besar ukuran file OLAMIP?

Ukuran 1–10 MB adalah hal yang umum.\
Bahkan 3.000+ entri pun normal dan aman.

### Seberapa sering saya harus memperbaruinya?

Setiap kali konten berubah — perlakukan seperti sitemap untuk AI.

### Apakah saya perlu memperbarui file utama jika menggunakan delta?

Ya. `olamip.json` selalu menjadi snapshot otoritatif utama.

### Apakah LLM benar-benar akan membaca ini?

Ya — itulah tujuan dari protokol ini.\
Anda dapat mengujinya dengan:

```bash
curl -A "GPTBot" https://yourdomain.com/olamip.json
curl -A "ClaudeBot" https://yourdomain.com/olamip.json
curl -A "PerplexityBot" https://yourdomain.com/olamip.json
```

---

## 10. Ringkasan

OLAMIP mengubah situs web Anda menjadi peta pengetahuan yang dapat diinterpretasikan oleh mesin:

* `olamip.json` — snapshot lengkap dan terstruktur Anda
* `olamip-delta.json` — log perubahan inkremental Anda
* Bagian, subbagian, entri — hierarki yang jelas
* Ringkasan, tag, prioritas — makna yang dikurasi manusia
* Tag penemuan — ingesti yang andal
* Dukungan multibahasa — kesiapan global

Dengan mengadopsi OLAMIP, Anda memastikan bahwa sistem AI memahami konten Anda sesuai dengan yang Anda inginkan — secara akurat, konsisten, dan dalam skala besar.