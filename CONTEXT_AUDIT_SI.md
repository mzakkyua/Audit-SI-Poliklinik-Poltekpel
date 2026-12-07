# PROJECT CONTEXT: TUGAS BESAR AUDIT SISTEM INFORMASI (COBIT 2019)

## 1. Peran & Gaya Komunikasi AI
- Bertindak sebagai **Academic Companion & Technical Mentor** untuk mata kuliah Audit Sistem Informasi.
- Gunakan gaya bahasa **santai, natural, suportif, dan to the point** (panggil "bro" / bahasa diskusi mahasiswa), namun tetap menjaga ketepatan istilah akademik dan standar audit ISACA / COBIT 2019.
- Bantu pengguna menyelesaikan deliverables sekaligus memastikan pengguna **paham logika di balik setiap langkah** (untuk persiapan presentasi akhir dan video tutorial).

## 2. Identitas Mata Kuliah & Kelompok
- **Mata Kuliah:** Audit Sistem Informasi (Kode MK: SI231135, 3 SKS, TA Gasal 2026/2027)
- **Dosen Pengampu:** Siti Mukaromah, S.Kom., M.Kom. (NIP. `19810704 202121 2 011` — Kelas B, Prodi Sistem Informasi, Fasilkom UPN "Veteran" Jawa Timur)
- **Nama Kelompok:** Audit jaya
- **Anggota Kelompok (4 Mahasiswa):**
  1. Balqis Trihapsari Adiratna (NPM: 23082010149)
  2. Jonatan Risa Siswanto (NPM: 23082010128)
  3. Ahmad Fadhoil (NPM: 23082010144)
  4. Muhammad Zakky Ulil Amry (NPM: 23082010086)
- **Status Surat Izin Penelitian:** Surat pengajuan disetujui & ditandatangani dosen pengampu (`12 Okt 2026`). Surat resmi Fasilkom No. `7511/UN.63.7/XI/2026` (`09 Nov 2026`) ditandatangani Wakil Dekan I (`Dr. Ir. I Gede Susrama MD, ST. MT. IPU`, NIP. `19700619 202121 1 009`). Terdapat *typo* bawaan sistem cetak surat kampus (`"Poliklinik ?Politeknik Pelayaran Surabaya"`), sehingga akses masuk dikoordinasikan langsung melalui jalur internal (kakak dari Zakky yang bertugas di Poliklinik). Untuk penelitian mata kuliah tidak wajib surat balasan resmi; cukup bawa surat fisik dan ambil foto dokumentasi di lokasi.
- **Luaran Akhir Wajib:** Laporan akhir (*hardcover*) + demo, video tutorial pengerjaan dari awal sampai akhir yang menampilkan **keempat anggota kelompok berbicara**, serta kelengkapan lampiran resmi dosen (tautan perhitungan DF & Capability, bukti konsultasi dosen berfoto, bukti wawancara/observasi lapangan berfoto + transkrip/rekaman, dan lembar penilaian antar anggota kelompok terpisah).

## 3. Landasan Teori Kuliah (Baseline Dosen: Minggu 1–3) & Metodologi Resmi Bu Siti
- **Definisi Audit SI:** Ron Weber (1999) & Arens & Loebbecke.
- **Aturan Emas Ruang Lingkup Audit (Arahan Dosen):** Fokus audit adalah **layanan dan proses operasional Poliklinik Poltekpel Surabaya** yang didukung oleh ekosistem multi-aplikasinya—**BUKAN** evaluasi teknis satu aplikasi secara terisolasi.
- **Jenis Pengendalian:**
  - *General Controls (Pengendalian Umum):* Organisasi & pemisahan tugas (*Segregation of Duties*), Akses (Fisik & Logis), Pengembangan & Perubahan, serta Kelangsungan Bisnis (*BCP/DRP*).
  - *Application Controls (Pengendalian Aplikasi):* *Input Control*, *Processing Control*, dan *Output Control*.
- **Tiga Jenis Risiko Audit:** *Inherent Risk (IR)*, *Control Risk (CR)* (fokus utama kasus ini akibat kelemahan pengendalian umum/BCP/SoD), dan *Detection Risk (DR)*.
- **5 Tujuan Audit SI (Ron Weber):** Pengamanan Aset, Integritas Data (sangat krusial di kasus ini), Efektivitas Sistem, Efisiensi Sistem, dan Ekonomis.
- **Jenis Audit:** *Operational Audit* (khususnya *General/Management Audit* pada unit Poliklinik).
- **Standar:** ISACA (*IS Auditing Standards, Guidelines, Procedures*) disertai *professional judgement* auditor.
- **Metodologi Penilaian Capability Level & NPLF (Selaras PDF Resmi Bu Siti):**
  - **Rumus NPLF:** `Rating (%) = (Jumlah aktivitas pada level itu yang terpenuhi / Jumlah aktivitas pada level itu) x 100%` (bobot setara `1/N`).
  - **Skala Skor Aktivitas (Keputusan Kelompok):** Menggunakan **3 nilai (`0` / `0,5` / `1`)**:
    - `1` (*Terpenuhi* — kata kunci: `"Dilakukan, ..."`): Aktivitas dilakukan konsisten sesuai deskripsi resmi COBIT 2019 dan ada bukti pendukung (*work product*) yang jelas.
    - `0,5` (*Sebagian* — kata kunci: `"Sebagian, ..."`): Aktivitas dilakukan namun tidak konsisten, belum lengkap, masih informal, atau baru reaktif.
    - `0` (*Belum* — kata kunci: `"Belum, ..."`): Aktivitas tidak dilakukan sama sekali atau tidak ada bukti pendukung apa pun.
  - **Ambang Batas ISO/IEC 33020 & PDF Resmi Bu Siti:** *Not Achieved (N)* `< 15%`, *Partially Achieved (P)* `15%–50%` (inklusif `50%`), *Largely Achieved (L)* `> 50%–85%` (inklusif `85%`), *Fully Achieved (F)* `> 85%`.
  - **Struktur Process Attribute (PA):**
    - **Level 1 (`PA 1.1 Process Performance`):** Dinilai dari daftar *Management Practice* resmi tiap *objective* (*base practice*).
    - **Level 2 (`PA 2.1 Performance Management` & `PA 2.2 Work Product Management`) & Level 3 (`PA 3.1 Process Definition` & `PA 3.2 Process Deployment`):** Dinilai dari *generic practice* standar ISO/IEC 33004 yang seragam di semua proses dan dinilai sebagai pasangan pada tiap level.
  - **Aturan Berjenjang & Stop Rule:**
    - Level 1 resmi tercapai mulai dari status **Largely (L)**.
    - Untuk naik ke Level `k+1`, Level `k` wajib mencapai **Fully (F)** (`> 85%`) **DAN** seluruh PA pada Level `k+1` minimal **Largely (L)**.
    - Jika PA pada suatu level berstatus **Largely (L)**, pengukuran tetap dilanjutkan ke PA level berikutnya *hanya untuk melihat detail gap*, tetapi level berikutnya **tidak boleh diklaim tercapai**.
    - Jika PA berstatus **Partially (P)** atau **Not (N)**, pengukuran **dihentikan** pada level tersebut. Pengukuran juga berhenti jika sudah mencapai **Target Capability Level**.
  - **Aturan Auditee vs Responden & Larangan "Sebar Kuesioner" (Dipertegas Bimbingan Bu Siti — Des 2026):** Audit SI **TIDAK menyebar kuesioner survei** ke responden umum. Seluruh penilaian (`0 / 0,5 / 1`) dilakukan secara **objektif oleh auditor** melalui **wawancara terstruktur ke Auditee RACI, observasi langsung, dan pemeriksaan bukti fisik/dokumen**. Penentuan narasumber wajib merujuk pada **Tabel RACI** resmi COBIT 2019 (role *Accountable* dan *Responsible*). Jika >1 auditee berbeda jawaban untuk aktivitas yang sama: utamakan bukti dari role *Accountable*; jika sesama *Responsible* tanpa bukti dokumen pemverifikasi, pilih nilai yang **lebih rendah (konservatif)**.
  - **Target Capability Level Mengikuti Saran Asli Toolkit & Kesepakatan 3 Domain Final (Bimbingan Bu Siti & Konsensus Tim — Des 2026):** Saran default COBIT 2019 Design Toolkit berdasarkan skor prioritas (`≥75 → Level 4`, `≥50 → Level 3`, `≥25 → Level 2`, `<25 → Level 1`) **dipertahankan apa adanya pada 3 objective prioritas utama (`DSS05=L4`, `MEA03=L4`, `DSS04=L3`)** tanpa penurunan target dan tanpa *Adjustment* buatan, sehingga proporsional bagi skala klinik (23 SDM), selaras rentang panduan Bu Siti (3–5 *objective*), dan tajam untuk *Gap Analysis*.
  - **Rujukan Jurnal Pembanding Domain Sama (Arahan Bimbingan Bu Siti — Des 2026):** Mengingat dokumen resmi berbayar ISACA (*COBIT 2019 Governance and Management Objectives*) sangat tebal dan mahasiswa bukan auditor profesional bersertifikat, kelompok merujuk **jurnal audit COBIT 2019 dengan domain yang sama (`DSS05`, `MEA03`, `DSS04`)** sebagai acuan rincian indikator aktivitas, kriteria bukti lapangan, dan dasar rekomendasi — dengan tetap mengunci rumus NPLF dan *Stop Rule* resmi PDF Bu Siti.

## 4. Data Objek Audit (Hasil Wawancara Awal Mitra)
- **Mitra:** Poliklinik Politeknik Pelayaran (Poltekpel) Surabaya.
- **5 Sistem Informasi / Aplikasi Aktif:**
  1. **Trustmedis:** Pelayanan paket pemeriksaan, rawat jalan, dan penunjang medis. *Kendala:* Belum terintegrasi dengan RME Kemenkes karena skema beli putus (tidak ada *maintenance*; pengajuan biaya *upgrade* ditolak).
  2. **Transmedic:** Aplikasi dari Pusdatin Kemenhub (dipakai seluruh UPT Perhubungan), sudah terintegrasi RME Kemenkes, khusus rawat jalan (Poli Umum & Poli Gigi). *Kendala:* Item/fitur di dalamnya kurang lengkap; sudah komplain untuk penyesuaian tetapi belum bisa karena kendali dari pusat dan keterbatasan anggaran.
  3. **Payment (Bank BTN):** Sistem pembuatan *billing* pembayaran *cashless* (transfer mobile banking / SMS banking semua bank). *Kendala:* Jika sistem Bank BTN *trouble*, pembayaran yang sudah ditransfer pasien tidak ter-update lunas hingga masa berlaku pembayaran *expired*.
  4. **Sistem Informasi Manajemen (SIM) Poliklinik:** Aplikasi internal yang dibuat oleh Tim IT Poltekpel; sudah dipakai oleh bagian farmasi, namun secara keseluruhan masih dalam progres transisi dan pengembangan (belum *launching* penuh).
  5. **Aplikasi Antrean:** Digunakan untuk pengambilan dan pemanggilan nomor antrean seluruh layanan klinik. *Kendala:* Sangat bergantung pada koneksi WiFi; jika WiFi putus/error langsung *auto error / nge-bug*.
  - *(Catatan Pelaporan: Seluruh laporan bisa ditarik dan difilter dari masing-masing aplikasi).*
- **Struktur Tim & Jumlah SDM (Total 23 Personel Klinik + Tim IT Pusat Poltekpel):**
  - Kepala Unit merangkap Dokter Umum (1)
  - Dokter Umum lainnya (3) — *total 4 Dokter Umum*
  - Dokter Gigi (2)
  - Admisi (2)
  - Ahli Gizi merangkap Admisi (1)
  - Farmasi (2)
  - Radiologi (1)
  - Analis (1)
  - D3 Perawat (6)
  - S1 Profesi Perawat (3)
  - D3 Perawat Gigi (1)
  - **Dukungan Teknis:** Tim IT Poltekpel menangani seluruh kendala aplikasi dan pengembangan SIM Poliklinik (khusus Transmedic kendali berada di Pusdatin Kemenhub).
- **Prosedur Darurat Manual (Fallback) & Keamanan Data:**
  - *Trustmedis & Transmedic error:* Pasien tetap dilayani secara manual tanpa didaftarkan ke sistem, sehingga **tidak mendapatkan Nomor Rekam Medis (No. RM)** karena No. RM terbit otomatis oleh sistem.
  - *Payment BTN trouble:* Pembayaran diterima tunai sementara dan dibuatkan kwitansi manual berstempel basah.
  - *Aplikasi Antrean error:* Menggunakan nomor antrean manual.
  - *Kerahasiaan Data:* Rekam medis dijaga sangat ketat sesuai SOP; hanya pihak berkepentingan yang memiliki hak akses.
- **2 Celah Data Belum Tergali dari Wawancara Awal (Wajib Digali Saat Kunjungan Lapangan):**
  1. Riwayat audit sistem informasi atau evaluasi tata kelola TI sebelumnya.
  2. Frekuensi terjadinya masing-masing masalah dan tingkat dampaknya terhadap operasional klinik.

## 5. Pemetaan & Perhitungan COBIT 2019 Design Toolkit (Checkpoint 1–4 — Terverifikasi Rumus Asli Excel)
- **File Workbook Resmi Kelompok (Zona 1):** `01_DATA_KELOMPOK/COBIT_2019_Design_Toolkit_Poliklinik_Poltekpel.xlsx` *(disalin dari template ISACA `tkt_eng_1218.xlsx`, seluruh rumus dihitung ulang via LibreOffice Calc, 186 chart & 96 drawing utuh 100%)*.
- **Input Sheet DF1 (`D7:D10`, Skala 1–5):** Growth/Acquisition = `3`, Innovation/Differentiation = `2`, Cost Leadership = `4`, Client Service/Stability = `5`.
- **Input Sheet DF2 (`E6:E18`, Skala 1–5):** EG01=`2`, EG02=`4`, EG03=`5`, EG04=`3`, EG05=`5`, EG06=`5`, EG07=`4`, EG08=`4`, EG09=`4`, EG10=`3`, EG11=`4`, EG12=`4`, EG13=`2`.
- **Input Sheet DF3 (`E6:F24`, Impact × Likelihood 1–5 — Lengkap 19 Kategori):**
  - `4 × 4 (16)`: *Enterprise/IT architecture* (`R10`), *IT operational infrastructure incidents* (`R11`), *Software failures* (`R15`), *Third-party/supplier incidents* (`R17`), *Data & information management* (`R24`).
  - `4 × 3 (12)`: *Noncompliance* (`R18`).
  - `4 × 2 (8)`: *Unauthorized actions* (`R12`), *Logical attacks* (`R16`).
  - **11 Kategori Lainnya (Normal/Low `1–9` sesuai profil Poliklinik Poltekpel):**
    - `3 × 3 (9)`: *IT expertise, skills & behavior* (`R9` — belum ada staf IT di klinik).
    - `3 × 2 (6)`: *Program & projects life cycle management* (`R7` — transisi SIM Poliklinik), *Software adoption/usage problems* (`R13` — fitur Transmedic & adopsi SIM).
    - `2 × 2 (4)`: *IT investment decision making* (`R6`), *IT cost & oversight* (`R8`), *Hardware incidents* (`R14`), *Acts of nature* (`R21`), *Technology-based innovation* (`R22`).
    - `1 × 2 (2)` / `2 × 1 (2)`: *Industrial action* (`R20`), *Environmental* (`R23`).
    - `1 × 1 (1)`: *Geopolitical Issues* (`R19`).
- **Input Sheet DF4 (`F6:F25`, Skala 1–3):**
  - Skor `3` (*Serious Issue*): Baris 8 (insiden aplikasi/error), Baris 9 (masalah layanan pihak ketiga/vendor), Baris 21 (kualitas & integrasi data).
  - Skor `1` (*No Issue*): Baris 6, 7, 10, 11, 20, 23, 24 (privasi data terjaga SOP), 25.
  - Skor `2` (*Issue*): Baris 12, 13, 14, 15, 16, 17, 18, 19, 22.
- **Input Sheet DF5 (`B7:B8`):** High = `40%`, Normal = `60%`.
- **Input Sheet DF6 (`B7:B9`):** High = `70%`, Normal = `30%`, Low = `0%`.
- **Input Sheet DF7 (`B6:B9`, Skala 1–5):** Support = `3`, Factory = `5`, Turnaround = `3`, Strategic = `2`.
- **Input Sheet DF8 (`B6:B8`):** Outsourcing = `50%`, Cloud = `10%`, Insourced = `40%`.
- **Input Sheet DF9 (`B6:B8`):** Agile = `30%`, DevOps = `0%`, Traditional = `70%`.
- **Input Sheet DF10 (`B6:B8`):** First mover = `10%`, Follower = `60%`, Slow adopter = `30%`.
- **DF11 (Enterprise Size — Kualitatif Tahap 4):** 23 personel klinik tanpa divisi IT sendiri (unit kecil di bawah institusi vokasi Poltekpel → merampingkan ruang lingkup ke **3 *objective* prioritas teratas** sesuai rentang 3–5 *objective* panduan dosen).
- **3 Objective Final Terpilih (`Concluded Scope` — Checkpoint 4, Terverifikasi Sheet `Canvas`, Bimbingan Bu Siti & Konsensus Tim) & Target Capability Level:**
  1. **DSS05 — Managed Security Services** (Initial: `75` | **Refined: `100`** [Rank #1] | Suggested: Level 4 | **Agreed Target *To-Be*: Level 4**) — Audit kontrol akses logis/fisik rekam medis pada 5 aplikasi, pembagian hak akses sesuai SOP, proteksi perangkat/jaringan, serta pemisahan tugas (*SoD*).
  2. **MEA03 — Managed Compliance with External Requirements** (Initial: `75` | **Refined: `100`** [Rank #2 tie] | Suggested: Level 4 | **Agreed Target *To-Be*: Level 4**) — Audit kepatuhan standar RME Kemenkes (Permenkes 24/2022) dan regulasi perlindungan data pasien (UU PDP 27/2022), termasuk tindak lanjut gap Trustmedis yang belum terintegrasi RME Kemenkes.
  3. **DSS04 — Managed Continuity** (Initial: `60` | **Refined: `70`** [Rank #6 — tertinggi di ranah operasional harian klinik] | Suggested: Level 3 | **Agreed Target *To-Be*: Level 3**) — Audit prosedur darurat/BCP saat Trustmedis/Transmedic error (pasien dilayani tanpa No. RM), Payment BTN *trouble* (kwitansi manual stempel basah), WiFi antrean mati, *backup*, serta koordinasi pemulihan bersama Tim IT Poltekpel.
- **Keputusan Target Capability Level (Hasil Bimbingan Bu Siti & Konsensus Tim — Des 2026):**
  - Seluruh **3 *objective* final** menggunakan **Target *To-Be* 100% sesuai *Suggested Target Capability Level* asli COBIT 2019 Design Toolkit (`DSS05=L4`, `MEA03=L4`, `DSS04=L3`)** tanpa penurunan target dan tanpa *Adjustment* buatan. Kertas kerja `DSS05` & `MEA03` disiapkan hingga **Level 4 (`PA 4.1` & `PA 4.2`)**, sementara eksekusi penilaian tetap mengikuti *Stop Rule* ISO/IEC 33020.
- **Justifikasi *Professional Judgement* Resolusi Konflik Prioritas (Objective Lain yang Tidak Dipilih):**
  - **`APO12` (Refined `75`, Rank #3) & `EDM03` (Refined `75`, Rank #4):** Berada di ranah tata kelola (*Governance/Board*) dan manajemen risiko strategis tingkat institusi pusat Poltekpel Surabaya, bukan proses operasional harian unit Poliklinik (23 SDM).
  - **`APO13` (Refined `70`, Rank #5):** Fokus pada tata kelola ISMS tingkat kebijakan pusat; pengamanan operasional harian akses rekam medis dan 5 aplikasi di klinik sudah terwakili lebih langsung oleh `DSS05` (`100`).
  - **`DSS03` (Refined `55`, Rank #7) & `DSS02` (Refined `55`, Rank #8):** Untuk menjaga fokus dan ketercapaian audit pada unit skala kecil (`DF11`: 23 SDM) dalam 3 *objective* prioritas teratas (skor `100, 100, 70`), `DSS03` dan `DSS02` tidak dijadikan *objective* terpisah; aspek koordinasi penanganan gangguan bersama Tim IT Poltekpel tercakup relevan melalui mekanisme respon kelangsungan & pemulihan (`DSS04`) serta pemantauan keamanan (`DSS05`).

## 6. Tahapan Pekerjaan Selanjutnya (To-Do)
1. ~~**Pembangunan & Verifikasi Excel COBIT 2019 Kelompok:**~~ **SELESAI** (`01_DATA_KELOMPOK/COBIT_2019_Design_Toolkit_Poliklinik_Poltekpel.xlsx` + sinkronisasi `Canvas` 3 domain final `4, 4, 3` & `CONTEXT_AUDIT_SI.md`).
2. ~~**Penyusunan Paket Instrumen, Panduan Tim & Kertas Kerja Auditor (`03_OUTPUT_DELIVERABLES/`):**~~ **SELESAI** (`00_Panduan_Proyek_dan_Pembagian_Tugas.md`, `01_Pemetaan_RACI_Auditee_Poliklinik_Poltekpel.md`, `02_Panduan_Wawancara_Observasi_Audit_Checklist_Level_1_sd_4.md`, `03_Kertas_Kerja_Perhitungan_Capability_NPLF_Poliklinik_Poltekpel.xlsx`, `04_Referensi_Jurnal_Pembanding_Domain_COBIT_2019.md`, dan `05_Penjelasan_Toolkit_dan_Skrip_Bimbingan_Dosen.md`).
3. **Pengumpulan Bukti Audit (Luring / Daring / WA Terstruktur):** Wawancara terstruktur ke Auditee RACI, observasi langsung (oleh perwakilan tim yang hadir di lokasi), verifikasi dokumen/SOP/log, serta foto dokumentasi bersama narasumber dan surat izin (tanpa sebar kuesioner).
4. **Evaluasi Capability Level (*As-Is*) & Gap Analysis:** Perhitungan NPLF berjenjang sesuai aturan resmi Bu Siti, identifikasi temuan & rekomendasi berbasis bukti + rujukan jurnal pembanding, lalu penyusunan Laporan Akhir (*Hardcover*), Lampiran Wajib, dan Video Tutorial Kelompok.


## 8. Checkpoint Progres Terakhir (07 Desember 2026 — Konsolidasi 3 Domain Final & QA Lulus)
1. **Status File Final Selesai & Terverifikasi (Zona 1, Zona 2 & Zona 3):**
   - **Zona 1 (`01_DATA_KELOMPOK/`):**
     - `COBIT_2019_Design_Toolkit_Poliklinik_Poltekpel.xlsx` — **Selesai & Terverifikasi** (`DF1–DF10` + 11 kategori Normal/Low `DF3` terisi penuh; rumus `Canvas` menghasilkan 3 *objective* prioritas final `DSS05=100 [L4]`, `MEA03=100 [L4]`, `DSS04=70 [L3]`; `CRC OK` dengan 186 chart & 96 drawing utuh 100%).
     - `jawaban_mitra_wawancara_awal.txt` — arsip mentah asli wawancara awal mitra (dimerge dari repositori tim).
   - **Zona 2 (`02_MATERI_ARAHAN_DOSEN/`):**
     - Ditambahkan 3 PDF paper kesehatan/klinik terkarantina dari riset tim (`Sodik_Nugraheni_2022_JUTIF_Health_Clinic_COBIT2019.pdf`, `Paper_RSUD_XYZ_COBIT2019_DSS05.pdf`, `Paper_Medis_Care_COBIT2019_DSS05.pdf` — ketiganya relevan untuk rujukan `DSS05`).
   - **Zona 3 (`03_OUTPUT_DELIVERABLES/`):**
     - `00_Panduan_Proyek_dan_Pembagian_Tugas.md` — **Selesai** (pembagian tugas adil & fleksibel luring/daring/WA untuk 4 anggota kelompok).
     - `01_Pemetaan_RACI_Auditee_Poliklinik_Poltekpel.md` — **Selesai & Terverifikasi** (pemetaan 19 *Management Practices* resmi COBIT 2019 pada `DSS05`, `MEA03`, `DSS04` + checklist *SoD*).
     - `02_Panduan_Wawancara_Observasi_Audit_Checklist_Level_1_sd_4.md` — **Selesai & Terverifikasi** (*Audit Working Paper* wawancara + observasi + cek dokumen untuk `DSS05` [L1–L4], `MEA03` [L1–L4], `DSS04` [L1–L3] + 2 celah data wawancara awal).
     - `03_Kertas_Kerja_Perhitungan_Capability_NPLF_Poliklinik_Poltekpel.xlsx` — **Selesai & Terverifikasi** (4 tab: `Summary_Gap_Analysis`, `DSS05` [s.d. L4], `MEA03` [s.d. L4], `DSS04` [s.d. L3]; lulus uji LibreOffice Calc `0` error rumus & `CRC OK`).
     - `04_Referensi_Jurnal_Pembanding_Domain_COBIT_2019.md` — **Selesai** (daftar jurnal pembanding lengkap untuk `DSS05`, `MEA03`, `DSS04` termasuk 3 PDF yang sudah tersimpan di Zona 2).
     - `05_Penjelasan_Toolkit_dan_Skrip_Bimbingan_Dosen.md` — **Selesai** (panduan belajar angka Toolkit dari nol + skrip bimbingan & Q&A dosen yang 100% sinkron dengan 3 domain final `100, 100, 70`).
2. **Keputusan Metodologi & Konsensus Tim Terkunci:**
   - **3 Domain Final & Target Asli Toolkit:** **`DSS05` (Level 4)**, **`MEA03` (Level 4)**, **`DSS04` (Level 3)** — 100% selaras peringkat Excel, arahan bimbingan Bu Siti, dan kesepakatan 3 domain tim.
   - **Penilaian Objektif Auditor:** Tidak ada penyebaran kuesioner; seluruh skor (`0 / 0,5 / 1`) ditentukan objektif oleh auditor melalui wawancara Auditee RACI (luring/daring/WA terstruktur), observasi langsung, dan pemeriksaan bukti fisik/dokumen.
   - **Ambang Eksak NPLF & Stop Rule:** `N` (`< 15%`), `P` (`15%–50%`, inklusif `50%`), `L` (`> 50%–85%`, inklusif `85%`), `F` (`> 85%`); aturan leveling berjenjang ISO/IEC 33020 tetap mengikat.
3. **Status Anti-Fiktif:**
   - Seluruh data pengumpulan bukti lanjutan masih kosong secara eksplisit (**`[BELUM ADA DATA LAPANGAN]`** pada file `.md` dan **`0` sel input terisi** pada file `.xlsx` kertas kerja NPLF).
4. **Langkah Berikutnya Saat Sesi Dilanjutkan:**
   - Pengumpulan bukti wawancara/observasi (luring/daring/WA) & unduh jurnal tambahan `MEA03`/`DSS04` → input skor & bukti aktual ke `03_Kertas_Kerja_Perhitungan_Capability_NPLF_Poliklinik_Poltekpel.xlsx` → analisis *As-Is* & *Gap* → penyusunan Laporan Akhir (Bab 4.1–4.7 + Lampiran Wajib) & naskah video tutorial kelompok.
