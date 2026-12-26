# Integrasi Arsitektural Protokol MCP dan OLAMIP untuk Pengiriman Konten Web yang Siap AI

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

## 1. Pendahuluan

Sistem AI modern mendapatkan manfaat dari pengiriman konten yang terstruktur dan dapat dibaca mesin, alih-alih hanya mengandalkan perayapan buta (blind crawling), pengikisan heuristik (heuristic scraping), atau interpretasi HTML ad hoc. Dalam arsitektur ini, **OLAMIP** dan **MCP** bekerja sama untuk menyediakan alur konten (pipeline) yang lebih deterministik.

* **OLAMIP / OLAMIP-DELTA:** Representasi semantik dan hierarkis dari konten situs web beserta pembaruan inkremental.
* **MCP (Model Context Protocol):** Protokol terstandarisasi untuk mengekspos alat (tools), sumber daya (resources), dan instruksi (prompts) kepada klien AI melalui antarmuka terstruktur.

Bersama-sama, keduanya mendukung pipeline dengan sinyal tinggi:

`Website → OLAMIP → OLAMIP-DELTA → MCP tools/resources → AI agents / RAG pipelines`

Panduan ini menjelaskan cara mengimplementasikan arsitektur tersebut dengan cara yang selaras dengan semantik OLAMIP dan peran MCP saat ini sebagai protokol integrasi.

---

## 2. OLAMIP: Lapisan Snapshot Semantik

OLAMIP (`olamip.json`) adalah representasi otoritatif yang dapat diinterpretasikan mesin dari struktur konten dan metadata situs web. Ini dirancang untuk menyediakan lapisan semantik stabil yang dapat digunakan sistem AI untuk penyerapan (ingestion), navigasi, dan landasan (grounding).

### 2.1 Penemuan file (Discovery)

Penerbit harus mengekspos OLAMIP menggunakan sinyal penemuan ganda:

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

Sinyal-sinyal ini memudahkan perayap (crawler), validator, dan sistem AI untuk menemukan file secara konsisten.

### 2.2 Struktur file inti

File OLAMIP adalah dokumen JSON UTF-8 yang valid dengan:

* `protocol`: Harus bernilai `"OLAMIP"`.
* `version`: Versi protokol, seperti `"1.0.0"`.
* `identity`: Identitas situs atau organisasi.
* `content`: Ringkasan, bagian (sections), subbagian (subsections), dan entri (entries).
* `metadata`: Metadata tingkat file seperti bahasa dan tanggal pembaruan.

### 2.3 Objek identitas (`identity`)

Objek `identity` mendefinisikan situs web atau organisasi yang diwakili oleh file OLAMIP.

* `name`: Wajib.
* `type`: Wajib.
* `canonical_description`: Wajib.
* `canonical_context`: Wajib.
* `temporal_scope`: Opsional.
* `tags`: Opsional.

#### 2.3.1 Objek konteks kanonikal (`canonical_context`)

Objek `canonical_context` mendefinisikan pokok bahasan situs, tujuan editorial, tingkat otoritas, audiens target, dan pengecualian konten untuk membantu model bahasa besar (LLM) menginterpretasikan cakupan keseluruhan dan tingkat kepercayaannya.

Objek `canonical_context` berisi:

* `statement`: Wajib.
* `epistemic_status`: Wajib.
* `intended_audience`: Wajib.
* `exclusions`: Wajib.

### 2.4 Objek konten (`content`)

Objek `content` berisi:

* `overview`
* `sections`
* `subsections` bersarang (nested)
* `entries` daun (leaf entries)

Ini mendukung hierarki multi-tingkat.

### 2.5 Objek bagian (`Section`)

Sebuah bagian mewakili pengelompokan konten utama seperti kategori blog, kategori dokumentasi, koleksi produk, atau grup proyek.

**Bidang wajib:**

* `title`
* `summary`
* `url`
* `section_type`
* `entries`

**Bidang opsional:**

* `policy`
* `tags`
* `priority`
* `published`
* `subsections`
* `language`

**Nilai `section_type` yang diizinkan meliputi:**

* `blog_category`
* `news_section`
* `product_collection`
* `doc_category`
* `research_category`
* `project_group`
* `content_section`

### 2.6 Objek entri (`Entry`)

Entri adalah unit konten terkecil dalam OLAMIP.

**Bidang wajib:**

* `title`
* `summary`
* `url`
* `content_type`

**Bidang opsional:**

* `policy`
* `tags`
* `temporal_scope`
* `priority`
* `published`
* `language`
* `metadata`

**Nilai `content_type` yang diizinkan meliputi:**

* `page`
* `landing_page`
* `legal_page`
* `blog_article`
* `news_article`
* `product`
* `service`
* `doc_page`
* `research_paper`
* `dataset`
* `project`
* `media_item`
* `resource`

### 2.7 Aturan URL

Bidang `url` adalah pengidentifikasi kanonikal untuk setiap bagian atau entri.

* Harus absolut.
* Harus stabil.
* Harus digunakan untuk deduplikasi dan pengambilan (retrieval).
* Harus merujuk ke lokasi konten di dunia nyata.

### 2.8 Pewarisan kebijakan (`policy`)

Bidang `policy` mengontrol apakah sistem AI boleh menyerap (ingest) suatu bagian, subbagian, atau entri.

* **Nilai yang valid:** `allow`, `forbid`
* **Perilaku default:** jika tidak ada kebijakan yang ditetapkan di mana pun dalam rantai leluhur (ancestor chain), kebijakan efektifnya adalah `allow`.
* Kebijakan diwariskan ke bawah melalui hierarki.
* `forbid` adalah larangan ketat terhadap penyerapan.
* `allow` mengizinkan penyerapan node yang diwakili.

### 2.9 Array dan bidang multi-nilai

Setiap bidang yang berisi beberapa nilai harus direpresentasikan sebagai array JSON.

**Contohnya meliputi:**

* `tags`
* daftar kustom di dalam `metadata`

**Aturan array:**

* Gunakan tanda kurung siku (`[]`).
* Gunakan nilai yang dipisahkan koma.
* Setiap elemen harus berupa string mandiri.
* Pertahankan urutan ketika urutan memiliki makna semantik.

### 2.10 Objek metadata (`metadata`)

Objek `metadata` tingkat file dapat menyimpan atribut seperti:

* `last_updated`
* `language`
* `source_url`
* `copyright`

**Contoh:**

```json
{
  "metadata": {
    "last_updated": "2026-01-21",
    "language": "en",
    "source_url": "https://www.yourwebsite.com/",
    "copyright": "© year Copyright Holder"
  }
}
```

### 2.11 Dukungan multibahasa

Bahasa dapat didefinisikan di tingkat file, bagian, atau entri.

Gunakan kode **BCP-47** seperti:

* `en`
* `es`
* `fr`
* `de`
* `pt-BR`
* `zh-CN`
* `ar`

**Pedoman:**

* Cocokkan tag dengan bahasa entri kecuali konsep tersebut terstandarisasi secara global.
* Hindari mencampur bahasa dalam satu tag.
* Gunakan metadata bahasa untuk meningkatkan pengambilan, terjemahan, dan penalaran lintas bahasa.

### 2.12 Tag (`tags`)

Tag memberikan sinyal semantik ringkas yang membantu sistem AI mengelompokkan konten terkait, memperjelas topik serupa, dan meningkatkan akurasi pengambilan.

**Aturan:**

* Huruf kecil (Lowercase).
* Format token tunggal (Single-token).
* Hanya karakter ASCII.
* Tanda hubung (`-`) diizinkan untuk konsep multi-kata.
* Tanpa spasi.
* Tanpa tanda baca kecuali tanda hubung.
* Tanpa `camelCase`.
* Tanpa `snake_case`.

**Praktik terbaik:**

* Gunakan 3–7 tag per entri sebagai rentang tipikal.
* Pilih konsep yang stabil dan spesifik domain.
* Hindari menduplikasi informasi hierarki.
* Hindari pemberian tag yang berlebihan.
* Perlakukan tag sebagai metadata, bukan kata kunci pemasaran.

**Anti-pola:**

* Spasi.
* Garis bawah (`_`).
* CamelCase.
* Penggabungan kata tanpa pemisah (Concatenation).
* Tag yang berlebihan.
* Tag yang menduplikasi judul.
* Tag yang saling menduplikasi satu sama lain.

### 2.13 Prioritas (`priority`)

Bidang `priority` adalah sinyal kepentingan kategoris.

**Nilai yang diizinkan:**

* `high`
* `medium`
* `low`

**Panduan:**

* `high` untuk konten unggulan atau yang sangat penting (mission-critical).
* `medium` sebagai nilai default untuk sebagian besar konten.
* `low` untuk konten khusus (niche), kedaluwarsa, atau lawas (legacy).
* Jaga agar penggunaan `high` tetap jarang sehingga sinyal tetap bermakna.

### 2.14 Aturan validasi

File OLAMIP harus berupa JSON yang valid dan mengikuti aturan struktural yang ketat.

* Bidang wajib harus ada.
* URL harus kanonikal dan absolut.
* Ringkasan harus singkat, idealnya di bawah 500 karakter.
* Subbagian harus mengikuti skema `Section`.
* Bidang yang tidak dikenal dapat diabaikan oleh parser untuk kompatibilitas ke depan, sementara penerbit harus memvalidasi terhadap skema terbaru.

### 2.15 Penyelarasan semantik

OLAMIP melengkapi `schema.org` dan JSON-LD.

* `schema.org` menjelaskan *apa* halaman tersebut.
* OLAMIP menjelaskan *mengapa* halaman itu penting dan *bagaimana* LLM harus menginterpretasikannya.
* Menggunakan keduanya menyediakan lapisan data terstruktur yang lebih kuat untuk sistem AI.

---

## 3. OLAMIP-DELTA: Lapisan Pembaruan Inkremental

OLAMIP-DELTA (`olamip-delta.json`) adalah file pendamping opsional yang hanya berisi perubahan sejak penyegaran terakhir. Ini memungkinkan sistem AI memperbarui indeks mereka tanpa memproses ulang seluruh snapshot OLAMIP.

### 3.1 Tujuan delta

File delta membantu sistem AI tetap tersinkronisasi dengan perubahan situs web langsung seperti:

* Halaman baru.
* Halaman yang direvisi.
* Halaman yang dipensiunkan/dihapus.
* Bagian atau subbagian baru.
* Perubahan hierarki struktural.

### 3.2 Operasi delta

**Operasi yang didukung:**

* `added`
* `updated`
* `removed`

**Aturan:**

* Item `added` adalah objek OLAMIP lengkap untuk tipe yang terpengaruh.
* Item `updated` dapat bersifat parsial atau lengkap.
* Item `removed` hanya berisi `url`.
* `url` harus kanonikal dan absolut.
* Tidak ada URL yang boleh muncul lebih dari sekali dalam objek delta yang sama.

### 3.3 Struktur delta

Objek delta yang seragam harus menyertakan ketiga array, meskipun kosong:

```json
{
  "date": "2026-03-02",
  "added": [],
  "updated": [],
  "removed": []
}
```

### 3.4 Aturan tingkat file

Untuk file OLAMIP-DELTA:

* `protocol` harus bernilai `"OLAMIP-DELTA"`.
* `version` harus mengikuti skema versi yang didokumentasikan.
* `window_days`, jika ada, harus berupa bilangan bulat positif.
* `deltas` tidak boleh kosong.
* Setiap objek delta harus menyertakan tanggal ISO 8601.
* Objek delta harus diurutkan dalam urutan tanggal menaik.

### 3.5 Jendela bergulir (Rolling window)

Jendela bergulir menyimpan perubahan terbaru untuk periode tertentu, umumnya 7–30 hari.

**Mengapa ini membantu:**

* Mengurangi risiko pembaruan yang terlewat.
* Membuat penyerapan yang tertunda menjadi lebih aman.
* Mencegah file delta tumbuh tanpa batas.

**Panduan tipikal:**

* Pembaruan harian: 7 hari.
* Pembaruan mingguan: 14–30 hari.
* Pembaruan bulanan: 30–60 hari.
* Situs bervolume tinggi: setidaknya 30 hari.

### 3.6 File delta berversi

Delta berversi menyimpan satu hari per file alih-alih jendela bergulir.

**Contoh:**

* `olamip-delta-2026-03-01.json`
* `olamip-delta-2026-03-02.json`
* `olamip-delta-2026-03-03.json`

Ini dapat bekerja dengan baik untuk:

* Situs berita.
* Katalog besar.
* Dokumentasi yang sering diperbarui.

### 3.7 Penemuan (Discovery)

Dalam model OLAMIP, `olamip.json` ditemukan terlebih dahulu melalui tag penemuan standar, dan `olamip-delta.json` dapat ditemukan di direktori yang sama atau melalui konvensi penamaan yang disepakati.

Pendekatan implementasi yang aman adalah:

1. Temukan `olamip.json` terlebih dahulu.
2. Periksa direktori yang sama untuk file delta.
3. Terapkan delta bergulir atau berversi sesuai dengan strategi pengemasan yang dipilih situs.

### 3.8 Hubungan dengan snapshot dasar

* `olamip.json` adalah snapshot lengkap yang otoritatif.
* `olamip-delta.json` adalah log perubahan inkremental.
* Delta bukan pengganti snapshot lengkap.

### 3.9 Delta bagian dan subbagian

Protokol delta berlaku untuk bagian dan subbagian serta entri.

**Contoh:**

* `added` untuk bagian atau subbagian baru.
* `updated` untuk bagian atau subbagian yang diganti namanya atau direvisi.
* `removed` untuk bagian atau subbagian yang dipensiunkan.

**Untuk penambahan tingkat bagian:**

* Sertakan objek bagian lengkap.
* Gunakan URL absolut kanonikal.
* Gunakan `section_type` yang benar.

**Untuk pembaruan:**

* Sertakan `url`.
* Sertakan hanya bidang yang berubah, atau objek lengkap.

**Untuk penghapusan:**

* Sertakan hanya `url`.

### 3.10 Praktik terbaik

* Hubungkan pembuatan delta dengan acara CMS atau penerapan (deployment).
* Perbarui delta setiap kali konten berubah.
* Jaga agar stempel waktu (timestamp) tetap akurat.
* Pertahankan `olamip.json` lengkap yang terkini.
* Gunakan URL kanonikal yang stabil.

---

## 4. MCP: Lapisan Integrasi Agen

MCP adalah protokol terstandarisasi untuk mengekspos alat, sumber daya, dan instruksi (prompts) kepada klien AI. Protokol ini lebih luas dari sekadar pengambilan data, tetapi tetap harus dideskripsikan sebagai protokol integrasi alih-alih runtime agen serba guna.

MCP umumnya mendukung:

* Penemuan kapabilitas (Capability discovery).
* Skema alat terstruktur.
* Output terstruktur.
* Interaksi permintaan/respons tingkat transportasi.
* Streaming atau pembaruan progres yang didukung transportasi jika berlaku.
* Sumber daya dan instruksi bersama dengan alat.

Sumber MCP terbaru juga menunjukkan arah yang lebih stateless dalam revisi `2026-07-28`, dengan sesi dan inisialisasi dihapus dari inti protokol.

---

## 5. Arsitektur Alat MCP untuk OLAMIP

### 5.1 Kumpulan alat yang direkomendasikan

| Alat | Tujuan |
| :--- | :--- |
| `get_olamip_snapshot` | Mengambil snapshot lengkap atau snapshot parsial yang didukung. |
| `get_partial_snapshot` | Mengambil bagian, entri, atau metadata tertentu. |
| `get_olamip_delta` | Mengambil file delta terbaru. |
| `get_delta_since` | Mengambil pembaruan sejak stempel waktu tertentu. |
| `list_sections` | Menghitung/menampilkan hierarki OLAMIP. |
| `get_entry` | Mengambil entri berdasarkan URL kanonikal. |
| `resolve_url` | Mengambil HTML atau dokumen kanonikal untuk landasan (grounding). |
| `get_metadata_only` | Mengembalikan metadata penyerapan yang ringan. |
| `subscribe_deltas` | Alur kerja pembaruan kustom opsional yang diimplementasikan oleh server. |

### 5.2 Persyaratan skema alat

Setiap alat harus mendefinisikan:

* Skema input (Input schema).
* Skema output (Output schema).
* Skema kesalahan (Error schema).
* Versi skema (Schema version).
* Dukungan streaming, jika berlaku.

### 5.3 Penemuan kapabilitas

Deskripsikan penanganan kapabilitas MCP sebagai penemuan dan pemilihan fitur.

Klien dapat menanyakan apakah server mendukung:

* Streaming atau pemberitahuan progres.
* Pengambilan snapshot parsial.
* Pengambilan delta berdasarkan stempel waktu.
* Versi skema tertentu.

Server hanya boleh mengekspos kapabilitas yang benar-benar didukungnya.

---

## 6. Mengimplementasikan Server MCP untuk OLAMIP

### 6.1 Siklus hidup implementasi

1. Tentukan alat.
2. Implementasikan handler.
3. Deklarasikan skema dan kapabilitas yang didukung.
4. Daftarkan alat dengan server.
5. Terapkan (deploy) server MCP.
6. Biarkan klien terhubung.
7. Biarkan klien menemukan kapabilitas.
8. Ekspos alat untuk digunakan.

### 6.2 Tanggung jawab handler

Setiap handler harus:

* Memvalidasi input.
* Mengembalikan output yang divalidasi skema.
* Memberikan kesalahan terstruktur.
* Menghormati tanda kapabilitas yang didukung.
* Mendukung pengambilan parsial saat diminta.
* Mendukung streaming hanya jika transportasi dan implementasi server mengizinkannya.

### 6.3 Opsi penerapan (Deployment)

Target penerapan yang memungkinkan:

* Cloud VM.
* Microservice dalam kontainer.
* Backend CMS.
* Layanan jaringan perusahaan.
* Integrasi sisi tepi (Edge-side integration).

Selama klien dapat menjangkau server dan transportasi yang dipilih didukung, alat dapat ditemukan dan digunakan.

---

## 7. Cara Sistem AI Menggunakan MCP + OLAMIP

### 7.1 Sinkronisasi awal

1. Klien menemukan kapabilitas yang didukung.
2. Mengambil snapshot OLAMIP lengkap atau parsial.
3. Membangun indeks semantik lokal.
4. Menyimpan snapshot di cache untuk digunakan nanti.

### 7.2 Sinkronisasi inkremental

1. Klien mengambil delta sejak stempel waktu terakhir yang diketahui, jika didukung.
2. Atau melakukan polling untuk file delta terbaru.
3. Menerapkan pembaruan dalam urutan kronologis.

### 7.3 Pengambilan konten

1. Klien mengambil HTML lengkap atau konten kanonikal melalui `resolve_url` saat landasan (grounding) yang lebih dalam diperlukan.
2. Klien dapat meminta hanya konten parsial jika server mengekspos opsi tersebut.
3. Kemudian menyematkan (embed), merangkum, atau mengindeks konten tersebut.

### 7.4 Integrasi RAG

* Ringkasan OLAMIP memberi umpan ke pipeline penyematan dan pengambilan.
* URL kanonikal menyediakan landasan (grounding).
* Tag dan prioritas membantu pemeringkatan (ranking).
* Kebijakan memandu apa yang boleh atau tidak boleh diserap.

### 7.5 Pembaruan berkelanjutan

* File delta membantu menjaga sistem tetap tersinkronisasi.
* Pemrosesan ulang sering kali dapat dikurangi.
* Caching dan pemeriksaan kesegaran dapat menurunkan penggunaan bandwidth dan komputasi.

---

## 8. Praktik terbaik untuk webmaster

### 8.1 Kualitas OLAMIP

* Pertahankan JSON yang bersih dan tervalidasi.
* Jaga agar ringkasan tetap ringkas.
* Gunakan URL kanonikal secara konsisten.
* Normalisasikan tag.
* Gunakan kode bahasa BCP-47.

### 8.2 Manajemen delta

* Otomatiskan pembuatan delta.
* Dukung pengambilan delta berdasarkan stempel waktu jika diperlukan.
* Gunakan jendela bergulir jika kesederhanaan operasional penting.
* Jaga agar aturan penghapusan tetap deterministik.

### 8.3 Praktik terbaik server MCP

* Gunakan nama alat yang deskriptif.
* Deklarasikan versi skema secara eksplisit.
* Kembalikan kesalahan terstruktur.
* Dukung streaming hanya jika berguna dan didukung.
* Tawarkan titik akhir (endpoint) snapshot parsial saat melibatkan kumpulan konten besar.
* Rancang untuk caching klien dan validasi kesegaran.

### 8.4 Performa

* Gunakan ETag atau stempel waktu jika sesuai.
* Kompres respons besar.
* Alirkan (stream) transfer besar jika transportasi dan server mendukungnya.
* Pilih pembaruan inkremental dibandingkan transfer penuh berulang kali jika memungkinkan.

---

## 9. Manfaat arsitektural

* **Tanpa perayapan buta:** Agen yang patuh dapat menggunakan antarmuka terstruktur alih-alih penemuan heuristik.
* **Tanpa pengikisan heuristik:** Ringkasan OLAMIP memberikan makna secara langsung.
* **Lebih sedikit ambiguitas:** URL kanonikal dan kebijakan mengurangi kesalahan interpretasi.
* **Risiko halusinasi lebih rendah:** Entri harus ada di sumber terstruktur sebelum diperlakukan sebagai otoritatif.
* **Landasan mendalam opsional:** HTML lengkap masih dapat diambil saat diperlukan.
* **Penyerapan deterministik:** Sistem AI menerima data yang dapat diprediksi dan tervalidasi.

---

## 10. Kesimpulan

MCP dan OLAMIP dapat membentuk fondasi arsitektur web yang siap AI:

* **OLAMIP** menyediakan struktur semantik.
* **OLAMIP-DELTA** menyediakan pembaruan inkremental.
* **MCP** menyediakan antarmuka terstandarisasi untuk alat, sumber daya, penemuan, dan akses terstruktur.

Bersama-sama, keduanya dapat membantu sistem AI memahami, mengindeks, dan mengambil konten dengan keandalan lebih tinggi dan lebih sedikit ambiguitas dibandingkan perayapan buta saja. Keduanya tidak menghilangkan kebutuhan akan validasi, logika penyegaran, atau pengambilan cadangan, tetapi menyediakan model penyerapan yang jauh lebih terkendali.