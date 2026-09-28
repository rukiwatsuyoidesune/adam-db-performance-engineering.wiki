# Database Performance Engineering dalam Arsitektur Modern

Dokumentasi ini menyajikan panduan arsitektur dan rekayasa performa basis data (*Database Performance Engineering*) untuk sistem perangkat lunak modern berskala tinggi. Pembahasan mencakup siklus hidup eksekusi kueri, strategi pengindeksan, optimasi kueri berbasis biaya (*cost-based optimization*), mekanisme *profiling*, manajemen koneksi (*connection pooling*), serta studi kasus implementasi nyata dalam arsitektur mikroservis / e-commerce.

---

## 1. Diagram Arsitektur Pemrosesan Kueri & Aliran Data

Berikut adalah diagram alur yang menggambarkan interaksi antara komponen klien, engine pengolah kueri (*Relational Query Processor*), transactional storage manager, dan alur I/O:

<img width="1024" height="720" alt="db-diagram" src="https://github.com/user-attachments/assets/6708862f-3061-4dd4-98ac-65110a6616fd" />

---

## 2. Penjelasan Komponen Inti

### A. Execution Plans & Query Execution Engine
* **The Life of a Query**: Setiap kueri SQL deklaratif melalui tahapan *Parsing*, *Authorization*, *Rewriting*, *Optimization*, hingga menghasilkan rencana eksekusi prosedural (*Execution Plan*).
* **Volcano / Iterator Model**: Mayoritas RDBMS modern menerapkan antarmuka berbasis iterator (`open()`, `get_next()`, `close()`). Setiap operator relasional (seperti `Seq Scan`, `Index Scan`, `Nested Loop Join`, `Hash Join`) mengembalikan satu baris/tupel sekaligus secara *pull-based* ke atas tumpukan eksekusi tanpa memerlukan alokasi memori sementara yang masif.
* **Komponen Rencana Eksekusi**:
  * **Estimated Plan**: Prediksi biaya kalkulasi CPU dan I/O dari optimizer berdasarkan statistik internal katalog.
  * **Actual Plan**: Realitas eksekusi di level *engine*, memuat waktu riil per operator, pemindaian baris aktual, serta pembacaan *shared buffer* disk.

### B. Indexes & Access Methods
Indeks adalah struktur data fisik tambahan yang memetakan kunci pencarian ke alamat record fisik (*Record ID/RID*) atau Primary Key:
* **B+ Tree Index**: Struktur seimbang berlapis untuk pencarian kesetaraan (*equality*) dan jangkauan (*range scan*). Node daun saling terhubung secara horizontal (*right-link/bidirectional link*) yang mempercepat navigasi tanpa kembali menelusuri akar.
* **Hash Index**: Sangat cepat untuk perbandingan langsung (`=`), tetapi tidak mendukung operasi *range scan* atau pengurutan.
* **Covering Index (`INCLUDE`)**: Mengikutsertakan kolom non-kunci di level daun indeks sehingga kueri dapat diselesaikan seutuhnya di level indeks tanpa perlu membaca blok data tabel (*Index-Only Scan*).
* **Partial Index**: Indeks kondisional dengan klausa `WHERE` guna menghemat alokasi ruang penyimpanan dan biaya I/O modifikasi data.

### C. Query Optimization & Rewriting
* **Heuristic Rewriting**: Mengeliminasi join redundan, menyederhanakan kondisi boolean konstan, ekspansi view, dan melakukan *flattening* pada subkueri berkorelasi (*correlated subqueries*).
* **Cost-Based Optimizer (CBO)**: Membandingkan ratusan ribu variasi pohon eksekusi (urutan join dan metode akses) menggunakan formula biaya:
  $$\text{Total Cost} = (N_{\text{pages}} \times \text{Page Cost}) + (N_{\text{tuples}} \times \text{CPU Operator Cost})$$
* **Statistik Katalog**: Akurasi CBO bergantung mutlak pada distribusi nilai statistik (analisis histogram frekuensi dan *HyperLogLog* untuk estimasi *cardinality*).

### D. Profiling, Metrics & Observability
Teknik observasi sistem basis data secara proaktif dan reaktif:
* **Query Level**: Pemanfaatan `EXPLAIN (ANALYZE, BUFFERS)` untuk membedah konsumsi buffer pool, *cache hits*, *disk spills*, dan waktu proses per node.
* **Engine Level**: Analisis *wait events*, *latch contention*, pembacaan tabel katalog internal (seperti `pg_stat_statements` atau `sys.dm_exec_query_stats`), serta logging transaksi lambat (*slow query log*).
* **OS & Hardware Level**: Pengawasan I/O disk (*IOPS*, *queue depth*, waktu latensi akses cakram melalui `iostat`), saturasi CPU, serta saturasi memori RAM buffer.

### E. Connection Pooling & Admission Control
Membangun koneksi baru ke basis data membutuhkan biaya komputasi yang mahal (alokasi memori sesi, pembuatan proses/utas OS, negosiasi TLS/otentikasi):
* **Connection Multiplexing**: *Pooler* mempertahankan kumpulan koneksi aktif yang siap digunakan oleh ribuan *worker thread* aplikasi.
* **Mekanisme Pooling**:
  * *Session Pooling*: Satu koneksi pool dialokasikan eksklusif untuk seluruh masa hidup sesi koneksi klien.
  * *Transaction Pooling*: Koneksi fisik hanya dipinjamkan selama transaksi berjalan (`BEGIN` hingga `COMMIT`), lalu dikembalikan ke pool. Sangat efisien untuk arsitektur serverless atau mikroservis.
* **Admission Control**: Menolak atau menunda antrean pekerjaan baru ketika kapasitas komputasi (CPU/Buffer RAM) telah mencapai titik jenuh untuk mencegah kondisi sistem tercekik (*thrashing*).

---

## 3. Workflow Pemrosesan Kueri Berperforma Tinggi

<img width="800" height="800" alt="workflow" src="https://github.com/user-attachments/assets/76de12ce-418e-4da0-a743-c12fd2b6ac55" />

1. **Permintaan Klien**: Aplikasi mengirimkan kueri SQL melalui soket jaringan menggunakan *pooler* koneksi.
2. **Reuse Sesi**: *Connection pooler* meminjamkan utas koneksi yang sudah terbuka tanpa *overhead handshake* OS baru.
3. **Parse & Plan Cache**: Kueri diperiksa sintaksnya. Jika prepared statement sudah tersimpan di cache, tahap optimasi yang berat dilewati.
4. **Optimasi & Rencana Eksekusi**: CBO menentukan lintasan akses data terbaik berdasarkan statistik indeks saat ini.
5. **Eksekusi Iterator**: Node eksekutor menarik data baris per baris (*pull-based*).
6. **Pemeriksaan Buffer Pool**: Engine memeriksa apakah blok data yang diminta sudah dimuat di memori RAM shared buffer.
7. **Hit / Pin Buffer**: Jika ada di memori, blok dipasang pin (`pin count` dinaikkan) agar tidak digantikan oleh algoritma pembersihan buffer.
8. **Miss / Disk I/O Fetch**: Jika tidak ada, engine membaca blok fisik dari disk secara asinkron atau menggunakan teknik *read-ahead*.
9. **Stream Hasil**: Baris data ditransfer ke socket output klien secara bertahap.
10. **Selesai**: Pin dilepas dan koneksi dikembalikan ke *pool*.

---

## 4. Perbandingan Pendekatan & Keputusan Arsitektur

Berikut adalah evaluasi teknis pemilihan strategi arsitektur rekayasa performa:

| Komponen / Masalah | Opsi 1 (Pendekatan Tradisional) | Opsi 2 (Pendekatan Terpilih / Modern) | Keunggulan Opsi Terpilih | Catatan & Trade-off |
| :--- | :--- | :--- | :--- | :--- |
| **Pola Koneksi Klien** | *Direct Connection* (Thread/Process per client) | *Layered Connection Pooler* (cth: PgBouncer, HikariCP) | Membatasi konkurensi di titik optimal engine; menekan overhead memori hingga 80%; mencegah *CPU context switching*. | Dibutuhkan konfigurasi timeout yang ketat dan manajemen status sesi klien (*session state*). |
| **Metode Akses Baris** | *Full Table Scan* (Sequential Scan) | *Index Seek with Covering Index* (B+ Tree) | Menurunkan I/O dari $O(N)$ ke $O(\log N)$; baris disajikan langsung dari daun indeks tanpa menyentuh *heap storage*. | Menambah overhead penulisan (*write amplification*) pada operasi INSERT/UPDATE/DELETE. |
| **Desain Penulisan Kueri** | Dynamic Raw SQL Concatenation | Prepared Statements / Parameterized Execution | Plan dapat digunakan kembali dari cache memori; meminimalisir waktu parse; proteksi penuh dari SQL Injection. | Kurang optimal jika distribusi nilai data sangat miring (*skewed data distribution*), kecuali didukung *adaptive plan*. |
| **Format Pooling** | *Session-level Pooling* | *Transaction-level Pooling* | Utilisasi koneksi fisik melonjak drastis; ribuan klien mikroservis dapat dilayani hanya dengan puluhan koneksi database. | Membatasi fungsionalitas sesi seperti `SET search_path` dinamis atau penggunaan *Prepared Statement* tingkat sesi tanpa trik khusus. |

---

## 5. Ringkasan Parameter Kunci Engine

| Parameter / Konfigurasi | Deskripsi Teknis | Nilai Rekomendasi Standar Produksi | Dampak Performa |
| :--- | :--- | :--- | :--- |
| `shared_buffers` / `innodb_buffer_pool_size` | Alokasi memori RAM untuk caching data tabel dan indeks. | 25% – 70% dari total RAM server | Menekan latensi disk I/O; meningkatkan *cache hit ratio*. |
| `max_connections` | Batas maksimum sesi simultan yang diterima RDBMS. | 100 – 300 (diimbangi pooling) | Nilai yang terlalu tinggi menyebabkan *thrashing* CPU dan saturasi lock table. |
| `work_mem` / `sort_buffer_size` | Alokasi memori untuk operasi sortasi dan hash join per operasi. | 16MB – 128MB (tergantung beban) | Mencegah tumpahan data sortir ke disk sementara (*temporary disk files*). |
| `effective_io_concurrency` | Jumlah operasi baca disk asinkron simultan yang dapat ditangani I/O subsystem. | 200 (untuk SSD / NVMe) | Memaksimalkan kemampuan *read-ahead* perangkat penyimpanan modern. |

---

## 6. Studi Kasus: Optimasi Latensi Checkout & Riwayat Pesanan E-Commerce

### Latar Belakang Masalah
Sebuah platform marketplace mengalami lonjakan latensi dramatis pada endpoint kueri riwayat pesanan pelanggan selama periode festival belanja tahunan. Kueri tersebut dijalankan jutaan kali per jam.

* **Beban Server**: Penggunaan CPU database menyentuh 100%, terjadi antrean koneksi (*connection starvation*), dan throughput transaksi anjlok dari 1.200 TPS menjadi 85 TPS.
* **Skema Data**:
  * Tabel `orders`: Berisi 45.000.000 baris.
  * Tabel `customers`: Berisi 2.000.000 baris.

### Investigasi Awal (Profiling)

Kueri yang bermasalah:
```sql
SELECT order_id, order_date, total_amount, status
FROM orders
WHERE customer_id = 482910 AND status = 'COMPLETED'
ORDER BY order_date DESC
LIMIT 10;