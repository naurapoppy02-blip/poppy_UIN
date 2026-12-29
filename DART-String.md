### Title : Dart String
### group : Dart
### Sort  : 1
### Terms : Dart String 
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


