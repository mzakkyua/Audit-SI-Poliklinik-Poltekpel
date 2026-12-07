# 05. Panduan Memahami Hasil Design Toolkit & Skrip Presentasi Bimbingan Dosen
**Objek Audit:** Poliklinik Politeknik Pelayaran (Poltekpel) Surabaya — Kelompok **Audit jaya**  
**File Excel Acuan (Zona 1):** [COBIT_2019_Design_Toolkit_Poliklinik_Poltekpel.xlsx](file:///home/cycoel/Projects/Audit-SI-Poliklinik-Poltekpel/01_DATA_KELOMPOK/COBIT_2019_Design_Toolkit_Poliklinik_Poltekpel.xlsx)  
**Ruang Lingkup Final Terkunci:** **`DSS05` (`100`, Target L4)** | **`MEA03` (`100`, Target L4)** | **`DSS04` (`70`, Target L3)**

> **Untuk siapa dokumen ini?** Panduan belajar dari nol agar seluruh 4 anggota kelompok memahami arti angka di dalam Excel *Design Toolkit*, siap menjawab pertanyaan kritis dosen saat bimbingan/presentasi akhir, dan siap membuat naskah **Video Tutorial Kelompok**.

---

## BAGIAN 1: KONSEP DASAR (JANGAN SAMPAI TERTUKAR!)
1. **Apa fungsi Excel *Design Toolkit*?** COBIT 2019 punya **40 proses (GMO)**. Tidak mungkin mengaudit semuanya di unit kecil (23 personel). *Design Toolkit* berfungsi sebagai alat saringan objektif dari 10 faktor (`DF1–DF10`, ditambah `DF11` secara kualitatif) untuk memilih **domain prioritas** dan **Target Capability Level (*To-Be*)**.
2. **Jangan tertukar *Design Factor* vs *Capability Level*:**
   - **Design Factor (`Step 2` & `Step 3`):** Menentukan **apa yang diaudit** dan **target levelnya (*To-Be*)** — *bukan* nilai rapor Poliklinik.
   - **Capability Level (`Langkah 4`):** Mengukur **nilai rapor aktual Poliklinik (*As-Is*)** pada skala 0–5 dengan rumus **NPLF** melalui penilaian objektif auditor (wawancara Auditee RACI, observasi langsung, & cek dokumen — **bukan sebar survei**).
3. **Aturan Ambang Target Toolkit (Sheet `Canvas`):** Skor `≥ 75` → Target **Level 4**, `50–74` → **Level 3**, `25–49` → **Level 2**, `< 25` → **Level 1**.

---

## BAGIAN 2: RINGKASAN LOGIKA INPUT `DF1–DF11` POLIKLINIK POLTEKPEL SURABAYA

| DF | Faktor | Input Utama yang Diisikan ke Excel | Alasan Berbasis Fakta Wawancara Awal |
| :---: | :--- | :--- | :--- |
| **DF1** | *Enterprise Strategy* | *Client Service/Stability* (`5`), *Cost Leadership* (`4`), *Growth* (`3`), *Innovation* (`2`) | Prioritas utama adalah kestabilan layanan pasien, tetapi sangat dibatasi anggaran (*upgrade* Trustmedis ditolak). |
| **DF2** | *Enterprise Goals* | `EG03`, `EG05`, `EG06` = **`5`**; `EG02, 07, 08, 09, 11, 12` = `4`; `EG04, 10` = `3`; `EG01, 13` = `2` | Kepatuhan RME Kemenkes, budaya layanan pasien, dan keberlangsungan operasional menjadi tujuan tertinggi. |
| **DF3** | *Risk Profile* | `4×4 (16)`: Arsitektur TI, Infra Ops, *Software Failures*, Vendor/*3rd-Party*, Data Mgmt; `4×3 (12)`: *Noncompliance*; `4×2 (8)`: *Unauthorized Actions*, *Logical Attacks*; 11 lainnya Normal/Low (`1–9`) | Mencerminkan 5 aplikasi terpisah, WiFi/antrean error, kendala Trustmedis/BTN/Pusdatin, pasien tanpa No. RM, & gap RME. |
| **DF4** | *I&T-Related Issues* | Skor **`3`** (*Serious*): Insiden aplikasi (R8), layanan vendor/pihak ketiga (R9), kualitas & integrasi data (R21); lainnya `1`–`2` | Memetakan langsung 6 *pain points* operasional Poliklinik Poltekpel. |
| **DF5** | *Threat Landscape* | *High* `40%`, *Normal* `60%` | Menyimpan data rekam medis sensitif (ancaman nyata), namun di lingkungan institusi vokasi negeri. |
| **DF6** | *Compliance Req.* | *High* **`70%`**, *Normal* `30%`, *Low* `0%` | Sektor kesehatan wajib tunduk pada **Permenkes 24/2022 (RME)**, **UU PDP 27/2022**, & ketentuan Kemenhub. |
| **DF7** | *Role of IT* | *Factory* = **`5`**, *Support* = `3`, *Turnaround* = `3`, *Strategic* = `2` | Operasional harian klinik sangat bergantung pada 5 aplikasi; jika gangguan langsung beralih ke manual. |
| **DF8** | *Sourcing Model* | *Outsourcing* `50%`, *Insourced* `40%`, *Cloud* `10%` | Campuran vendor/Pusdatin/BTN (*outsourcing*) dan Tim IT Poltekpel (*insourced* — SIM Poliklinik & Antrean). |
| **DF9** | *IT Implementation* | *Traditional* `70%`, *Agile* `30%`, *DevOps* `0%` | Aplikasi eksternal kaku/tradisional; SIM Poliklinik dikembangkan bertahap oleh Tim IT internal. |
| **DF10** | *Tech Adoption* | *Follower* `60%`, *Slow Adopter* `30%`, *First Mover* `10%` | Mengikuti standar instansi & lambat *upgrade* akibat keterbatasan anggaran. |
| **DF11** | *Enterprise Size* | **23 personel** (kualitatif di Tahap 4 — tidak ada sheet input di Excel) | Unit kecil tanpa divisi IT sendiri → merampingkan ruang lingkup ke **3 *objective* prioritas tertinggi**. |

---

## BAGIAN 3: HASIL RUMUS ASLI EXCEL (`Canvas`) & ALASAN 3 DOMAIN FINAL

| Rank Excel | Objective | Initial (`DF1–4`) | **Refined (`DF1–10`)** | Suggested Target | Keputusan Final Kelompok |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **1** | **`DSS05` — Managed Security Services** | `75` | **`100`** | **Level 4** | **DIPILIH — Target Level 4** |
| **2** | **`MEA03` — Managed Compliance with External Requirements** | `75` | **`100`** | **Level 4** | **DIPILIH — Target Level 4** |
| 3 | `APO12` — Managed Risk | `45` | `75` | Level 4 | Tidak dipilih (ranah manajemen risiko strategis tingkat pusat Poltekpel) |
| 4 | `EDM03` — Ensured Risk Optimization | `40` | `75` | Level 4 | Tidak dipilih (domain *Governance/Board* tingkat direksi/pusat, bukan unit klinik) |
| 5 | `APO13` — Managed Security | `65` | `70` | Level 3 | Tidak dipilih (kebijakan ISMS pusat; kontrol keamanan operasional klinik sudah terwakili `DSS05`) |
| **6** | **`DSS04` — Managed Continuity** | `60` | **`70`** | **Level 3** | **DIPILIH — Target Level 3** |
| 7–8 | `DSS03` (`55`), `DSS02` (`55`) | `100` / `85` | `55` | Level 3 | Tidak dipilih terpisah (fokus 3 domain teratas sesuai skala 23 SDM; aspek pemulihan bersama Tim IT tetap tercakup di `DSS04` & `DSS05`) |

---

## BAGIAN 4: SKRIP BAHASA LISAN UNTUK BIMBINGAN / PRESENTASI & VIDEO TUTORIAL

> **1. Pembukaan & Objek Audit:**
> *"Selamat pagi/siang, Bu Siti. Kami dari Kelompok Audit jaya melaporkan progres finalisasi ruang lingkup dan persiapan pengumpulan bukti Audit SI berbasis COBIT 2019 pada **layanan dan proses operasional Poliklinik Poltekpel Surabaya** yang didukung 5 aplikasi aktif (Trustmedis, Transmedic, Payment Bank BTN, SIM Poliklinik, dan Aplikasi Antrean) dengan 23 personel tanpa divisi IT internal."*
>
> **2. Hasil Design Toolkit & 3 Domain Final (`4, 4, 3`):**
> *"Setelah seluruh input DF1 sampai DF10 kami hitung pada Excel COBIT 2019 Design Toolkit tanpa mengubah rumus bawaan ISACA, keluar peringkat teratas pada sheet Canvas. Sesuai arahan bimbingan Ibu sebelumnya untuk mempertahankan target asli Toolkit serta mempertimbangkan skala unit kecil 23 personel (DF11), kami mengunci **3 objective prioritas utama** tanpa *Adjustment* buatan, yaitu:*
> 1. ***DSS05 (Managed Security Services)*** *dengan skor 100 dan **Target Level 4** untuk mengaudit keamanan akses logis/fisik rekam medis pada 5 aplikasi serta pemisahan tugas (SoD);*
> 2. ***MEA03 (Managed Compliance with External Requirements)*** *dengan skor 100 dan **Target Level 4** untuk mengaudit kepatuhan Permenkes RME dan UU PDP termasuk gap Trustmedis yang belum terintegrasi RME Kemenkes; dan*
> 3. ***DSS04 (Managed Continuity)*** *dengan skor 70 dan **Target Level 3** untuk mengaudit kelangsungan layanan dan prosedur darurat manual saat aplikasi error (pasien tanpa No. RM, kwitansi manual Bank BTN, WiFi antrean mati, dan backup data).*
> *Adapun EDM03, APO12, dan APO13 tidak kami ambil karena berada di level tata kelola/kebijakan institusi pusat Poltekpel, bukan operasional harian unit Poliklinik."*
>
> **3. Kesiapan Pengumpulan Bukti (Tanpa Sebar Kuesioner):**
> *"Sesuai koreksi Ibu pada bimbingan sebelumnya, kami **tidak menyebar kuesioner survei**. Kami sudah menyusun **Pemetaan RACI Auditee** (Kepala Unit Poliklinik, Staf Admisi/RM & Farmasi, serta Tim IT Poltekpel), **Panduan Wawancara Terstruktur, Observasi & Audit Checklist** hingga Level 4 untuk DSS05 dan MEA03 serta Level 3 untuk DSS04, **Kertas Kerja Excel NPLF otomatis** (skala auditor `0 / 0,5 / 1` + aturan berjenjang & Stop Rule ISO/IEC 33020), serta **kumpulan jurnal pembanding** dengan domain yang sama."*

---

## BAGIAN 5: CONTEKAN CEPAT Q&A PERTANYAAN KRITIS DOSEN

1. ***"Kenapa DSS05 masuk skor 100 padahal di wawancara awal katanya data rekam medis aman sesuai SOP?"***
   - **Jawab:** Karena Poliklinik mengelola data medis sensitif yang diatur ketat oleh regulasi (**DF6 High = 70%** — Permenkes RME & UU PDP) pada **5 aplikasi yang terpisah**, sehingga bobot bawaan COBIT 2019 mendorong `DSS05` ke peringkat #1. Justru audit ini perlu membuktikan secara objektif ke Tim IT & Admisi apakah kontrol teknisnya (akun individual, *SoD* pada peran rangkap, WiFi, *logging*) benar-benar sekuat klaim SOP-nya.
2. ***"Kenapa target DSS05 dan MEA03 Level 4 — apakah pasti harus dihitung sampai PA 4.2?"***
   - **Jawab:** Penetapan Level 4 mengikuti saran asli Toolkit (`skor ≥ 75 → Level 4`) dan arahan bimbingan agar analisis *Gap* lebih tajam. Kertas kerja sudah kami siapkan sampai `PA 4.1` & `PA 4.2`; namun saat penilaian aktual di lapangan, kami tetap mengikuti **Stop Rule ISO/IEC 33020** — pengukuran berhenti bila suatu PA baru mencapai *Partially/Not* (`≤ 50%`).
3. ***"Kenapa tidak pakai kuesioner?"***
   - **Jawab:** Karena dalam Audit SI (ITAF/ISACA), yang menilai adalah **auditor secara objektif** berdasarkan triangulasi wawancara Auditee RACI, observasi langsung, dan pemeriksaan bukti fisik (*work product*), bukan merata-ratakan opini responden.
