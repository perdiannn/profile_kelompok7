Latar Belakang SIPRO:

Perkembangan teknologi website mendorong sektor properti untuk mengalihkan pencarian 
informasi dan transaksi ke platform digital. Studi mengenai pengembang properti 
menunjukkan bahwa metode pemasaran dan pencatatan yang belum otomatis menyulitkan 
calon pembeli untuk mendapatkan informasi secara langsung, serta, meningkatkan 
kemungkinan kesalahan dalam pengelolaan data transaksi (Wijayanto dkk., 2025). Hasil yang 
sama dilaporkan pada sebuah perusahaan real-estate di Pekanbaru, saat penjualan rumah yang 
dilakukan secara manual oleh agen menyebabkan kesalahan dalam pengolahan data dan pemesanan (Rahmaddion & Arrribe, 2024).

Dalam praktiknya, transaksi properti bukan langkah yang terpadu, melainkan beberapa 
tahap: pembeli potensial menanyakan ketersediaan, berdiskusi dengan agen, menyepakati 
waktu survei, menawar harga, hingga transaksi dicatat. Jika setiap langkah dicatat di lokasi 
yang berbeda (pesan pribadi, catatan verbal, atau lembar kerja terpisah), maka riwayat 
komunikasi dan kesepakatan menjadi sulit untuk dilacak. Penelitian pada (Rahmaddion & 
Arrribe, 2024), menyatakan bahwa sistem informasi properti harus mengelola data terkait 
properti, seperti lokasi, jenis, ukuran, dan status ketersediaan, serta mendukung penjadwalan 
pertemuan atau kunjungan properti. Rancangan di (Pratomo & Wicaksono, 2025),
mengindikasikan bahwa proses akuisisi properti yang melibatkan banyak pihak menjadi lebih 
tertata dan bisa dipantau oleh admin saat diakses melalui sistem pusat.

SIPRO (Sistem Informasi Penjualan Properti) merupakan aplikasi berbasis web yang 
mengintegrasikan seluruh proses tersebut: katalog properti dengan foto dan spesifikasi, 
pengajuan ketertarikan dari pembeli, komunikasi antara pembeli dan agen, pengusulan jadwal 
survei serta harga beserta responnya, catatan tindak lanjut dari agen, hingga pencatatan 
transaksi penjualan. Seluruh informasi tersebut tersimpan dalam database MySQL yang 
mencakup 10 tabel dengan 18 foreign key, sehingga setiap permintaan, pesan, usulan, jadwal, 
dan transaksi tetap terintegrasi dengan properti dan pengguna yang relevan.

Aplikasi semacam ini sangat tergantung pada mutu basis datanya. Desain basis data yang 
efektif sangat berpengaruh pada kinerja dan kelancaran sebuah organisasi (Khomsi Pane dkk., 
2022). Langkah-langkah umum dilakukan adalah membuat Entity Relationship Diagram 
(ERD), melakukan normalisasi, mengonversi ERD ke relasi tabel, kemudian 
diimplementasikan ke dalam DBMS seperti MySQL dengan primary key dan foreign key 
(Khomsi Pane dkk., 2022), (Maharani dkk., 2026). Penelitian (Maharani dkk., 2026)
menyatakan bahwa penerapan normalisasi sampai 3NF dapat mengurangi redundansi data, 
sementara foreign key memastikan integritas hubungan antar data. 

Dalam SIPRO, hubungan antar tabel memerlukan ketentuan perilaku yang tegas. Saat 
sebuah properti dihapus, foto, spesifikasi, permintaan, dan pesan yang berkaitan dengannya 
juga dihapus (CASCADE), sedangkan akun pengguna dan transaksi penjualan tetap harus ada 
untuk menjaga riwayat tetap lengkap (RESTRICT). Pemrosesan data yang berulang, seperti 
menghitung total properti seorang agen, mengelompokkan properti berdasarkan harga, atau 
menghitung perbedaan antara harga tawaran dan harga akhir, dapat dirangkum dalam stored 
function agar hasilnya seragam baik di aplikasi maupun dalam laporan.

Data SIPRO juga mengandung informasi sensitif seperti akun, nomor telepon, dan nilai 
transaksi, sehingga harus dilindungi melalui pencadangan. Penelitian mengenai aplikasi 
layanan publik (Wuryanto, 2026), menunjukkan bahwa data yang berisi informasi sensitif 
mudah hilang atau mengalami kerusakan tanpa adanya perlindungan yang cukup, serta 
mengungkapkan bahwa pencadangan database MySQL yang terjadwal dapat dilakukan dengan 
sukses pada pengujian delapan kali pencadangan.
