# Sertifikasi
**Portofolio Sertifikasi — Yugabyte University**

Nama: Francisco G I dc Corbafo

NIM: 255410003

Kelas: IF-1

Daftar Sertifikasi yang Diperoleh

No

Nama Sertifikasi / Track

Tingkat Kualifikasi

Tanggal Perolehan

Status

1

Introduction to Distributed SQL

Practitioner — Skills

5 Desember 2026

✅ Lulus

 1. YugabyteDB: Introduction to Distributed SQL

Informasi Kredensial

Penerbit: Yugabyte University

Nama Kursus / Track: Introduction to Distributed SQL

Tingkat Kualifikasi: Practitioner — Skills

Tanggal Perolehan: 5 Desember 2026

Tautan Verifikasi / Credly: https://www.credential.net/383064e2-fe06-4cc3-8ee8-dd949b4b8976#acc.kCoIJLmz



Ringkasan Materi yang Dipelajari

Sertifikasi ini membahas konsep dasar basis data SQL terdistribusi (Distributed SQL) serta arsitektur inti dari YugabyteDB untuk menangani beban kerja transaksional berskala global dengan ketahanan tinggi.

Konsep Dasar Distributed SQL

Perbedaan RDBMS Tradisional, NoSQL, dan Distributed SQL: Memahami bagaimana Distributed SQL menggabungkan konsistensi kuat (ACID) dan dukungan relasional SQL dengan skalabilitas horizontal layaknya NoSQL.

Resiliensi & High Availability: Replikasi data otomatis lintas node, zone, maupun region untuk mencegah single point of failure.

Arsitektur YugabyteDB

Yugabyte Query Layer (YQL):

YSQL: API relasional yang kompatibel dengan PostgreSQL.

YCQL: API semi-relasional yang terinspirasi dari Apache Cassandra untuk beban kerja latensi sangat rendah.

DocDB (Distributed Document Store): Lapisan penyimpanan terdistribusi yang menangani sharding (pemecahan tabel menjadi tablet), replikasi berbasis protokol Raft, serta transaksi terdistribusi (Distributed ACID Transactions).

Skalabilitas & Distribusi Data

Tablet & Sharding: Pembagian tabel secara otomatis ke dalam tablet (menggunakan hash atau range sharding) dan penempatannya di berbagai node klaster.

Raft Consensus: Mekanisme pemilihan Tablet Leader dan sinkronisasi replika (Tablet Followers) guna menjamin konsistensi data meskipun terjadi kegagalan node.
