# SQL INSERT INTO Statement
### Definisi
Perintah INSERT INTO digunakan untuk menambahkan data atau record baru ke dalam sebuah tabel di database.
Dalam SQL, ada beberapa cara untuk menggunakan perintah INSERT INTO, tergantung pada data yang ingin dimasukkan.

### 1.  INSERT INTO dengan Menentukan Nama Kolom
Cara pertama adalah menuliskan nama kolom terlebih dahulu, kemudian memasukkan nilai yang sesuai dengan masing-masing kolom tersebut.
### Sintaks :

sql
INSERT INTO nama_tabel (kolom1, kolom2, kolom3, ...)

VALUES (nilai1, nilai2, nilai3,  ...);
### Penjelasan:
INSERT INTO digunakan untuk menentukan tabel tempat data akan ditambahkan.

nama_tabel merupakan nama tabel yang akan diisi.

Nama kolom menunjukkan bagian mana saja yang akan menerima data.

VALUES digunakan untuk memasukkan nilai atau isi dari setiap kolom.

### Contoh :
Misalnya kita memiliki tabel bernama Pelanggan. Kita ingin menambahkan data pelanggan baru seperti berikut:

sql

INSERT INTO Pelanggan

(NamaPelanggan, NamaKontak, Alamat, Kota, KodePos, Negara)

VALUES

('Andi Pratama', 'Andi', 'Jl. Melati No. 12', 'Jakarta', '12345', 'Indonesia');

Pada contoh tersebut, kita tidak memasukkan nilai untuk kolom IDPelanggan karena kolom tersebut menggunakan fitur AUTO_INCREMENT.

Artinya, database akan membuat nomor ID secara otomatis ketika ada data pelanggan baru yang ditambahkan.

### 2. INSERT INTO Tanpa Menuliskan Nama Kolom
Cara kedua adalah memasukkan data tanpa perlu menuliskan nama kolom satu per satu.

Cara ini bisa digunakan apabila kita ingin mengisi seluruh kolom yang ada di dalam tabel.

### Sintaks:

sql

INSERT INTO nama_tabel

VALUES (nilai1, nilai2, nilai3, ...);

Hal yang perlu diperhatikan adalah urutan nilai yang dimasukkan harus sesuai dengan urutan kolom yang sudah dibuat di dalam tabel.

### Contoh :

INSERT INTO Pelanggan

VALUES

(NULL, 'Andi Pratama', 'Andi', 'Jl. Melati No. 12', 'Jakarta', '12345', 'Indonesia');

Pada contoh di atas, kita menggunakan NULL pada bagian pertama karena kolom IDPelanggan dibuat secara otomatis oleh database.

Dengan begitu, database akan menghasilkan ID baru tanpa perlu kita tentukan sendiri.

### 3. INSERT INTO Hanya pada Kolom Tertentu

Selain memasukkan data ke seluruh kolom, kita juga bisa menambahkan data hanya pada beberapa kolom yang diperlukan.

Kolom lainnya tidak harus diisi selama aturan tabel mengizinkannya. Jika tidak memiliki nilai default, kolom tersebut biasanya akan berisi NULL apabila diperbolehkan.

### Contoh :

Kita hanya ingin memasukkan nama pelanggan, kota, dan negara.

sql

INSERT INTO Pelanggan

(NamaPelanggan, Kota, Negara)

VALUES

('Budi Santoso', 'Bandung', 'Indonesia');

Dari contoh tersebut, hanya tiga kolom yang kita isi secara langsung, yaitu NamaPelanggan, Kota, dan Negara.

Sementara itu, IDPelanggan dibuat otomatis oleh database dan kolom lainnya berisi NULL.

### 4. INSERT INTO untuk Menambahkan Banyak Data Sekaligus

SQL juga memungkinkan kita memasukkan beberapa data sekaligus ke dalam satu tabel menggunakan satu perintah INSERT INTO.

Dengan cara ini, kita tidak perlu menulis perintah INSERT berulang kali untuk setiap data baru.

### Sintaks:

sql

INSERT INTO nama_tabel (kolom1, kolom2, kolom3, ...)

VALUES

(nilai1, nilai2, nilai3, ...),

(nilai1, nilai2, nilai3, ...),

(nilai1, nilai2, nilai3, ...);

### Contoh:
Misalnya kita ingin menambahkan tiga pelanggan baru ke dalam tabel Pelanggan.

sql

INSERT INTO Pelanggan

(NamaPelanggan, NamaKontak, Alamat, Kota, KodePos, Negara)

VALUES

('Rina Amelia', 'Rina', 'Jl. Anggrek No. 5', 'Surabaya', '60123', 'Indonesia'),

('Doni Saputra', 'Doni', 'Jl. Kenanga No. 8', 'Yogyakarta', '55281', 'Indonesia'),

('Siti Rahma', 'Siti', 'Jl. Mawar No. 10', 'Semarang', '50123', 'Indonesia');

setiap kelompok data dipisahkan menggunakan tanda koma (,). Dengan begitu, SQL dapat membedakan satu data dengan data lainnya.
# SQL NULL Values
Dalam SQL, NULL digunakan untuk menunjukkan bahwa suatu kolom di dalam tabel tidak memiliki data atau nilainya belum diketahui.

Penggunaan NULL biasanya ditemukan pada kolom yang tidak wajib diisi, sehingga ketika sebuah data baru ditambahkan, kolom tersebut boleh dibiarkan tanpa nilai.
### 1. Apa Itu NULL Value?
NULL Value merupakan kondisi ketika suatu kolom di dalam database tidak memiliki informasi yang tersedia, baik karena datanya belum dimasukkan, belum diketahui, maupun tidak berlaku.

Perlu diketahui bahwa NULL berbeda dengan angka 0 (0) atau teks kosong (''). Ketiganya memiliki arti yang berbeda.
### 2.  Bagaimana Cara Memeriksa NULL Values?
Untuk memeriksa nilai NULL di dalam SQL, kita tidak bisa menggunakan operator perbandingan biasa seperti:

= (sama dengan)

< (lebih kecil dari)

<> (tidak sama dengan)
Sebagai gantinya, SQL menyediakan dua operator khusus, yaitu IS NULL dan IS NOT NULL.

Keduanya digunakan untuk mengetahui apakah suatu kolom memiliki nilai NULL atau sudah berisi data.
### 3. Menggunakan IS NULL
IS NULL digunakan untuk mencari data pada kolom yang tidak memiliki nilai atau berisi NULL.

### Sintaks:

sql

SELECT nama_kolom

FROM nama_tabel

WHERE nama_kolom IS NULL;
### Contoh :
Misalnya, kita ingin menampilkan pelanggan yang belum memiliki informasi alamat.

sql

SELECT NamaPelanggan, Alamat, Kota

FROM Pelanggan

WHERE Alamat IS NULL;

Dari perintah tersebut, SQL hanya akan menampilkan pelanggan yang kolom alamatnya memiliki nilai NULL.

Dengan begitu, kita bisa mengetahui pelanggan mana saja yang informasi alamatnya belum tersedia.
Jika ingin mencari data yang bernilai NULL, selalu gunakan IS NULL, bukan = NULL.

Jika ingin mencari data yang bernilai NULL, selalu gunakan IS NULL, bukan = NULL.
### Menggunakan IS NOT NULL
Kebalikan dari IS NULL, operator IS NOT NULL digunakan untuk mencari data yang sudah memiliki nilai atau tidak bernilai NULL.
### Sintaks :
sql

SELECT nama_kolom

FROM nama_tabel

WHERE nama_kolom IS NOT NULL;
### Contoh :
Misalnya, kita ingin menampilkan seluruh pelanggan yang sudah memiliki informasi alamat.

sql

SELECT NamaPelanggan, Alamat, Kota

FROM Pelanggan

WHERE Alamat IS NOT NULL;

Perintah tersebut akan menampilkan pelanggan yang kolom alamatnya sudah berisi data dan mengabaikan pelanggan yang alamatnya masih NULL.
### 5. Perbedaan IS NULL dan IS NOT NULL
### IS NULL
Digunakan untuk mencari data yang bernilai NULL.
Menampilkan kolom yang belum memiliki nilai.
Contohnya mencari pelanggan yang belum memiliki alamat.
### IS NOT NULL
Digunakan untuk mencari data yang tidak bernilai NULL. 
Menampilkan kolom yang sudah memiliki nilai.
Contohnya mencari pelanggan yang sudah memiliki alamat.
# Dart Strings
String adalah tipe data yang digunakan untuk menyimpan teks, seperti nama seseorang, kalimat, alamat, atau informasi lainnya.

Dalam bahasa pemrograman Dart, string ditulis menggunakan tanda petik satu (' ') atau tanda petik dua (" ").

### 1. Cara Menulis String
Dart menyediakan dua cara untuk membuat string, yaitu menggunakan tanda petik satu dan tanda petik dua. Keduanya memiliki fungsi yang sama.

### Contoh :
dart

void main() {
  String nama = 'Andi';
  String kota = "Jakarta";

  print(nama);
  print(kota);
}
Dari contoh kita menggunakan dua jenis tanda petik untuk menyimpan teks. Keduanya tetap menghasilkan nilai string yang sama.
### 2. Menggunakan Tanda Petik di Dalam String
bisa menggunakan tanda petik di dalam sebuah string. Namun, penulisannya perlu diperhatikan agar tidak membuat Dart salah membaca bagian akhir teks.
Caranya menggunakan tanda petik yang berbeda.

### Contoh :
dart

void main() {
  print("Hari ini cuacanya cerah");
  print('Andi berkata "Selamat pagi"');
}

Pada contoh, kita menggunakan tanda petik dua untuk membungkus kalimat.
### 3. Escape Characters
Escape character adalah karakter khusus yang menggunakan tanda garis miring terbalik (\) sebelum karakter tertentu.

Fungsinya untuk memberikan perintah khusus dalam sebuah string, misalnya membuat baris baru, memberikan jarak, atau menampilkan tanda petik.
beberapa escape character yang sering digunakan dalam Dart:

\' Menampilkan tanda petik satu.

\" Menampilkan tanda petik dua.

\\ Menampilkan garis miring terbalik.

\n Membuat baris baru.

\t Memberikan jarak tab.

\$ Menampilkan simbol dolar.
### Contoh : 
dart

void main() {
  print('Namaku Andi\'s');
  print('Belajar Dart\nSangat Menyenangkan');
  print('Nama:\tBudi');
  print('Folder: C:\\Data\\Dart');
  print('Harga: \$25');
}
Dari contoh tersebut, setiap escape character memiliki kegunaan yang berbeda sesuai dengan kebutuhan penulisan teks.
### 4. Multi-line Strings
Multi-line string digunakan ketika kita ingin menuliskan teks yang terdiri dari beberapa baris dalam satu variabel.

Untuk membuatnya, kita bisa menggunakan tiga tanda petik satu (''') atau tiga tanda petik dua (""").
### Contoh :
dart

void main() {
  var kalimat = '''
Selamat datang di kelas Dart.
Hari ini kita belajar tentang String.
Semoga materi ini mudah dipahami.
''';

  print(kalimat);
}
Dengan menggunakan multi-line string, kita tidak perlu menambahkan \n secara manual untuk setiap baris teks.
### 5. Raw Strings
Raw string merupakan jenis string yang membuat Dart membaca karakter di dalamnya secara langsung tanpa memproses escape character.

Untuk membuat raw string, kita cukup menambahkan huruf r sebelum tanda petik pembuka.
### Contoh :
dart

void main() {
  print(r'Belajar\nPemrograman');
  print('Belajar\nPemrograman');
}

Pada contoh pertama, \n ditampilkan sebagai teks biasa karena menggunakan raw string.

Sedangkan pada contoh kedua, \n berfungsi sebagai perintah untuk membuat baris baru.

Jadi, perbedaan keduanya terletak pada cara Dart membaca karakter khusus di dalam string.
### 6. Menggabungkan String (Concatenation)
Dalam Dart, kita bisa menggabungkan dua atau lebih string menggunakan operator tambah (+).

Proses menggabungkan beberapa teks menjadi satu disebut concatenation.
### Contoh :
dart

void main() {
  var namaDepan = 'Rizky';
  var namaBelakang = 'Pratama';

  var namaLengkap = namaDepan + ' ' + namaBelakang;

  print(namaLengkap);
}
Pada contoh tersebut, variabel namaDepan dan namaBelakang digabungkan menggunakan operator +.

Kita juga menambahkan ' ' agar terdapat spasi di antara kedua nama tersebut.

Selain menggunakan operator +, kita bisa memakai operator += untuk menambahkan teks ke bagian akhir sebuah variabel string.
### Contoh :
dart

void main() {
  var pesan = 'Selamat';

  pesan += ' pagi';

  print(pesan);
}
Operator += merupakan cara singkat untuk menambahkan teks ke variabel yang sudah ada.
### 7. Menghitung Panjang dan Mengambil Karakter String
Dalam Dart, kita bisa mengetahui jumlah karakter di dalam sebuah string menggunakan properti length.
### Contoh :
dart

void main() {
  var kata = 'PEMROGRAMAN';

  print(kata.length);
}
Selain menghitung jumlah karakter, kita juga bisa mengambil satu karakter tertentu menggunakan nomor indeks (index) di dalam tanda kurung siku [].

Indeks karakter dimulai dari angka 0, bukan 1.
### Contoh :
dart

void main() {
  var buah = 'Mangga';

  print(buah[0]);
  print(buah[2]);
  print(buah[buah.length - 1]);
}
buah[0] digunakan untuk mengambil karakter pertama, yaitu M.

buah[2] digunakan untuk mengambil karakter pada indeks 2, yaitu n.

buah[buah.length - 1] digunakan untuk mengambil karakter terakhir dari sebuah string.
### 8. String Tidak Bisa Diubah Secara Langsung (Immutable)
Dalam Dart, string bersifat immutable. Artinya, teks yang sudah dibuat tidak bisa diubah secara langsung pada karakter tertentu.

Sebagai contoh, kita tidak bisa mengganti huruf pertama dari sebuah string menggunakan indeks seperti pada contoh berikut.

### Contoh kode yang salah
dart

void main() {
  var buah = 'Mangga';

  buah[0] = 'S';

  print(buah);
}
Kode tersebut menghasilkan error karena Dart tidak mengizinkan perubahan karakter string secara langsung menggunakan indeks.

Jika ingin mengubah teks, kita harus membuat string baru atau menggunakan metode pengolahan string yang tersedia.

### Contoh :
dart

void main() {
  var buah = 'Mangga';

  var buahBaru = 'S' + buah.substring(1);

  print(buahBaru);
}
Pada contoh tersebut, kita membuat string baru dengan menggabungkan huruf S dan bagian teks lama yang dimulai dari indeks 1.

Dengan begitu, nilai string awal tidak diubah secara langsung.

# Dart String Interpolation
String interpolation merupakan cara untuk memasukkan nilai dari sebuah variabel atau hasil perhitungan langsung ke dalam sebuah teks (string).

Dengan menggunakan string interpolation, kita tidak perlu menggabungkan teks dan variabel secara manual menggunakan operator +.

Dalam Dart string interpolation dilakukan dengan menambahkan tanda dolar ($) sebelum nama variabel yang ingin ditampilkan.
### 1. Menggunakan String Interpolation
Untuk memasukkan nilai variabel ke dalam string, kita cukup menuliskan tanda $ diikuti dengan nama variabel tersebut.
### Contoh :
dart

void main() {
  var nama = 'Rizky';

  print('Halo, $nama!');
}
Pada contoh tersebut, $nama akan diganti secara otomatis dengan isi dari variabel nama, yaitu Rizky.

Jadi, kita tidak perlu menuliskan nilai variabel secara langsung di dalam kalimat.
### 2. Menggunakan Banyak Variabel dalam Satu String
String interpolation juga memungkinkan kita memasukkan beberapa variabel sekaligus ke dalam satu kalimat.

Caranya tetap sama, yaitu menggunakan tanda $ sebelum setiap nama variabel.
### Contoh :
dart

void main() {
  var nama = 'Dinda';
  var kota = 'Bandung';
  var umur = 21;

  print('$nama tinggal di $kota dan berusia $umur tahun.');
}

Hasil:

Dinda tinggal di Bandung dan berusia 21 tahun.

Dari contoh tersebut, terdapat tiga variabel yang dimasukkan ke dalam satu kalimat, yaitu nama, kota, dan umur.

Dart akan mengambil nilai dari masing-masing variabel dan menampilkannya sesuai dengan posisi yang sudah ditentukan.
### 3. Menggunakan Expression dengan $
Selain memasukkan nilai variabel, kita juga bisa memasukkan sebuah expression atau ekspresi ke dalam string.

Expression merupakan bagian dari kode yang menghasilkan suatu nilai, seperti operasi penjumlahan, pengurangan, perkalian, atau perhitungan lainnya.

Untuk melakukannya, kita perlu menggunakan tanda ${}.
### Contoh : 
dart

void main() {
  var harga = 15000;
  var jumlah = 3;

  print('Total belanja: ${harga * jumlah} rupiah');
}
Pada contoh tersebut, ${harga * jumlah} digunakan untuk menghitung total harga berdasarkan harga barang dikalikan jumlah pembelian.

Dart akan menghitung ekspresi tersebut terlebih dahulu, kemudian memasukkan hasilnya ke dalam kalimat.
### 4. Menggunakan Property dan Method dalam String
Tanda ${} juga diperlukan ketika kita ingin menggunakan property atau method dari sebuah variabel di dalam string.

Contohnya, kita ingin mengubah teks menjadi huruf kapital menggunakan toUpperCase() atau menghitung jumlah karakter menggunakan length.
### Contoh :
dart

void main() {
  var nama = 'Dinda';

  print('${nama.toUpperCase()} memiliki ${nama.length} huruf.');
}

nama.toUpperCase() digunakan untuk mengubah seluruh huruf menjadi huruf kapital.

nama.length digunakan untuk menghitung jumlah karakter dalam variabel nama.

${} digunakan agar Dart bisa membaca dan menjalankan property maupun method tersebut di dalam string.

Jika kita tidak menggunakan tanda kurung kurawal, Dart hanya akan membaca nama variabelnya saja.
### Contoh :
dart

void main() {
  var nama = 'Dinda';

  print('Jumlah huruf: $nama.length');
  print('Jumlah huruf: ${nama.length}');
}
Perbedaannya adalah pada penulisan ${nama.length}, Dart akan membaca nama.length sebagai sebuah ekspresi, bukan sebagai teks biasa.
### 5. Perbedaan String Interpolation dan Concatenation
Dalam Dart, kita bisa menggabungkan teks menggunakan dua cara, yaitu string interpolation dan concatenation.

Concatenation merupakan proses menggabungkan beberapa string menggunakan operator tambah (+).

Namun, operator + hanya bisa digunakan untuk menggabungkan nilai yang bertipe string dengan string lainnya.
### Contoh Concatenation yang Salah:
dart

void main() {
  var umur = 21;

  print('Umur: ' + umur);
}
Kode tersebut menghasilkan error karena variabel umur bertipe int, sedangkan operator + pada contoh tersebut digunakan untuk menggabungkan string.

Jika menggunakan string interpolation, masalah tersebut bisa dihindari karena Dart akan mengubah nilai variabel menjadi teks secara otomatis ketika ditampilkan.
### Contoh String Interpolation:
dart

void main() {
  var umur = 21;
  var tinggi = 1.65;
  var mahasiswa = true;

  print('Umur: $umur');
  print('Tinggi: $tinggi');
  print('Mahasiswa: $mahasiswa');
}
Dari contoh tersebut, kita bisa memasukkan berbagai jenis tipe data seperti int, double, dan bool ke dalam string tanpa perlu mengubahnya secara manual.

Oleh karena itu, string interpolation lebih praktis digunakan untuk menyusun teks yang berisi banyak variabel.
### 6. Menampilkan Simbol Dolar ($)
Jika kita ingin menampilkan simbol dolar ($) sebagai bagian dari teks, kita perlu menambahkan tanda garis miring terbalik (\) sebelum simbol tersebut.

Hal ini dilakukan agar Dart tidak menganggap simbol $ sebagai awal dari string interpolation.
### Contoh :
dart

void main() {
  var harga = 25000;

  print('Harga barang: \$$harga');
}
Selain itu, kita juga bisa menggunakan raw string dengan menambahkan huruf r sebelum tanda petik pembuka.

Raw string tidak menjalankan string interpolation maupun escape character.
### Contoh :
dart

void main() {
  var harga = 25000;

  print(r'Harga barang: $harga');
}
Pada contoh tersebut, $harga ditampilkan apa adanya karena Dart tidak memproses string interpolation pada raw string.
### 7. String Interpolation pada Multi-line Strings
String interpolation juga bisa digunakan pada multi-line string.

Artinya, kita tetap bisa memasukkan nilai variabel atau hasil perhitungan ke dalam teks yang terdiri dari beberapa baris.

Caranya sama seperti penggunaan string interpolation biasa, yaitu menggunakan $ atau ${}.
### Contoh :
dart

void main() {
  var namaBarang = 'Laptop';
  var harga = 5000000;
  var jumlah = 2;

  print('''
Struk Pembelian
Nama Barang: $namaBarang
Jumlah: $jumlah
Total Harga: ${harga * jumlah}
''');
}
Pada contoh tersebut, kita membuat struk pembelian sederhana yang berisi nama barang, jumlah pembelian, dan total harga.

Nilai total harga dihitung secara otomatis menggunakan ${harga * jumlah}.

Dengan begitu, kita bisa membuat teks beberapa baris yang berisi data variabel sekaligus tanpa harus menggabungkannya satu per satu.

# Dart String Methods
String methods merupakan kumpulan fungsi bawaan dalam Dart yang digunakan untuk mengolah atau memanipulasi teks (string).

Setiap method memiliki kegunaan yang berbeda, seperti mengubah huruf menjadi kapital, mencari kata tertentu, mengambil sebagian teks, mengganti kata, hingga menghapus spasi.

Untuk menggunakan string method, kita cukup menambahkan tanda titik (.) setelah variabel atau nilai string, kemudian menuliskan nama method yang ingin digunakan.

Perlu diketahui bahwa string method tidak mengubah isi string aslinya. Sebaliknya, method akan menghasilkan nilai baru dari proses yang dilakukan.
### 1. Mengubah Huruf Menjadi Kapital dan Kecil
Dart menyediakan dua method yang bisa digunakan untuk mengubah bentuk huruf dalam sebuah string, yaitu:

toUpperCase() digunakan untuk mengubah seluruh huruf menjadi huruf kapital.

toLowerCase() digunakan untuk mengubah seluruh huruf menjadi huruf kecil.
### Contoh :
dart

void main() {
  var teks = 'Belajar Dart Itu Mudah';

  print(teks.toUpperCase());
  print(teks.toLowerCase());
  print(teks);
}
Pada contoh tersebut, toUpperCase() mengubah semua huruf menjadi kapital, sedangkan toLowerCase() mengubahnya menjadi huruf kecil.

Sementara itu, nilai variabel teks tetap seperti semula karena method tersebut tidak mengubah string aslinya.
### 2. Mencari Teks di Dalam String
Dart memiliki beberapa method yang bisa digunakan untuk memeriksa keberadaan teks atau karakter tertentu dalam sebuah string.

Beberapa method yang sering digunakan adalah:

contains() untuk memeriksa apakah suatu teks terdapat di dalam string.

startsWith() untuk memeriksa apakah string diawali dengan teks tertentu.

endsWith() untuk memeriksa apakah string diakhiri dengan teks tertentu.

Ketiga method tersebut akan menghasilkan nilai boolean, yaitu true atau false.
### Contoh :
dart

void main() {
  var email = 'dinda@gmail.com';

  print(email.contains('@'));
  print(email.startsWith('dinda'));
  print(email.endsWith('.com'));
}
contains('@') menghasilkan true karena terdapat simbol @ dalam email.

startsWith('dinda') menghasilkan true karena teks email diawali dengan kata dinda.

endsWith('.com') menghasilkan true karena email diakhiri dengan .com.

Selain itu, ada juga method indexOf() dan lastIndexOf() yang digunakan untuk mencari posisi suatu karakter atau teks.

indexOf() mencari posisi kemunculan pertama.

lastIndexOf() mencari posisi kemunculan terakhir.

Jika teks yang dicari tidak ditemukan, hasilnya adalah -1.
### Contoh :
dart

void main() {
  var kalimat = 'Saya suka belajar pemrograman';

  print(kalimat.indexOf('belajar'));
  print(kalimat.indexOf('a'));
  print(kalimat.lastIndexOf('a'));
  print(kalimat.indexOf('coding'));
}
Perlu diperhatikan bahwa pencarian string di Dart bersifat case-sensitive. Artinya, huruf kapital dan huruf kecil dianggap berbeda.

Contohnya, Dart tidak sama dengan dart.
### 3. Mengambil Sebagian String
Method substring() digunakan untuk mengambil sebagian teks dari sebuah string berdasarkan posisi indeks tertentu.

Penulisannya menggunakan dua parameter, yaitu indeks awal (start) dan indeks akhir (end).
### Sintaks : 
dart

nama_variabel.substring(start, end);
Indeks awal akan ikut diambil, sedangkan indeks akhir tidak ikut dimasukkan ke dalam hasil.

Jika hanya menuliskan indeks awal, Dart akan mengambil teks sampai karakter terakhir.
### Contoh : 
dart

void main() {
  var kalimat = 'Belajar Dart';

  print(kalimat.substring(0, 7));
  print(kalimat.substring(8));
}
substring(0, 7) mengambil karakter dari indeks 0 sampai sebelum indeks 7.

substring(8) mengambil teks mulai dari indeks 8 sampai akhir string.
### 4. Mengganti, Memisahkan, dan Menghapus Spasi pada String
Dart juga menyediakan beberapa method untuk mengolah isi string, seperti mengganti kata, memisahkan teks, dan menghilangkan spasi yang tidak diperlukan.

A. replaceAll()
Method replaceAll() digunakan untuk mengganti semua bagian teks yang sesuai dengan kata atau karakter tertentu.
### Contoh : 
dart

void main() {
  var kalimat = 'Saya suka belajar Java. Java itu menarik.';

  print(kalimat.replaceAll('Java', 'Dart'));
}
Pada contoh tersebut, semua kata Java diganti menjadi Dart.

Perlu diingat bahwa pencarian huruf bersifat case-sensitive. Jadi, kata Java dan java dianggap berbeda.

B. split()
Method split() digunakan untuk memisahkan sebuah string menjadi beberapa bagian berdasarkan pemisah tertentu.

Hasil dari method ini berupa sebuah list yang berisi beberapa string.
### Contoh : 
dart

void main() {
  var daftarBuah = 'Apel,Mangga,Jeruk';

  print(daftarBuah.split(','));
}
Pada contoh tersebut, tanda koma (,) digunakan sebagai pemisah antara setiap nama buah.

C. trim()
Method trim() digunakan untuk menghapus spasi yang terdapat di bagian awal dan akhir sebuah string.

Method ini berguna ketika kita menerima input teks dari pengguna yang mungkin memiliki spasi berlebihan.
### Contoh : 
dart

void main() {
  var nama = '   Dinda   ';

  print('Sebelum: [$nama]');
  print('Sesudah: [${nama.trim()}]');
}
Dari contoh tersebut, trim() menghilangkan spasi di bagian depan dan belakang teks tanpa menghapus spasi yang berada di antara kata.
### 5. Menambahkan Karakter pada String (Padding)
Dart menyediakan method padLeft() dan padRight() untuk menambahkan karakter pada bagian awal atau akhir sebuah string hingga mencapai panjang yang ditentukan.

A. padLeft()
Method padLeft() digunakan untuk menambahkan karakter di sebelah kiri string sampai panjangnya sesuai dengan jumlah yang diinginkan.
### Contoh :
dart

void main() {
  var nomor = '25';

  print(nomor.padLeft(5, '0'));
}
Pada contoh tersebut, angka 0 ditambahkan di bagian kiri sampai panjang string menjadi 5 karakter.

B. padRight()
Method padRight() digunakan untuk menambahkan karakter di sebelah kanan string hingga mencapai panjang yang ditentukan.
### Contoh : 
dart

void main() {
  print('Buku'.padRight(8, '.') + '15000');
  print('Pensil'.padRight(8, '.') + '5000');
}
Pada contoh tersebut, tanda titik (.) ditambahkan di bagian kanan teks agar tampilannya lebih rapi.
### 6. Referensi String Methods dalam Dart
beberapa property dan method string yang sering digunakan dalam pemrograman Dart.


Property / Method

Fungsi

Contoh

Hasil

length

Menghitung jumlah karakter.

'Halo'.length

4

isEmpty

Memeriksa apakah string kosong.

''.isEmpty

true

isNotEmpty

Memeriksa apakah string memiliki isi.

'Dart'.isNotEmpty

true

toUpperCase()

Mengubah huruf menjadi kapital.

'dart'.toUpperCase()

DART

toLowerCase()

Mengubah huruf menjadi kecil.

'DART'.toLowerCase()

dart

contains()

Memeriksa keberadaan teks.

'Halo'.contains('lo')

true

startsWith()

Memeriksa awal teks.

'Halo'.startsWith('Ha')

true

endsWith()

Memeriksa akhir teks.

'Halo'.endsWith('lo')

true

indexOf()

Mencari posisi pertama teks.

'Belajar'.indexOf('a')

2

lastIndexOf()

Mencari posisi terakhir teks.

'Belajar'.lastIndexOf('a')

4

substring()

Mengambil sebagian teks.

'Belajar'.substring(0, 3)

Bel

replaceAll()

Mengganti semua teks yang cocok.

'aku aku'.replaceAll('aku', 'dia')

dia dia

replaceFirst()

Mengganti kemunculan pertama.

'aku aku'.replaceFirst('aku', 'dia')

dia aku

split()

Memisahkan string menjadi list.

'a,b,c'.split(',')

[a, b, c]

trim()

Menghapus spasi di awal dan akhir.

' Hai '.trim()

Hai

trimLeft()

Menghapus spasi di awal.

' Hai'.trimLeft()

Hai

trimRight()

Menghapus spasi di akhir.

'Hai '.trimRight()

Hai

padLeft()

Menambahkan karakter di kiri.

'7'.padLeft(3, '0')

007

padRight()

Menambahkan karakter di kanan.

'7'.padRight(3, '0')

700

compareTo()

Membandingkan dua string berdasarkan urutan kode karakter.

'a'.compareTo('b')

-1

*

Mengulang string beberapa kali.

'ha' * 3

hahaha


































































































































































