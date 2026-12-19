# Treasury Desk

Platform manajemen kas, pengendalian anggaran lintas divisi, dan meja persetujuan pengeluaran multi-entitas untuk perusahaan menengah, organisasi, koperasi, dan yayasan. Dirancang untuk membantu tim keuangan menjaga disiplin anggaran, kejelasan wewenang, dan kesiapan audit dalam satu ruang kerja terpadu.

## Nilai & Kapabilitas Utama

- **Isolasi Multi-Entitas & Akses Berbasis Peran:** Mendukung pengelolaan banyak entitas dalam satu platform dengan pemisahan hak akses yang tegas untuk pengaju, verifikator, penyetuju, bendahara, dan auditor.
- **Alur Persetujuan Bertingkat (*Segregation of Duties*):** Setiap pengeluaran melalui pemeriksaan dan persetujuan berjenjang sesuai nilai transaksi, memastikan satu pihak tidak dapat mengajukan sekaligus menyetujui transaksinya sendiri.
- **Pengendalian Pagu Anggaran Proaktif:** Alokasi dana divisi dikunci sejak pengajuan dikirim dengan ambang peringatan, eskalasi persetujuan tambahan, hingga penguncian otomatis saat batas anggaran tercapai.
- **Buku Besar Berpresisi Penuh:** Mencatat seluruh transaksi dalam satuan nilai bulat tanpa pembulatan desimal, memisahkan tegas pemasukan, pengeluaran, dan transfer antar-dompet (termasuk pencatatan terpisah untuk biaya administrasi), serta mengganti penghapusan permanen dengan pembatalan atau jurnal balik berjejak.
- **Jejak Audit Permanen & Terverifikasi:** Setiap perubahan data tercatat dalam riwayat yang tidak dapat diubah maupun dihapus, lengkap dengan verifikasi keutuhan secara kriptografis untuk mendukung pemeriksaan internal dan eksternal.
- **Pelaporan Siap Audit:** Menyediakan ringkasan siap cetak bergaya eksekutif dalam format PDF serta paket kerja spreadsheet berformula dinamis untuk analisis lanjutan tanpa angka total statis.
- **Ketahanan Transaksi Paralel:** Dirancang untuk menjaga konsistensi saldo dan batas anggaran saat banyak pengajuan atau pencairan diproses bersamaan, guna mencegah pengeluaran ganda dan selisih pencatatan.

## Modul Antarmuka

Antarmuka mengadopsi pendekatan operasional bersih dengan dukungan tema terang dan gelap serta tata letak responsif di berbagai ukuran layar.

| Modul | Gambaran Fungsi |
| :--- | :--- |
| **Approval Desk** | Ringkasan indikator utama, antrean pengajuan bertingkat, filter pencarian cepat, dan panel rincian riwayat persetujuan. |
| **Budget Matrix** | Pemantauan utilisasi pagu per divisi lengkap dengan penanda status ambang serta pengelolaan revisi dan realokasi anggaran. |
| **Treasury Ledger** | Ikhtisar saldo dompet kas dan bank, pencatatan mutasi transaksi, rekonsiliasi saldo, dan verifikasi keseimbangan buku besar. |
| **Audit Explorer** | Penelusuran riwayat aktivitas permanen, pemeriksaan keutuhan jejak audit, dan inspeksi detail perubahan data. |
| **Ekspor Laporan** | Pemilihan periode laporan, pratinjau kesiapan audit, serta pengunduhan laporan spreadsheet dan PDF sesuai hak akses pengguna. |

## Stack Teknologi

- **Bahasa:** TypeScript
- **Antarmuka:** React & Tailwind CSS
- **Runtime:** Bun
- **Basis Data:** PostgreSQL
- **Infrastruktur:** Docker

---

Dokumentasi teknis dan akses demo tersedia berdasarkan permintaan.
