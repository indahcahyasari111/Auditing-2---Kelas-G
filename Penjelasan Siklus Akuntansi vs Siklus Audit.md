# Penjelasan Konsep: Siklus Akuntansi vs. Siklus Audit
*(Perspektif Mata Kuliah Auditing 2 / Pemeriksaan Akuntansi Lanjutan)*

Gambar di atas menunjukkan perbandingan fundamental antara **arah kerja akuntansi (pencatatan data)** dan **arah kerja audit (pengujian bukti)**. Dalam mata kuliah Auditing 2, pemahaman atas arah aliran data ini menjadi fondasi utama dalam merancang **Pengujian Pengendalian (Test of Controls)** dan **Pengujian Substantif atas Transaksi & Saldo (Substantive Tests)**.

---

## 1. Bagian Atas: SIKLUS AKUNTANSI (Forward Processing / Aliran Maju)

$$\text{Dokumen Sumber} \longrightarrow \text{Jurnal} \longrightarrow \text{Buku Besar \& Sub-Ledger} \longrightarrow \text{Laporan Keuangan}$$

### A. Penjelasan Konseptual
Siklus akuntansi bergerak dari **kiri ke kanan (arah maju)**:
1. **Dokumen Sumber (*Source Documents*):** Transaksi riil bisnis dibuktikan dengan dokumen fisik/digital (misalnya: *Sales Order*, Surat Jalan / *Bill of Lading*, Faktur Penjualan / *Sales Invoice*, atau Bukti Kas Masuk).
2. **Jurnal (*Journalizing*):** Dokumen transaksi dianalisis dan dicatat secara kronologis ke dalam jurnal (misalnya: Jurnal Penjualan, Jurnal Penerimaan Kas).
3. **Buku Besar (*General Ledger*) & Buku Pembantu (*Sub-Ledger*):** Data jurnal di-*posting* ke masing-masing akun buku besar dan buku pembantu (misalnya: rincian piutang per pelanggan).
4. **Laporan Keuangan (*Financial Statements*):** Saldo buku besar diikhtisarkan ke neraca saldo (*trial balance*) dan disajikan dalam Neraca, Laporan Laba Rugi, dan Laporan Arus Kas.

### B. Relevansi dalam Auditing (Tujuan Asersi: *Kelengkapan / Completeness*)
Dalam audit, jika auditor mengikuti arah siklus akuntansi (dari dokumen menuju laporan keuangan/catatan), teknik ini disebut **Tracing (Penelusuran Maju)**.
* **Tujuan Asersi:** Menguji **Kelengkapan (*Completeness*)** dan **Pisah Batas (*Cutoff*)**.
* **Fokus Risiko:** *Understatement* (ada transaksi riil yang tidak dicatat/disembunyikan oleh entitas).
* **Contoh pada Siklus Pendapatan:**
  Auditor mengambil sampel dokumen Surat Jalan (*Bill of Lading*) dari gudang, lalu menelusuri apakah sudah dibuatkan faktur, dicatat di jurnal penjualan, dan masuk ke buku besar piutang.

---

## 2. Bagian Bawah: SIKLUS AUDIT (Top-Down / Reverse Processing / Aliran Mundur)

$$\text{Laporan Keuangan} \longrightarrow \text{Buku Besar \& Sub-Ledger} \longrightarrow \text{Jurnal} \longrightarrow \text{Dokumen Sumber}$$

### A. Penjelasan Konseptual
Siklus audit bergerak dari **kiri ke kanan pada gambar (arah mundur dari perspektif akuntansi)**:
1. **Laporan Keuangan:** Auditor memulai dari angka saldo akun yang disajikan oleh manajemen dalam laporan keuangan (misalnya: Saldo Piutang Usaha Rp 10 Miliar, Penjualan Rp 50 Miliar).
2. **Buku Besar & Buku Pembantu:** Auditor meminta rincian daftar saldo (*aged trial balance*) dan mencocokkan total saldo pembantu dengan saldo buku besar.
3. **Jurnal:** Mengidentifikasi entri jurnal spesifik yang membentuk saldo tersebut.
4. **Dokumen Sumber (*Supporting Documents*):** Auditor memeriksa dokumen pendukung yang mendasari entri jurnal tersebut (faktur, surat jalan terotorisasi, pesanan pelanggan).

### B. Relevansi dalam Auditing (Tujuan Asersi: *Keterjadian / Keberadaan - Occurrence / Existence*)
Jika auditor bergerak dari angka yang tercatat mundur ke dokumen pembukti, teknik ini disebut **Vouching (Pemeriksaan Bukti Transaksi)**.
* **Tujuan Asersi:** Menguji **Keterjadian (*Occurrence*)**, **Keberadaan (*Existence*)**, dan **Hak/Kewajiban (*Rights and Obligations*)**.
* **Fokus Risiko:** *Overstatement* (angka di laporan keuangan digelembungkan melalui pencatatan transaksi fiktif atau belum sah).
* **Contoh pada Siklus Pendapatan:**
  Auditor mengambil sampel saldo Piutang Usaha di Laporan Keuangan $\rightarrow$ telusuri ke kartu piutang pelanggan di Sub-Ledger $\rightarrow$ periksa entri Jurnal Penjualan $\rightarrow$ minta bukti fisik Surat Jalan (*Bill of Lading*) dan *Purchase Order* dari pelanggan.

---

## 3. Matriks Perbandingan: *Vouching* vs *Tracing*

| Dimensi | Siklus Akuntansi (Basis *Tracing*) | Siklus Audit (Basis *Vouching*) |
| :--- | :--- | :--- |
| **Arah Pengujian** | Dokumen Sumber $\rightarrow$ Catatan / Laporan Keuangan | Laporan Keuangan / Jurnal $\rightarrow$ Dokumen Sumber |
| **Tujuan Audit Utama** | Memastikan semua yang terjadi telah dicatat. | Memastikan semua yang dicatat benar-benar terjadi. |
| **Asersi Utama** | **Kelengkapan (*Completeness*)** | **Keterjadian / Keberadaan (*Occurrence / Existence*)** |
| **Kecenderungan Salah Saji** | *Understatement* (Pencatatan lebih rendah dari riil). | *Overstatement* (Pencatatan lebih tinggi dari riil). |
| **Penerapan Khas** | Menguji utang yang belum dicatat (*unrecorded liabilities*), barang terkirim tanpa faktur. | Menguji penjualan fiktif, piutang fiktif, aset yang tidak ada fisiknya. |

---

## 4. Hubungan dengan Flowchart Transaksi Penjualan & Piutang (Konteks Diagram Sebelumnya)

Pada flowchart alur penjualan dan 5 anomali yang dibahas sebelumnya, kedua arah ini diterapkan secara langsung:

1. **Kasus ANOMALI 4 (Invoice Diterbitkan Tanpa Adanya Bill of Lading / Sales Fiktif):**
   * **Metode Audit:** Dilakukan melalui **Siklus Audit (*Vouching*)**.
   * **Prosedur:** Auditor mengambil sampel dari saldo Penjualan di Laporan Keuangan $\rightarrow$ memeriksa entri di Jurnal Penjualan $\rightarrow$ meminta dokumen *Bill of Lading* (BL). Ketika BL tidak ditemukan, auditor mendeteksi adanya penjualan fiktif (*sham sales* / pelanggaran asersi *Occurrence*).

2. **Kasus ANOMALI 3 (Pengiriman Barang Tanpa Penerbitan Faktur Penjualan / *Unbilled Shipment*):**
   * **Metode Audit:** Dilakukan melalui **Arah Siklus Akuntansi (*Tracing*)**.
   * **Prosedur:** Auditor mengambil sampel fisik Surat Jalan / *Bill of Lading* (BL-88403) di Gudang $\rightarrow$ menelusuri ke Jurnal Penjualan dan Subledger Piutang. Ketika tidak ditemukan fakturnya, auditor mendeteksi barang keluar yang belum ditagih/dibukukan (*unbilled shipment* / pelanggaran asersi *Completeness*).

3. **Kasus ANOMALI 2 (Cutoff Violation: Barang Dikirim Jan 2024, BL Di-backdate ke Des 2023):**
   * **Metode Audit:** Pengujian Pisah Batas (*Sales Cutoff Test*).
   * **Prosedur:** Auditor membandingkan tanggal dokumen pengiriman barang terakhir sebelum tutup buku dan pertama setelah tutup buku terhadap tanggal pencatatan jurnal penjualan untuk menguji asersi **Pisah Batas (*Cutoff*)**.

---

## 5. Ringkasan untuk Ujian / Pemahaman Kuliah Auditing 2
* **Akuntan menyusun laporan keuangan** secara induktif/maju (*bottom-up*): dari bukti transaksi $\rightarrow$ laporan.
* **Auditor memverifikasi laporan keuangan** secara deduktif/mundur (*top-down*): dari saldo akun $\rightarrow$ menelusuri bukti pendukung untuk membuktikan kewajaran asersi manajemen.