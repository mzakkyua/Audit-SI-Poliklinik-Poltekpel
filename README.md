# Tugas Besar Audit Sistem Informasi (COBIT 2019) — Poliklinik Poltekpel Surabaya

**Mata Kuliah:** Audit Sistem Informasi (`SI231135`) — Kelas B, Prodi Sistem Informasi, Fasilkom UPN "Veteran" Jawa Timur  
**Dosen Pengampu:** Siti Mukaromah, S.Kom., M.Kom.  
**Kelompok:** **Audit jaya**
1. Balqis Trihapsari Adiratna (`23082010149`)
2. Jonatan Risa Siswanto (`23082010128`)
3. Ahmad Fadhoil (`23082010144`)
4. Muhammad Zakky Ulil Amry (`23082010086`)

---

## Ruang Lingkup Final (`Concluded Scope` — Terverifikasi Excel & Bimbingan Dosen)
Fokus audit adalah **layanan dan proses operasional Poliklinik Politeknik Pelayaran (Poltekpel) Surabaya** yang didukung oleh ekosistem 5 aplikasi aktif (*Trustmedis*, *Transmedic*, *Payment Bank BTN*, *SIM Poliklinik*, *Aplikasi Antrean*):

| Objective | Refined Score (DF) | Target *To-Be* | Fokus Audit |
| :--- | :---: | :---: | :--- |
| **`DSS05`** — *Managed Security Services* | `100` | **Level 4** | Kontrol akses logis/fisik rekam medis pada 5 aplikasi, proteksi perangkat/WiFi, & *SoD* |
| **`MEA03`** — *Managed Compliance with External Requirements* | `100` | **Level 4** | Kepatuhan standar RME Kemenkes, UU PDP, & tindak lanjut gap integrasi Trustmedis |
| **`DSS04`** — *Managed Continuity* | `70` | **Level 3** | Prosedur darurat manual/BCP (pasien tanpa No. RM, kwitansi BTN, antrean WiFi) & *backup* |
| **`DSS02`** — *Managed Service Requests & Incidents* | `55` | **Level 3** | Alur pelaporan, klasifikasi, eskalasi, & penanganan insiden harian oleh Tim IT Poltekpel |

---

## Arsitektur 3 Zona Repositori
- **`CONTEXT_AUDIT_SI.md`** — *Single Source of Truth (SSOT)* konteks, metodologi terkunci, hasil verifikasi Excel, dan checkpoint progres.
- **`01_DATA_KELOMPOK/` (Zona 1 — Data Aktual Kelompok):** Surat izin penelitian (`13797.pdf`), surat persetujuan dosen, hasil wawancara awal, dan workbook resmi COBIT 2019 kelompok (`COBIT_2019_Design_Toolkit_Poliklinik_Poltekpel.xlsx`).
- **`02_MATERI_ARAHAN_DOSEN/` (Zona 2 — Referensi & Karantina):** Materi kuliah, panduan resmi Bu Siti (Rumus NPLF, Peta Checkpoint, RPS, Contoh Struktur Laporan), template kosong ISACA, serta jurnal referensi pembanding.
- **`03_OUTPUT_DELIVERABLES/` (Zona 3 — Kertas Kerja & Luaran):**
  1. `01_Pemetaan_RACI_Auditee_Poliklinik_Poltekpel.md` — Pemetaan RACI Auditee sah (`A`/`R`) & cek *SoD*.
  2. `02_Panduan_Wawancara_Observasi_Audit_Checklist_Level_1_sd_4.md` — *Audit Working Paper* wawancara terstruktur, observasi langsung, & cek bukti fisik (Level 1–4 + 2 celah data wawancara awal).
  3. `03_Kertas_Kerja_Perhitungan_Capability_NPLF_Poliklinik_Poltekpel.xlsx` — Kertas kerja hitung NPLF & *Gap Analysis* otomatis (kosong / siap diisi data lapangan).
  4. `04_Referensi_Jurnal_Pembanding_Domain_COBIT_2019.md` — Daftar jurnal pembanding domain `DSS05`, `MEA03`, `DSS04`, `DSS02` sesuai arahan bimbingan dosen.

> **Catatan Privasi:** Repositori ini bersifat **PRIVATE** khusus internal kelompok karena memuat dokumen administrasi kampus dan materi perkuliahan.
