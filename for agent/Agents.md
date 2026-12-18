# Rencana Induk Penyelarasan dan Pengembangan Modul MPPL 0–6

## Acuan Penyelarasan Materi Lama, Materi Tambahan, Kesinambungan Antarmodul, dan Operasional Praktikum

**Tujuan dokumen**\
Dokumen ini menjadi acuan bersama bagi seluruh penyusun Modul 0–6 agar revisi setiap modul tetap konsisten dengan alur praktikum MPPL,
mempertahankan materi lama yang masih relevan, serta menambahkan konsep
yang diperlukan tanpa mengubah fokus utama praktikum.

## 0. Arahan utama untuk seluruh penyusun modul (WAJIB DIBACA)

Dokumen ini merupakan **rencana induk penyelarasan Modul 0–6**. Gunakan sebagai sumber konteks ketika menyusun atau merevisi salah satu modul. Jangan membaca satu modul secara terpisah dari rangkaian praktikum.

### 0.1 Prinsip kesinambungan

1. Praktikum menggunakan **satu proyek kelompok yang berlanjut dari Modul 1 sampai Modul 6**. Jangan membuat proyek, workspace Jira, atau artefak baru yang tidak diminta oleh alur modul.
2. Setiap modul harus menyebutkan masukan dari modul sebelumnya dan keluaran yang akan digunakan modul berikutnya.
3. Pertahankan materi teknis lama yang masih relevan. Materi PMBOK/Agile ditambahkan sebagai penjelas konteks dan alasan praktik, bukan untuk menggusur kegiatan teknis.
4. Jangan menganggap usulan di dokumen rencana sebagai isi modul lama yang sudah terverifikasi. Bedakan dengan jelas antara **materi lama**, **rekomendasi baru**, dan **keputusan kurikulum yang masih perlu dikonfirmasi**.
5. Jika terdapat konflik antara modul lama dan ketentuan terbaru, gunakan versi resmi terbaru yang telah disepakati pengelola praktikum. Catat konflik dan jangan menyelesaikannya dengan asumsi.
6. Gunakan istilah, nama peran, ukuran kelompok, target tugas, tools, dan rubrik secara konsisten di seluruh modul.

### 0.2 Ketentuan lintas modul yang sudah diketahui

- **Ukuran kelompok terbaru: 4–5 mahasiswa.** Modul 0 versi 1.0 masih menyebut tepat 3 mahasiswa; ketentuan lama tersebut harus diperbarui agar selaras dengan Modul 1 terbaru.
- Modul 1 menggunakan lima peran: **Manager, Initiator, Planner, Executor, dan Closing Role**. Untuk kelompok beranggotakan 4 orang, satu anggota dapat memegang dua peran dengan tanggung jawab yang tetap dibedakan; untuk 5 orang, satu peran per anggota.
- Kelompok harus mengikuti kelas praktikum yang sesuai dengan pembagian resmi.
- Jira/workspace yang dibuat pada Modul 1 dilanjutkan pada modul berikutnya. Jangan meminta kelompok membuat workspace baru.
- Modul 3 menggunakan backlog dari Modul 2, Story Points, Planning Poker, Sprint Goal, Sprint Backlog, dan Sprint 1 aktif di Jira.
- Modul 4 melanjutkan User Story/Acceptance Criteria dan Sprint Backlog untuk merancang user flow, antarmuka, serta prototipe.
- Modul 6 versi PDF yang diperiksa membahas **Non-Functional Testing dan Performance Testing**. Jangan menggantinya menjadi Sprint Reporting/Project Closing hanya karena terdapat usulan lama di `plan.md` atau `plan1.md`.

### 0.3 Cara AI/penyusun lain menggunakan dokumen ini

Saat membantu menyusun modul, AI atau penyusun harus:

- Membaca bagian modul yang sedang dikerjakan beserta bagian kesinambungan Modul 1–6.
- Mengacu pada PDF modul sumber untuk menyatakan apa yang benar-benar sudah ada. Jangan mengarang subbab, aktivitas, target, atau rubrik versi lama.
- Mempertahankan struktur umum modul: Pendahuluan (Objectives, Module Targets, Preparation, Keywords), materi, Practicum Activities & Worksheets, dan Assessment Rubric, kecuali ada alasan yang disepakati.
- Menandai rekomendasi tambahan dengan `[baru]`, materi lama yang diperbaiki dengan `[revisi]`, dan materi yang dipertahankan dengan `[tetap]` selama tahap perencanaan.
- Memastikan tujuan, materi, langkah aktivitas, hasil yang dikumpulkan, dan rubrik saling cocok. Jangan sampai target di bagian awal berbeda dengan instruksi aktivitas atau rubrik.
- Menulis instruksi praktikum secara operasional: apa yang dilakukan mahasiswa, di tools mana, artefak apa yang dihasilkan, bukti apa yang dikumpulkan, dan bagaimana hasilnya dinilai.
- Tidak mengubah fokus modul atau menambah beban tugas besar tanpa alasan dan persetujuan pengelola praktikum.

---

## 1. Acuan utama dan prinsip penyusunan

### 1.1 Dokumen acuan

1.  **Modul 1 --- Inisiasi Proyek & Pengaturan Jira, Versi 2.1, Januari
    2027.** Acuan untuk konteks proyek, pembagian peran tim, Business
    Case, Project Charter, ruang lingkup, stakeholder, dan konfigurasi
    Jira.
2.  **Modul 3 --- Perencanaan & Penjadwalan Sprint, Versi 2.1, Januari
    2027.** Acuan kesinambungan backlog, Story Points, Sprint Goal,
    Sprint Backlog, serta Sprint 1 yang sudah aktif.
3.  **Modul 2 versi lama --- Cost Estimation & Product Backlog.** Sumber
    materi lama Modul 2 yang harus dipertahankan.
4.  **Modul 6 versi lama --- Performance Testing.** Sumber materi lama
    Modul 6 yang harus dipertahankan.
5.  **Rencana pengembangan sebelumnya (`plan.md`, `plan1.md`, dan
    `plan_chatgpt.md`).** Digunakan sebagai catatan usulan penguatan
    konsep, bukan pengganti isi modul sumber.

**Catatan Modul 4:** PDF Modul 4 versi lama belum tersedia dalam bahan
yang diperiksa saat dokumen ini disusun. Karena itu, bagian Modul 4
merupakan acuan perencanaan berdasarkan tema *Prototyping with Figma*
dan catatan rencana sebelumnya, bukan audit lengkap terhadap daftar isi
Modul 4 lama. Cocokkan kembali dengan PDF Modul 4 sebelum menetapkan
subbab dan aktivitas final.

### 1.2 Prinsip revisi

-   **Dipertahankan:** materi lama yang masih relevan. Substansi,
    contoh, tutorial, urutan praktik, dan keluaran utama tetap
    digunakan; lakukan penerjemahan atau perapian bahasa seperlunya.
-   **Ditambahkan:** konsep baru yang belum ada di modul lama dan
    diperlukan untuk menjelaskan alasan, konteks, atau penerapan
    kegiatan praktikum.
-   **Disesuaikan/diperjelas:** materi lama yang tetap digunakan, tetapi
    perlu diperbaiki alur, istilah, contoh, instruksi, atau hubungan
    antarkonsepnya.
-   **Jangan membuat proyek atau artefak terpisah:** setiap modul
    melanjutkan proyek, dokumen, backlog, dan Jira yang sudah dibuat
    pada modul sebelumnya.
-   **Jangan menghapus materi teknis lama hanya untuk memasukkan teori
    baru.** Teori tambahan sebaiknya singkat, relevan, dan langsung
    dihubungkan dengan aktivitas praktikum.
-   Pertahankan pola modul: Pendahuluan (Objectives, Module Targets,
    Preparation, Keywords), materi, Practicum Activities & Worksheets,
    dan Assessment Rubric, kecuali ada alasan yang jelas untuk
    mengubahnya.

## 2. Benang merah Modul 1--6

  -------------------------------------------------------------------------------
  Modul             Fokus             Masukan dari modul Keluaran yang diteruskan
                                      sebelumnya         
  ----------------- ----------------- ------------------ ------------------------
  1                 Inisiasi proyek   Ide/kebutuhan      Business Case, Project
                    dan pengaturan    proyek dan calon   Charter, batas
                    Jira              klien              In-Scope/Out-of-Scope,
                                                         stakeholder, tim, Jira,
                                                         backlog awal

  2                 Estimasi          Business Case,     Estimasi COCOMO dan
                    biaya/usaha dan   Project Charter,   biaya awal, Epic, User
                    Product Backlog   ruang lingkup,     Story, Acceptance
                                      stakeholder, Jira  Criteria, Product
                                      dan backlog awal   Backlog
                                      Modul 1            

  3                 Estimasi relatif  Product Backlog,   Story Points, hasil
                    dan perencanaan   User Story,        Planning Poker, Sprint
                    Sprint            prioritas dan      Goal, Sprint Backlog,
                                      Acceptance         Sprint 1 aktif di Jira
                                      Criteria dari      
                                      Modul 2            

  4                 Perancangan UI/UX User Story,        User flow, rancangan
                    dan validasi      Acceptance         antarmuka, prototipe
                    prototipe         Criteria, Sprint   interaktif, umpan
                                      Goal dan Sprint    balik/validasi
                                      Backlog dari Modul stakeholder
                                      3                  

  5                 Dokumentasi       Produk/prototipe   User Manual dan
                    produk dan serah  dan hasil          dokumentasi proyek
                    terima            pengembangan       sesuai ketentuan modul
                    pengetahuan                          

  6                 Pengujian         Aplikasi           Hasil pengujian, metrik,
                    non-fungsional    web/mobile yang    analisis masalah, bukti
                    dan performance   telah dikembangkan pengujian, dan laporan
                    testing           dan dokumentasi    
                                      proyek             
  -------------------------------------------------------------------------------

**Perhatian:** Berdasarkan Modul 6 lama yang ditemukan, fokus Modul 6
adalah *Non-Functional Testing* dan *Performance Testing*, bukan *Sprint
Simulation & Reporting*. Jangan mengganti fokus tersebut menjadi laporan
Sprint kecuali ada keputusan kurikulum atau versi modul resmi yang lebih
baru.

------------------------------------------------------------------------

# 2. Rencana Pengembangan Modul 0

## 2.1 Identitas dan fungsi

**Judul dipertahankan:** `MODULE 0 – PRACTICUM GUIDELINES`

Modul 0 berfungsi sebagai **orientasi, tata kelola, dan pemeriksaan kesiapan praktikum**. Modul ini menjelaskan bagaimana praktikum MPPL berjalan, aturan yang harus diikuti, tanggung jawab mahasiswa, penggunaan sistem administrasi, serta kesiapan sebelum memasuki Modul 1. Modul 0 tidak perlu menjadi kuliah teori PMBOK; pengenalan konsep manajemen proyek yang lebih mendalam berada di Modul 1.

Sasaran operasional yang digunakan dalam perencanaan ini adalah kondisi terberat: **2 asisten menangani hingga 50 mahasiswa dalam sesi 100 menit**. Desain sesi harus menghindari pemeriksaan individual satu per satu dan konsultasi panjang yang menghambat kelompok lain.

## 2.2 Isi Modul 0 versi lama (1.0) yang terverifikasi

PDF `MPPL MODULE 0 - PRACTICUM GUIDELINES`, Version 1.0, February 2026, memiliki struktur berikut:

- Introduction.
- A. General Practicum Guidelines:
  - Official Practicum Website.
  - Team Formation and Submission.
  - Practicum Implementation Phases: Weeks 1–6 (Learning/Material Phase), Module Continuity Policy, Weeks 7–12 (Evaluation/Demo Phase).
  - Mandatory Consultations.
  - Attendance Policy and Sanctions.
  - Module 1 Prerequisites.
- B. Ramadan-Specific Practicum Guidelines:
  - Learning Mode.
  - Material Delivery Approach.
  - Google Meet Session Flow.
  - Attendance and Practicum Etiquette.
  - Q&A Sessions and Attendance Verification.
  - Instructor Unavailability.
  - Assessment Policy.
  - Online Session Duration.
- Closing Statement.

Isi tersebut menjadi dasar revisi. Jangan menghapus aturan substantif tanpa keputusan pengelola praktikum.

## 2.3 Materi lama yang dipertahankan

| Materi versi 1.0 | Keputusan dan penyesuaian |
|---|---|
| Official Practicum Website | Pertahankan. Jelaskan fungsi website untuk pendaftaran kelompok, presensi, konsultasi, monitoring progres, data kelompok, dan status sanksi. Tambahkan demonstrasi singkat alur akses. |
| Team Formation and Submission | Pertahankan mekanisme pendaftaran, tetapi **ubah ketentuan tepat 3 mahasiswa** menjadi 4–5 mahasiswa sesuai ketentuan Modul 1 terbaru. |
| Practicum Implementation Phases | Pertahankan pembagian fase Weeks 1–6 dan Weeks 7–12 jika masih sesuai kalender resmi. Sajikan dalam timeline ringkas. |
| Module Continuity Policy | Pertahankan. Perjelas indikator progres minimum, bukti yang harus tersedia, dan konsekuensi jika belum memenuhi syarat demo. |
| Mandatory Consultations | Pertahankan. Jelaskan frekuensi, alur, bukti konsultasi, pencatatan pada sistem, dan tanggung jawab kelompok. |
| Attendance Policy and Sanctions | Pertahankan substansi aturan, tetapi perjelas validasi ketidakhadiran, dokumen alasan, proses pemberitahuan, dan mekanisme keputusan sanksi. |
| Module 1 Prerequisites | Pertahankan. Ubah menjadi checklist kesiapan, termasuk akun Jira aktif dan pemahaman dasar pembuatan/configuration workspace. |
| Ramadan-Specific Guidelines | Pertahankan sebagai lampiran atau bagian kondisional yang hanya berlaku ketika jadwal praktikum berlangsung pada periode Ramadan. Jangan campurkan aturan kondisional dengan prosedur umum. |

**Catatan konflik yang wajib diselesaikan:** Modul 0 versi 1.0 menyatakan satu kelompok tepat 3 mahasiswa, sedangkan Modul 1 terbaru menggunakan 4–5 mahasiswa. Gunakan 4–5 sebagai ketentuan terbaru dalam draf revisi, tetapi pastikan keputusan tersebut telah disahkan pengelola praktikum sebelum modul dipublikasikan.

## 2.4 Struktur Modul 0 yang direkomendasikan

### A. Practicum Overview and Governance `[revisi]`

- Tujuan dan ruang lingkup praktikum MPPL.
- Gambaran alur Modul 1–6 dan kesinambungan proyek.
- Fase pembelajaran dan fase evaluasi/demo.
- Peran mahasiswa, asisten, dan dosen/instruktur.
- Website resmi praktikum dan fungsi utamanya.

Batasi bagian ini pada orientasi. Jangan mengulang teori PMBOK secara panjang.

### B. Team Formation and Responsibilities `[revisi]`

- Ketentuan kelompok 4–5 mahasiswa.
- Kelas praktikum dan mekanisme pendaftaran kelompok.
- Pengenalan lima peran Modul 1: Manager, Initiator, Planner, Executor, dan Closing Role.
- Ketentuan kelompok 4 orang (satu anggota memegang dua peran dengan tanggung jawab berbeda) dan kelompok 5 orang (satu peran per anggota), mengikuti ketentuan Modul 1 terbaru.
- Batas waktu pengumpulan dan prosedur koreksi/perubahan data kelompok.

Pengenalan tugas tiap peran cukup singkat; uraian dan penerapannya dibahas di Modul 1.

### C. Practicum Rules and Assessment `[revisi]`

- Presensi dan etika praktikum.
- Konsultasi wajib dan pencatatan hasilnya.
- Monitoring progres dan persyaratan minimum sebelum demo.
- Mekanisme penilaian selama fase pembelajaran dan demo.
- Ketentuan pelanggaran, sanksi, dan proses klarifikasi.

Gunakan tabel aturan dengan kolom: ketentuan, tindakan yang wajib dilakukan, bukti/sistem pencatatan, dan konsekuensi. Pastikan aturan sanksi disetujui pengelola praktikum dan tidak ambigu.

### D. Practicum Readiness Checklist `[baru]`

Setiap kelompok memeriksa bahwa: anggota sesuai ketentuan; kelas dan data kelompok benar; pembagian peran sudah ditetapkan; seluruh anggota memahami aturan; setiap anggota memiliki akun Jira aktif; kelompok dapat mengakses website praktikum; dan kelompok mengetahui jadwal konsultasi serta mekanisme presensi. Checklist menjadi bukti kesiapan, bukan penilaian teknis proyek.

## 2.5 Rancangan pelaksanaan 100 menit untuk 50 mahasiswa dan 2 asisten

Gunakan model **One-to-Many Briefing + Parallel Group Verification**: penjelasan aturan disampaikan kepada seluruh kelas sekaligus, sementara pemeriksaan administratif dilakukan paralel berdasarkan kelompok. Dengan kelompok 4–5 orang, jumlah kelompok diperkirakan 10–13. Setiap asisten menangani sekitar 5–7 kelompok.

| Waktu | Kegiatan | Pelaksanaan |
|---|---|---|
| 00–10 (10 menit) | Presensi dan persiapan | Mahasiswa mengisi presensi, duduk bersama kelompok, dan menyiapkan data/akun. |
| 10–25 (15 menit) | Briefing aturan | Asisten 1 memimpin; Asisten 2 membantu dan mencatat pertanyaan. |
| 25–35 (10 menit) | Demonstrasi sistem | Tunjukkan website praktikum, pendaftaran kelompok, presensi, dan pencatatan konsultasi. Asisten 1 demo; Asisten 2 membantu kendala teknis. |
| 35–80 (45 menit) | Verifikasi kelompok paralel | Asisten 1 dan 2 memeriksa kelompok yang telah ditetapkan. Target 6–7 menit per kelompok. |
| 80–90 (10 menit) | Penanganan kasus khusus | Tangani kelompok belum lengkap, data tidak cocok, akun bermasalah, dan pertanyaan yang belum selesai. |
| 90–100 (10 menit) | Penutupan dan konfirmasi | Umumkan status kesiapan, tenggat tindak lanjut, dan prasyarat Modul 1. |

Pembagian kerja: Asisten 1 memimpin briefing dan demo, kemudian memverifikasi kelompok 1–5/7; Asisten 2 membantu briefing/demo, kemudian memverifikasi kelompok berikutnya. Nomor kelompok dibagi sebelum sesi dan tidak boleh terjadi antrean bebas.

**Batas kapasitas:** 7 kelompok × 7 menit = 49 menit, sehingga sedikit melebihi slot verifikasi 45 menit. Karena itu, target normal adalah 5–6 kelompok per asisten atau maksimal 6 menit per kelompok. Untuk 13 kelompok, kelompok yang membutuhkan pemeriksaan lebih lama harus masuk daftar tindak lanjut setelah sesi. Jangan menjanjikan seluruh masalah individual selesai dalam 100 menit.

## 2.6 Persiapan sebelum sesi (wajib untuk skenario 50 mahasiswa)

Agar 100 menit realistis, data administratif harus dikumpulkan sebelum pertemuan. Jangan menggunakan sesi Modul 0 untuk membentuk semua kelompok dari nol.

- Buka pengumpulan data kelompok sebelum sesi dengan tenggat yang jelas.
- Minta satu formulir per kelompok berisi nama, NIM, kelas, kontak ketua, pembagian peran, dan status akun Jira tiap anggota.
- Siapkan daftar kelompok bernomor dan pembagian kelompok untuk masing-masing asisten.
- Siapkan tautan website, QR code, slide aturan, FAQ, serta panduan singkat akses Jira.
- Siapkan lembar rekap bersama yang dapat diperbarui kedua asisten.
- Identifikasi kelompok yang belum lengkap atau memiliki masalah sebelum sesi dimulai.

## 2.7 Prosedur verifikasi dan penanganan kendala

Verifikasi dilakukan **per kelompok**, bukan dengan memanggil 50 mahasiswa satu per satu. Satu perwakilan kelompok menyampaikan data, asisten mencocokkan data dengan daftar yang telah dikumpulkan, lalu mencatat status.

| Kendala | Tindakan saat sesi |
|---|---|
| Kesalahan data anggota | Koreksi saat verifikasi jika bukti tersedia. |
| Akun Jira belum aktif | Berikan panduan dan tenggat penyelesaian; catat sebagai tindak lanjut. |
| Kelompok belum lengkap | Catat anggota yang belum ada dan arahkan ke prosedur pembentukan kelompok. |
| Tidak memahami aturan umum | Jawab melalui briefing/FAQ agar jawaban konsisten untuk semua. |
| Kendala website | Catat kendala dan eskalasi ke penanggung jawab teknis. |
| Persoalan presensi/sanksi | Catat dan tindak lanjuti secara administratif; hindari diskusi panjang di depan kelas. |

Status rekap minimal: **Siap**, **Siap dengan tindak lanjut**, atau **Belum siap**. Status bukan pengganti keputusan resmi pengelola praktikum.

## 2.8 Hal yang sebaiknya tidak dilakukan di Modul 0

- Tidak meminta 50 mahasiswa memperkenalkan diri satu per satu.
- Tidak meminta semua kelompok mempresentasikan pembagian peran.
- Tidak mengajarkan tutorial Jira mendalam; cukup demonstrasi akses dan alur dasar. Tutorial teknis berada di Modul 1.
- Tidak membahas teori PMBOK secara mendalam; materi tersebut berada di Modul 1.
- Tidak melakukan konsultasi proyek pada sesi orientasi.
- Tidak memaksakan semua masalah administratif selesai pada hari yang sama jika dapat ditangani melalui tenggat tindak lanjut.

## 2.9 Artefak pendukung Modul 0

1. **FAQ/Quick Reference:** jawaban ringkas tentang perubahan anggota, konsultasi, akun Jira, progres modul, demo, presensi, dan sanksi.
2. **Formulir data kelompok:** satu pengajuan per kelompok.
3. **Checklist kesiapan kelompok:** pemeriksaan aturan, peran, website, dan akun Jira.
4. **Lembar rekap asisten:** nomor kelompok, jumlah anggota, validitas pembagian peran, status Jira, status website, catatan, asisten pemeriksa, dan status akhir.
5. **Slide briefing dan rundown:** digunakan agar kedua asisten menyampaikan informasi yang sama.

---

# 3. Rencana Pengembangan Modul 2

## 3.1 Identitas dan fokus

**Judul lama dipertahankan:** `COST ESTIMATION & PRODUCT BACKLOG`

Modul 2 melanjutkan hasil inisiasi Modul 1. Business Case dan Project
Charter menjadi dasar untuk memperkirakan usaha/biaya serta menguraikan
kebutuhan produk ke dalam Epic dan User Story. Backlog awal yang mungkin
sudah dibuat di Jira pada Modul 1 dikembangkan, bukan dibuat sebagai
proyek baru.

## 3.2 Materi lama yang dipertahankan

Berdasarkan daftar isi Modul 2 lama, pertahankan dua kelompok materi
berikut.

### A. THE SCIENCE OF ESTIMATION (COCOMO)

-   1.1 Understanding Software Estimation.
-   1.2 Determining the Project Mode.
-   1.3 The COCOMO Formula.
-   1.4 Case Study: The Library System.
-   Pemilihan mode Organic, Semi-Detached, dan Embedded.
-   Rumus serta tabel koefisien COCOMO untuk menghitung Effort, Time,
    dan People.
-   Studi kasus Library System dan contoh perhitungannya.

### B. AGILE REQUIREMENTS ENGINEERING

-   2.1 Agile Requirement Hierarchy in Jira.
-   2.2 Writing User Stories for Practicum Projects.
-   2.3 Acceptance Criteria and Definition of Done.
-   Hierarki Epic dan User Story pada Jira.
-   Format User Story:
    `As a [Role], I want to [Action], so that [Benefit]`.
-   Prinsip INVEST.
-   Acceptance Criteria dan contoh penerapannya.
-   Tutorial atau langkah Jira yang sudah ada dan masih sesuai dengan
    versi Jira yang digunakan.

### C. Aktivitas dan penilaian

-   Activity 1: Practicum -- Planning and Guided Setup.
-   Activity 2: Assignment -- Digital Execution and Demonstration.
-   Assessment Rubric.

Pertahankan dua aktivitas dan keluaran pokoknya. Perbaiki instruksi jika
terdapat ketidaksesuaian antara target modul, aktivitas, dan rubrik.

## 3.3 Materi yang ditambahkan

### A. Pengantar: From Project Initiation to Planning `[baru, singkat]`

Jelaskan hubungan artefak Modul 1 dengan pekerjaan Modul 2:

-   Business Case menjelaskan masalah, kebutuhan bisnis, manfaat, dan
    alasan proyek dilakukan.
-   Project Charter memberi otorisasi serta batas awal proyek, termasuk
    tujuan dan In-Scope/Out-of-Scope.
-   Stakeholder Analysis/Mapping digunakan sebagai masukan untuk
    memahami pihak yang memberi kebutuhan, menerima manfaat, atau
    memengaruhi keputusan.
-   Jira dan backlog awal dari Modul 1 dilanjutkan untuk mengembangkan
    kebutuhan yang lebih lengkap.
-   Modul 2 mengubah informasi tersebut menjadi estimasi awal dan
    Product Backlog yang lebih terstruktur.

### B. Estimation Fundamentals and Uncertainty `[diperkaya]`

Perjelas pengertian estimasi dan asumsi yang memengaruhi hasilnya
sebelum mahasiswa menghitung COCOMO. Bahas secara ringkas bahwa estimasi
merupakan perkiraan berdasarkan informasi yang tersedia dan dapat
berubah ketika informasi proyek bertambah.

Hal yang dapat ditambahkan: - Perbedaan effort, duration, people, dan
cost. - Asumsi estimasi dan sumber ketidakpastian. - Keterbatasan hasil
estimasi awal; hasil bukan angka pasti. - Catatan bahwa COCOMO yang
digunakan di modul merupakan pendekatan estimasi berbasis ukuran
perangkat lunak/KLOC.

Jangan mengubah rumus COCOMO atau menambahkan metode estimasi lain tanpa
kebutuhan yang jelas.

### C. From Effort Estimation to Project Budget `[baru]`

Hubungkan hasil Effort/Person-Month dari COCOMO dengan estimasi biaya
tenaga kerja.

Materi yang dapat dimasukkan: - Pengertian biaya tenaga kerja proyek. -
Asumsi tarif biaya per Person-Month. - Perhitungan estimasi biaya awal
berdasarkan hasil Effort. - Asumsi dan batasan perhitungan biaya. -
Pengantar *Cost Baseline* sebagai acuan biaya yang disetujui untuk
dibandingkan dengan realisasi. - Pengantar *Contingency Reserve* sebagai
cadangan untuk risiko yang telah diidentifikasi, jika memang digunakan
dalam skenario praktikum.

Gunakan contoh angka yang jelas dan nyatakan bahwa tarif tenaga kerja
merupakan asumsi pembelajaran, bukan standar gaji yang berlaku umum.

### D. From Project Charter to Product Backlog `[baru, singkat]`

Jelaskan keterlacakan kebutuhan: - Tujuan dan batas ruang lingkup dalam
Project Charter menjadi acuan pengembangan kebutuhan. - Kebutuhan atau
kapabilitas besar diuraikan menjadi Epic. - Epic diuraikan menjadi User
Story. - User Story dapat dipecah menjadi Task/Sub-task jika
diperlukan. - Setiap User Story harus memiliki nilai/manfaat yang dapat
dijelaskan dan tetap berada dalam batas proyek.

Tidak perlu membuat WBS formal baru jika tidak termasuk tugas lama.

## 3.4 Materi lama yang perlu disesuaikan

1.  **Acceptance Criteria dan Definition of Done:** jelaskan
    perbedaannya. Acceptance Criteria merupakan kondisi penerimaan untuk
    suatu User Story, sedangkan Definition of Done merupakan standar
    umum yang harus dipenuhi agar pekerjaan/increment dinyatakan
    selesai.
2.  **Target backlog:** samakan seluruh bagian modul. Modul lama
    memiliki target minimal 3 Epic dan 10 User Story pada Module
    Targets/rubrik, tetapi Activity 2 menyebut minimal 1 Epic beserta
    Stories. Gunakan target minimal 3 Epic dan 10 User Story jika itu
    tetap menjadi ketentuan resmi.
3.  **Hubungan dengan Modul 1:** backlog awal Modul 1 dikembangkan di
    Modul 2. Jangan meminta mahasiswa membuat workspace atau proyek Jira
    baru.
4.  **Istilah dan field Jira:** pastikan nama field dan tampilan sesuai
    dengan proyek Scrum Company-managed yang digunakan praktikum.

## 3.5 Rekomendasi struktur Modul 2

1.  **Pendahuluan**
2.  **The Science of Estimation (COCOMO)**
    -   2.1 Understanding Software Estimation `[diperkaya]`
    -   2.2 Determining the Project Mode `[dipertahankan]`
    -   2.3 The COCOMO Formula `[dipertahankan]`
    -   2.4 Case Study: The Library System `[dipertahankan]`
    -   2.5 From Effort Estimation to Project Budget `[baru]`
3.  **Agile Requirements Engineering**
    -   Pengantar: From Project Charter to Product Backlog
        `[baru, singkat]`
    -   3.1 Agile Requirement Hierarchy in Jira `[dipertahankan]`
    -   3.2 Writing User Stories for Practicum Projects
        `[dipertahankan]`
    -   3.3 Acceptance Criteria and Definition of Done
        `[dipertahankan, diperjelas]`
4.  **Practicum Activities & Worksheets**
    -   Activity 1: Practicum -- Planning and Guided Setup
        `[dipertahankan, diperjelas]`
    -   Activity 2: Assignment -- Digital Execution and Demonstration
        `[dipertahankan, diselaraskan]`
5.  **Assessment Rubric** `[dipertahankan, diselaraskan]`

Struktur ini merupakan rekomendasi penataan. Jika penomoran atau susunan
pada dokumen kerja berbeda, sesuaikan tanpa menghilangkan materi lama.

## 3.6 Aktivitas dan keluaran Modul 2

**Activity 1 --- Practicum: Planning and Guided Setup**

Pertahankan kegiatan: - Strategic Breakdown. - COCOMO Exploration. -
Initial Requirement Drafting.

Gunakan Business Case, Project Charter, dan batas ruang lingkup Modul 1
sebagai masukan. Gunakan Epic/User Story awal dari Jira jika sudah
tersedia. Tambahkan lembar kerja yang mencatat asumsi KLOC, pemilihan
mode, Effort, Time, People, asumsi tarif Person-Month, estimasi biaya,
serta risiko/asumsi utama.

**Activity 2 --- Assignment: Digital Execution and Demonstration**

Pertahankan kegiatan finalisasi backlog di Jira dan demonstrasi hasil.
Pastikan: - Minimal 3 Epic dan 10 User Story jika target tersebut tetap
menjadi ketentuan resmi. - Hubungan Epic--Story benar. - User Story
mengikuti format yang ditetapkan dan menggunakan perspektif pengguna. -
User Story memiliki Acceptance Criteria. - Hasil COCOMO dan asumsi biaya
dapat dijelaskan.

**Keluaran akhir yang disarankan:** 1. Lembar perhitungan COCOMO beserta
asumsi. 2. Estimasi biaya awal beserta dasar perhitungannya. 3. Product
Backlog di Jira yang berisi Epic dan User Story sesuai target. 4.
Acceptance Criteria untuk User Story. 5. Penjelasan keterkaitan backlog
dengan Business Case dan Project Charter.

------------------------------------------------------------------------

# 4. Rencana Pengembangan Modul 4

## 4.1 Identitas dan fokus

**Tema yang dipertahankan berdasarkan rencana modul:**
`PROTOTYPING WITH FIGMA` atau perancangan dan validasi prototipe UI/UX.

Modul 4 melanjutkan hasil Modul 2 dan Modul 3. User Story, Acceptance
Criteria, Sprint Goal, dan Sprint Backlog menjadi dasar dalam menentukan
alur pengguna serta merancang prototipe. Prototipe digunakan untuk
memeriksa apakah rancangan solusi sudah sesuai dengan kebutuhan sebelum
pengembangan lebih lanjut.

**Catatan:** Karena PDF Modul 4 lama belum tersedia, daftar materi lama
di bawah belum dapat dipastikan terhadap daftar isi dan halaman aslinya.
Cocokkan seluruh poin dengan modul lama sebelum mengunci struktur.

## 4.2 Materi lama yang perlu dipertahankan

Berdasarkan catatan perencanaan sebelumnya, pertahankan materi teknis
Figma yang sudah ada, terutama: - Pengenalan dan navigasi dasar Figma. -
Pembuatan atau pengaturan Frame. - Perancangan elemen antarmuka. -
Penggunaan komponen/elemen desain yang memang sudah diajarkan. -
Pembuatan interaksi atau tautan antarhalaman/frame. - Tutorial pembuatan
prototipe dan aktivitas praktik yang sudah ada. - Activity, lembar
kerja, serta rubrik lama setelah diverifikasi pada PDF Modul 4.

Jangan menghapus tutorial teknis Figma untuk menggantinya dengan teori
manajemen proyek.

## 4.3 Materi yang ditambahkan

### A. Prototype as Early Quality Validation `[baru]`

Jelaskan fungsi prototipe sebagai sarana memeriksa rancangan sebelum
implementasi perangkat lunak dilakukan lebih jauh.

Pokok bahasan: - Prototipe sebagai representasi awal dari solusi yang
direncanakan. - Prototipe membantu memeriksa kesesuaian rancangan dengan
kebutuhan pengguna. - Validasi lebih awal dapat menemukan masalah alur
atau kebutuhan sebelum biaya perubahan menjadi lebih besar. - Hubungkan
dengan *Delivery Performance Domain* PMBOK 7: fokus pada hasil/produk
yang memenuhi kebutuhan dan memberikan nilai. - Hubungkan dengan
*Uncertainty Performance Domain*: prototipe dapat membantu mengurangi
ambiguitas atau ketidakjelasan kebutuhan.

Hindari menyatakan bahwa prototipe Figma sendiri sudah membuktikan
kualitas seluruh aplikasi. Prototipe memvalidasi aspek rancangan dan
alur yang direpresentasikan; kualitas implementasi tetap memerlukan
pengujian.

### B. From User Stories to User Flow `[penguatan/pengembangan]`

Jelaskan bagaimana kebutuhan dari Modul 2 dan Sprint Backlog Modul 3
diterjemahkan menjadi alur interaksi pengguna.

Pokok bahasan: - Pilih User Story yang menjadi fokus rancangan. -
Gunakan Acceptance Criteria sebagai acuan perilaku yang perlu
ditunjukkan. - Identifikasi langkah pengguna dari awal hingga tujuan
tercapai. - Gambarkan perpindahan halaman dan keputusan pengguna. -
Periksa apakah alur mendukung Sprint Goal.

### C. Stakeholder Review and Prototype Approval `[baru]`

Tambahkan sesi peninjauan prototipe oleh stakeholder/klien.

Pokok bahasan: - Menyiapkan skenario demonstrasi berdasarkan User
Story. - Menunjukkan alur prototipe kepada klien. - Mengumpulkan masukan
dan mencatat temuan. - Mengelompokkan masukan: kesalahan/ketidaksesuaian
kebutuhan, usulan perubahan, dan preferensi desain. - Mendokumentasikan
keputusan atau persetujuan stakeholder. - Menjelaskan bahwa perubahan
yang memengaruhi ruang lingkup atau prioritas perlu dikomunikasikan dan
ditinjau dampaknya.

Jangan menganggap semua masukan harus langsung diterapkan. Tim perlu
memeriksa kesesuaian dengan kebutuhan, ruang lingkup, dan prioritas
proyek.

## 4.4 Materi lama yang perlu disesuaikan

1.  **Interactive User Flow:** fokuskan penilaian pada kelogisan dan
    kelengkapan alur pengguna, bukan hanya estetika, warna, atau
    dekorasi tampilan.
2.  **Keterlacakan desain:** setiap layar/alur yang dibuat sebaiknya
    dapat dikaitkan dengan User Story dan Acceptance Criteria.
3.  **Sesi presentasi:** jika sudah ada presentasi desain, perjelas
    bahwa sesi tersebut digunakan untuk memperoleh umpan balik/validasi
    stakeholder dan mencatat keputusan.
4.  **Istilah prototipe:** bedakan wireframe, high-fidelity design, dan
    interactive prototype jika istilah tersebut memang digunakan dalam
    materi lama. Jangan memasukkan semua istilah jika tidak dibutuhkan
    oleh tingkat praktikum.

## 4.5 Rekomendasi struktur Modul 4

Struktur berikut bersifat usulan dan harus dicocokkan dengan daftar isi
Modul 4 lama.

1.  **Pendahuluan**
2.  **Prototype and Early Quality Validation** `[baru]`
    -   Tujuan prototipe dalam pengembangan perangkat lunak.
    -   Hubungan prototipe dengan validasi kebutuhan dan pengurangan
        ambiguitas.
3.  **User Flow and Interface Design**
    `[materi lama dipertahankan, diperkuat]`
    -   Menurunkan User Story menjadi alur pengguna.
    -   Menentukan layar dan interaksi.
    -   Dasar perancangan antarmuka.
4.  **Prototyping with Figma** `[tutorial lama dipertahankan]`
    -   Frame dan pengaturan halaman.
    -   Perancangan elemen antarmuka.
    -   Interaksi dan navigasi prototipe.
    -   Pengujian alur prototipe.
5.  **Stakeholder Review and Prototype Approval** `[baru]`
6.  **Practicum Activities & Worksheets**
    `[aktivitas lama dipertahankan dan diselaraskan]`
7.  **Assessment Rubric** `[rubrik lama dipertahankan dan diselaraskan]`

## 4.6 Aktivitas dan keluaran Modul 4

Pertahankan aktivitas praktik Figma yang sudah ada setelah memeriksa PDF
aslinya. Jika belum terdapat kegiatan validasi stakeholder, tambahkan
sesi singkat untuk mempresentasikan prototipe dan mencatat masukan
klien.

**Keluaran yang disarankan:** 1. User flow yang diturunkan dari User
Story terpilih. 2. Rancangan antarmuka/prototipe Figma. 3. Prototipe
interaktif yang dapat dicoba sesuai skenario. 4. Catatan umpan balik
stakeholder dan keputusan revisi. 5. Bukti keterkaitan layar/alur dengan
User Story dan Acceptance Criteria.

------------------------------------------------------------------------

# 5. Rencana Pengembangan Modul 6

## 5.1 Identitas dan fokus

**Fokus Modul 6 lama yang ditemukan:** `NON-FUNCTIONAL TESTING` dan
`PERFORMANCE TESTING`.

Modul 6 menguji kualitas non-fungsional aplikasi web atau mobile yang
telah dikembangkan. Modul ini menggunakan hasil proyek dari modul
sebelumnya sebagai objek pengujian. Jangan mengubahnya menjadi modul
Sprint Report tanpa keputusan resmi, karena isi Modul 6 lama yang
diperiksa berfokus pada pengujian non-fungsional dan performance
testing.

## 5.2 Materi lama yang dipertahankan

Berdasarkan daftar isi Modul 6 lama, pertahankan:

### A. Concept of Non-Functional Testing

-   1.1 Functional vs Non-Functional Testing.
-   1.2 Types of Non-Functional Testing:
    -   1.2.1 Performance Testing.
    -   1.2.2 Security Testing.
    -   1.2.3 Accessibility Testing.
    -   1.2.4 Code Maintainability (Static Analysis).
    -   1.2.5 Compatibility Testing.
    -   1.2.6 Usability Testing.

Pertahankan penjelasan perbedaan pengujian fungsional dan non-fungsional
serta pengenalan atribut kualitas perangkat lunak tersebut.

### B. Performance Testing Tools and Implementation

-   2.1 Web Performance Testing.
    -   2.1.1 Pingdom.
    -   2.1.2 Lighthouse.
-   2.2 Mobile Performance Testing with Apptim.

Pertahankan tutorial alat dan prosedur yang sudah tersedia, termasuk: -
Pingdom untuk pengujian website yang sudah dapat diakses melalui URL
publik/hosting. - Lighthouse untuk pengujian halaman web, termasuk
aplikasi yang berjalan secara lokal. - Apptim untuk pengujian performa
aplikasi mobile. - Pencatatan metrik, interpretasi hasil, dan
dokumentasi tangkapan layar.

### C. Aktivitas dan penilaian

-   Practicum Activities and Worksheet.
-   A. Pre-Lab.
-   B. Lab Session.
-   Assessment Rubric.

Pertahankan pemisahan Pre-Lab dan Lab Session serta pembedaan prosedur
berdasarkan jenis proyek web atau mobile.

## 5.3 Materi yang ditambahkan

### A. Non-Functional Quality in Project Delivery `[baru, singkat]`

Berikan pengantar yang menghubungkan pengujian non-fungsional dengan
kualitas hasil proyek.

Pokok bahasan: - Fungsi aplikasi yang berjalan benar belum tentu
menjamin kualitas penggunaan yang baik. - Atribut kualitas seperti
performa, keamanan, aksesibilitas, kompatibilitas, maintainability, dan
usability. - Hubungan pengujian dengan kebutuhan dan ekspektasi
pengguna. - Hubungkan dengan *Delivery Performance Domain* PMBOK 7:
hasil proyek perlu memenuhi kebutuhan dan kriteria kualitas yang
relevan.

Bagian ini menjadi pengantar, bukan pengganti penjelasan teknis yang
sudah ada.

### B. Test Planning and Evidence `[baru/penguatan]`

Sebelum menjalankan alat, mahasiswa perlu menetapkan apa yang diuji dan
bukti apa yang dikumpulkan.

Pokok bahasan: - Menentukan aplikasi/halaman/fitur yang diuji. -
Menentukan jenis pengujian yang relevan. - Menentukan alat sesuai
platform dan kondisi aplikasi. - Mencatat kondisi pengujian agar hasil
dapat dipahami. - Mengumpulkan tangkapan layar, metrik, dan temuan. -
Membedakan hasil pengamatan dengan kesimpulan.

Jangan mewajibkan seluruh jenis pengujian untuk semua proyek apabila
alat atau platform tidak mendukungnya. Modul lama sudah membedakan
pengujian web dan mobile.

### C. Analysis of Results and Improvement Recommendation `[diperkaya]`

Perkuat cara mahasiswa menafsirkan hasil, bukan hanya mengambil
screenshot.

Pokok bahasan: - Membaca metrik yang dihasilkan alat. - Mengidentifikasi
masalah atau bottleneck yang terlihat dari hasil. - Menjelaskan dampak
temuan terhadap pengguna. - Menentukan rekomendasi perbaikan yang
relevan. - Menyatakan keterbatasan pengujian dan kondisi saat pengujian
dilakukan.

### D. Testing Findings and Project Evaluation `[baru, singkat]`

Tambahkan ringkasan evaluasi hasil pengujian sebagai bagian penutup
proyek: - Temuan yang memenuhi atau belum memenuhi harapan. - Masalah
yang perlu ditangani. - Rekomendasi prioritas perbaikan. - Status tindak
lanjut, jika ada. - Ringkasan kualitas berdasarkan bukti yang tersedia.

Jangan menyatakan aplikasi telah sepenuhnya aman atau berkualitas hanya
berdasarkan satu alat atau satu jenis pengujian.

## 5.4 Materi lama yang perlu disesuaikan

1.  **Cakupan pengujian:** modul lama mengenalkan beberapa jenis
    non-functional testing, tetapi kegiatan praktik utamanya dibatasi
    pada page speed testing untuk web dan mobile performance testing
    dengan Apptim. Tegaskan perbedaan antara jenis pengujian yang
    dipelajari secara konseptual dan jenis yang benar-benar wajib
    dilakukan.
2.  **Pemilihan alat:** pertahankan Pingdom, Lighthouse, dan Apptim
    sesuai jenis proyek serta kondisi aplikasi. Periksa kembali
    ketersediaan, nama menu, dan prosedur alat ketika modul final
    disusun.
3.  **Pre-Lab:** instruksi lama menyebut situs yang berbeda untuk NIM
    ganjil/genap, tetapi nama situs yang tertulis tampak berulang/tidak
    konsisten. Verifikasi ketentuan pembagian situs dengan pengelola
    praktikum sebelum menerbitkan modul.
4.  **Lab Session:** pastikan mahasiswa menguji proyek web/mobile milik
    tim sendiri dan menyertakan tautan dokumentasi proyek sesuai
    template.
5.  **Rubrik:** pertahankan bobot lama:
    -   Analysis of Testing Results: 40%.
    -   Understanding and Fluency in Demo Presentation: 35%.
    -   Completeness of Documentation: 25%.

    Perjelas indikator analisis agar mencakup interpretasi metrik,
    identifikasi masalah, kesimpulan, dan rekomendasi. Jangan mengubah
    bobot tanpa persetujuan pengelola praktikum.

## 5.5 Rekomendasi struktur Modul 6

1.  **Pendahuluan**
2.  **Concept of Non-Functional Testing**
    `[dipertahankan, diberi pengantar kualitas]`
    -   2.1 Functional vs Non-Functional Testing `[dipertahankan]`
    -   2.2 Types of Non-Functional Testing `[dipertahankan]`
        -   Performance Testing
        -   Security Testing
        -   Accessibility Testing
        -   Code Maintainability (Static Analysis)
        -   Compatibility Testing
        -   Usability Testing
3.  **Performance Testing Tools and Implementation** `[dipertahankan]`
    -   3.1 Web Performance Testing
        -   Pingdom
        -   Lighthouse
    -   3.2 Mobile Performance Testing with Apptim
4.  **Test Planning, Evidence, and Result Analysis** `[baru/diperkaya]`
    -   Menentukan objek dan kondisi pengujian.
    -   Mengumpulkan bukti dan metrik.
    -   Menganalisis temuan dan menyusun rekomendasi.
5.  **Practicum Activities and Worksheet** `[dipertahankan, diperjelas]`
    -   Pre-Lab.
    -   Lab Session.
6.  **Assessment Rubric** `[dipertahankan, indikator diperjelas]`

Struktur ini adalah usulan penataan. Pertahankan tutorial alat yang
sudah ada dan sesuaikan penomoran dengan naskah final.

## 5.6 Aktivitas dan keluaran Modul 6

**Pre-Lab** - Pertahankan latihan berdasarkan jenis proyek sebagaimana
ketentuan modul lama. - Web-based project: gunakan alat yang ditentukan
untuk situs pembanding dan analisis hasil. - Mobile-based project:
gunakan Apptim untuk aplikasi yang ditentukan. - Pastikan daftar situs,
pembagian NIM, dan instruksi alat telah diverifikasi.

**Lab Session** - Uji proyek web/mobile milik tim. - Untuk web: gunakan
Pingdom jika aplikasi sudah di-hosting atau Lighthouse jika masih
berjalan secara lokal, sesuai instruksi modul. - Untuk mobile: gunakan
Apptim. - Catat hasil, metrik, screenshot, temuan, dan rekomendasi. -
Sertakan tautan dokumentasi proyek pada template yang disediakan.

**Keluaran akhir yang disarankan:** 1. Bukti proses pengujian. 2. Hasil
metrik dari alat yang digunakan. 3. Analisis performa dan/atau temuan
non-fungsional yang memang diuji. 4. Identifikasi masalah atau
bottleneck. 5. Kesimpulan dan rekomendasi perbaikan. 6. Tautan
dokumentasi proyek web/mobile.

------------------------------------------------------------------------

# 6. Hal yang harus dijaga lintas modul

## 6.1 Konsistensi artefak

-   Modul 2 menggunakan Business Case, Project Charter, dan Jira dari
    Modul 1.
-   Modul 3 menggunakan Product Backlog, User Story, dan Acceptance
    Criteria dari Modul 2.
-   Modul 4 menggunakan User Story, Acceptance Criteria, Sprint Goal,
    dan Sprint Backlog dari Modul 3.
-   Modul 6 menguji aplikasi yang telah dikembangkan dan
    didokumentasikan pada tahapan sebelumnya.

## 6.2 Konsistensi istilah

Gunakan istilah secara konsisten: - Business Case. - Project Charter. -
Stakeholder. - Epic. - User Story. - Acceptance Criteria. - Definition
of Done. - Product Backlog. - Story Points. - Sprint Goal. - Sprint
Backlog. - Prototype. - User Flow. - Functional Testing. -
Non-Functional Testing. - Performance Testing.

## 6.3 Konsistensi format modul

Usahakan seluruh modul memiliki pola: 1. Pendahuluan: Objectives, Module
Targets, Preparation, Keywords. 2. Pengantar hubungan dengan modul
sebelumnya. 3. Materi konsep. 4. Tutorial atau implementasi alat bila
diperlukan. 5. Practicum Activities & Worksheets. 6. Assessment Rubric.

## 6.4 Penanda perubahan pada dokumen kerja

Gunakan penanda berikut ketika menyusun atau mengulas naskah: -
`[DIPERTAHANKAN]` --- materi berasal dari modul lama dan substansinya
tetap. - `[DITAMBAHKAN]` --- konsep atau subbab baru. - `[DISESUAIKAN]`
--- materi lama diperjelas, diperbaiki, atau diperluas penerapannya. -
`[PERLU VERIFIKASI]` --- bagian yang sumbernya belum tersedia atau
ketentuannya belum pasti.

Penanda ini hanya untuk proses penyusunan. Hapus atau ubah menjadi
catatan editorial sebelum modul diterbitkan.

------------------------------------------------------------------------

# 7. Ringkasan keputusan untuk penyusun

  ------------------------------------------------------------------------------
  Modul             Fokus yang wajib  Tambahan utama          Tingkat perubahan
                    dipertahankan                             yang disarankan
  ----------------- ----------------- ----------------------- ------------------
  2                 COCOMO, mode      Penghubung Project      Revisi konseptual
                    proyek, rumus,    Charter--Backlog,       dengan struktur
                    studi kasus,      asumsi/ketidakpastian   lama tetap menjadi
                    Epic, User Story, estimasi, estimasi      dasar
                    INVEST,           biaya, Cost Baseline    
                    Acceptance        dan Contingency Reserve 
                    Criteria, Jira    secara proporsional     
                    backlog, dua                              
                    aktivitas dan                             
                    rubrik                                    

  4                 Tutorial dasar    Prototipe sebagai       Pertahankan
                    Figma dan         validasi awal,          praktik Figma,
                    pembuatan         keterlacakan User       perkuat konsep dan
                    prototipe yang    Story--User             validasi
                    ada pada modul    Flow--Acceptance        
                    lama (perlu       Criteria, stakeholder   
                    dicocokkan dengan review/approval         
                    PDF)                                      

  6                 Functional vs     Perencanaan pengujian,  Revisi
                    Non-Functional    bukti pengujian,        ringan/penguatan
                    Testing, jenis    analisis hasil,         analisis; jangan
                    pengujian,        rekomendasi dan         mengubah fokus
                    Pingdom,          evaluasi temuan         menjadi Sprint
                    Lighthouse,                               Reporting
                    Apptim, Pre-Lab,                          
                    Lab Session,                              
                    rubrik 40/35/25                           
  ------------------------------------------------------------------------------

**Arahan akhir:** Pertahankan materi lama yang masih digunakan dalam
praktik. Tambahkan konsep untuk menjelaskan alasan dan hubungan
antarpekerjaan. Perubahan harus membuat mahasiswa memahami tujuan
aktivitas, mampu melaksanakannya, dan dapat menjelaskan hasilnya---tanpa
membuat setiap modul menjadi terlalu teoritis atau memutus kesinambungan
proyek.


# 7. Daftar keputusan dan hal yang wajib dikonfirmasi

Gunakan daftar ini sebelum seluruh modul dinyatakan final. Jangan mengisi bagian yang belum pasti dengan asumsi.

| Isu | Kondisi yang diketahui | Tindakan |
|---|---|---|
| Ukuran kelompok | Modul 0 v1.0: tepat 3 orang; Modul 1 terbaru: 4–5 orang. | Perbarui Modul 0 menjadi 4–5 setelah pengesahan pengelola. |
| Peran tim | Modul 1 terbaru menggunakan lima peran. | Samakan penyebutan di Modul 0 dan modul terkait. |
| Modul 4 versi lama | PDF sumber belum tersedia saat rencana ini dibuat. | Audit PDF sebelum menetapkan materi lama yang dipertahankan. |
| Modul 6 | PDF yang diperiksa fokus pada Non-Functional Testing dan Performance Testing. | Pertahankan fokus tersebut; koreksi plan lama yang menyebut Sprint Simulation & Reporting. |
| Target Epic/User Story Modul 2 | Terdapat perbedaan antara Module Targets/rubrik dan Activity 2. | Konfirmasi target resmi; jangan diam-diam menganggap target 3 Epic dan 10 User Story final. |
| Durasi dan kalender | Modul 0 lama menyebut Weeks 1–6 dan Weeks 7–12; Ramadan memiliki ketentuan sesi daring 60 menit. Rencana operasional baru mengasumsikan sesi orientasi 100 menit. | Konfirmasi kalender dan durasi resmi. Rundown 100 menit hanya berlaku bila durasi tersebut disahkan. |
| Website praktikum | Modul 0 lama menyebut `https://mppl.codrihub.my.id`. | Verifikasi bahwa URL dan fitur masih aktif sebelum dicantumkan pada versi terbit. |
| Sanksi | Modul 0 lama menyebut sanksi setelah dua ketidakhadiran tanpa alasan sah dan terdokumentasi. | Konfirmasi kesesuaian dengan kebijakan akademik dan prosedur klarifikasi yang berlaku. |

## 8. Checklist finalisasi untuk penyusun setiap modul

Sebelum mengirimkan modul untuk ditinjau, pastikan:

- [ ] Isi modul sesuai fokus yang ditetapkan dalam peta Modul 0–6.
- [ ] Materi lama yang dipertahankan benar-benar ditemukan pada PDF sumber.
- [ ] Materi baru diberi alasan dan ditandai sebagai tambahan.
- [ ] Istilah dan artefak konsisten dengan modul sebelum dan sesudahnya.
- [ ] Tidak ada instruksi membuat ulang proyek/workspace/artefak yang seharusnya dilanjutkan.
- [ ] Tujuan, target, materi, aktivitas, keluaran, dan rubrik saling konsisten.
- [ ] Setiap aktivitas menyebutkan langkah, tools, hasil yang dikumpulkan, dan bukti yang diperlukan.
- [ ] Nama menu/fitur aplikasi telah disesuaikan dengan versi tools yang digunakan atau diberi catatan jika dapat berubah.
- [ ] Ketentuan administratif yang belum disahkan ditandai untuk konfirmasi, bukan ditulis sebagai keputusan final.
