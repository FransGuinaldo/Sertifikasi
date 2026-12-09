# Sertifikasi
**Nama : Francisco G I dc Corbafo**
---
**Nim : 255410003**
---
**Kelas : IF-1**
---

 YugabyteDB: Introduction to Distributed SQL (Practitioner Skills)

 Informasi Kredensial

Penerbit: Yugabyte University

Nama Kursus / Track: Introduction to Distributed SQL

Tingkat Kualifikasi: Practitioner — Skills

Tautan Verifikasi / Credly: (Tempelkan URL verifikasi resmi badge/sertifikat Anda di sini)

Tanggal Perolehan: (Isi tanggal kelulusan Anda, misal: 9 Desember 2026)

📖 Ringkasan Materi yang Dipelajari

Sertifikasi ini membahas konsep dasar basis data SQL terdistribusi (Distributed SQL) serta arsitektur inti dari YugabyteDB untuk menangani beban kerja transaksional berskala global dengan ketahanan tinggi.

1. Konsep Dasar Distributed SQL

Perbedaan RDBMS Tradisional, NoSQL, dan Distributed SQL: Memahami bagaimana Distributed SQL menggabungkan konsistensi kuat (ACID) dan dukungan relasional SQL dengan skalabilitas horizontal layaknya NoSQL.

Resiliensi & High Availability: Replikasi data otomatis lintas node, zone, maupun region untuk mencegah single point of failure.

2. Arsitektur YugabyteDB

Yugabyte Query Layer (YQL):

YSQL: API relasional yang kompatibel dengan PostgreSQL.

YCQL: API semi-relasional yang terinspirasi dari Apache Cassandra untuk beban kerja latensi sangat rendah.

DocDB (Distributed Document Store): Lapisan penyimpanan terdistribusi yang menangani sharding (pemecahan tabel menjadi tablet), replikasi berbasis protokol Raft, serta transaksi terdistribusi (Distributed ACID Transactions).

3. Skalabilitas & Distribusi Data

Tablet & Sharding: Pembagian tabel secara otomatis ke dalam tablet (menggunakan hash atau range sharding) dan penempatannya di berbagai node klaster.

Raft Consensus: Mekanisme pemilihan Tablet Leader dan sinkronisasi replika (Tablet Followers) guna menjamin konsistensi data meskipun terjadi kegagalan node.

<img width="400" height="400" alt="2ded7b3496ba956a9d5d220bed8a1ab9" src="https://github.com/user-attachments/assets/19fab889-acdd-4109-998b-84cd99fc96e5" />


Badge Resmi: Tersimpan pada ./assets/badge-intro-distributed-sql.png

Sertifikat PDF (Opsional): (Jika mengunduh sertifikat PDF, simpan di folder assets/ dan tautkan di sini)
