# PEMETAAN RACI & PENENTUAN AUDITEE (COBIT 2019)
**Objek Audit:** Layanan & Proses Operasional Poliklinik Politeknik Pelayaran (Poltekpel) Surabaya  
**Mata Kuliah:** Audit Sistem Informasi (`SI231135`) — Dosen Pengampu: Siti Mukaromah, S.Kom., M.Kom.  
**Kelompok:** Audit jaya (Balqis Trihapsari Adiratna, Jonatan Risa Siswanto, Ahmad Fadhoil, Muhammad Zakky Ulil Amry)  
**Baseline Scope Terverifikasi Excel (`Canvas` & Bimbingan Bu Siti):** `DSS05` (`100`, Target L4), `MEA03` (`100`, Target L4), `DSS04` (`70`, Target L3), `DSS02` (`55`, Target L3)

---

## 1. Landasan Metodologi: Auditee vs Responden (Sesuai Arahan Resmi & Bimbingan Bu Siti)
Mengacu pada panduan resmi dosen (*Perhitungan Capability Level: Rumus NPLF dan Auditee vs Responden — COBIT 2019*) dan penegasan langsung Bu Siti saat bimbingan:
1. **Audit ≠ Sebar Kuesioner Survei:** Istilah *responden* dan penyebaran kuesioner digunakan dalam survei opini kuantitatif (disebar ke banyak karyawan lalu dirata-rata). Dalam audit berbasis standar **ITAF/ISACA & COBIT 2019**, **tidak ada penyebaran kuesioner** — pihak yang diperiksa adalah **Auditee** (pemegang peran **`A`** dan **`R`** pada Tabel RACI), dan seluruh penilaian (`0 / 0,5 / 1`) ditentukan secara **objektif oleh auditor** melalui wawancara terstruktur, observasi langsung, serta pemeriksaan bukti fisik/dokumen (*work product*).
2. **Alat Bantu Berupa Panduan Wawancara & Audit Checklist:** Instrumen pada file `02_Panduan_Wawancara_Observasi_Audit_Checklist_Level_1_sd_4.md` berfungsi sebagai **kertas kerja (*Audit Working Paper*) auditor** saat mewawancarai Auditee RACI dan mengobservasi lapangan — bukan angket untuk diisi sendiri oleh staf klinik.
3. **Aturan Resolusi Perbedaan Jawaban Antar Auditee:**
   - Satu nilai status (`0` / `0,5` / `1`) per aktivitas merepresentasikan bukti objektif auditee yang paling relevan.
   - Jika RACI menunjuk lebih dari satu auditee untuk aktivitas yang sama dan jawaban/bukti mereka berbeda:
     1. **Prioritaskan bukti dari peran `Accountable (A)`** sebagai penentu akhir, dengan jawaban peran `Responsible (R)` sebagai bukti pendukung.
     2. Jika perbedaan terjadi antara dua peran yang sama-sama **`Responsible (R)`** tanpa bukti dokumen yang memverifikasi salah satunya, **gunakan nilai yang lebih rendah (lebih konservatif)** sesuai prinsip skeptisisme profesional auditor — **jangan dirata-rata**.

---

## 2. Translasi Peran Generik COBIT 2019 ke Struktur Nyata Poliklinik Poltekpel Surabaya

Karena Poliklinik Poltekpel Surabaya merupakan unit layanan kesehatan skala kecil (**23 tenaga kesehatan** tanpa divisi IT internal; seluruh dukungan teknis ditangani **Tim IT Pusat Poltekpel** dan sebagian aplikasi dikendalikan **Pusdatin Kemenhub / Vendor Trustmedis / Bank BTN**), peran generik ISACA COBIT 2019 dipetakan ke **3 kelompok peran aktual** berikut:

| Kelompok Peran Nyata di Lapangan | Komposisi SDM Aktual (Hasil Wawancara Awal) | Padanan Peran Generik COBIT 2019 (ISACA) | Cakupan Sistem / Proses yang Dikuasai |
| :--- | :--- | :--- | :--- |
| **1. Kepala Unit Poliklinik** | 1 orang (*merangkap Dokter Umum*) | *Business Process Owner*, *Compliance Owner (tingkat unit)*, *Continuity Sponsor*, penanggung jawab SOP & otorisasi akses unit klinik | Kebijakan/SOP kerahasiaan rekam medis, pengajuan *upgrade*/komplain ke pusat, otorisasi prosedur darurat manual, supervisi 23 SDM |
| **2. Staf Operasional Klinik** *(diwakili peran kunci paling terdampak)* | 22 personel lainnya: **Admisi (2)**, **Ahli Gizi merangkap Admisi (1)**, **Farmasi (2)**, Dokter Umum (3), Dokter Gigi (2), Perawat D3 (6), Perawat S1 Profesi (3), Perawat Gigi D3 (1), Radiologi (1), Analis (1) | *Business Process Users / Operational Staff*, *Data Custodians (Rekam Medis/Admisi)*, *First-line Continuity Executors* | **Admisi/RM:** Trustmedis, Transmedic, Payment BTN, Antrean, fallback manual tanpa No. RM & kwitansi stempel basah.<br>**Farmasi:** SIM Poliklinik (tahap transisi).<br>**Perawat/Dokter:** layanan rawat jalan & akses rekam medis. |
| **3. Tim IT Poltekpel Surabaya** | Unit IT Pusat Poltekpel Surabaya *(eksternal dari 23 SDM klinik, internal kampus)* | *Head of IT Operations*, *Service Manager / Service Desk*, *Information Security Manager (fungsi operasional CISO)*, *IT Continuity & Infrastructure Manager*, *Head of Development (SIM Poliklinik)* | Penanganan seluruh kendala/insiden 5 aplikasi, jaringan WiFi (Aplikasi Antrean), manajemen akun/hak akses teknis, pengembangan SIM Poliklinik, backup & koordinasi teknis ke Pusdatin/BTN/vendor |

> **Catatan Batas Kewenangan Eksternal:** Untuk **Transmedic** (kendali fitur di Pusdatin Kemenhub), **Trustmedis** (vendor beli putus tanpa *maintenance*), dan **Payment (Bank BTN)** (sistem perbankan eksternal), audit tetap difokuskan pada **proses operasional dan koordinasi yang berada dalam kendali Poliklinik & Tim IT Poltekpel** (sesuai Aturan Emas ruang lingkup audit).

**Legenda RACI:**
- **`A` (Accountable):** Penanggung jawab akhir atas terlaksananya aktivitas (tepat **1 peran** per *Management Practice*).
- **`R` (Responsible):** Pelaksana langsung aktivitas dan penyedia bukti operasional/teknis.
- **`C` (Consulted):** Pihak yang dimintai masukan/konfirmasi dua arah.
- **`I` (Informed):** Pihak yang diberi informasi hasil/status pelaksanaan.

---

## 3. Tabel Pemetaan RACI per Objective Final (`Concluded Scope`)

### 3.1 `DSS05` — Managed Security Services *(Refined Score: `100` | Target *To-Be*: Level 4)*
Fokus audit: pengamanan akses logis & fisik rekam medis lintas 5 aplikasi, proteksi perangkat/jaringan WiFi klinik, pengelolaan dokumen sensitif (rekam medis & kwitansi manual), serta pemisahan tugas (*SoD*).

| Kode & Management Practice COBIT 2019 | Peran Generik RACI ISACA (Acuan Utama)* | Kepala Unit Poliklinik | Staf Operasional Klinik (Admisi/RM/Farmasi) | Tim IT Poltekpel | Auditee Sah (A & R) & Fokus Verifikasi Lapangan |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **DSS05.01** *Protect against malicious software* | A: CISO; R: Head IT Operations | I | C | **A / R** | **Tim IT Poltekpel** — cek antivirus, *update* berkala, & pencegahan *malware* pada PC klinik (Admisi, Poli, Farmasi). |
| **DSS05.02** *Manage network and connectivity security* | A: CISO; R: Head IT Operations | I | I | **A / R** | **Tim IT Poltekpel** — cek segmentasi & pengamanan jaringan WiFi klinik (terutama jalur Aplikasi Antrean, Transmedic, Payment BTN). |
| **DSS05.03** *Manage endpoint security* | A: CISO; R: Head IT Operations | C | **R** | **A / R** | **Tim IT Poltekpel (`A/R`) & Staf Operasional (`R`)** — cek kunci layar/*password* PC klinik, pembatasan USB/perangkat pribadi, & keamanan perangkat operasional. |
| **DSS05.04** *Manage user identity and logical access* | A: CISO / Business Process Owner; R: Head IT Operations, Business Process Owners | **A** *(otorisasi akses klinik)* | **R** *(pengguna akun sesuai peran)* | **R** *(administrasi akun teknis)* | **Kepala Unit (`A`), Tim IT (`R`), Staf Admisi/Farmasi (`R`)** — cek pembagian *user ID* per peran pada 5 aplikasi, tidak ada *sharing password*, review hak akses berkala, & cek **SoD** (perangkapan peran). |
| **DSS05.05** *Manage physical access to I&T assets* | A: Head IT Operations / Business Process Owner; R: Facilities/Operations | **A** *(area fisik klinik)* | **R** *(ruang RM & PC loket)* | **R** *(perangkat jaringan/server)* | **Kepala Unit (`A`), Staf Admisi/RM (`R`), Tim IT (`R`)** — observasi akses fisik ruang rekam medis, posisi layar PC pendaftaran, & keamanan perangkat jaringan/server. |
| **DSS05.06** *Manage sensitive documents and output devices* | A: Business Process Owner / CISO; R: Business Process Owners | **A** | **R** | C | **Kepala Unit (`A`) & Staf Admisi/RM (`R`)** — cek SOP pengelolaan berkas rekam medis fisik, kwitansi manual stempel basah, cetakan hasil lab/radiologi, & printer loket. |
| **DSS05.07** *Manage vulnerabilities and monitor infrastructure for security-related events* | A: CISO; R: Head IT Operations | I | C | **A / R** | **Tim IT Poltekpel** — cek pemantauan *log* keamanan, deteksi kerentanan 5 aplikasi/WiFi, & apakah monitoring proaktif atau baru reaktif setelah ada keluhan. |

---

### 3.2 `MEA03` — Managed Compliance with External Requirements *(Refined Score: `100` | Target *To-Be*: Level 4)*
Fokus audit: kepatuhan layanan Poliklinik terhadap regulasi **Rekam Medis Elektronik (RME) Kemenkes**, regulasi perlindungan data pribadi pasien (UU PDP / kerahasiaan rekam medis), serta tindak lanjut atas gap **Trustmedis** yang belum terintegrasi RME Kemenkes.

| Kode & Management Practice COBIT 2019 | Peran Generik RACI ISACA (Acuan Utama)* | Kepala Unit Poliklinik | Staf Operasional Klinik (Admisi/RM/Farmasi) | Tim IT Poltekpel | Auditee Sah (A & R) & Fokus Verifikasi Lapangan |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **MEA03.01** *Identify external compliance requirements* | A: Compliance / Legal; R: Compliance, Business Process Owners, CISO | **A / R** | C | **R** | **Kepala Unit (`A/R`) & Tim IT (`R`)** — cek daftar/pemantauan regulasi eksternal yang mengikat klinik (Permenkes RME/SATUSEHAT, UU PDP, aturan Kemenhub untuk Transmedic). |
| **MEA03.02** *Optimize response to external requirements* | A: Compliance; R: Business Process Owners, CIO/IT | **A** | C | **R** | **Kepala Unit (`A`) & Tim IT (`R`)** — cek langkah penyesuaian SOP & sistem (termasuk bukti pengajuan *upgrade* Trustmedis yang ditolak, komplain fitur Transmedic ke Pusdatin, & penyesuaian SIM Poliklinik agar siap RME). |
| **MEA03.03** *Confirm external compliance* | A: Compliance; R: Business Process Owners, Head IT Operations | **A** | **R** | **R** | **Kepala Unit (`A`), Staf Admisi/RM (`R`), Tim IT (`R`)** — cek verifikasi berkala apakah input rekam medis di Transmedic/Trustmedis dan proses manual memenuhi ketentuan RME Kemenkes & SOP kerahasiaan pasien. |
| **MEA03.04** *Obtain assurance of external compliance* | A: Compliance; R: Audit/Compliance, Business Process Owners | **A / R** | I | C | **Kepala Unit (`A/R`)** — cek apakah pernah dilakukan evaluasi/audit kepatuhan internal/eksternal (terkait langsung dengan Celah Data #1: riwayat audit/evaluasi sebelumnya) dan tindak lanjut temuannya. |

---

### 3.3 `DSS04` — Managed Continuity *(Refined Score: `70` | Target *To-Be*: Level 3)*
Fokus audit: kesiapan & kelangsungan layanan operasional Poliklinik saat **Trustmedis/Transmedic error** (dampak kritis: pasien dilayani tanpa No. RM), **Payment Bank BTN trouble** (kwitansi tunai manual stempel basah), **WiFi Aplikasi Antrean mati/bug**, serta mekanisme *backup* & rekonsiliasi data pasca-gangguan.

| Kode & Management Practice COBIT 2019 | Peran Generik RACI ISACA (Acuan Utama)* | Kepala Unit Poliklinik | Staf Operasional Klinik (Admisi/RM/Farmasi) | Tim IT Poltekpel | Auditee Sah (A & R) & Fokus Verifikasi Lapangan |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **DSS04.01** *Define the business continuity policy, objectives and scope* | A: Business Continuity Manager / Head of Unit; R: Business Process Owners, CIO | **A / R** | C | **R** | **Kepala Unit (`A/R`) & Tim IT (`R`)** — cek apakah ada kebijakan/SOP tertulis tentang batas waktu toleransi gangguan (*RTO/RPO* sederhana) dan cakupan layanan kritis (pendaftaran, pembayaran, farmasi, antrean). |
| **DSS04.02** *Maintain business resilience* | A: Business Process Owner / BCM; R: Head IT Operations, Business Process Owners | **A** | **R** | **R** | **Kepala Unit (`A`), Staf Operasional (`R`), Tim IT (`R`)** — cek identifikasi titik kegagalan tunggal (*single point of failure*, mis. ketergantungan penuh Aplikasi Antrean pada 1 jaringan WiFi & ketergantungan tunggal ke Tim IT) serta mitigasi cadangannya. |
| **DSS04.03** *Develop and implement a business continuity response* | A: BCM / Head of Unit; R: Business Process Owners, Head IT Operations | **A** | **R** | **R** | **Kepala Unit (`A`), Staf Admisi/Farmasi (`R`), Tim IT (`R`)** — cek prosedur *fallback* tertulis vs informal saat Trustmedis/Transmedic error (penanganan No. RM), BTN *trouble* (kwitansi manual stempel basah), dan Antrean error (nomor manual). |
| **DSS04.04** *Exercise, test and review the BCP and DRP* | A: BCM; R: Business Process Owners, Head IT Operations | **A** | **R** | **R** | **Kepala Unit (`A`), Staf Operasional (`R`), Tim IT (`R`)** — cek apakah prosedur darurat/BCP pernah diuji coba atau dievaluasi efektivitasnya (atau baru berjalan reaktif saat error terjadi). |
| **DSS04.05** *Review, maintain and improve the continuity plans* | A: BCM; R: Business Process Owners, Head IT Operations | **A / R** | C | **R** | **Kepala Unit (`A/R`) & Tim IT (`R`)** — cek apakah prosedur darurat diperbarui saat ada perubahan sistem (misalnya masuknya SIM Poliklinik di Farmasi atau gangguan berulang Payment BTN). |
| **DSS04.06** *Conduct continuity plan training* | A: BCM; R: HR / Business Process Owners | **A** | **R** | C | **Kepala Unit (`A`) & Staf Operasional (`R`)** — cek apakah seluruh staf klinik (terutama Admisi, Perawat, Farmasi) pernah diberi sosialisasi/pelatihan prosedur darurat manual & rekonsiliasi data. |
| **DSS04.07** *Manage backup arrangements* | A: Head IT Operations; R: Head IT Operations | I | C | **A / R** | **Tim IT Poltekpel (`A/R`)** — cek jadwal *backup* database lokal (Trustmedis, SIM Poliklinik, data laporan), lokasi penyimpanan *backup*, dan apakah *restore* pernah diuji. |
| **DSS04.08** *Conduct post-resumption review* | A: Business Process Owner / BCM; R: Business Process Owners, Head IT Operations | **A** | **R** | **R** | **Kepala Unit (`A`), Staf Admisi (`R`), Tim IT (`R`)** — **krusial:** cek proses rekonsiliasi pasca-sistem pulih (apakah pasien yang dilayani manual akhirnya didaftarkan ulang agar mendapat No. RM? Bagaimana rekonsiliasi kwitansi tunai manual dengan sistem Payment BTN?). |

---

### 3.4 `DSS02` — Managed Service Requests and Incidents *(Refined Score: `55` [Initial: `85`] | Target *To-Be*: Level 3)*
Fokus audit: alur pelaporan, pencatatan, klasifikasi prioritas, eskalasi, penyelesaian, dan pelaporan status gangguan/permintaan layanan harian lintas 5 aplikasi antara Staf Poliklinik dan **Tim IT Poltekpel** (serta eskalasi eksternal ke Pusdatin/BTN).

| Kode & Management Practice COBIT 2019 | Peran Generik RACI ISACA (Acuan Utama)* | Kepala Unit Poliklinik | Staf Operasional Klinik (Admisi/RM/Farmasi) | Tim IT Poltekpel | Auditee Sah (A & R) & Fokus Verifikasi Lapangan |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **DSS02.01** *Define incident and service request classification schemes* | A: Service Manager; R: Service Desk / Head IT Operations | C | I | **A / R** | **Tim IT Poltekpel (`A/R`)** — cek apakah ada skema kategori & tingkat prioritas insiden (misal: gangguan pendaftaran/pembayaran = *High*, bug minor = *Low*) serta klasifikasi permintaan layanan (*service request*). |
| **DSS02.02** *Record, classify and prioritize requests and incidents* | A: Service Manager; R: Service Desk, Users (pelapor) | I | **R** *(pelapor)* | **A / R** *(pencatat & pengklasifikasi)* | **Tim IT Poltekpel (`A/R`) & Staf Operasional (`R`)** — cek media pelaporan gangguan (apakah pakai sistem tiket/log tertulis atau sekadar chat WhatsApp/telepon informal?) dan konsistensi pencatatannya. |
| **DSS02.03** *Verify, approve and fulfill service requests* | A: Service Manager; R: Service Desk, Business Process Owner (approver) | **C / Approver** | I | **A / R** | **Tim IT Poltekpel (`A/R`) & Kepala Unit (`C`/persetujuan)** — cek alur permintaan layanan standar (pembuatan akun staf baru, penarikan laporan khusus, penyesuaian fitur SIM Poliklinik) & mekanisme otorisasinya. |
| **DSS02.04** *Investigate, diagnose and allocate incidents* | A: Service Manager; R: Service Desk / IT Operations | I | C | **A / R** | **Tim IT Poltekpel (`A/R`)** — cek cara investigasi & penentuan eskalasi (kapan ditangani internal Tim IT Poltekpel vs kapan dieskalasi ke Pusdatin Kemenhub untuk Transmedic atau Bank BTN untuk Payment). |
| **DSS02.05** *Resolve and recover from incidents* | A: Service Manager; R: IT Operations / Service Desk | I | C | **A / R** | **Tim IT Poltekpel (`A/R`)** — cek prosedur pemulihan layanan saat aplikasi/WiFi error, dokumentasi *workaround*, dan apakah ada target waktu penyelesaian (*SLA* internal). |
| **DSS02.06** *Close service requests and incidents* | A: Service Manager; R: Service Desk, Users (konfirmasi) | I | **R** *(konfirmasi selesai)* | **A / R** | **Tim IT Poltekpel (`A/R`) & Staf Operasional (`R`)** — cek apakah penutupan insiden disertai konfirmasi bahwa layanan klinik benar-benar sudah normal dan tercatat status penutupannya. |
| **DSS02.07** *Track status and produce reports* | A: Service Manager; R: Service Desk / IT Operations | **I / Penerima Laporan** | I | **A / R** | **Tim IT Poltekpel (`A/R`) & konfirmasi Kepala Unit (`I`)** — cek apakah ada rekap/laporan tren insiden berkala (frekuensi error WiFi, BTN, Trustmedis) yang dilaporkan ke Kepala Unit untuk pencegahan gangguan berulang. |

---

## 4. Checklist Khusus Pengecekan *Segregation of Duties (SoD)*
Sesuai *Panduan COBIT 2019* Bu Siti (Langkah 4) dan standar CISA, auditor wajib memeriksa potensi konflik perangkapan tugas/kewenangan berikut saat kunjungan lapangan:
1. **Kepala Unit merangkap Dokter Umum (`1 orang`):** Cek apakah otorisasi hak akses rekam medis dan evaluasi kepatuhan SOP tetap memiliki mekanisme pemeriksaan silang (*checks & balances*) atau terdokumentasi terpisah dari aktivitas pelayanan medis harian.
2. **Ahli Gizi merangkap Admisi (`1 orang`):** Cek apakah staf tersebut memiliki hak akses/akun berbeda untuk fungsi admisi/billing (*Payment BTN*, pendaftaran *Trustmedis/Transmedic*) versus fungsi pelayanan gizi, guna mencegah konflik akses data finansial & medis.
3. **Ketergantungan Tunggal pada Tim IT Poltekpel:** Cek apakah terdapat pemisahan antara pihak yang menyetujui pembuatan/perubahan hak akses (**Kepala Unit Poliklinik**) dan pihak yang mengeksekusi secara teknis (**Tim IT Poltekpel**), serta apakah aktivitas akun *administrator* tercatat dalam *log*.

---

## 5. Rencana Pembagian Sesi Wawancara Auditee (Efisien & Sesuai RACI)
Agar kunjungan lapangan efisien dan tepat sasaran tanpa membebani layanan pasien:
- **Sesi 1 — Kepala Unit Poliklinik** *(~30–40 menit):* Fokus `MEA03` (`A` seluruh practice), `DSS04` (`A` kebijakan BCP, fallback, pasca-pemulihan), `DSS05.04–05.06` (otorisasi akses & SOP rekam medis), `PA 2.1–4.2` tata kelola unit, + **2 Celah Data Wawancara Awal**.
- **Sesi 2 — Perwakilan Staf Operasional Klinik (Admisi/Rekam Medis & Farmasi)** *(~30–40 menit):* Fokus bukti pelaksanaan harian `DSS05.03–05.06`, `MEA03.03`, `DSS04.02–04.04/04.06/04.08` (alur manual tanpa No. RM, kwitansi stempel basah BTN, antrean manual), `DSS02.02/02.06` (pelaporan gangguan), + **Celah Data #2** (frekuensi & dampak nyata insiden harian) + observasi langsung loket & ruang RM.
- **Sesi 3 — Perwakilan Tim IT Poltekpel Surabaya** *(~30–45 menit):* Fokus `DSS05.01–05.04/05.07` (antivirus, WiFi, *endpoint*, administrasi akun, monitoring kerentanan), `DSS04.02/04.07/04.08` (ketahanan WiFi/aplikasi & *backup/restore*), `DSS02.01–02.07` (alur tiket/pencatatan, prioritas, SLA, eskalasi ke Pusdatin/BTN, laporan insiden), serta `MEA03.01–03.03` (dukungan teknis RME/SIM Poliklinik).

---

> **Catatan Transparansi Akademik (COBIT 2019):**  
> Seluruh kode dan nama *Management Practice* di atas (`DSS05.01–05.07`, `MEA03.01–03.04`, `DSS04.01–04.08`, `DSS02.01–02.07`) mengikuti struktur resmi **COBIT 2019**. Mengacu pada catatan resmi Bu Siti (*Perhitungan Capability Level*, hal. 5), matriks RACI lengkap 26 peran organisasi dan redaksi rinci *activities* serta *Input/Output* resmi berada pada publikasi berbayar **ISACA — *COBIT 2019 Framework: Governance and Management Objectives***. Kolom *"Peran Generik RACI ISACA"* pada dokumen ini merupakan ringkasan peran inti (`A/R`) untuk pemetaan ke konteks unit klinik skala kecil; apabila saat bimbingan diperlukan kutipan teks persis seluruh 26 kolom RACI ISACA, kelompok dapat melakukan verifikasi silang langsung melalui akses resmi ISACA / `cobitonline.isaca.org`.
