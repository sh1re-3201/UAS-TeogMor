# Rencana Penulisan Makalah (`PLANS.md`)

## 1. Identitas & Spesifikasi Teknis
- **Judul:** Algoritma Tanpa Wajah: Martabat Pekerja dan Fenomena PHK Massal di Era Kecerdasan Buatan dalam Terang Ajaran Sosial Gereja
- **Berkas Utama:** `paper.tex` (`article`, A4, Times New Roman 12 pt, spasi 1,5, margin 3 cm, tanpa abstrak)
- **Sitasi:** Catatan kaki (`biblatex` gaya `verbose-trad2` + `indonesian.lbx`, perintah `\footcite[...]{kunci}`)
- **Target Panjang:** ±6 halaman total (±2.300–2.700 kata termasuk Daftar Pustaka)
- **Bahasa & Gaya:** Bahasa Indonesia baku sesuai EYD Edisi V (`Docs/EYD/SK_EYD_Edisi_V_16082022.md`); kalimat ringkas, lugas, tanpa basa-basi; istilah asing belum terserap dicetak miring (`\textit{...}`).

---

## 2. Rumusan Masalah (Disepakati)
1. Bagaimana otomatisasi pengambilan keputusan berbasis kecerdasan buatan dalam dunia kerja mereduksi martabat pekerja, memutus relasi interpersonal, dan mengaburkan tanggung jawab moral hingga memicu fenomena PHK massal?
2. Bagaimana Teologi Moral Katolik dan Ajaran Sosial Gereja menilai fenomena tersebut serta menuntut pertanggungjawaban moral atas perlindungan martabat pekerja?

---

## 3. Daftar Sumber Resmi (`Docs/` → `referensi.bib`)
*Seluruh sitasi wajib berasal semata-mata dari berkas di dalam `Docs/`:*

### A. Dokumen Magisterium & Ajaran Sosial Gereja
1. `rerumnovarum` — Paus Leo XIII, *Rerum Novarum* (1891; SDG No. 42, Dokpen KWI, 2022) [`Docs/eBoook-DG-42-RERUM-NOVARUM.md`]
2. `laboremexercens` — Paus Yohanes Paulus II, *Laborem Exercens* (14 September 1981; no. 1–27) [`Docs/laborem_exercens_EN.md`]
3. `antiquaetnova` — Dikasteri untuk Ajaran Iman & Dikasteri untuk Kebudayaan dan Pendidikan, *Antiqua et Nova* (2025; Dokpen KWI, 2025) [`Docs/SDG_ANTIQUA_ET_NOVA.md`]
4. `leoxiv2026comms` — Paus Leo XIV, *Preserving Human Voices and Faces* (Pesan Hari Komunikasi Sosial Sedunia ke-60, 24 Januari 2026) [`Docs/60th_world_day_of_social_communications_pope_leo_XIV_message.md`]
5. `magnificahumanitas` — Paus Leo XIV, *Magnifica Humanitas* (15 Mei 2026; SDG No. 156, Dokpen KWI, 2026) [`Docs/SDG 156 Magnifica Humanitas [e-Book].md`]

### B. Laporan Empiris & Keamanan AI (2026)
6. `aiindex2026` — Stanford HAI, *The AI Index 2026 Annual Report* (April 2026) [`Docs/2606.15708v3.md`]
7. `aisafety2026` — Bengio dkk. / DSIT, *International AI Safety Report 2026* (Februari 2026) [`Docs/2602.21012v1.md`]

### C. Literatur Hukum HAM, Etika Algoritma, & Ilmu Komputer
8. `raso2018ai` — Raso dkk., *Artificial Intelligence & Human Rights: Opportunities & Risks* (Harvard Berkman Klein Center, 2018) [`Docs/ssrn-3259344.md`]
9. `mcgregor2019ihrl` — McGregor, Murray, & Ng, "International Human Rights Law as a Framework for Algorithmic Accountability" (*ICLQ*, 2019) [`Docs/international-human-rights-law-as-a-framework-for-algorithmic-accountability.md`]
10. `green2022escaping` — Ben Green, "Escaping the Impossibility of Fairness: From Formal to Substantive Algorithmic Fairness" (*Philosophy & Technology*, 2022) [`Docs/ssrn-3883649.md`]
11. `abrusci2023questionable` — Abrusci & Mackenzie-Gray Scott, "The questionable necessity of a new human right against being subject to automated decision-making" (*IJLIT*, 2023) [`Docs/eaad013.md`]
12. `fikfak2025automating` — Fikfak & Helfer, "Automating International Human Rights Adjudication" (*Michigan Journal of International Law*, 2025) [`Docs/Automating International Human Rights Adjudication.md`]

---

## 4. Rencana Isi Per Bagian & Alokasi Halaman

### Bagian 1: Pendahuluan (`Makalah/1_pendahuluan.tex` — Target ±1 halaman / ±400–450 kata)
- **1.1 Latar Belakang** (2 paragraf):
  - Kontras ledakan investasi dan adopsi AI korporasi (US$581,69 miliar pada 2025; 88% organisasi memakai AI; 51% fungsi SDM pemakai AI analitik memangkas biaya) dengan ancaman pengurangan tenaga kerja pada 32% perusahaan (35% korporasi besar) dan penurunan hampir 20% pekerja pengembang perangkat lunak usia 22–25 tahun, sementara hanya 16% perusahaan menganggap dislokasi pekerja sebagai risiko relevan (`aiindex2026`, hlm. 10, 142, 178, 193–195, 221–225; `aisafety2026`, hlm. 84–87).
  - Pergeseran keputusan SDM (rekrutmen, penilaian kinerja, PHK) ke *automated decision-making* (ADM) mengubah relasi antarpribadi pimpinan–pekerja menjadi kalkulasi statistik semata dan mengaburkan tanggung jawab moral (`raso2018ai`, hlm. 42–46, 56; `magnificahumanitas` no. 102–103, 151).
- **1.2 Rumusan Masalah:** Memuat dua pertanyaan penelitian pada Bagian 2 rencana ini.
- **1.3 Metode Penulisan** (1 paragraf pendek): Studi pustaka kualitatif dengan analisis teologis-etis yang mendialogkan dokumen Ajaran Sosial Gereja dengan laporan empiris AI dan literatur hukum HAM/etika algoritma.

### Bagian 2: Kerangka Teologis (`Makalah/2_kerangka_teologis.tex` — Target ±1,5 halaman / ±600–700 kata)
- **2.1 Martabat Manusia sebagai Citra Allah** (1–2 paragraf):
  - Martabat ontologis tak bersyarat sebagai *imago Dei* yang tidak ditentukan oleh efisiensi, produktivitas, atau fungsi ekonomi (`rerumnovarum` no. 41; `antiquaetnova` no. 1, 34; `magnificahumanitas` no. 50–52).
  - Pribadi manusia sebagai wajah (*prósōpon*) dan suara (*persona*) yang kudus dan berakar pada perjumpaan relasional (`leoxiv2026comms`; `magnificahumanitas` no. 233).
- **2.2 Kerja dan Pekerja dalam Ajaran Sosial Gereja** (2 paragraf):
  - Larangan memperlakukan pekerja sebagai sekadar alat pencari laba atau sumber daya; sifat *pribadi* dan *perlu* dari kerja (`rerumnovarum` no. 1–2, 17, 43–45).
  - Keunggulan **dimensi subjektif kerja** atas dimensi objektif ("kerja untuk manusia, bukan manusia untuk kerja"; `laboremexercens` no. 6), penolakan **ekonomisme materialistis** yang mereduksi pekerja menjadi komoditas atau instrumen produksi (`laboremexercens` no. 7, 13, 15), serta prinsip **prioritas kerja atas modal**—termasuk mesin dan komputer yang merupakan buah akumulasi kerja manusia sehingga wajib menjadi sekutu pekerja, bukan "musuh" yang menggusur atau memperbudaknya (`laboremexercens` no. 5, 12–13; dilanjutkan dalam `antiquaetnova` no. 68–70 dan `magnificahumanitas` no. 30, 37, 43, 148–150).
  - Tanggung jawab pemberi kerja langsung maupun **pemberi kerja tidak langsung** (*indirect employer*: negara, korporasi multinasional, kebijakan sosial-ekonomi) untuk menolak kriteria laba maksimum semata dan melawan pengangguran—termasuk pada pekerja terampil/intelektual dan kaum muda terdidik—sebagai keburukan moral dan **bencana sosial** (`laboremexercens` no. 1, 8, 16–18; `magnificahumanitas` no. 151–156).
- **2.3 Pandangan Gereja tentang Kecerdasan Buatan** (1–2 paragraf):
  - Kritik atas paradigma teknokratis, "sindrom Babel", dan "reduksionisme digital" yang memeras misteri pribadi menjadi data (`antiquaetnova` no. 30–32, 54, 94, 112; `magnificahumanitas` no. 10, 92).
  - Ketidaknetralan moral teknologi; hanya manusia yang merupakan agen moral berhati nurani sehingga tanggung jawab keputusan tidak pernah dapat dialihkan kepada mesin (`antiquaetnova` no. 39, 44–47, 111; `magnificahumanitas` no. 99, 102–105, 111).

### Bagian 3: Pembahasan (`Makalah/3_pembahasan.tex` — Target ±2 halaman / ±850–950 kata)
- **3.1 Dari Pribadi Menjadi Angka** (2 paragraf):
  - ADM ketenagakerjaan menilai pekerja lewat korelasi statistik populasi yang tidak andal di tingkat individu dan mengabaikan agensi bebas serta kemampuan manusia untuk berubah (`raso2018ai`, hlm. 11, 18, 22, 44–45; `mcgregor2019ihrl`, hlm. 316–317, 337–338; `abrusci2023questionable`, hlm. 118–120, 127–128), mengulangi kesalahan kapitalisme awal dan ekonomisme materialistis yang memperlakukan manusia sekadar sebagai "angkatan kerja" impersonal atau sekrup dalam mesin raksasa (`laboremexercens` no. 6–7, 13, 15).
  - Kritik informatika terhadap *formal algorithmic fairness*: optimasi metrik matematis terisolasi memberi selubung objektivitas semu (*veneer of objectivity*) sembari melanggengkan ketimpangan kuasa korporasi (`green2022escaping`, hlm. 3–6, 12–16, 23; `magnificahumanitas` no. 10, 51, 104).
- **3.2 Algoritma Tanpa Wajah: Jarak antara Pimpinan dan Pekerja** (2 paragraf):
  - Algoritma memutus perjumpaan tatap muka, empati, solidaritas, dan *"martabat untuk didengarkan"* (*the dignity of being heard*) antara pimpinan dan pekerja (`fikfak2025automating`, hlm. 89; `abrusci2023questionable`, hlm. 119, 139–140; `antiquaetnova` no. 58, 65; `leoxiv2026comms`).
  - Dalam logika kapitalistik yang memindahkan nilai tambah dari buruh ke pemilik modal (`aisafety2026`, hlm. 86–87), komputer dan algoritma—yang sejatinya hanyalah modal hasil kerja manusia—dibalik menjadi "subjek impersonal" yang mendominasi pekerja (`laboremexercens` no. 5, 12–13). Pekerja tanpa wajah direduksi menjadi "biaya kemanusiaan yang harus dipotong" (`antiquaetnova` no. 68), melahirkan gelombang PHK massal pada pekerja terampil maupun kaum muda terdidik yang merusak tatanan sosial (`aiindex2026`, hlm. 142, 221–225; `laboremexercens` no. 1, 8, 18; `magnificahumanitas` no. 151–156, 166).
- **3.3 Kaburnya Tanggung Jawab Moral** (2 paragraf):
  - Kegagalan pengawasan *human-in-the-loop* akibat *automation bias*, praktik *rubber-stamping*, ketakutan manajer melawan rekomendasi komputer, dan pemakaian algoritma sebagai *moral buffer* (penyangga moral) yang menumpulkan rasa tanggung jawab pribadi (`fikfak2025automating`, hlm. 107–111; `abrusci2023questionable`, hlm. 117; `mcgregor2019ihrl`, hlm. 339–341; `aisafety2026`, hlm. 91, 129).
  - Ketertutupan model *black box* (skor transparansi FMTI turun ke 40/100; `aiindex2026`, hlm. 163–164) membuat ketidakadilan berlangsung "dalam keheningan" (`magnificahumanitas` no. 103). Dalam terang Teologi Moral Katolik dan HAM, di balik modal dan sistem teknis selalu berdiri manusia nyata—baik pemberi kerja langsung, pemberi kerja tidak langsung, maupun pengembang informatika—yang tanggung jawab moral dan hukumnya justru semakin berat sepanjang siklus hidup sistem (`laboremexercens` no. 14, 16–17; `antiquaetnova` no. 39, 44–46, 111; `magnificahumanitas` no. 104–105, 111; `mcgregor2019ihrl`, hlm. 333–334, 341–342; `green2022escaping`, hlm. 21–23).

### Bagian 4: Relevansi (`Makalah/4_relevansi.tex` — Target ±0,5 halaman / ±200–250 kata)
- *Diisi sendiri oleh penulis.*

### Bagian 5: Kesimpulan (`Makalah/5_kesimpulan.tex` — Target ±0,5 halaman / ±200–250 kata)
- Paragraf 1: Jawaban ringkas dan tegas atas kedua rumusan masalah.
- Paragraf 2: Tuntutan etis-praktis bagi tata kelola perusahaan (transparansi, larangan ADM eksklusif dalam pemutusan kerja, pemulihan dialog manusiawi) dan tanggung jawab moral perancang sistem informatika.

### Daftar Pustaka (`referensi.bib` — Target ±0,5 halaman)
- Dicetak otomatis oleh `biblatex` dari sumber-sumber `Docs/` yang dikutip di teks.

---

## 5. Tahapan Kerja Bertahap (Step-by-Step Review)
*Setiap tahap wajib diajukan drafnya terlebih dahulu dan mendapat persetujuan eksplisit sebelum ditulis ke berkas:*
- [x] **Tahap 1:** Mempelajari bagian relevan `Docs/laborem_exercens_EN.md` dan menyusun `referensi.bib` (12 sumber `Docs/`).
- [ ] **Tahap 2:** Menyusun draf `Makalah/1_pendahuluan.tex` (±1 hlm.).
- [ ] **Tahap 3:** Menyusun draf `Makalah/2_kerangka_teologis.tex` (±1,5 hlm.).
- [ ] **Tahap 4:** Menyusun draf `Makalah/3_pembahasan.tex` (±2 hlm.).
- [ ] **Tahap 5:** Menyusun draf `Makalah/5_kesimpulan.tex` (±0,5 hlm.).
- [ ] **Tahap 6:** Kompilasi penuh `paper.pdf`, verifikasi panjang ±6 halaman, audit EYD V, dan peninjauan `BACKLOG.md`.
