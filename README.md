# Aplikasi Pendataan PSAT — Maluku Utara

Aplikasi web satu berkas (`index.html`) untuk pendataan pengawasan Pangan Segar Asal Tumbuhan (PSAT) **pra-pasar** dan **post-market** di Provinsi Maluku Utara, oleh UPTD Balai Pengawasan Mutu dan Keamanan Pangan (BPMKP), Dinas Pangan Provinsi Maluku Utara.

## Fitur Utama
- **Penyimpanan Lokal Otomatis (`localStorage`)**: Data pendataan dan draf formulir tersimpan aman di perangkat sehingga tidak hilang saat halaman dimuat ulang atau sinyal terputus.
- **Sinkronisasi Otomatis & Sadar Koneksi**: Setiap entri baru langsung dikirim ke Google Sheets **“Rekap Pendataan PSAT — Maluku Utara”** (tab `Data PSAT`) dengan deteksi status online/offline, batas waktu (*timeout*), serta pengiriman ulang otomatis saat koneksi kembali.
- **Formulir Lapangan Cerdas**:
  - Tanggal otomatis mengikuti tanggal hari ini di perangkat.
  - Opsi **Pertahankan data kunjungan** untuk mencatat banyak komoditas di lokasi yang sama dengan cepat.
  - Input tambahan otomatis muncul untuk opsi *Lainnya* (petugas, jenis lokasi, buah/sayur lainnya).
  - Validasi dan penanda kontekstual untuk parameter uji sampel lab, nomor izin, temuan, tindak lanjut, serta estimasi nilai stok (`volume × harga`).
  - Mendukung **Edit**, **Lokasi Sama** (salin data kunjungan), **Simpan Draf Lokal**, dan konfirmasi hapus aman.
- **Data & Rekap Lengkap**:
  - Filter berdasarkan kata kunci, jenis pengawasan, hasil penilaian, kabupaten/kota, status sinkron, dan tanggal.
  - Tampilan responsif **Tabel** / **Kartu** (otomatis menyesuaikan layar HP & desktop) beserta ringkasan KPI terfilter.
  - Grafik sebaran di tab Input dapat diklik untuk langsung memfilter rekap.
  - Ekspor **CSV** (dengan perlindungan formula & UTF-8 BOM), **Salin Rekap WhatsApp** (dengan fallback clipboard), **Bagikan** (pada perangkat yang mendukung), **Cetak** laporan rapi, serta **Cadangkan / Pulihkan JSON**.
- **Panduan & Checklist Interaktif**: Checklist pemeriksaan 6 poin dengan progres tersimpan, alur pengawasan, dan referensi cepat status izin/sertifikat PSAT.
- **Aksesibilitas & Tema Tampilan**: Pilihan tema **Otomatis / Terang / Gelap** (dengan kontras tinggi untuk pemakaian di luar ruangan).

## Cara Pakai Petugas Lapangan
1. Buka tautan aplikasi dari HP (dapat ditambahkan ke layar utama browser).
2. Isi formulir pendataan (*Pra-pasar* atau *Post-market*).
3. Tekan **Simpan & Sinkronkan** — data tersimpan di perangkat dan terkirim langsung ke spreadsheet Rekap Pendataan PSAT.
4. Bila tidak ada sinyal, data tetap tersimpan dengan status **Menunggu sinkron** dan akan dikirim ulang otomatis saat online atau melalui tombol **Kirim Ulang** di tab **Data & Rekap**.
5. Gunakan **Unduh CSV** atau **Cadangkan JSON** secara berkala sebagai arsip cadangan.

## Catatan Teknis
- Tautan Google Apps Script (`SYNC_URL`), nama spreadsheet, daftar petugas/komoditas/kabupaten, dan skema 20 kolom payload tetap dipertahankan identik dengan versi sebelumnya.
- Seluruh aset (CSS, JS, ikon SVG, dan favicon) tergabung di dalam `index.html` agar mudah dijalankan dari GitHub Pages maupun dibuka langsung.

by matahari
