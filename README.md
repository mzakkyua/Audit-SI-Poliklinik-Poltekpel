# Tugas Besar Audit Sistem Informasi (COBIT 2019) — Poliklinik Poltekpel Surabaya

**Mata Kuliah:** Audit Sistem Informasi (`SI231135`) — Kelas B, Prodi Sistem Informasi, Fasilkom UPN "Veteran" Jawa Timur  
**Dosen Pengampu:** Siti Mukaromah, S.Kom., M.Kom.  
**Kelompok:** **Audit jaya**
1. Balqis Trihapsari Adiratna (`23082010149`)
2. Jonatan Risa Siswanto (`23082010128`)
3. Ahmad Fadhoil (`23082010144`)
4. Muhammad Zakky Ulil Amry (`23082010086`)

---

## Ruang Lingkup Final (`Concluded Scope` — 3 Domain Terverifikasi Excel & Bimbingan Dosen)
Fokus audit adalah **layanan dan proses operasional Poliklinik Politeknik Pelayaran (Poltekpel) Surabaya** yang didukung oleh ekosistem 5 aplikasi aktif (*Trustmedis*, *Transmedic*, *Payment Bank BTN*, *SIM Poliklinik*, *Aplikasi Antrean*):

| Objective | Refined Score (DF) | Target *To-Be* (Asli Toolkit) | Fokus Audit |
| :--- | :---: | :---: | :--- |
| **`DSS05`** — *Managed Security Services* | `100` (Rank #1) | **Level 4** | Kontrol akses logis/fisik rekam medis pada 5 aplikasi, proteksi perangkat/WiFi, & *SoD* |
| **`MEA03`** — *Managed Compliance with External Requirements* | `100` (Rank #2 tie) | **Level 4** | Kepatuhan standar RME Kemenkes (Permenkes 24/2022), UU PDP, & tindak lanjut gap Trustmedis |
| **`DSS04`** — *Managed Continuity* | `70` (Rank #6) | **Level 3** | Prosedur darurat manual/BCP (pasien tanpa No. RM, kwitansi BTN, antrean WiFi), *backup*, & pemulihan |

---

## Arsitektur 3 Zona Repositori
- **`CONTEXT_AUDIT_SI.md`** — *Single Source of Truth (SSOT)* konteks, metodologi terkunci, hasil verifikasi Excel, dan checkpoint progres.
- **`01_DATA_KELOMPOK/` (Zona 1 — Data Aktual Kelompok):** Surat izin penelitian (`13797.pdf`), surat persetujuan dosen, hasil wawancara awal (PDF & catatan mentah `jawaban_mitra_wawancara_awal.txt`), dan workbook resmi COBIT 2019 kelompok (`COBIT_2019_Design_Toolkit_Poliklinik_Poltekpel.xlsx`).
- **`02_MATERI_ARAHAN_DOSEN/` (Zona 2 — Referensi & Karantina):** Materi kuliah, panduan resmi Bu Siti (Rumus NPLF, Peta Checkpoint, RPS, Contoh Struktur Laporan), template kosong ISACA, serta jurnal referensi pembanding (termasuk 3 PDF jurnal kesehatan/klinik untuk rujukan `DSS05`).
- **`03_OUTPUT_DELIVERABLES/` (Zona 3 — Kertas Kerja & Luaran):**
  0. `00_Panduan_Proyek_dan_Pembagian_Tugas.md` — Pusat navigasi, pembagian tugas adil & fleksibel (4 anggota), dan pelacak progres.
  1. `01_Pemetaan_RACI_Auditee_Poliklinik_Poltekpel.md` — Pemetaan RACI Auditee sah (`A`/`R`) untuk 19 *Management Practices* (`DSS05`, `MEA03`, `DSS04`) & cek *SoD*.
  2. `02_Panduan_Wawancara_Observasi_Audit_Checklist_Level_1_sd_4.md` — *Audit Working Paper* wawancara terstruktur, observasi langsung, & cek bukti fisik (Level 1–4 + 2 celah data wawancara awal).
  3. `03_Kertas_Kerja_Perhitungan_Capability_NPLF_Poliklinik_Poltekpel.xlsx` — Kertas kerja hitung NPLF & *Gap Analysis* otomatis 4 tab (`Summary_Gap_Analysis`, `DSS05`, `MEA03`, `DSS04`; kosong / siap diisi bukti aktual).
  4. `04_Referensi_Jurnal_Pembanding_Domain_COBIT_2019.md` — Daftar jurnal pembanding domain `DSS05`, `MEA03`, `DSS04` sesuai arahan bimbingan dosen.
  5. `05_Penjelasan_Toolkit_dan_Skrip_Bimbingan_Dosen.md` — Panduan membaca angka Toolkit dari nol + skrip presentasi bimbingan & Q&A dosen.

> **Catatan Privasi:** Repositori ini bersifat **PRIVATE** khusus internal kelompok karena memuat dokumen administrasi kampus dan materi perkuliahan.
