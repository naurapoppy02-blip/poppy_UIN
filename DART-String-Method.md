### tittle : DART String Method
### group  : Dart
### sorts  : 3
### terms  : programming 
### owner  : Naura Poppy Kirana
### description : Memahami pengguna string pada bahasa pemrograman dart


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
