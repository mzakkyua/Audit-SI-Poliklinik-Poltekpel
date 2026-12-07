# 00. Panduan Proyek & Pembagian Tugas Kelompok
**Proyek:** Tugas Besar Audit Sistem Informasi (COBIT 2019) — **Poliklinik Politeknik Pelayaran (Poltekpel) Surabaya**  
**Mata Kuliah:** Audit Sistem Informasi (`SI231135`, Kelas B) — Dosen Pengampu: **Siti Mukaromah, S.Kom., M.Kom.**  
**Kelompok:** **Audit jaya** (Balqis Trihapsari Adiratna, Jonatan Risa Siswanto, Ahmad Fadhoil, Muhammad Zakky Ulil Amry)

> **Baca file ini terlebih dahulu!** Dokumen ini adalah pusat navigasi proyek, kesepakatan 3 domain final, dan pembagian peran yang adil serta fleksibel bagi seluruh 4 anggota kelompok.

---

## 1. Ruang Lingkup Final Terkunci (`Concluded Scope`)
Berdasarkan perhitungan rumus asli [COBIT_2019_Design_Toolkit_Poliklinik_Poltekpel.xlsx](file:///home/cycoel/Projects/Audit-SI-Poliklinik-Poltekpel/01_DATA_KELOMPOK/COBIT_2019_Design_Toolkit_Poliklinik_Poltekpel.xlsx), arahan bimbingan Bu Siti (Des 2026), dan konsensus kelompok:

| No | Objective | Refined Score | Target *To-Be* (Asli Toolkit) | Jumlah *Base Practices* | Fokus Utama Audit |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | **`DSS05`** — *Managed Security Services* | `100` (Rank #1) | **Level 4** | 7 (`DSS05.01–05.07`) | Kontrol akses logis/fisik rekam medis pada 5 aplikasi, keamanan perangkat/WiFi, & *SoD* |
| 2 | **`MEA03`** — *Managed Compliance with External Requirements* | `100` (Rank #2 tie) | **Level 4** | 4 (`MEA03.01–03.04`) | Kepatuhan Permenkes RME (24/2022), UU PDP (27/2022), & tindak lanjut gap Trustmedis |
| 3 | **`DSS04`** — *Managed Continuity* | `70` (Rank #6) | **Level 3** | 8 (`DSS04.01–04.08`) | Prosedur darurat/BCP (pasien tanpa No. RM, kwitansi BTN, antrean WiFi), *backup*, & rekonsiliasi |

**Aturan Metodologi Terkunci (Sesuai PDF & Bimbingan Bu Siti):**
- **Penilaian Objektif oleh Auditor (Bukan Sebar Kuesioner):** Seluruh skor (`0 / 0,5 / 1`) ditentukan secara objektif oleh auditor berdasarkan wawancara terstruktur ke Auditee RACI, observasi langsung, dan pemeriksaan dokumen/bukti pendukung.
- **Fleksibilitas Pengumpulan Bukti:** Pengumpulan bukti dapat dilakukan secara fleksibel melalui kunjungan langsung ke lokasi (wawancara/observasi fisik), wawancara daring/WhatsApp terstruktur dengan Auditee RACI, maupun pengiriman bukti dokumen/SOP/screenshot (dengan tetap menjaga kerahasiaan data pasien).
- **Ambang Eksak NPLF & Stop Rule (ISO/IEC 33020):** `N` (`< 15%`), `P` (`15%–50%`, inklusif `50%`), `L` (`> 50%–85%`, inklusif `85%`), `F` (`> 85%`). Pengukuran dihentikan bila PA berstatus `P`/`N` atau sudah mencapai batas Target *To-Be*.
- **Luaran Akhir Wajib:** Laporan Akhir (*Hardcover*) + Lampiran Wajib (tautan Excel DF & NPLF, foto bukti konsultasi dosen, log bukti wawancara/observasi, lembar penilaian antar anggota terpisah) + **Video Tutorial** dari awal–akhir yang menampilkan **keempat anggota kelompok berbicara**.

---

## 2. Pembagian Peran & Tanggung Jawab (Adil & Fleksibel untuk 4 Anggota)
Agar kontribusi seluruh anggota merata (tidak ada yang sekadar menyusun format laporan di akhir), setiap anggota bertanggung jawab penuh atas **riset jurnal referensi**, **pengumpulan/verifikasi bukti (luring maupun daring/WA)**, **analisis/penyusunan bahan**, serta **bagian presentasi & video tutorial**:

| Anggota | Peran Utama & Pengumpulan Bukti (Luring / Daring / WA) | Riset Jurnal & Referensi | Kontribusi Analisis, Laporan & Video |
| :--- | :--- | :--- | :--- |
| **Jonatan Risa Siswanto** (`23082010128`) | **PIC Domain `MEA03` (Target L4 — 4 Practices)**<br>• Pengumpulan bukti & wawancara terstruktur (luring/daring/WA) dengan **Kepala Unit Poliklinik** terkait kepatuhan RME, surat pengajuan *upgrade* Trustmedis, & komplain Pusdatin. | Riset & bedah jurnal pembanding **`MEA03`** + regulasi Permenkes 24/2022 (RME) & UU PDP 27/2022. | Dokumentasi DF1–DF11 (Bab 4.3–4.4), bahan presentasi DF, + perhitungan NPLF, temuan, & rekomendasi **`MEA03`**. |
| **Muhammad Zakky Ulil Amry** (`23082010086`) | **PIC Domain `DSS04` (Target L3 — 8 Practices)**<br>• Koordinasi komunikasi/akses mitra Poliklinik + pengumpulan bukti & wawancara/observasi (luring/daring/WA) bersama **Staf Admisi/RM, Farmasi & Tim IT** terkait fallback manual (tanpa No. RM, kwitansi BTN, antrean WiFi) & *backup*. | Riset & bedah jurnal pembanding **`DSS04`** (BCP/DRP faskes) + pengelolaan RACI & *Audit Working Paper*. | Perhitungan NPLF, temuan, & rekomendasi **`DSS04`** + pengelolaan repositori GitHub & arsip bukti dokumentasi. |
| **Ahmad Fadhoil** (`23082010144`) | **PIC Domain `DSS05` (Target L4 — 7 Practices)**<br>• Pengumpulan bukti & wawancara/observasi (luring/daring/WA) bersama **Tim IT Poltekpel & Admisi/RM** terkait antivirus, keamanan WiFi, *endpoint*, akun/hak akses 5 aplikasi, akses fisik ruang RM, & *log* keamanan. | Bedah 3 PDF jurnal **`DSS05`** di Zona 2 (`Sodik & Nugraheni JUTIF 2022`, `RSUD XYZ`, `Medis Care`) + jurnal tambahan `DSS05`. | Perhitungan NPLF, temuan, & rekomendasi **`DSS05`** + integrasi tab **`Summary_Gap_Analysis`** & grafik perbandingan Bab 4.5. |
| **Balqis Trihapsari Adiratna** (`23082010149`) | **PIC Data Pendukung, Verifikasi Bukti & Integrasi Laporan**<br>• Penggalian **2 Celah Data Wawancara Awal** (riwayat audit TI sebelumnya & frekuensi/dampak 6 *pain points*) serta verifikasi checklist ***SoD*** (dapat dilakukan secara luring maupun daring/WA bersama narasumber/tim), transkripsi wawancara, & verifikasi kelengkapan bukti lampiran. | Riset jurnal pembanding konteks klinik/faskes + landasan teori Audit SI (Bab 2) & standar sitasi/daftar pustaka. | Kompilasi & penyelarasan **Laporan Akhir (*Hardcover*)** dari draf temuan tiap PIC + kelengkapan seluruh Lampiran Wajib (Log Bukti, Bukti Konsultasi Dosen, Daftar Pustaka). |

> **Catatan Koordinasi Fleksibel:** Anggota yang berkesempatan hadir langsung di lokasi Poliklinik Poltekpel Surabaya mengambil **foto dokumentasi fisik, surat izin, dan observasi langsung** mewakili tim, sementara anggota lain dapat tetap berkontribusi aktif melalui **wawancara daring/WA terstruktur, verifikasi bukti dokumen, bedah jurnal, dan penyusunan analisis domain masing-masing**.

---

## 3. Pelacak Progres Proyek
- [x] **Tahap 1 — Wawancara Awal & Profil Mitra:** Selesai (`01_DATA_KELOMPOK/Hasil Wawancara Awal...pdf` & `jawaban_mitra_wawancara_awal.txt`).
- [x] **Tahap 2 — COBIT 2019 Design Toolkit (`DF1–DF10` + `DF11`):** Selesai & terverifikasi rumus asli Excel (`01_DATA_KELOMPOK/COBIT_2019_Design_Toolkit_Poliklinik_Poltekpel.xlsx`).
- [x] **Tahap 3 — Kesepakatan 3 Domain Final & Target Asli Toolkit (`DSS05 L4`, `MEA03 L4`, `DSS04 L3`):** Selesai & sinkron dengan bimbingan Bu Siti.
- [x] **Tahap 4 — Persiapan Kertas Kerja Auditor (`RACI`, `Audit Checklist L1–L4`, `Excel NPLF`, `Jurnal Pembanding`, `Skrip Bimbingan`):** Selesai di `03_OUTPUT_DELIVERABLES/`.
- [ ] **Tahap 5 — Pengumpulan Bukti (Wawancara Auditee RACI, Observasi, Review Dokumen) & Unduh Jurnal Tambahan (`MEA03`/`DSS04`).**
- [ ] **Tahap 6 — Pengisian Skor Auditor pada Excel NPLF, *Gap Analysis*, Temuan & Rekomendasi (Bab 4.5–4.7).**
- [ ] **Tahap 7 — Finalisasi Laporan Akhir (*Hardcover*), Lampiran Wajib, & Rekaman Video Tutorial (4 Anggota).**

---

## 4. Aturan Main Repositori
1. **Isolasi 3 Zona:** `01_DATA_KELOMPOK/` khusus data aktual Poliklinik Poltekpel; `02_MATERI_ARAHAN_DOSEN/` khusus materi Bu Siti, template kosong, & PDF jurnal pembanding (karantina); `03_OUTPUT_DELIVERABLES/` khusus seluruh hasil kerja kelompok.
2. **Anti-Fiktif & Privasi:** Jangan pernah mengarang skor atau bukti lapangan. Pastikan repo GitHub tetap **Private** dan samarkan data pribadi pasien pada setiap foto/screenshot bukti.
3. **Konsistensi 100%:** Angka pada Excel DF, Excel NPLF, Laporan Akhir, dan Video Tutorial wajib 100% sama.
