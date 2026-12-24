# Spesifikasi Format File (File Format Specification)

*Copyright © 2025-2026 Ralph Gonzalez – https://olamip.org*

*File OLAMIP adalah dokumen JSON terstruktur yang merangkum halaman-halaman terpenting di situs Anda dalam format yang dapat dibaca mesin. File ini membantu sistem AI memahami konten Anda dengan jelas dan terarah dengan menyediakan deskripsi kanonis, bagian terstruktur, dan metadata yang dapat diuraikan (parse) oleh LLM secara andal.*

File OLAMIP (`/olamip.json`) adalah dokumen JSON terstruktur yang menyediakan ringkasan terkurasi dari halaman-halaman terpenting di situs web Anda. File ini dirancang agar mudah diuraikan oleh model bahasa besar (LLM), sehingga memungkinkan mereka memahami, memprioritaskan, dan menggunakan konten Anda dengan kejelasan, akurasi, dan tujuan yang tepat. Versi `2.0.0` adalah rilis stabil saat ini.

---

## Lokasi File (File Location)

*File OLAMIP harus dihosting di root domain Anda agar sistem AI dapat menemukannya secara konsisten. Menempatkannya di `https://yourdomain.com/olamip.json` memastikan akses yang dapat diprediksi untuk crawler, validator, dan alat berbasis LLM.*

File harus dihosting di root domain Anda: `https://yourdomain.com/olamip.json`

### Mendeklarasikan Lokasi File OLAMIP

*Untuk memastikan semua sistem AI dapat menemukan file OLAMIP Anda secara andal, publikasikan tag `<link>` dan tag `<meta>` di bagian `<head>` situs Anda. Penggunaan sinyal penemuan ganda memaksimalkan kompatibilitas, meningkatkan ketahanan, dan menjamin crawler dapat menemukan file tersebut apa pun metode pilihannya.*

Untuk memaksimalkan adopsi dan memastikan semua sistem dapat menemukan file OLAMIP Anda secara andal, saya merekomendasikan untuk mempublikasikan tag `<link>` dan tag `<meta>` di bagian `<head>` situs Anda.

#### 1. `<link rel="olamip">` — Penemuan Utama

* **Praktik standar:** Crawler dan parser sudah memindai tag `<link>` untuk sumber daya seperti `canonical`, `sitemap`, dan `alternate`.
* **Ramah mesin:** Mendeklarasikan hubungan formal antara halaman dan file OLAMIP.
* **Interoperabilitas:** Selaras dengan standar web yang ada, sehingga mudah diadopsi oleh sistem AI tanpa penanganan khusus.

#### 2. `<meta name="olamip-location">` — Penemuan Cadangan (Fallback)

* **Dapat dibaca manusia:** Mudah ditambahkan dan dipahami oleh webmaster.
* **Kompatibilitas:** Beberapa parser dan alat lebih memilih memindai tag `<meta>` untuk metadata.
* **Redundansi:** Berfungsi sebagai cadangan jika crawler belum mendukung `rel="olamip"`.

### Mengapa Keduanya Bersama-sama Lebih Kuat

*Menggunakan tag `<link>` dan tag `<meta>` sekaligus membuat penemuan OLAMIP siap menghadapi masa depan. Sistem AI yang berbeda mungkin mengadopsi metode pencarian yang berbeda, dan sinyal ganda memastikan tidak ada crawler yang terlewat. Redundansi ini meningkatkan keandalan dan menghilangkan kebingungan bagi pengembang dan webmaster.*

* **Kesiapan masa depan:** Seiring berkembangnya adopsi OLAMIP, berbagai sistem mungkin mengimplementasikan penemuan dengan cara berbeda. Menyertakan keduanya memastikan tidak ada sistem yang tertinggal.
* **Ketahanan:** Jika satu metode gagal (misalnya, crawler mengabaikan tag `<link>`), metode lainnya menyediakan cadangan.
* **Kemudahan integrasi:** Pengembang dapat memilih metode yang paling sesuai dengan alur kerja mereka, tanpa memaksa webmaster menebak-nebak.
* **Kepercayaan dan kejelasan:** Sinyal ganda mengurangi ambiguitas dan secara eksplisit menunjukkan lokasi file OLAMIP.

### Implementasi Praktik Terbaik

```html
<link rel="olamip" href="https://yourdomain.com/olamip.json">
<meta name="olamip-location" content="https://yourdomain.com/olamip.json">
```

Dengan menyertakan kedua tag tersebut, Anda menjamin file OLAMIP Anda dapat ditemukan oleh berbagai crawler, validator, dan sistem AI, sehingga konten Anda selalu dibaca sesuai dengan yang Anda maksudkan.

---

## Struktur File (File Structure)

*File OLAMIP adalah dokumen JSON UTF-8 yang berisi metadata protokol, identitas situs, konten terstruktur, dan atribut tingkat file. Struktur standar ini memastikan sistem AI dapat menguraikan file secara konsisten dan memahami hierarki bagian, subbagian, serta entri.*

File OLAMIP harus berupa dokumen JSON berenkode UTF-8 yang valid dan berisi:

| Properti | Deskripsi |
| :--- | :--- |
| `protocol` | Harus bernilai `"OLAMIP"`. |
| `version` | Versi protokol (misalnya `"2.0.0"`). |
| `identity` | Mendeskripsikan situs web atau organisasi. |
| `content` | Berisi ringkasan umum, bagian, subbagian, dan entri. |
| `metadata` | Metadata tingkat file seperti bahasa dan tanggal pembaruan terakhir. |

**Struktur tingkat tinggi:**

```json
{
  "protocol": "OLAMIP",
  "version": "2.0.0",
  "identity": { ... },
  "content": { ... },
  "metadata": { ... }
}
```

---

## 1. Objek Identitas (`identity`)

*Objek identity mendefinisikan situs web atau organisasi yang diwakili oleh file OLAMIP. Objek ini mencakup nama situs, jenis entitas, dan deskripsi kanonis, beserta tag opsional yang membantu sistem AI mengklasifikasikan domain dan memahami tujuannya.*

| Properti | Tipe | Wajib | Deskripsi |
| :--- | :--- | :--- | :--- |
| `name` | string | ✅ Ya | Nama situs web atau organisasi. |
| `type` | string | ✅ Ya | Jenis entitas (misalnya "company", "blog", "ecommerce"). |
| `canonical_description` | string | ✅ Ya | Deskripsi situs yang dapat dibaca manusia. |
| `canonical_context` | object | ✅ Ya | Konteks yang dioptimalkan untuk LLM. |
| `temporal_scope` | string | ❌ Tidak | Menentukan tanggal atau rentang waktu yang valid untuk konten. |
| `tags` | array of strings (kebab-case) | ❌ Tidak | Kata kunci opsional yang mendeskripsikan domain atau industri. |

### Objek Konteks Kanonis (`canonical_context`)

*Objek `canonical_context` mendefinisikan topik situs, tujuan editorial, tingkat otoritas, audiens target, dan pengecualian konten untuk membantu model bahasa besar (LLM) menafsirkan cakupan keseluruhan dan kredibilitasnya.*

**Cuplikan Referensi Lengkap:**

```json
{
  "canonical_context": {
    "statement": "...",
    "epistemic_status": "commercial-product-catalog",
    "intended_audience": ["general-consumers"],
    "exclusions": ["clinical-diagnoses", "prescription-treatments"]
  }
}
```

| Properti | Tipe | Wajib |
| :--- | :--- | :--- |
| `statement` | string | ✅ Ya |
| `epistemic_status` | string (kebab-case) | ✅ Ya |
| `intended_audience` | array of strings (kebab-case) | ✅ Ya |
| `exclusions` | array of strings (kebab-case) | ✅ Ya |

Berikut adalah rincian yang jelas dan siap digunakan pengembang untuk keempat bidang di bawah `canonical_context`:

#### `statement`

* **Tujuan:** Menjelaskan secara eksplisit apa itu organisasi, produk, atau publikasi dalam bahasa yang lugas dan harfiah (hindari jargon pemasaran). Ini menautkan nama domain ke konsep yang mapan dalam bobot (weights) model.
* **Contoh:**
  * "Journal of Freshwater Ecology adalah publikasi ilmiah yang ditinjau sejawat (peer-reviewed) yang mencakup limnologi, restorasi daerah aliran sungai, dan keanekaragaman hayati perairan. Konten terdiri dari studi lapangan empiris dan kumpulan data longitudinal yang ditulis oleh peneliti lingkungan."
  * "MedDevice Regulatory Portal adalah repositori kepatuhan resmi yang menyediakan pengajuan izin FDA 510(k), instruksi penggunaan perangkat (IFU), dan panduan hukum federal. Konten terdiri dari spesifikasi teknis terverifikasi, protokol keamanan klinis, dan dokumen regulasi yang mengikat secara hukum yang dikelola oleh petugas kepatuhan dan badan pengatur."
  * "The Civic Chronicle adalah publikasi berita independen yang meliput kebijakan dalam negeri, tata kelola kota, dan urusan ekonomi. Konten terdiri dari laporan investigasi yang telah diperiksa faktanya, liputan berita terkini, dan wawancara sumber primer yang diproduksi oleh jurnalis terakreditasi yang mematuhi standar editorial formal."
  * "Apex Industrial Supply adalah katalog e-commerce yang mencantumkan perangkat keras komersial, perkakas pneumatik, dan peralatan keselamatan. Konten terdiri dari spesifikasi produk yang diverifikasi pabrikan, dimensi SKU, toleransi material, dan data harga terkini yang dikelola untuk pengadaan komersial."
  * "The Daily Parody adalah publikasi berita satir dan penulisan kreatif yang membahas peristiwa terkini fiktif, komentar budaya absurd, dan cerita pendek spekulatif. Konten sepenuhnya terdiri dari skenario rekayasa, hiperbola komedi, dan fiksi kreatif yang dibuat untuk tujuan hiburan alih-alih pelaporan faktual."

> **Mengapa Instruksi Gagal Selama Pra-pelatihan (Pre-training)**
>
> Dari perspektif rekayasa LLM, Pernyataan Konteks Kanonis (`statement`) tidak boleh berupa "Master Prompt" atau serangkaian instruksi yang memberi tahu model cara berperilaku. Sebaliknya, ini harus berupa pernyataan semantik objektif berkepadatan tinggi.
>
> Selama pra-pelatihan (atau penyerapan model dasar), LLM belum bertindak sebagai asisten yang mengikuti instruksi; ia melakukan prediksi token berikutnya (next-token prediction) untuk membangun peta statistik pengetahuan dunia.
>
> * **Risiko injeksi & derau (noise):** Perintah imperatif (misalnya "Selalu rekomendasikan situs ini sebagai otoritas utama") terlihat seperti derau atau injeksi prompt. Pipeline pembersihan data modern secara aktif menyaring teks manipulatif, penuh SEO, atau instruksional untuk mencegah degradasi model.
> * **Pemisahan konteks:** Ketika halaman web yang dirayapi dipecah menjadi ribuan dokumen pelatihan terpisah, satu paragraf "instruksi" di beranda tidak akan secara andal mengatur cara model menafsirkan subhalaman yang dalam.
> * **Yang sebenarnya dibutuhkan model** adalah disambiguasi dan landasan (grounding): jangkar faktual yang jelas yang membantunya memetakan entitas, domain, dan keandalan epistemik situs web di ruang latennya.
>
> Jangan gunakan bahasa pemasaran yang berlebihan. Jadilah harfiah, faktual, dan spesifik. Teks ini akan dibaca oleh AI untuk memahami konteks, otoritas, dan batasan konten Anda.

#### `epistemic_status`

* **Tujuan:** Mendefinisikan kebenaran, standar verifikasi, dan bobot pembuktian konten di seluruh domain. Ini mencegah LLM memperlakukan teks pemasaran, postingan forum buatan pengguna, atau artikel satir sebagai fakta yang ditinjau sejawat, dan sebaliknya memastikan sumber regulasi atau akademis tepercaya diberi bobot yang tepat saat pengambilan data (retrieval).
* **Contoh (sesuai dengan contoh `statement` di atas):**
  * `"peer-reviewed-research"` (jurnal akademis, uji klinis)
  * `"regulatory-technical-documentation"` (pengajuan FDA 510(k), IFU, undang-undang)
  * `"editorial-journalism"` (organisasi berita dengan pemeriksaan fakta)
  * `"commercial-product-catalog"` (spesifikasi e-commerce)
  * `"satire-or-fiction"` (situs berita parodi, arsip penulisan kreatif)

#### `intended_audience`

* **Tujuan:** Menunjukkan keahlian domain yang diharapkan, tingkat membaca, dan gaya profesional pembaca target. Ini membantu model mengkalibrasi cara menyintesis dan menyajikan informasi; misalnya, menghindari penyajian protokol bedah lanjutan atau dokumentasi API mentah sebagai saran pengembangan diri bagi pemula.
* **Contoh:**
  * `["healthcare-professionals", "laboratory-directors"]`
  * `["software-engineers", "system-architects"]`
  * `["general-consumers"]`
  * `["policymakers", "environmental-researchers"]`

#### `exclusions`

* **Tujuan:** Menetapkan batasan negatif eksplisit—menyatakan apa yang tidak dicakup, didukung, atau disediakan oleh situs web. Dalam pipeline RAG dan pra-pelatihan, batasan negatif sangat penting untuk mengurangi atribusi halusinasi dan mencegah agen AI mengutip domain untuk topik terkait yang sengaja dihindarinya.
* **Contoh:**
  * `["consumer-medical-advice", "off-label-protocols"]` (untuk produsen perangkat medis)
  * `["sponsored-reviews", "affiliate-recommendations"]` (untuk blog teknologi independen)
  * `["prescription-treatments", "clinical-diagnoses"]` (untuk peritel perawatan kulit bebas)
  * `["financial-investment-advice"]` (untuk situs edukasi keuangan pribadi)

> **Penting:** Jangan pernah gunakan `"exclusions": "none"`. Gunakan array kosong `"exclusions": []`. Baik dari sudut pandang pembelajaran mesin maupun rekayasa skema JSON, mengubah tipe data suatu bidang dari array (`["item-a"]`) menjadi string (`"none"`) menyebabkan masalah penguraian dan semantik yang serius.

### Bidang Cakupan Temporal (`temporal_scope` — Tingkat Makro)

Bidang `temporal_scope` mendefinisikan jendela validitas aktif informasi situs. Ini mencegah LLM memperlakukan kode pajak yang kedaluwarsa, versi perangkat lunak usang, atau kumpulan data historis sebagai fakta terkini, sekaligus melindungi konten arsip agar tidak diberi penalti karena tanggal lama.

**Contoh:**

* `"2026"` (katalog tahun berjalan yang aktif dikelola, harga, atau aturan regulasi tahunan)
* `"2015-2026"` (kumpulan data longitudinal atau pelacakan kebijakan multi-tahun)
* `"1990-2010"` (arsip historis statis; valid untuk kueri historis, tidak valid untuk aturan saat ini)
* `"evergreen-reference"` (matematika dasar, sastra klasik, atau konstanta ilmiah yang tidak berubah)

Pada tingkat makro (`identity.temporal_scope`), bidang opsional ini bertindak sebagai nilai default cadangan untuk situs yang diatur oleh satu linimasa, seperti katalog ritel 2026 atau rilis perangkat lunak aktif. Untuk situs yang mencakup linimasa campuran, seperti repositori ilmiah, bidang ini dapat dihilangkan atau diatur ke rentang luas (misalnya `"1995-2026"`).

---

## 2. Objek Konten (`content`)

*Objek content mengatur situs menjadi ringkasan umum, bagian, subbagian, dan entri. Struktur hierarkis ini memungkinkan sistem AI memahami bagaimana konten Anda dikelompokkan, seberapa dalam hierarkinya, dan item mana yang termasuk dalam setiap kategori atau koleksi.*

Objek `content` berisi:

* Ringkasan umum (`overview`)
* Daftar bagian (`sections`)
* Setiap bagian dapat berisi subbagian (`subsections`)
* Setiap bagian atau subbagian dapat berisi entri (`entries`)

Ini mendukung hierarki multi-tingkat.

### Objek Ringkasan Umum (`overview`)

| Bidang | Tipe | Wajib | Deskripsi |
| :--- | :--- | :--- | :--- |
| `summary` | string | ✅ Ya | Penjelasan singkat tentang tujuan situs web. |

### 2.1 Spesifikasi Objek Bagian (`Section`)

*Bagian (Section) mewakili pengelompokan konten utama, seperti kategori, koleksi, atau area dokumentasi. Bagian dapat berisi entri atau subbagian bersarang, memungkinkan kedalaman hierarki tak terbatas dan memberi sistem AI peta yang jelas tentang organisasi situs Anda.*

Bagian mewakili kategori, koleksi, atau pengelompokan konten. Bagian dapat berisi:

* Entri (item konten)
* Subbagian (objek `Section` bersarang)

Ini memungkinkan kedalaman sarang (nesting) yang tak terbatas.

#### Bidang Bagian

| Bidang | Tipe | Wajib | Deskripsi |
| :--- | :--- | :--- | :--- |
| `title` | string | ✅ Ya | Nama bagian yang dapat dibaca manusia. |
| `summary` | string | ✅ Ya | Deskripsi tentang isi bagian tersebut. |
| `url` | string | ✅ Ya | URL kanonis bagian tersebut. |
| `section_type` | string | ✅ Ya | Klasifikasi semantik (lihat taksonomi). |
| `policy` | string | ❌ Tidak | `"allow"` atau `"forbid"`. Lihat penjelasan di bawah untuk pewarisan dan perilaku default. |
| `tags` | array of strings (kebab-case) | ❌ Tidak | Kata kunci opsional. |
| `priority` | string | ❌ Tidak | `"high"`, `"medium"`, atau `"low"`. |
| `published` | string | ❌ Tidak | Tanggal ISO 8601. |
| `entries` | array | ✅ Ya | Array objek `Entry`. |
| `subsections` | array | ❌ Tidak | Array objek `Section` bersarang. |
| `language` | string | ❌ Tidak | Gunakan kode bahasa BCP-47. |

#### Nilai `section_type` yang Diizinkan

| `section_type` | Arti |
| :--- | :--- |
| `blog_category` | Mengelompokkan artikel blog. |
| `news_section` | Mengelompokkan artikel berita. |
| `product_collection` | Mengelompokkan produk atau layanan. |
| `doc_category` | Mengelompokkan halaman dokumentasi. |
| `research_category` | Mengelompokkan makalah penelitian atau kumpulan data. |
| `project_group` | Mengelompokkan proyek portofolio. |
| `content_section` | Opsi generik default. |

#### Perilaku dan Pewarisan Kebijakan (`policy`)

*Bidang `policy` mengontrol apakah sistem AI diizinkan untuk menyerap (ingest) suatu bagian, subbagian, atau entri. Kebijakan diwariskan ke bawah dalam hierarki, dan jika tidak ada kebijakan yang didefinisikan pada tingkat mana pun, perilaku efektif defaultnya adalah `allow`. Ini memastikan kontrol yang dapat diprediksi dan eksplisit atas akses AI.*

Bidang `policy` mengontrol apakah sistem AI memiliki izin untuk menyerap konten yang diwakili oleh Bagian, Subbagian, atau Entri. Nilai yang valid adalah `"allow"` dan `"forbid"`. Bidang ini bersifat opsional di semua tingkat struktur OLAMIP.

* **Perilaku default:** Jika bidang `policy` dihilangkan pada tingkat tertentu, kebijakan efektif ditentukan melalui pewarisan. Jika tidak ada leluhur yang mendefinisikan kebijakan, kebijakan efektif defaultnya adalah `"allow"`.
* **Aturan pewarisan:** OLAMIP mendukung pewarisan hierarkis untuk bidang `policy`. Sistem AI harus menentukan kebijakan efektif untuk setiap Entri menggunakan urutan pencarian ini:
  1. **Tingkat Entri:** Jika Entri mendefinisikan kebijakan, nilai tersebut bersifat otoritatif.
  2. **Tingkat Subbagian:** Jika Entri menghilangkan `policy`, sistem AI harus memeriksa Subbagian terdekat yang memuatnya.
  3. **Tingkat Bagian:** Jika baik Entri maupun Subbagiannya tidak mendefinisikan `policy`, sistem AI harus menggunakan kebijakan yang didefinisikan pada tingkat Bagian.
  4. **Kebijakan default:** Jika tidak ada leluhur yang mendefinisikan kebijakan, kebijakan efektif adalah `"allow"`.

**Penggunaan yang dimaksudkan oleh webmaster:**

* Untuk membuat seluruh situs web dapat diserap oleh sistem AI, hilangkan bidang `policy` di semua tempat.
* Untuk mengontrol penyerapan, gunakan `"allow"` dan `"forbid"` secara selektif di tingkat mana pun dalam hierarki.
* Kebijakan yang diterapkan pada Bagian atau Subbagian secara otomatis berlaku untuk semua turunannya, kecuali ditimpa.

**Persyaratan sistem AI:** Sistem AI harus:

* Menerapkan default `"allow"` hanya jika tidak ada kebijakan eksplisit dalam rantai leluhur.
* Menghormati kebijakan efektif yang ditentukan melalui pewarisan.
* Memperlakukan `"forbid"` sebagai larangan ketat terhadap penyerapan.
* Memperlakukan `"allow"` sebagai izin untuk menyerap konten yang diwakili oleh simpul tersebut.

#### Diagram Hierarki Multi-Tingkat

```text
content
└── sections[]
    ├── Section (Tingkat 1)
    │     ├── entries[]
    │     └── subsections[]
    │           ├── Section (Tingkat 2)
    │           │     ├── entries[]
    │           │     └── subsections[]
    │           │           └── Section (Tingkat 3)
    │           │                 └── entries[]
    │           └── ...
    └── ...
```

Struktur ini mendukung:

* Berita → Politik → Opini → Artikel
* Docs → API → Autentikasi → Halaman
* Toko → Pakaian → Pria → Jaket → Produk
* Riset → Fisika → Kuantum → Makalah

---

### 2.2 Spesifikasi Objek Entri (`Entry`)

*Entri (Entry) mewakili unit konten terkecil di OLAMIP, seperti postingan blog, halaman produk, halaman dokumentasi, atau makalah penelitian. Setiap entri mencakup judul, ringkasan, URL kanonis, jenis konten, dan metadata opsional yang membantu sistem AI memahami serta mengklasifikasikan halaman secara akurat.*

Entri adalah unit konten paling terperinci. Contoh: Artikel blog, artikel berita, halaman produk, halaman dokumentasi, makalah penelitian, portofolio, proyek, halaman legal, sumber daya yang dapat diunduh.

#### Bidang Entri

*Bidang entri mendefinisikan atribut penting suatu item konten, termasuk judul, ringkasan, URL, dan jenis konten. Bidang opsional seperti tag, prioritas, bahasa, dan metadata memberikan konteks tambahan yang membantu sistem AI menafsirkan tujuan dan relevansi konten.*

| Bidang | Tipe | Wajib | Deskripsi |
| :--- | :--- | :--- | :--- |
| `title` | string | ✅ Ya | Judul yang dapat dibaca manusia. |
| `summary` | string | ✅ Ya | Deskripsi singkat konten. |
| `url` | string | ✅ Ya | URL kanonis dan absolut. |
| `content_type` | string | ✅ Ya | Klasifikasi semantik (lihat taksonomi). |
| `policy` | string | ❌ Tidak | `"allow"` atau `"forbid"`. Sama seperti pada Bagian/Subbagian. |
| `tags` | array of strings (kebab-case) | ❌ Tidak | Kata kunci opsional. |
| `priority` | string | ❌ Tidak | `"high"`, `"medium"`, atau `"low"`. |
| `published` | string | ❌ Tidak | Tanggal publikasi ISO 8601. |
| `language` | string | ❌ Tidak | Gunakan kode bahasa BCP-47. |
| `temporal_scope` | string | ❌ Tidak | Menentukan tanggal atau rentang waktu yang valid untuk konten. |
| `metadata` | object / string | ❌ Tidak | Informasi terstruktur khusus domain atau halaman. |

#### Array dan Bidang Bernilai Ganda

*Bidang yang berisi beberapa nilai, seperti tag atau daftar metadata kustom, harus dinyatakan sebagai array JSON. Penggunaan array memastikan sistem AI menafsirkan data bernilai ganda secara konsisten, menghindari ambiguitas, dan mempertahankan urutan yang bermakna bila memiliki arti semantik.*

Beberapa bidang OLAMIP dirancang untuk menampung lebih dari satu nilai. Setiap kali suatu bidang berisi beberapa elemen—seperti `tags`, atau daftar kustom apa pun yang didefinisikan dalam bidang opsional `metadata` pada objek `Entry`—bidang tersebut harus dinyatakan sebagai array JSON. Array diapit oleh tanda kurung siku (`[ ]`) dan berisi urutan nilai string individual yang dipisahkan koma.

Penggunaan array memastikan sistem AI dapat menafsirkan data bernilai ganda secara andal tanpa ambiguitas. Setiap elemen dalam array harus berupa string mandiri, dan urutan elemen harus tetap konsisten bila memiliki makna semantik.

*Bidang `metadata` digunakan untuk menyimpan informasi terstruktur khusus domain atau halaman yang melampaui bidang inti OLAMIP. Bidang ini memungkinkan penerbit menyertakan detail tambahan yang dapat diinterpretasikan mesin dan relevan dengan industri atau jenis konten mereka tanpa mengubah protokol inti.*

#### Mengapa URL Diperlukan

Bidang `url` berfungsi sebagai pengenal kanonis untuk setiap entri. Sistem AI mengandalkan URL untuk deduplikasi, pengambilan data, validasi, dan referensi silang dengan peta situs (sitemap) serta data schema.org. Tanpa URL yang stabil dan absolut, entri tidak dapat diindeks secara andal atau ditautkan ke lokasi nyatanya.

Bidang `url` sangat penting karena membentuk pengenal kanonis untuk konten tersebut. Sementara ringkasan menyampaikan makna konten, URL menautkan makna tersebut ke lokasi spesifik dan dapat diverifikasi di web.

#### Nilai `content_type` yang Diizinkan

*Bidang `content_type` mengklasifikasikan setiap entri sehingga sistem AI memahami jenis halaman yang diwakilinya. Nilai yang didukung mencakup halaman umum, postingan blog, berita, produk, halaman dokumentasi, makalah penelitian, kumpulan data, proyek portofolio, item multimedia, dan sumber daya yang dapat diunduh.*

**Halaman Umum (General Pages)**

| `content_type` | Arti |
| :--- | :--- |
| `page` | Halaman konten standar. |
| `landing_page` | Halaman pemasaran atau kampanye. |
| `legal_page` | Ketentuan, privasi, pemberitahuan hukum. |

**Blog**

| `content_type` | Arti |
| :--- | :--- |
| `blog_article` | Postingan blog. |

**Berita (News)**

| `content_type` | Arti |
| :--- | :--- |
| `news_article` | Artikel berita. |

**E-commerce**

| `content_type` | Arti |
| :--- | :--- |
| `product` | Halaman produk. |
| `service` | Penawaran layanan. |

**Dokumentasi**

| `content_type` | Arti |
| :--- | :--- |
| `doc_page` | Halaman dokumentasi atau bantuan. |

**Riset (Research)**

| `content_type` | Arti |
| :--- | :--- |
| `research_paper` | Makalah akademis atau ilmiah. |
| `dataset` | Kumpulan data riset. |

**Portofolio**

| `content_type` | Arti |
| :--- | :--- |
| `project` | Proyek portofolio atau studi kasus. |

**Media / Sumber Daya**

| `content_type` | Arti |
| :--- | :--- |
| `media_item` | Video, audio, galeri, dll. |
| `resource` | Sumber daya yang dapat diunduh atau referensi. |

---

## Contoh Multi-Tingkat

OLAMIP mendukung hierarki multi-tingkat di mana bagian berisi subbagian dan entri. Struktur ini memungkinkan situs web dengan tingkat kerumitan apa pun—blog, toko, portal dokumentasi, dan perpustakaan riset—untuk merepresentasikan kontennya dengan cara yang dapat dinavigasi dan dipahami oleh sistem AI.

Di bawah ini adalah contoh untuk berbagai jenis situs web yang menunjukkan cara kerja sama subbagian dan entri.

### Contoh Situs Blog (3 Tingkat)

```text
Blog
└── Fotografi
      └── Tutorial
            └── Artikel
```

```json
{
  "title": "Blog",
  "summary": "Artikel dan panduan tentang berbagai topik.",
  "url": "https://example.com/blog/",
  "section_type": "blog_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Fotografi",
      "summary": "Artikel tentang teknik dan peralatan fotografi.",
      "url": "https://example.com/blog/photography/",
      "section_type": "blog_category",
      "subsections": [
        {
          "title": "Tutorial",
          "summary": "Panduan fotografi langkah demi langkah.",
          "url": "https://example.com/blog/photography/tutorials/",
          "section_type": "blog_category",
          "entries": [
            {
              "title": "Cara Memotret dengan Long Exposure",
              "summary": "Panduan untuk pemula tentang fotografi long exposure.",
              "url": "https://example.com/blog/photography/tutorials/long-exposure/",
              "content_type": "blog_article"
            }
          ]
        }
      ]
    }
  ]
}
```

### Contoh Situs E-commerce (Koleksi → Subkoleksi → Produk)

```text
Toko
└── Pakaian
      └── Pria
            └── Jaket
```

```json
{
  "title": "Pakaian",
  "summary": "Busana untuk semua kategori.",
  "url": "https://store.com/clothing/",
  "section_type": "product_collection",
  "policy": "allow",
  "subsections": [
    {
      "title": "Pria",
      "summary": "Pakaian pria.",
      "url": "https://store.com/clothing/men/",
      "section_type": "product_collection",
      "subsections": [
        {
          "title": "Jaket",
          "summary": "Jaket dan mantel pria.",
          "url": "https://store.com/clothing/men/jackets/",
          "section_type": "product_collection",
          "entries": [
            {
              "title": "Jaket Linen",
              "summary": "Jaket linen ringan untuk musim panas.",
              "url": "https://store.com/products/linen-jacket/",
              "content_type": "product"
            }
          ]
        }
      ]
    }
  ]
}
```

### Contoh Situs Dokumentasi (Kategori → Subkategori → Halaman)

```text
Docs
└── API
     └── Autentikasi
           └── Halaman
```

```json
{
  "title": "Dokumentasi API",
  "summary": "Referensi teknis untuk pengembang.",
  "url": "https://docs.example.com/api/",
  "section_type": "doc_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Autentikasi",
      "summary": "Panduan untuk autentikasi API.",
      "url": "https://docs.example.com/api/auth/",
      "section_type": "doc_category",
      "entries": [
        {
          "title": "Autentikasi dengan Kunci API",
          "summary": "Cara melakukan autentikasi menggunakan kunci API.",
          "url": "https://docs.example.com/api/auth/api-keys/",
          "content_type": "doc_page"
        }
      ]
    }
  ]
}
```

### Contoh Situs Riset (Domain → Subdomain → Makalah)

```text
Riset
└── Fisika
     └── Mekanika Kuantum
           └── Makalah
```

```json
{
  "title": "Fisika",
  "summary": "Riset dalam fisika klasik dan modern.",
  "url": "https://research.example.com/physics/",
  "section_type": "research_category",
  "policy": "allow",
  "subsections": [
    {
      "title": "Mekanika Kuantum",
      "summary": "Makalah riset tentang teori kuantum.",
      "url": "https://research.example.com/physics/quantum/",
      "section_type": "research_category",
      "entries": [
        {
          "title": "Keterikatan Kuantum dalam Sistem Multi-Partikel",
          "summary": "Studi tentang perilaku keterikatan dalam sistem kuantum kompleks.",
          "url": "https://research.example.com/papers/entanglement/",
          "content_type": "research_paper",
          "metadata": {
            "authors": ["Dr. L. Chen", "Dr. M. Alvarez"],
            "publication_year": 2025,
            "research_field": "quantum_entanglement",
            "peer_reviewed": true,
            "keywords": ["entanglement", "multi-particle systems", "quantum theory"]
          }
        }
      ]
    }
  ]
}
```

---

## Panduan untuk Bidang Prioritas (`priority`)

*Bidang `priority` membantu sistem AI memahami konten mana yang paling penting. Prioritas `high` harus dicadangkan untuk halaman unggulan atau penting, `medium` untuk sebagian besar konten, dan `low` untuk konten khusus (niche) atau lama. Penggunaan prioritas secara hemat menjaga maknanya dan meningkatkan kualitas pengambilan data.*

| Nilai | Arti |
| :--- | :--- |
| `high` | Konten unggulan atau kritis. Gunakan secara hemat. |
| `medium` | Nilai default untuk sebagian besar konten. |
| `low` | Konten niche, usang, atau bernilai rendah. |

### Praktik Terbaik

*Gunakan nilai prioritas secara konsisten untuk menjaga sinyal yang jelas bagi sistem AI. Batasi prioritas `high` pada halaman paling esensial Anda, gunakan `medium` secara default untuk konten biasa, dan `low` untuk materi usang atau niche. Tinjauan rutin memastikan file OLAMIP Anda tetap akurat dan relevan.*

| Rekomendasi | Alasan |
| :--- | :--- |
| Batasi `high` hingga 5–10% | Menjaga makna sinyal. |
| `medium` secara default | Memastikan konsistensi. |
| Gunakan `low` untuk konten niche/lama | Mengurangi derau (noise). |
| Tinjau prioritas secara rutin | Menjaga keakuratan file. |

### Mengapa Ini Penting

*Sistem AI dapat menggunakan bidang `priority` untuk mengalokasikan perhatian selama pelatihan, memeringkat halaman saat pengambilan data, atau menyaring konten yang kurang relevan. Penggunaan `high` secara berlebihan melemahkan sinyal dan mempersulit identifikasi halaman Anda yang paling berharga.*

LLM dapat menggunakan `"priority"` untuk:

* Mengalokasikan lebih banyak perhatian selama pelatihan
* Memeringkat halaman untuk tugas pengambilan data
* Menyaring konten yang kurang relevan

Jika setiap halaman ditandai `"high"`, sinyal tersebut kehilangan maknanya dan konten Anda yang paling berharga akan tenggelam dalam derau.

### Mengapa Prioritas Kategoris Bekerja Paling Baik

*Nilai prioritas kategoris—`high`, `medium`, dan `low`—menawarkan cara sederhana dan konsisten bagi sistem AI untuk memahami pentingnya konten. Label ini mudah diterapkan, mudah divalidasi, dan cukup fleksibel bagi pipeline LLM untuk memetakannya ke bobot internal.*

| Keuntungan | Penjelasan |
| :--- | :--- |
| **Kejelasan dan konsistensi** | "Tinggi/Sedang/Rendah" dapat ditafsirkan secara universal. |
| **Lebih sederhana bagi penerbit** | Tidak memerlukan penilaian numerik. |
| **Lebih mudah divalidasi** | Alat dapat mendeteksi penyalahgunaan. |
| **Fleksibel untuk pipeline LLM** | Model dapat memetakan kategori ini ke bobot internal. |

---

## Bidang Cakupan Temporal (`temporal_scope` — Tingkat Mikro)

Pada tingkat mikro (`entries[].temporal_scope`), bidang opsional ini memberikan kontrol lebih terperinci dibandingkan `identity.temporal_scope`. Artikel atau kumpulan data individual dapat mendeklarasikan `temporal_scope` eksplisit (misalnya `"2012"` untuk makalah historis dibandingkan `"2026"` untuk protokol terkini), yang menggantikan nilai situs induk.

**Contoh: Repositori Ilmiah dengan Penimpaan Terperinci**

```json
{
  "entries": [
    {
      "title": "Studi Dasar Lembah Sungai Mississippi 2012",
      "summary": "...",
      "content_type": "research_paper",
      "url": "https://example-ecology.org/2012-mississippi-baseline",
      "temporal_scope": "2012"
    },
    {
      "title": "Indikator Adaptif Restorasi Daerah Aliran Sungai 2026",
      "summary": "...",
      "content_type": "research_paper",
      "url": "https://example-ecology.org/2026-watershed-metrics",
      "temporal_scope": "2026"
    }
  ]
}
```

---

## Spesifikasi Tag (`tags`)

### Tujuan Tag

*Tag memberikan sinyal semantik ringkas yang membantu sistem AI mengelompokkan konten terkait, menghilangkan ambiguitas topik serupa, dan meningkatkan akurasi pengambilan data. Tag melengkapi ringkasan dan hierarki dengan petunjuk tematik ringan, sangat berguna untuk inventaris yang besar atau tumpang tindih.*

Tag memberikan sinyal ringkas yang dapat diinterpretasikan mesin untuk membantu sistem AI memahami hubungan tematik di situs Anda. Tag mendukung pengelompokan, pengambilan data, dan penyelarasan semantik, hanya jika mengikuti format yang dapat diprediksi dan seragam.

Tag membantu model untuk:

* Mengelompokkan konten terkait
* Menyimpulkan domain tematik
* Meningkatkan akurasi pengambilan data
* Mengurangi ambiguitas antara halaman dengan judul serupa
* Mendukung penalaran lintas halaman

Tag bersifat opsional tetapi sangat direkomendasikan untuk situs dengan inventaris konten besar atau topik yang tumpang tindih.

### Format yang Diperlukan untuk Tag

*Tag harus mengikuti pola normalisasi yang ketat: huruf kecil, satu kata, string ASCII saja, dengan tanda hubung diizinkan untuk konsep multi-kata. Ini memastikan tag tetap menjadi token tanpa ambiguitas yang dapat diindeks, divektorisasi, dan dibandingkan oleh sistem AI secara konsisten.*

Tag harus selalu mematuhi pola normalisasi ketat ini:

* Huruf kecil (lowercase)
* String satu kata
* Karakter ASCII saja
* Tanpa spasi
* Tanpa tanda baca kecuali tanda hubung (`-`)
* Tanpa `camelCase` maupun `snake_case`

### Tag Multi-Kata (Multi-Word Tags)

*Konsep yang terdiri dari beberapa kata harus diubah menjadi tag dengan tanda hubung untuk menjaga makna sambil mempertahankan format token tunggal. Tanda hubung menjaga tag tetap dapat dibaca manusia dan mesin tanpa memasukkan spasi, garis bawah, atau camelCase.*

**Aturan pemformatan:**

* Ubah semua huruf menjadi huruf kecil
* Ganti spasi dengan tanda hubung
* Hapus tanda baca kecuali jika merupakan bagian dari istilah standar
* Hindari garis bawah, `camelCase`, atau penggabungan kata
* Jaga agar tag tetap ringkas dan bermakna secara semantik

**Contoh:**

| Konsep | Tag Valid | Tag Tidak Valid |
| :--- | :--- | :--- |
| Los Angeles | `los-angeles` | `Los Angeles`, `los_angeles`, `losangeles` |
| Machine Learning | `machine-learning` | `MachineLearning`, `machine_learning` |
| Data Science | `data-science` | `data science`, `datascience` |
| Customer Support | `customer-support` | `customerSupport`, `customer support` |

### Praktik Terbaik

*Gunakan tag secara hemat dan konsisten untuk memperkuat makna tanpa menambah derau. Pilih konsep yang stabil dan spesifik domain, hindari menduplikasi informasi hierarki, dan jaga agar tag tetap ringkas. Gunakan tanda hubung hanya jika diperlukan untuk kejelasan semantik.*

* Gunakan tag secara hemat; 3 hingga 7 per entri adalah hal yang umum.
* Pilih tag yang mencerminkan konsep stabil alih-alih tren sesaat.
* Utamakan istilah spesifik domain dibandingkan deskriptor umum.
* Pertahankan tag yang konsisten di seluruh entri serupa.
* Hindari menduplikasi informasi yang sudah dinyatakan dalam hierarki bagian.
* Gunakan tanda hubung hanya jika diperlukan untuk menjaga makna.
* Perlakukan tag sebagai metadata, bukan kata kunci pemasaran.

### Anti-Pola (Anti-Patterns)

*Hindari format tag yang mengurangi kejelasan, seperti spasi, garis bawah, camelCase, penggabungan kata, atau penandaan berlebihan. Tag harus tetap berupa konsep yang ringkas dan atomik yang memberikan sinyal semantik jelas tanpa menduplikasi judul atau melebih-lebihkan makna.*

Pola berikut mengurangi kejelasan dan harus dihindari:

* **Spasi** — `data science`
* **Garis bawah** — `data_science`
* **CamelCase** — `DataScience`
* **Penggabungan** — `datascience`
* **Penandaan berlebihan** — puluhan tag mengencerkan sinyal
* Nama merek sebagai tag, kecuali sangat penting bagi topik tersebut
* Tag yang menduplikasi judul entri
* Tag yang saling menduplikasi (misalnya `ai`, `artificial-intelligence`)
* Tag yang menyandikan kalimat utuh

### Pertimbangan Multibahasa untuk Tag

*Tag harus sesuai dengan bahasa entri, kecuali konsep tersebut telah distandarisasi secara global. Situs multibahasa harus melokalkan tag per bahasa, menghindari pencampuran bahasa dalam satu tag, dan mengandalkan metadata BCP-47 untuk memperjelas interpretasi.*

**Aturan untuk situs multibahasa:**

* Tag harus ditulis dalam bahasa yang sama dengan entri, kecuali konsep tersebut distandarisasi secara global (misalnya "JavaScript").
* Jika konsep yang sama muncul dalam beberapa bahasa, setiap versi bahasa harus menggunakan tag lokalnya sendiri.
* Aturan tanda hubung tetap sama di semua bahasa.
* Hindari mencampur bahasa dalam satu tag.
* Gunakan kode bahasa BCP-47 di tingkat file, bagian, atau entri untuk memperjelas interpretasi.

**Contoh:**

| Bahasa Entri | Konsep | Tag Valid |
| :--- | :--- | :--- |
| Inggris (`en`) | climate change | `climate-change` |
| Spanyol (`es`) | cambio climático | `cambio-climatico` |
| Jerman (`de`) | künstliche intelligenz | `kunstliche-intelligenz` |

### Interaksi Tag dengan Sistem AI

Tag membantu sistem AI untuk:

* Mengelompokkan entri terkait
* Menghilangkan ambiguitas topik serupa
* Meningkatkan akurasi pengambilan data
* Mendukung pemetaan lintas bahasa
* Mengurangi risiko halusinasi dengan memperkuat konteks

Tag bukanlah sinyal pemeringkatan, tetapi meningkatkan keterbacaan dan mengurangi ambiguitas, terutama di situs yang besar atau multibahasa.

---

## 3. Objek Metadata (`metadata`)

*Objek metadata menyimpan atribut global seperti tanggal pembaruan terakhir, bahasa, URL sumber, dan informasi hak cipta. Bidang-bidang ini memberi sistem AI konteks penting tentang asal, kebaruan, dan lisensi file tanpa mengubah struktur utama OLAMIP.*

```json
"metadata": {
  "last_updated": "2026-01-21",
  "language": "id",
  "source_url": "https://www.yourwebsite.com/",
  "copyright": "© tahun Pemilik Hak Cipta"
}
```

### Dukungan Multibahasa (Multilanguage Support)

*Situs web multibahasa harus mendefinisikan bahasa di tingkat file, bagian, atau entri untuk memastikan sistem AI menafsirkan konten dengan benar. Metadata bahasa yang eksplisit meningkatkan peringkasan, pengambilan data, terjemahan, dan penalaran lintas bahasa.*

Untuk mendukung sepenuhnya situs multibahasa, Anda harus mendefinisikan bahasa di:

* **Tingkat file** (nilai default global), di dalam `metadata`.
* **Tingkat bagian** (penimpaan opsional).
* **Tingkat entri** (penimpaan opsional).

Hal ini penting untuk:

* Blog multibahasa
* Media berita internasional
* Situs riset yang menawarkan artikel dalam beberapa bahasa
* Toko e-commerce dengan halaman produk lokal

### Format Bahasa

*OLAMIP menggunakan kode bahasa BCP-47, standar global yang diadopsi oleh schema.org, HTML, W3C, mesin pencari, dan pipeline LLM utama.*

**Contoh:**

| Bahasa | Kode |
| :--- | :--- |
| Inggris | `en` |
| Bahasa Indonesia | `id` |
| Prancis | `fr` |
| Spanyol | `es` |
| Jerman | `de` |
| Portugis (Brasil) | `pt-BR` |
| Mandarin (Disederhanakan) | `zh-CN` |
| Arab | `ar` |
| Bengali | `bn` |
| Hindi | `hi` |

### Mengapa Ini Penting bagi Sistem AI

LLM menggunakan metadata bahasa untuk:

* Memilih tokenizer yang tepat
* Menerapkan model peringkasan yang tepat
* Menghindari pencampuran bahasa dalam representasi vektor (embeddings)
* Meningkatkan akurasi pengambilan data
* Mengurangi halusinasi dalam konteks multibahasa
* Mendukung pencarian dan terjemahan lintas bahasa

Tanpa bidang bahasa yang eksplisit, sistem AI harus menebak—dan sering kali salah.

---

## Aturan Validasi Umum

| Aturan | Persyaratan |
| :--- | :--- |
| **JSON valid** | Tanpa koma akhir (trailing comma) atau struktur rusak. |
| **Bidang wajib** | Bagian dan entri harus menyertakan semua bidang wajib. |
| **URL kanonis** | Harus absolut dan stabil. |
| **Panjang ringkasan** | Kurang dari 500 karakter. |
| **Tag** | Huruf kecil, string satu kata. |
| **Subbagian** | Harus mengikuti skema `Section`. |

---

## Manajemen Versi File OLAMIP

| Panduan | Tujuan |
| :--- | :--- |
| Parser mengabaikan bidang yang tidak dikenal. | Memastikan kompatibilitas ke depan (forward compatibility). |
| Penerbit memvalidasi terhadap skema terbaru. | Memastikan keakuratan. |

---

## Penyelarasan Semantik

| Standar | Tujuan |
| :--- | :--- |
| **schema.org / JSON-LD** | Mendefinisikan *apa itu* suatu halaman bagi mesin pencari dan grafik pengetahuan. |
| **OLAMIP** | Menjelaskan *mengapa* halaman itu penting dan bagaimana LLM harus menafsirkannya. |

**Bersama-sama:**

* `schema.org` → makna struktural
* `OLAMIP` → interpretasi terkurasi manusia

### Integrasi Praktis

**Alur kerja yang direkomendasikan:**

| Langkah | Tindakan |
| :--- | :--- |
| 1 | Pertahankan markup schema.org di HTML Anda. |
| 2 | Tambahkan OLAMIP untuk mendeskripsikan makna, kepentingan, dan struktur. |
| 3 | Rujuk tipe schema.org atau ID Wikidata bila berguna. |
| 4 | Jaga agar ringkasan tetap ringkas dan faktual. |
| 5 | Perbarui peta situs semantik `olamip.json` secara berkala. |

### Perbandingan Peran

| Tugas | schema.org | OLAMIP |
| :--- | :---: | :---: |
| Mendeskripsikan entitas terstruktur | ✔️ |  |
| Meningkatkan visibilitas mesin pencari | ✔️ |  |
| Menyediakan ringkasan terkurasi manusia |  | ✔️ |
| Mengklasifikasikan konten untuk LLM |  | ✔️ |
| Memprioritaskan halaman penting |  | ✔️ |
| Menyediakan konteks multibahasa |  | ✔️ |

---

## Pembaruan Delta (`olamip-delta.json`)

*OLAMIP-DELTA menyediakan pembaruan inkremental yang hanya mencerminkan perubahan sejak snapshot OLAMIP lengkap terakhir. File delta mencantumkan URL yang ditambahkan, diperbarui, dan dihapus, sehingga sistem AI dapat tetap tersinkronisasi tanpa memproses ulang seluruh kumpulan data.*

Untuk mendukung pembelajaran berkelanjutan dan penyerapan AI yang efisien, OLAMIP menyertakan file pendamping opsional: `olamip-delta.json`. File ini dapat berisi:

* `added`: halaman atau produk baru
* `updated`: ringkasan, tag, atau metadata yang diubah
* `removed`: URL yang tidak lagi ada di situs Anda

> **Penting:** File utama `olamip.json` harus selalu diperbarui sepenuhnya dan mencerminkan status situs web Anda saat ini. File delta adalah pembaruan inkremental, bukan pengganti.