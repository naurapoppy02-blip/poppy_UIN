### Title : Dart String
### Sort  : 1
### Terms : Dart String, Dart String Interpolation, Dart String Methods
### Owner : Naura Poppy Kirana
### Description : Dokumentasi mengenai tipe data String dalam Dart, termasuk penggunaan String Interpolation dan berbagai metode untuk memanipulasi teks.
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

####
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
### Attribute
Beberapa properti dan karakter khusus yang digunakan dalam Dart Strings:

String: Tipe data untuk menyimpan teks.

Single Quotes (' '): Tanda petik satu untuk membuat string.

Double Quotes (" "): Tanda petik dua untuk membuat string.

Escape Characters: Karakter khusus yang menggunakan tanda \.

Multi-line String: String yang terdiri dari beberapa baris.

Raw String: String yang tidak memproses escape character dan interpolasi.

Concatenation: Proses menggabungkan beberapa string.

length: Properti untuk menghitung jumlah karakter.

Index ([]): Digunakan untuk mengambil karakter berdasarkan posisi.

Immutable: Sifat string yang tidak dapat diubah secara langsung.
### Contoh Materi Dart String
### Code Snippet 1 - Menyimpan nama Mahasiswa
dart

void main() {
  String nama = 'Naura Sabrina';

  print(nama);
}
Output :
Naura Sabrina
Variabel nama digunakan untuk menyimpan teks berupa nama mahasiswa dengan tipe data string.
### Code Snippet 2 - Menyimpan informasi kampus 
dart

void main() {
  String kampus = "UIN Syarif Hidayatullah Jakarta";

  print(kampus);
}
Output :
UIN Syarif Hidayatullah Jakarta

Penggunaan tanda petik dua untuk menyimpan sebuah teks.
### Code Snippet 3 - Menggabungkan dua teks (Concatenation)
dart

void main() {
  String namaDepan = 'Alya';
  String namaBelakang = 'Putri';

  String namaLengkap = namaDepan + ' ' + namaBelakang;

  print(namaLengkap);
}
Output : 
Alya Putri

Operator + digunakan untuk menggabungkan dua variabel String dengan tambahan spasi di antaranya.
### Code Snippet 4 - Menghitung panjang karakter
dart

void main() {
  String judulBuku = 'Perpustakaan';

  print(judulBuku.length);
}
Output : 
12

Properti length digunakan untuk menghitung jumlah karakter dalam sebuah string.
### Code Snippet 5 - Mengambil karakter berdasarkan indeks
dart

void main() {
  String buah = 'Semangka';

  print(buah[0]);
  print(buah[3]);
  print(buah[buah.length - 1]);
}
Output : S  a  a

buah [0] mengambil karakter pertama.

buah [3] mengambil karakter pada indeks ke-3.

buah[buah.length - 1] mengambil karakter terakhir.
### Security and Privacy

String dapat digunakan untuk menyimpan berbagai informasi, termasuk data pribadi seperti nama, alamat, dan informasi akun.

Oleh karena itu, data sensitif tidak sebaiknya ditampilkan atau disimpan sembarangan. Jika string berisi informasi rahasia, pengelolaannya perlu memperhatikan keamanan dan privasi data.
### Compatibility
Dart Strings merupakan bagian dari fitur dasar bahasa pemrograman Dart. Penggunaannya dapat diterapkan dalam berbagai pengembangan aplikasi berbasis Dart, termasuk aplikasi Flutter.
### Reference
Dokumentasi bahasa pemrograman Dart: https://dart.dev/language/built-in-types#strings

W3Schools. (n.d.). Dart Strings. https://www.w3schools.com/dart/dart_strings.php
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
### Attribute
Beberapa elemen penting yang digunakan dalam Dart String Interpolation:

String Interpolation: Cara memasukkan nilai variabel atau ekspresi ke dalam string.

Dollar Sign ($): Digunakan untuk memasukkan nilai variabel ke dalam string.

Curly Braces (${}): Digunakan untuk memasukkan ekspresi, property, atau method ke dalam string.

Expression: Ekspresi yang menghasilkan suatu nilai.

Concatenation (+): Operator untuk menggabungkan beberapa string.

Raw String (r): String yang tidak memproses interpolasi dan escape character.

Multi-line String: String yang terdiri dari beberapa baris dan dapat menggunakan interpolasi.
### Contoh materi Dart String Interpolation
### Code Snippet 1 - Menampilkan nama mahasiswa
dart

void main() {
  var nama = 'Naura Poppy';

  print('Nama mahasiswa: $nama');
}
Output : 
Nama Mahasiswa : Naura Poppy

Tanda $ digunakan untuk memasukkan nilai variabel nama ke dalam sebuah kalimat.
### Code Snippet 2 - Menampilkan identitas mahasiswa
dart

void main() {
  var nama = 'Alya';
  var jurusan = 'Ilmu Perpustakaan';
  var semester = 3;

  print('$nama adalah mahasiswa $jurusan semester $semester.');
}
Output : 
Alya adalah mahasiswa Ilmu Perpustakaan semester 3.

menggunakan beberapa variabel sekaligus dalam satu kalimat dengan string interpolation
### Code Snippet 3 - Menghitung total harga belanja
dart

void main() {
  var hargaBarang = 15000;
  var jumlahBarang = 3;

  print('Total belanja: ${hargaBarang * jumlahBarang} rupiah');
}
Output : 
Total belanja: 45000 rupiah

${} digunakan untuk memasukkan hasil perhitungan perkalian antara harga barang dan jumlah barang ke dalam string.
### Code Snippet 4 - Menampilkan informasi buku
dart

void main() {
  var judul = 'Laskar Pelangi';
  var penulis = 'Andrea Hirata';
  var tahun = 2005;

  print('Buku $judul ditulis oleh $penulis pada tahun $tahun.');
}
Output :
Buku laskar pelangi ditulis oleh Andrea Hirata pada tahun 2005.

Beberapa variabel dengan tipe data berbeda dimasukkan ke dalam satu kalimat menggunakan string interpolation
### Code Snippet 5 - Menampilkan hasil pengolahan nama
dart

void main() {
  var nama = 'naura';

  print('Nama: ${nama.toUpperCase()}');
  print('Jumlah huruf: ${nama.length}');
}
Output :
Nama: Naura
Jumlah huruf: 5

${} digunakan untuk menjalankan method toUpperCase () dan mengambil properti length dari variabel nama.
### Security and Privacy
digunakan untuk menampilkan data dari variabel secara langsung ke dalam teks.

Jika variabel berisi informasi pribadi atau data sensitif, pastikan informasi tersebut tidak ditampilkan kepada pihak yang tidak berwenang.

Dalam aplikasi yang menampilkan input pengguna, data juga perlu diproses dan diamankan sesuai konteks penggunaannya.
### Compatibility
String interpolation merupakan fitur bawaan bahasa Dart sehingga dapat digunakan dalam berbagai proyek yang menggunakan Dart, termasuk pengembangan aplikasi Flutter.
### Reference
Dokumentasi bahasa pemrograman Dart: https://dart.dev/language/strings

W3Schools. (n.d.). Dart Strings. https://www.w3schools.com/dart/dart_strings.php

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
### Attribute
Beberapa method dan properti yang digunakan dalam Dart String Methods:

toUpperCase(): Mengubah seluruh huruf menjadi huruf kapital.

toLowerCase(): Mengubah seluruh huruf menjadi huruf kecil.

contains(): Memeriksa keberadaan teks tertentu dalam string.

startsWith(): Memeriksa teks pada bagian awal string.

endsWith(): Memeriksa teks pada bagian akhir string.

indexOf(): Mencari posisi kemunculan pertama teks.

lastIndexOf(): Mencari posisi kemunculan terakhir teks.

substring(): Mengambil sebagian teks berdasarkan indeks.

replaceAll(): Mengganti semua bagian teks yang sesuai.

split(): Memisahkan string menjadi beberapa bagian dalam bentuk list.

trim(): Menghapus spasi di bagian awal dan akhir string.

padLeft(): Menambahkan karakter pada bagian kiri string.

padRight(): Menambahkan karakter pada bagian kanan string.
### Example materi Dart String Method
### Code Snippet 1 - Mengubah nama menjadi huruf kapital dan kecil 
dart

void main() {
  var nama = 'Naura Poppy';

  print(nama.toUpperCase());
  print(nama.toLowerCase());
}
Output : 
NAURA POPPY
naura poppy

toUpperCase() digunakan untuk mengubah seluruh huruf menjadi kapital.
toLowerCase() digunakan untuk mengubah seluruh huruf menjadi kecil.
### Code Snippet 2 - Memeriksa isi alamat email
dart

void main() {
  var email = 'naura@gmail.com';

  print(email.contains('@'));
  print(email.startsWith('naura'));
  print(email.endsWith('.com'));
}
Output : 
true
true
true

contains() memeriksa apakah teks tertentu terdapat dalam string.
startWith() memeriksa bagian awal string.
endsWith() memeriksa bagian akhir string.
### Code Snippet 3 - Mengambil sebagian teks
dart

void main() {
  var judul = 'Belajar Pemrograman Dart';

  print(judul.substring(0, 7));
  print(judul.substring(8, 20));
}
Output : 
Belajar 
Pemrograman

Method substring() digunakan untuk mengambil sebagian teks berdasarkan indeks awal dan indeks akhir.
### Code Snippet 4 - Mengganti kata dalam kalimat
dart

void main() {
  var kalimat = 'Saya belajar Java setiap hari';

  print(kalimat.replaceAll('Java', 'Dart'));
}
Output : 
Saya belajar dart setiap hari

Method replaceAll() digunakan untuk mengganti semua teks yang sesuai dengan kata atau karakter baru.
### Code Snippet 5 - Menghapus spasi pada nama
dart

void main() {
  var nama = '   Alya Putri   ';

  print('Sebelum: [$nama]');
  print('Sesudah: [${nama.trim()}]');
}
Output:
Sebelum: [  Alya Putri   ]
Sesudah: [Alya Putri]

Method trim() digunakan untuk menghapus spasi yang terdapat di bagian awal dan akhir string.
### Security and Privacy
String methods dapat digunakan untuk mengolah data teks, termasuk data yang berasal dari input pengguna.

Method seperti trim() dapat membantu membersihkan spasi yang tidak diperlukan. Namun, method tersebut tidak secara otomatis menjamin bahwa input pengguna aman.

Data yang dimasukkan pengguna tetap perlu divalidasi dan diproses sesuai kebutuhan aplikasi.
### Reference

Dokumentasi bahasa pemrograman Dart: https://api.dart.dev/dart-core/String-class.html

W3Schools. (n.d.). Dart Strings. https://www.w3schools.com/dart/dart_strings.php













