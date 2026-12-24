# PLAN CHATGPT — Pengembangan Modul 2 dan Modul 3 MPPL

**Tujuan dokumen:** Menjadi panduan kerja ChatGPT saat membantu merevisi Modul 2 dan Modul 3 praktikum Manajemen Proyek Perangkat Lunak (MPPL), agar materi lebih konseptual, saling terhubung, dan tetap mempertahankan kegiatan praktikum pada modul lama.

**Sumber utama yang harus dijadikan acuan:**
- `Modul 1 - Inisiasi Proyek & Pengaturan Jira(1).pdf` — Modul 1 revisi terbaru, **Versi 2.1, Januari 2027**. Ini menjadi acuan utama untuk bahasa, format, komposisi tim, istilah, artefak, dan kesinambungan Modul 2–3.
- `Modul 1.pdf` — Modul 1 versi sebelumnya (Version 2.0, January 2026); gunakan hanya untuk membandingkan perubahan bila diperlukan, bukan sebagai acuan utama.
- `Modul 2.pdf` — Modul 2: *Cost Estimation & Product Backlog* (Version 2.0, January 2026).
- `Modul 3.pdf` — Modul 3: *Sprint Planning & Scheduling* (Version 2.0, January 2026).
- `1a666c0baa457f0d4c6f8679afce187a10957module.pdf` — *PMBOK® Guide – Seventh Edition and The Standard for Project Management* (2021).




## 1. Prinsip utama revisi

1. **Jangan merombak struktur praktikum lama.** Pertahankan tema utama, urutan kegiatan, tutorial Jira, jumlah aktivitas, keluaran pokok, dan bentuk penilaian selama tidak ada masalah substansial.
2. **Perkaya teori sebelum praktik.** Tambahkan penjelasan konsep, alasan penggunaan metode, hubungan antarartefak, asumsi, batasan, dan contoh singkat. Mahasiswa tidak cukup hanya mengikuti langkah tutorial.
3. **Pertahankan tugas inti.** Modul 2 tetap menghasilkan estimasi awal dan Product Backlog. Modul 3 tetap menghasilkan estimasi Story Points dan Sprint 1 yang aktif di Jira.
4. **Bangun kesinambungan artefak.** Setiap modul harus menggunakan hasil modul sebelumnya sebagai masukan, bukan membuat proyek atau dokumen baru yang terpisah.
5. **Bedakan konsep PMBOK dari praktik Scrum/Jira.** PMBOK menjadi kerangka pemahaman manajemen proyek; Scrum menjelaskan kerangka kerja iteratif; Jira adalah alat untuk mengelola artefak dan alur kerja. Jangan menulis seolah-olah PMBOK mewajibkan Jira, Scrum, atau COCOMO.
6. **Jaga kedalaman materi tetap proporsional.** Modul ditujukan untuk praktikum mahasiswa. Hindari memasukkan seluruh isi PMBOK atau teori manajemen proyek yang tidak langsung mendukung tugas.
7. **Gunakan istilah secara konsisten.** Ikuti gaya Modul 1 Versi 2.1: penjelasan utama dalam Bahasa Indonesia dengan istilah teknis bahasa Inggris yang lazim, lalu beri padanan/definisi saat pertama kali digunakan. Jangan kembali ke gaya naskah penuh bahasa Inggris pada Modul 2–3 kecuali ada arahan baru.
8. **Ikuti konteks tim Modul 1 terbaru.** Asumsikan kelompok beranggotakan 4–5 mahasiswa dan menggunakan lima peran fungsional (Manager, Initiator, Planner, Executor, Closing Role), dengan satu peran ganda diperbolehkan untuk kelompok beranggotakan empat orang. Jangan memakai lagi ketentuan lama maksimal tiga anggota.

## 2. Penilaian terhadap rencana awal

### 2.1 Arah yang sudah tepat

- Mempertahankan alur besar Modul 1 sampai Modul 6 merupakan keputusan yang baik. Urutan inisiasi proyek → perencanaan ruang lingkup dan estimasi → perencanaan Sprint → desain/prototipe → dokumentasi → monitoring dan penutupan sudah membentuk perjalanan proyek yang mudah diikuti.
- Penguatan Modul 2 melalui estimasi biaya, anggaran, dan backlog sesuai dengan *Planning Performance Domain* PMBOK 7.
- Mempertahankan Story Points, Planning Poker, time-boxing, dan Sprint Planning pada Modul 3 juga tepat. Materi ini selaras dengan perencanaan adaptif dalam PMBOK 7.
- Gagasan menghubungkan hasil perencanaan dengan pengukuran di modul berikutnya merupakan benang merah yang penting.

### 2.2 Koreksi yang perlu dilakukan

**A. COCOMO bukan materi baru pada Modul 2.** Modul 2 versi lama sudah memiliki penjelasan software estimation, tiga project mode (Organic, Semi-Detached, Embedded), rumus Effort/Time/People, tabel koefisien, dan studi kasus Library System. Karena itu, tandai COCOMO sebagai **[tetap — diperdalam]**, bukan `[baru]`.

**B. Estimasi biaya tenaga kerja juga sudah mulai ada.** Studi kasus Modul 2 telah menghitung biaya dengan mengalikan Person-Month dan asumsi gaji bulanan. Penambahan yang diperlukan adalah menjelaskan asumsi tarif, komponen anggaran, ketidakpastian, dan hubungan estimasi biaya dengan *cost baseline* serta *reserves*.

**C. Story Points dan Planning Poker sudah ada pada Modul 3.** Materi lama sudah menjelaskan estimasi relatif, Fibonacci, konsensus Planning Poker, time-boxing, prioritas backlog, dan konfigurasi Active Sprint. Jadi tandai sebagai **[tetap — diperdalam]** atau **[revisi ringan]**, bukan materi baru.

**D. Jangan menyebut COCOMO sebagai metode yang hanya cocok untuk Waterfall.** COCOMO I adalah model estimasi parametrik berbasis ukuran perangkat lunak (KLOC), yang dapat digunakan sebagai estimasi makro dengan asumsi dan keterbatasan yang dinyatakan secara jelas. Dalam alur Agile, posisikan COCOMO sebagai gambaran awal *effort/duration/staffing* tingkat proyek, bukan sebagai pengganti estimasi relatif per User Story.

**E. Product Backlog tidak otomatis sama dengan Scope Baseline formal.** Dalam PMBOK 7, proyek adaptif dapat menguraikan tema/Epic menjadi fitur dan User Stories yang dikelola sebagai backlog serta disempurnakan secara bertahap. Sementara itu, istilah *Scope Baseline* dalam artefak PMBOK merujuk pada baseline lingkup yang disetujui dalam konteks tertentu, bukan sekadar daftar backlog yang terus berkembang. Gunakan istilah **initial product scope / initial Product Backlog** dan jelaskan keterkaitannya dengan batas In-Scope/Out-of-Scope pada Project Charter.

**F. Hindari mencampur kerangka PMBOK edisi ke-6 dan ke-7.** *Five Process Groups* dan *Ten Knowledge Areas* adalah struktur yang dikenal dari PMBOK edisi ke-6. Jika modul menyatakan selaras dengan PMBOK 7, utamakan 12 prinsip dan 8 *Performance Domains*. Kerangka edisi ke-6 boleh disebut sebagai konteks historis/perbandingan bila memang diperlukan, bukan dijadikan struktur utama PMBOK 7.

**G. Jangan mengubah nilai Story Points menjadi Person-Month secara langsung.** COCOMO dan Story Points mengukur hal yang berbeda dan digunakan pada tingkat perencanaan yang berbeda. Konversi ke durasi/biaya membutuhkan data empiris tim, misalnya velocity dan burn rate yang telah diamati, serta tetap memiliki ketidakpastian.


---

### 2.3 Tinjauan Modul 1 terbaru — Versi 2.1 (Januari 2027)

Modul 1 Versi 2.1 menjadi fondasi langsung bagi revisi Modul 2 dan Modul 3. Perubahan yang harus dipertahankan dalam rencana lanjutan:

- **Bahasa dan tampilan:** modul ditulis dalam Bahasa Indonesia, dengan istilah teknis Inggris dipertahankan. Modul 2 dan 3 sebaiknya mengikuti gaya ini agar terasa sebagai satu rangkaian.
- **Komposisi tim:** kelompok terdiri dari 4–5 mahasiswa. Lima peran fungsionalnya adalah Manager, Initiator, Planner, Executor, dan Closing Role. Kelompok empat orang boleh menggabungkan dua peran pada satu anggota dengan batas tanggung jawab yang tetap jelas.
- **Keluaran inisiasi:** Business Case, Project Charter, Stakeholder Analysis/Stakeholder Mapping, serta workspace Jira berbasis Scrum (Company-managed).
- **Batas proyek:** Project Charter menetapkan Project Goal dan batas In-Scope/Out-of-Scope. Modul 2 harus menggunakan batas ini sebagai acuan saat merinci Epic dan User Story.
- **Konteks Jira:** bagian hierarki pekerjaan di halaman 23 menjelaskan Project/Space, Epic, User Story, Task/Sub-task, dan Bug. Modul 2 melanjutkan struktur ini, bukan mengajarkan ulang dari awal.
- **Peran Planner:** halaman 12 menghubungkan peran Planner dengan pemecahan Epic, Story Points, jadwal Sprint, estimasi biaya, dan risiko. Modul 2 dan 3 dapat mengaktifkan tanggung jawab ini secara bertahap: estimasi COCOMO/biaya pada Modul 2, lalu Story Points dan Sprint Planning pada Modul 3.

#### Catatan konsistensi yang perlu ditandai untuk peninjauan Modul 1

1. **Five Process Groups dan PMBOK 7 (halaman 6–8).** Naskah mengaitkan Initiating, Planning, Executing, Monitoring & Controlling, dan Closing serta infografis “5 Process Group” dengan PMBOK Edisi ke-7. Agar akurat, jelaskan bahwa 12 prinsip dan 8 Performance Domains adalah struktur utama PMBOK 7, sedangkan Five Process Groups adalah kerangka proses yang dikenal dari pendekatan edisi sebelumnya/PMBOK 6 dan dapat disebut sebagai gambaran siklus manajerial umum. Jangan menyebut Five Process Groups sebagai salah satu dari delapan domain atau struktur inti PMBOK 7.
2. **Stakeholder Analysis disebut sebagai keluaran, tetapi belum dijabarkan sebagai tugas khusus.** Pendahuluan halaman 4 dan tabel peran halaman 13 menyebut Stakeholder Analysis/Mapping, tetapi Objectives/Module Targets, aktivitas halaman 25, dan rubrik halaman 26 belum secara eksplisit meminta atau menilai artefak tersebut. Tentukan salah satu: tambahkan identifikasi/pemetaan stakeholder secara ringkas ke Activity 2 dan rubrik, atau nyatakan bahwa pemetaan stakeholder merupakan bagian dari dokumentasi inisiasi yang tidak menjadi deliverable penilaian tersendiri. Modul 2–3 jangan mengasumsikan ada stakeholder register lengkap sebelum hal ini dipastikan.
3. **Rubrik Modul 1 meminta minimal 1 Epic dan User Stories, tetapi Activity 2 belum secara eksplisit menginstruksikan pembuatannya.** Agar rubrik dapat dikerjakan, tambahkan langkah pembuatan backlog awal: minimal satu Epic beserta satu atau lebih User Stories awal yang diturunkan dari kebutuhan klien dan masih dapat disempurnakan. Modul 2 kemudian mengembangkan backlog tersebut menjadi minimal 3 Epics dan 10 User Stories; ini merupakan perluasan, bukan pengulangan.
4. **Company-managed belum dipastikan secara operasional.** Target Modul 1 menyebut Company-managed, tetapi tutorial halaman 20 menyatakan pemilihan itu hanya dilakukan bila pilihan muncul. Jika Company-managed memang wajib, tambahkan cara memverifikasi tipe proyek atau prosedur alternatif ketika pilihan tidak muncul; jangan menginstruksikan mahasiswa mengabaikan syarat wajib tanpa verifikasi.
5. **Judul Activity 2 (halaman 25) sama dengan Activity 1.** Pertimbangkan mengganti menjadi “Inisiasi Proyek Berbasis Klien Nyata” atau judul lain yang membedakan akuisisi klien dan penyusunan dokumen.
6. **Tanggal versi pada sampul** tertulis Januari 2027. Cocokkan dengan jadwal penerbitan resmi sebelum finalisasi.

Catatan di atas merupakan rekomendasi konsistensi dan penyuntingan. Jangan mengubah ketentuan Modul 1 secara sepihak ketika menulis Modul 2–3; minta arahan instruktur bila keputusan kurikulum belum ditetapkan.

---

## 3. Benang merah pembelajaran Modul 1–3

| Tahap | Pertanyaan utama | Artefak/hasil | Dipakai oleh modul berikutnya |
|---|---|---|---|
| **Modul 1 — Inisiasi Proyek & Pengaturan Jira (Versi 2.1)** | Mengapa proyek perlu dibuat, siapa yang berkepentingan, dan apa mandat awalnya? | Business Case, Project Charter, In-Scope/Out-of-Scope, identifikasi stakeholder (bila ditetapkan sebagai output), tim 4–5 orang, Jira Scrum Company-managed, serta backlog awal (minimal 1 Epic + Story sesuai rubrik saat ini) | Modul 2 memvalidasi batas proyek, mengembangkan backlog awal menjadi struktur kebutuhan yang lebih lengkap, dan membuat estimasi awal usaha/biaya. |
| **Modul 2 — Cost Estimation & Product Backlog** | Apa saja yang perlu dibuat, seberapa besar perkiraan usaha/biayanya, dan bagaimana kebutuhan dipecah? | Asumsi KLOC, hasil COCOMO, estimasi biaya awal, minimal 3 Epics dan 10 User Stories, Acceptance Criteria, backlog Jira | Modul 3 memakai User Stories dan prioritas dari Modul 2 sebagai bahan Planning Poker dan pemilihan Sprint Backlog. |
| **Modul 3 — Sprint Planning & Scheduling** | Pekerjaan mana yang paling bernilai dan realistis dikerjakan dalam satu Sprint? | Story Points, hasil Planning Poker, Sprint Goal, Sprint Backlog, Sprint 1 Active di Jira | Modul 4 dapat memakai User Stories, Acceptance Criteria, dan Sprint Goal untuk menentukan alur serta prototipe yang perlu divalidasi. |

**Alur ringkas:** Business Case → Project Charter dan batas In-Scope/Out-of-Scope → identifikasi stakeholder serta backlog awal di Jira → estimasi makro biaya/usaha dan pengembangan Epic/User Story di Modul 2 → Story Points relatif → prioritas, dependensi, dan kapasitas → Sprint Goal dan Sprint Backlog di Modul 3.

---

## 4. Rencana pengembangan Modul 2

### 4.1 Identitas dan fokus

**Judul dipertahankan:** `MODULE 2 — COST ESTIMATION & PRODUCT BACKLOG`

Fokus modul adalah melanjutkan Business Case, Project Charter, batas In-Scope/Out-of-Scope, workspace Jira, dan backlog awal (jika telah dibuat sesuai rubrik Modul 1 Versi 2.1) menjadi perkiraan usaha/biaya serta struktur kebutuhan produk yang lebih lengkap dan dapat dikelola di Jira. Modul ini menjadi jembatan dari **inisiasi** ke **perencanaan**. Gunakan kelompok 4–5 mahasiswa dan pembagian lima peran fungsional sesuai Modul 1 terbaru.

### 4.2 Materi lama yang harus dipertahankan

- *The Science of Estimation (COCOMO)*.
- Pemilihan mode Organic, Semi-Detached, dan Embedded.
- Rumus Effort, Time, dan People beserta tabel koefisien.
- Studi kasus Library System.
- *Agile Requirements Engineering*.
- Hierarki Epic dan User Story pada Jira.
- Format User Story `As a [Role], I want to [Action], so that [Benefit]`.
- Prinsip INVEST.
- Acceptance Criteria.
- Activity 1 (practicum/guided setup), Activity 2 (assignment/digital execution), dan Assessment Rubric.

### 4.3 Penguatan materi yang disarankan

#### A. Pengantar: From Project Initiation to Planning `[baru — singkat]`

Jelaskan hubungan input Modul 1 dan tujuan Modul 2:
- Business Case menjelaskan masalah, kebutuhan bisnis, manfaat, serta alasan proyek dilakukan.
- Project Charter memberi otorisasi dan batas awal proyek, termasuk tujuan dan In-Scope/Out-of-Scope.
- Stakeholder Analysis/Mapping dapat membantu mengenali pihak yang menerima manfaat, memberi persetujuan, atau memengaruhi kebutuhan; gunakan artefak ini sebagai input jika benar-benar diwajibkan/dikumpulkan pada Modul 1.
- Jira pada Modul 1 sudah disiapkan sebagai ruang kerja Scrum Company-managed. Apabila Activity 2 atau rubrik Modul 1 meminta backlog awal, lanjutkan dari Epic dan Stories awal tersebut.
- Modul 2 menerjemahkan informasi tersebut menjadi perkiraan usaha/biaya dan kebutuhan produk yang lebih terstruktur.
- Perencanaan bersifat *progressive elaboration*: tingkat detail dan akurasi estimasi meningkat ketika informasi bertambah.

#### B. Estimation Fundamentals and Uncertainty `[baru — konsep pendamping COCOMO]`

Tambahkan pemahaman bahwa estimasi adalah perkiraan kuantitatif atas effort, duration, cost, people, atau resources. Jelaskan:
- Perbedaan *effort* (volume usaha), *duration* (rentang waktu kalender), *people* (kebutuhan tenaga), dan *cost* (nilai uang).
- Estimasi awal memiliki rentang dan tingkat keyakinan yang lebih lebar karena kebutuhan, risiko, dan ukuran produk belum sepenuhnya diketahui.
- Estimasi bukan janji angka pasti; asumsi dan sumber perkiraan harus dituliskan.
- Secara umum terdapat pendekatan estimasi seperti analogous, parametric, dan bottom-up. COCOMO dipakai sebagai contoh estimasi parametrik berbasis KLOC.

Jaga penjelasan ini tetap ringkas agar fokus utama tetap pada COCOMO yang telah ada.

#### C. COCOMO I `[tetap — diperdalam]`

Pertahankan teori, rumus, koefisien, dan studi kasus yang ada. Tambahkan:
- Alasan memilih mode proyek dan bukti/asumsi yang mendukungnya.
- Cara memperoleh perkiraan KLOC dari fitur atau modul, serta keterbatasan perkiraan sebelum kode dibuat.
- Asumsi yang digunakan dan faktor yang dapat mengubah hasil.
- Interpretasi hasil: Person-Month adalah total usaha, bukan durasi kalender; durasi dan rekomendasi jumlah orang dihitung terpisah.
- Tegaskan bahwa hasil COCOMO adalah estimasi awal tingkat proyek dan perlu diperbarui ketika informasi/hasil aktual tersedia.

Jangan mengganti COCOMO dengan metode lain dan jangan menghapus perhitungan yang sudah menjadi tugas lama.

#### D. From Effort Estimate to Project Budget `[baru — perluasan dari studi kasus]`

Kembangkan perhitungan biaya tenaga kerja yang sudah muncul di studi kasus:
- Biaya tenaga kerja awal = Effort (Person-Month) × asumsi biaya tenaga kerja per Person-Month.
- Jelaskan sumber asumsi tarif (misalnya asumsi gaji/biaya bulanan yang ditetapkan untuk latihan) dan keterbatasan angka tersebut.
- Perkenalkan susunan anggaran PMBOK 7 secara konseptual: **Work Cost Estimates → Cost Baseline (termasuk Contingency Reserve) → Project Budget (ditambah Management Reserve)**.
- *Contingency Reserve* berkaitan dengan respons terhadap risiko yang telah diidentifikasi/ketidakpastian yang direncanakan.
- *Management Reserve* disediakan untuk pekerjaan tak terduga yang masih berada dalam lingkup proyek; pengelolaannya mengikuti tata kelola organisasi/sponsor.
- Jangan menetapkan persentase cadangan sebagai aturan universal. Apabila latihan membutuhkan persentase sederhana, nyatakan bahwa angka tersebut adalah asumsi instruktur untuk studi kasus, bukan ketentuan baku PMBOK.

Untuk level praktikum, cukup minta mahasiswa menunjukkan asumsi dan alasan perhitungan. Tidak perlu menambah tugas penganggaran kompleks.

#### E. From Project Charter to Product Backlog `[baru — konsep penghubung]`

Jelaskan bagaimana kebutuhan bisnis dan batas lingkup dari Charter diterjemahkan menjadi backlog:
- Tema/kapabilitas besar dapat dipecah menjadi Epic, kemudian fitur/User Stories, lalu Task/Sub-task bila dibutuhkan.
- Epic dan User Story harus dapat ditelusuri ke tujuan atau kebutuhan bisnis pada Business Case/Charter.
- Product Backlog adalah daftar kebutuhan yang dapat diperinci dan diprioritaskan ulang; bukan daftar yang harus dianggap beku sejak awal.
- In-Scope/Out-of-Scope tetap menjadi batas acuan untuk mencegah penambahan fitur tanpa pertimbangan dampaknya.

Gunakan hierarki dan contoh Jira yang sudah ada. Tidak perlu meminta mahasiswa membuat WBS formal baru apabila hal tersebut tidak termasuk tugas lama.

#### F. Acceptance Criteria vs Definition of Done `[revisi konseptual]`

Modul 2 sudah memiliki subbab `Acceptance Criteria and Definition of Done`, tetapi uraian saat ini terutama memberi contoh Acceptance Criteria. Perjelas perbedaannya:
- **Acceptance Criteria:** kondisi spesifik pada suatu User Story agar kebutuhan tersebut diterima.
- **Definition of Done (DoD):** standar kualitas umum yang harus dipenuhi oleh hasil pekerjaan/increment sebelum dinyatakan selesai.

Gunakan contoh sederhana dan konsisten dengan studi kasus. Hindari menyamakan Acceptance Criteria dan DoD.

### 4.4 Struktur bab yang direkomendasikan

Struktur ini menjaga urutan modul lama sambil menambah penghubung konsep:

1. **THE SCIENCE OF ESTIMATION (COCOMO)**
   - 1.1 Understanding Software Estimation and Uncertainty `[diperkaya]`
   - 1.2 Determining the Project Mode `[tetap]`
   - 1.3 The COCOMO Formula `[tetap]`
   - 1.4 Case Study: The Library System `[tetap dan diperkaya]`
   - 1.5 From Effort Estimation to Project Budget `[baru]`
2. **AGILE REQUIREMENTS ENGINEERING**
   - Pengantar: From Project Charter to Product Backlog `[baru, singkat]`
   - 2.1 Agile Requirement Hierarchy in Jira `[tetap]`
   - 2.2 Writing User Stories for Practicum Projects `[tetap]`
   - 2.3 Acceptance Criteria and Definition of Done `[revisi konseptual]`

### 4.5 Kegiatan praktikum dan penugasan

**Pertahankan dua aktivitas yang sudah ada.** Jangan menggantinya dengan proyek atau deliverable baru.

**Activity 1 — Practicum: Planning and Guided Setup**
- Gunakan Business Case dan Project Charter dari Modul 1 Versi 2.1, termasuk batas In-Scope/Out-of-Scope yang telah disepakati.
- Gunakan hasil Stakeholder Analysis/Mapping apabila artefak tersebut diwajibkan dan telah tersedia.
- Gunakan Epic/User Stories awal dari Jira Modul 1 sebagai bahan pengembangan, bukan membuat proyek atau workspace baru.
- Tetap lakukan Strategic Breakdown, COCOMO Exploration, dan Initial Requirement Drafting.
- Perluas lembar kerja dengan kolom: alasan pemilihan mode, asumsi KLOC, Effort, Time, People, asumsi tarif Person-Month, biaya tenaga kerja, risiko utama, serta alasan cadangan biaya bila digunakan.
- Minta mahasiswa menuliskan 1–2 asumsi/risiko yang paling memengaruhi estimasi.

**Activity 2 — Assignment: Digital Execution and Demonstration**
- Tetap finalisasi Epics dan User Stories di Jira.
- Konsistenkan target **minimal 3 Epics dan 10 User Stories** di seluruh bagian modul.
- Pastikan Stories tertaut pada Epic yang tepat, ditulis dari perspektif pengguna, memiliki prioritas, dan memiliki Acceptance Criteria.
- Perjelas bahwa target Modul 2 (minimal 3 Epics dan 10 User Stories) merupakan backlog yang sudah dikembangkan dari backlog awal Modul 1 (rubrik Modul 1 saat ini menyebut minimal 1 Epic beserta Stories terkait).
- Mahasiswa mempertahankan asumsi KLOC, hasil COCOMO, serta logika perkiraan biaya saat demonstrasi.

**Keluaran akhir Modul 2:**
1. Lembar estimasi COCOMO dan asumsi biaya awal.
2. Struktur Jira berisi minimal 3 Epics dan 10 User Stories yang saling terhubung.
3. Acceptance Criteria untuk User Stories yang dibuat.
4. Penjelasan singkat hubungan Business Case/Charter dengan backlog.

### 4.6 Koreksi konsistensi dan penilaian Modul 2

Ada ketidaksesuaian di modul lama:
- *Module Targets* menyebut minimal 3 Epics dan 10 User Stories.
- *Activity 2* menyebut minimal 1 Epic dengan Stories terkait.
- Rubric juga mengacu pada minimal 3 Epics dan 10 User Stories.

Samakan instruksi Activity 2 dengan Module Targets dan Rubric: **minimal 3 Epics dan 10 User Stories**. Pertahankan pembobotan rubric yang ada (Individual 30%, Group 70%) kecuali ada arahan resmi lain. Tambahkan penilaian atas asumsi/rasional estimasi dan pemahaman AC vs DoD ke kriteria yang sudah tersedia, bukan dengan membuat kategori penilaian baru yang terlalu banyak.

---

## 5. Rencana pengembangan Modul 3

### 5.1 Identitas dan fokus

**Judul dipertahankan:** `MODULE 3 — SPRINT PLANNING & SCHEDULING`

Fokus modul adalah mengubah backlog dan prioritas dari Modul 2 menjadi estimasi relatif dan rencana kerja satu Sprint. Modul ini menjadi jembatan dari **scope/backlog planning** ke **schedule planning adaptif**. Gunakan tim 4–5 mahasiswa dengan lima peran fungsional Modul 1; peran Planner memimpin estimasi dan perencanaan, sedangkan seluruh anggota yang mengerjakan/memahami pekerjaan ikut memberi estimasi.

### 5.2 Materi lama yang harus dipertahankan

- *The Art of Estimation (Story Points)*.
- Pergeseran dari estimasi jam ke estimasi effort relatif.
- Fibonacci Sequence dan Planning Poker.
- Time-boxing.
- Prioritization dan pemilihan item dari Product Backlog ke Sprint Backlog.
- Operasional Jira: Create Sprint, konfigurasi Sprint, Start Sprint, dan Active Sprint Board.
- Activity 1 (Planning Poker & Estimation), Activity 2 (Jira Sprint Setup & Activation), serta Assessment Rubric.

### 5.3 Penguatan materi yang disarankan

#### A. Two Levels of Estimation: COCOMO vs Story Points `[baru — penghubung Modul 2]`

Jelaskan hubungan dan perbedaannya:
- COCOMO pada Modul 2 memberikan estimasi makro tingkat proyek berdasarkan perkiraan ukuran perangkat lunak (KLOC), lalu menghitung effort, duration, dan staffing.
- Story Points pada Modul 3 adalah estimasi relatif untuk membandingkan ukuran/effort User Story dalam konteks tim yang sama.
- Story Points bersifat relatif dan tidak memiliki konversi universal ke jam, Person-Month, atau rupiah.
- Hasil aktual Sprint dapat menjadi data untuk memperbarui prediksi pada iterasi berikutnya.

Tujuannya bukan mengadu kedua metode, tetapi menunjukkan bahwa keduanya menjawab pertanyaan perencanaan yang berbeda.

#### B. Story Points, Fibonacci, and Reference Story `[tetap — diperdalam]`

Pertahankan definisi bahwa Story Points mempertimbangkan kombinasi kompleksitas, volume pekerjaan, dan ketidakpastian. Tambahkan:
- Gunakan satu *reference story* yang dipahami tim untuk menjadi pembanding.
- Jelaskan mengapa skala Fibonacci mengurangi kesan presisi palsu ketika ukuran pekerjaan semakin besar.
- Konsistenkan daftar nilai di teori dan aktivitas. Teori memuat `1, 2, 3, 5, 8, 13`, sedangkan Activity 1 saat ini hanya menuliskan `1, 2, 3, 5, 8`. Gunakan daftar yang sama di keduanya atau jelaskan batas skala yang digunakan.
- User Story yang terlalu besar atau terlalu tidak jelas perlu dipecah/diperjelas sebelum estimasi, bukan sekadar diberi angka besar.

#### C. Planning Poker as Collaborative Estimation `[tetap — diperkuat]`

Pertahankan proses estimasi mandiri, pengungkapan nilai secara bersamaan, pembahasan perbedaan, dan konsensus. Tambahkan peran diskusi: anggota yang memberi nilai tertinggi/rendah menjelaskan asumsi teknis atau ketidakpastian yang dilihat. Hasil diskusi harus meningkatkan pemahaman bersama, bukan sekadar memilih angka tengah.

#### D. Capacity, Velocity, and Forecasting `[baru — penghubung penting]`

Modul mencantumkan Velocity sebagai keyword dan menggunakan konsep kapasitas tim, tetapi belum menjelaskan cara memahaminya. Tambahkan uraian sederhana:
- **Capacity** adalah ketersediaan nyata tim untuk Sprint tertentu (jumlah anggota, waktu efektif, jadwal kuliah, dan tanggung jawab lain).
- **Velocity** adalah jumlah Story Points dari pekerjaan yang benar-benar selesai dan diterima dalam satu Sprint, berdasarkan cara pengukuran tim tersebut.
- Pada Sprint pertama, tim belum memiliki velocity historis. Gunakan kapasitas dan pertimbangan realistis sebagai dasar pemilihan awal; jangan berpura-pura bahwa velocity sudah diketahui.
- Setelah Sprint selesai, data hasil aktual dapat digunakan untuk memperbaiki perkiraan Sprint berikutnya.
- Jangan menyatakan bahwa satu Story Point setara dengan sejumlah jam tertentu.

Tidak perlu menambah perhitungan velocity kompleks pada modul ini; cukup memberi landasan untuk topik pengukuran di modul berikutnya.

#### E. Time-boxing, Sprint Goal, and Adaptive Planning `[tetap — diperjelas]`

Pertahankan durasi Sprint praktikum dua minggu sesuai rancangan lama. Perkuat konsep berikut:
- Time-box membatasi durasi Sprint, bukan berarti seluruh Product Backlog menjadi beku.
- Sprint Goal menjelaskan hasil/tujuan yang ingin dicapai, bukan hanya daftar tugas.
- Item yang dipilih ke Sprint Backlog mempertimbangkan nilai bisnis, prioritas, dependensi, risiko, dan kapasitas tim.
- Selama Sprint, detail pekerjaan dapat diperjelas dan penyesuaian dilakukan secara kolaboratif selama tidak merusak Sprint Goal atau dilakukan sebagai penambahan scope tanpa kendali.
- Pada akhir time-box, backlog dan estimasi dapat ditinjau serta diprioritaskan ulang untuk iterasi selanjutnya.

Dengan demikian, hindari kalimat absolut bahwa seluruh scope Sprint tidak boleh berubah dalam kondisi apa pun. Tekankan stabilitas tujuan Sprint dan pengelolaan perubahan yang disiplin.

#### F. Prioritization and Dependencies `[tetap — dibuat operasional]`

Pertahankan kriteria business value dan technical dependencies. Tambahkan pertanyaan praktis:
- Story mana yang paling mendukung tujuan/benefit dari Business Case?
- Apakah ada Story yang menjadi prasyarat bagi Story lain?
- Apakah pekerjaan berisiko/menantang perlu diuji lebih awal?
- Apakah pilihan ini masih realistis terhadap kapasitas tim?

Tidak harus menambahkan metode prioritisasi baru yang rumit. Gunakan prioritas High/Medium/Low dari backlog Modul 2 sebagai titik awal.

### 5.4 Struktur bab yang direkomendasikan

1. **THE ART OF ESTIMATION (STORY POINTS)**
   - 1.1 The Shift from Hours to Relative Effort `[diperdalam]`
   - 1.2 Fibonacci Sequence and Planning Poker `[tetap dan diperdalam]`
   - 1.3 From Project-Level Estimate to Team Capacity `[baru, singkat]`
2. **SPRINT PLANNING MECHANICS**
   - 2.1 The Concept of Time-boxing and Sprint Goal `[diperdalam]`
   - 2.2 Strategic Backlog Selection, Dependencies, and Capacity `[diperdalam]`
   - 2.3 Operational Workflow in Jira `[tetap]`

### 5.5 Kegiatan praktikum dan penugasan

**Pertahankan Activity 1 dan Activity 2 berikut keluaran utamanya.**

**Activity 1 — Practicum: Planning Poker & Estimation**
- Gunakan User Stories yang telah dibuat dan diprioritaskan pada Modul 2, bukan membuat backlog baru.
- Tinjau kejelasan Story dan Acceptance Criteria sebelum memberi poin.
- Lakukan Planning Poker menggunakan skala Fibonacci yang sudah disepakati.
- Gunakan reference story dan bahas perbedaan nilai.
- Simpan nilai akhir serta alasan singkat untuk Story dengan perbedaan estimasi yang besar.
- Pastikan semua User Stories dalam backlog memperoleh Story Point sesuai tuntutan modul lama.

**Activity 2 — Assignment: Jira Sprint Setup & Activation**
- Masukkan Story Point ke field Jira.
- Buat Sprint 1 dan pilih Stories dengan prioritas, business value, dependensi, serta kapasitas tim sebagai dasar.
- Tetapkan Sprint Name, durasi dua minggu, tanggal mulai/selesai, dan Sprint Goal.
- Pastikan Sprint 1 berstatus Active dan item terpilih tampil pada Active Sprint Board.
- Minta tim menjelaskan mengapa jumlah Story Points yang dipilih realistis, terutama karena Sprint 1 belum memiliki velocity historis.

**Keluaran akhir Modul 3:**
1. Seluruh User Stories memiliki Story Point.
2. Catatan hasil Planning Poker dan alasan estimasi yang diperlukan.
3. Sprint Goal dan daftar Sprint Backlog untuk Sprint 1.
4. Sprint 1 berstatus Active di Jira, dengan tanggal dan durasi sesuai ketentuan praktikum.

### 5.6 Koreksi konsistensi dan penilaian Modul 3

- Rubric saat ini memakai label komponen **“Charter”** untuk menilai kelengkapan dan kewajaran Story Points. Ganti label tersebut menjadi **“Story Point Estimation”** atau **“Estimation Quality”** agar tidak tertukar dengan Project Charter dari Modul 1.
- Masukkan ke kriteria *Sprint Setup* penilaian Sprint Goal dan kesesuaian kapasitas, tanpa harus mengubah bobot total Individual 30% dan Group 70%.
- Kriteria *Priority Logic* dapat tetap digunakan, tetapi pertegas bahwa alasan prioritas harus mengacu pada business value, dependency, risiko, dan kapasitas tim.
- Ada kalimat pada Activity 1 yang meminta tim menyepakati “price”/difficulty setiap ticket **sebelum memasuki laboratorium**, padahal aktivitas tersebut bertujuan melakukan Planning Poker secara kolaboratif. Ubah menjadi persiapan membawa daftar User Stories yang siap diestimasi; proses pemberian nilai dan konsensus dilakukan dalam sesi praktikum.

---

## 6. Referensi PMBOK 7 yang paling relevan

Gunakan referensi berikut sebagai landasan konsep, bukan untuk menambah teori yang tidak diperlukan:

- **Planning Performance Domain, Section 2.4** — perencanaan berlangsung sejak awal dan dapat diperbarui seiring berkembangnya informasi.
- **Section 2.4.2.1, Delivery (sekitar halaman cetak 54)** — pada pendekatan iteratif/incremental, tema atau Epic dapat diuraikan menjadi fitur, User Stories, dan backlog items.
- **Section 2.4.2.2, Estimating (sekitar halaman cetak 55–58)** — estimasi effort, duration, cost, people dan resources; estimasi awal memiliki ketidakpastian lebih tinggi; Planning Poker dan Story Points merupakan bentuk relative estimating.
- **Section 2.4.2.3, Schedules (sekitar halaman cetak 58–62)** — pendekatan jadwal dapat predictive atau adaptive; perencanaan adaptif menggunakan release/iteration planning dan time-box.
- **Section 2.4.2.4, Budget (sekitar halaman cetak 62–63)** — estimasi biaya diagregasi menjadi cost baseline; contingency reserve dan management reserve memiliki fungsi berbeda.
- **Measurement Performance Domain, Section 2.7 (terutama 2.7.2.3 Baseline Performance, sekitar halaman cetak 99–100)** — kinerja aktual dapat dibandingkan dengan rencana/baseline; data pengukuran digunakan untuk mengambil tindakan dan memperbarui prakiraan.

**Catatan akurasi:** COCOMO bukan metode yang ditentukan oleh PMBOK 7. Kaitkan COCOMO dengan konsep *parametric estimating* secara wajar. PMBOK 7 memberi konteks bahwa estimasi dapat menggunakan pendekatan yang berbeda, bergantung pada karakteristik dan pendekatan pengembangan proyek.

---

## 7. Hal yang tidak boleh dilakukan saat menyusun ulang modul

1. Jangan menghapus COCOMO, tabel koefisien, studi kasus, User Story, INVEST, Acceptance Criteria, Planning Poker, Fibonacci, time-boxing, atau tutorial Jira.
2. Jangan mengganti COCOMO dengan Story Points, atau menyamakan Person-Month dengan Story Points.
3. Jangan menamai seluruh Product Backlog sebagai Scope Baseline formal tanpa menjelaskan perbedaannya.
4. Jangan memperkenalkan Five Process Groups dan Ten Knowledge Areas sebagai struktur utama PMBOK 7.
5. Jangan membuat tugas wajib baru yang jauh lebih besar daripada dua aktivitas yang telah tersedia.
6. Jangan mengubah bobot rubric secara besar-besaran tanpa alasan dan arahan.
7. Jangan mengarang fitur Jira atau langkah antarmuka. Jika langkah UI perlu diperbarui, verifikasi terhadap versi Jira yang berlaku saat modul ditulis.
8. Jangan menambahkan angka persentase contingency reserve sebagai standar universal.
9. Jangan menulis bahwa velocity sudah diketahui sebelum ada data Sprint yang selesai.
10. Jangan mengulang materi Modul 1 secara panjang; cukup gunakan Business Case, Project Charter, batas In-Scope/Out-of-Scope, Jira Scrum Company-managed, serta Stakeholder Analysis/backlog awal bila benar-benar dihasilkan sebagai konteks/input.
11. Jangan memakai lagi aturan Modul 1 versi lama yang membatasi kelompok maksimal tiga anggota; Modul 1 Versi 2.1 menetapkan 4–5 anggota.
12. Jangan menyebut Stakeholder Analysis atau backlog awal sebagai luaran wajib yang sudah tersedia bila aktivitas dan ketentuan Modul 1 final belum secara eksplisit memintanya. Tandai sebagai hal yang perlu diselaraskan oleh penyusun Modul 1.

---

## 8. Checklist hasil revisi sebelum dianggap selesai

### Modul 2
- [ ] Tujuan dan target pembelajaran sesuai dengan isi teori dan aktivitas.
- [ ] Keterkaitan Business Case/Project Charter dari Modul 1 dijelaskan.
- [ ] COCOMO tetap utuh, dengan asumsi KLOC dan keterbatasan estimasi dijelaskan.
- [ ] Effort, duration, people, dan cost dibedakan dengan benar.
- [ ] Cost baseline, contingency reserve, management reserve, dan project budget dijelaskan tanpa menyamakan fungsinya.
- [ ] Epic/User Story/backlog dijelaskan sebagai dekomposisi kebutuhan yang dapat berkembang.
- [ ] Acceptance Criteria dibedakan dari Definition of Done.
- [ ] Target minimal 3 Epics dan 10 User Stories konsisten pada seluruh bagian.
- [ ] Dua aktivitas dan bentuk penilaian lama tetap dipertahankan.

### Modul 3
- [ ] Perbedaan COCOMO dan Story Points dijelaskan dengan jelas.
- [ ] Story Points dipahami sebagai ukuran relatif, bukan jam atau biaya.
- [ ] Skala Fibonacci konsisten di teori dan aktivitas.
- [ ] Planning Poker dijelaskan sebagai proses kolaboratif untuk mencapai pemahaman/konsensus.
- [ ] Capacity dibedakan dari velocity; Sprint 1 menggunakan perkiraan kapasitas, bukan velocity historis.
- [ ] Sprint Goal dijelaskan sebagai tujuan hasil, tidak hanya daftar tugas.
- [ ] Pemilihan Sprint Backlog mempertimbangkan business value, dependencies, risiko, dan kapasitas.
- [ ] Time-box Sprint dipertahankan, dengan penjelasan bahwa backlog dapat ditinjau ulang antar-iterasi.
- [ ] Dua aktivitas lama tetap dipertahankan dan tetap berujung pada Sprint 1 Active di Jira.
- [ ] Label “Charter” pada rubric diganti agar tepat untuk penilaian Story Points.

### Kesinambungan Modul 1–3
- [ ] Istilah dan keluaran Modul 1 Versi 2.1 digunakan secara konsisten.
- [ ] Ketentuan tim 4–5 mahasiswa dan lima peran fungsional digunakan; tidak ada sisa aturan lama maksimal tiga mahasiswa.
- [ ] Modul 2 menggunakan Business Case, Project Charter, batas In-Scope/Out-of-Scope, workspace Jira, dan output stakeholder/backlog awal hanya sejauh benar-benar diwajibkan di Modul 1; mahasiswa tidak diminta mengulang inisiasi.
- [ ] Modul 3 menggunakan backlog Modul 2, bukan membuat daftar kebutuhan baru.
- [ ] Keluaran Modul 3 dapat digunakan oleh Modul 4 untuk menentukan prototipe berdasarkan User Stories dan Acceptance Criteria.

---

## 9. Instruksi kerja untuk ChatGPT pada tahap penyusunan naskah

Saat diminta menulis revisi lengkap Modul 2 atau Modul 3:

1. Baca ulang file modul terkait dan `Modul 1 - Inisiasi Proyek & Pengaturan Jira(1).pdf` Versi 2.1 sebagai acuan terkini. Jika versi baru diunggah, gunakan versi paling baru. Gunakan dokumen asli sebagai dasar, bukan hanya rencana ini.
2. Tampilkan terlebih dahulu struktur revisi dan tandai setiap materi sebagai `[tetap]`, `[diperdalam]`, `[revisi]`, atau `[baru]`.
3. Tulis materi secara bertahap mengikuti urutan modul. Setiap konsep baru harus memiliki penjelasan sederhana, alasan pentingnya konsep, contoh kontekstual, dan hubungan ke aktivitas praktikum.
4. Pertahankan aktivitas lama dan edit instruksinya hanya untuk meningkatkan kejelasan, konsistensi target, dan kualitas pemahaman.
5. Periksa kembali konsistensi antara Objectives, Module Targets, isi teori, Activity 1, Activity 2, Required/Assessed Output, dan Assessment Rubric.
6. Gunakan PMBOK 7 secara akurat dan cantumkan bagian/halaman cetak yang relevan ketika membuat klaim berbasis buku.
7. Jangan mengasumsikan bahwa rencana ini menggantikan keputusan instruktur. Jika ada aturan praktikum yang berbeda, pertahankan ketentuan resmi dan tandai konflik untuk ditinjau.

**Hasil akhir yang diharapkan:** Modul 2 dan Modul 3 tetap terasa sebagai modul praktikum yang sama, tetapi mahasiswa memahami alasan di balik setiap perhitungan, artefak, keputusan prioritas, dan konfigurasi Jira—bukan sekadar mengikuti tutorial.
