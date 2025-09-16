📌 Deskripsi
- Service frontend untuk mencatat transaksi keuangan (pemasukan dan pengeluaran).

⚙️ Tech Stack
- React.js
- Webpack 5

🔗 Integrasi
Diekspos ke fe-host-mm sebagai remote module.

📝 Catatan
- Perlu pagination / infinite scroll jika data transaksi sangat besar.
- Pastikan ada validasi double entry agar transaksi tidak ganda.

🏗 Arsitektur
Microfrontend: independen, di-load via host.
Microservices: komunikasi ke service transaksi backend.