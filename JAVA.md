### Title : Java Type Casting & Java Operators
### Sorts : 1
### Terms : Java, Type Casting, Operators, Arithmetic, Assignment, Comparison, Logical, Precedence
### Owner : Naura Poppy Kirana
### Description : Dokumentasi mengenain konversi tipe data (Type Casting) dan operator dalam java, meliputi Arithmetic,Assignment, Comparison, Logical, dan Operator Precedence
# JAVA TYPE CASTING
### Definisi
Type Casting adalah proses mengubah suatu tipe data ke tipe data lainnya. Contohnya, mengubah tipe data int menjadi double.
Dalam bahasa Java, terdapat dua jenis Type Casting, yaitu:
1. Widening Casting (Otomatis), yaitu proses mengubah tipe data yang ukurannya lebih kecil menjadi tipe data yang ukurannya lebih besar.
   
   Urutannya:
   byte -> short -> char -> int -> long -> float -> double
2. Narrowing Casting (Manual), yaitu proses mengubah tipe data yang ukurannya lebih besar menjadi tipe data yang ukurannya lebih kecil.

   Urutannya:
   2. double -> float -> long -> int -> char -> short -> byte

### WIDENING CASTING
Widening Casting adalah proses mengubah tipe data yang ukurannya lebih kecil menjadi tipe data yang ukurannya lebih besar secara otomatis oleh Java.

Proses ini dapat dilakukan secara otomatis karena tipe data yang lebih besar mampu menampung nilai dari tipe data yang lebih kecil tanpa kehilangan informasi.

Contohnya, tipe data int dapat diubah menjadi double secara otomatis.
### Contoh Asli dari W3Schools
Java

int myInt = 9;
double myDouble = myInt; // Automatic casting: int to double

System.out.println(myInt);
System.out.println(myDouble);

Output :
9
9.0

variabel myInt memiliki tipe data int dengan nilai 9. Kemudian, nilai tersebut dimasukkan ke dalam variabel myDouble yang menggunakan tipe data double.
Java akan mengubah nilai tersebut secara otomatis dari 9 menjadi 9.0.
### Contoh Tambahan 1. Mengubah Umur Menjadi Tipe Data Double
Java

int umur = 20;
double umurDesimal = umur;

System.out.println("Umur: " + umur);
System.out.println("Umur dalam double: " + umurDesimal);

Output :
Umur: 20
Umur dalam double: 20.0

Pada contoh ini, saya membuat variabel umur dengan tipe data int dan nilai 20. Kemudian, nilainya dimasukkan ke variabel umurDesimal yang menggunakan tipe data double. Java akan mengubahnya secara otomatis menjadi 20.0.
### Contoh Tambahan 2. Mengubah Harga Barang Menjadi Double
Java

int harga = 15000;
double hargaBarang = harga;

System.out.println("Harga awal: " + harga);
System.out.println("Harga setelah casting: " + hargaBarang);

Output : 
Harga awal: 15000
Harga setelah casting: 15000.0

Pada contoh ini, menggunakan harga barang sebesar 15000 dengan tipe data int. Selanjutnya, harga tersebut diubah menjadi tipe data double secara otomatis. Hasilnya menjadi 15000.0.
### NARROWING CASTING
Narrowing Casting adalah proses mengubah tipe data yang ukurannya lebih besar menjadi tipe data yang ukurannya lebih kecil.

Berbeda dengan Widening Casting, proses ini harus dilakukan secara manual dengan menuliskan tipe data tujuan di dalam tanda kurung () sebelum nilai atau variabel yang ingin diubah.

Hal ini diperlukan karena proses perubahan tipe data bisa menyebabkan sebagian informasi hilang. Contohnya, angka di belakang koma akan hilang ketika tipe data double diubah menjadi int.
### Contoh Asli dari W3Schools
Java

double myDouble = 9.78d;
int myInt = (int) myDouble; // Manual casting: double to int

System.out.println(myDouble);
System.out.println(myInt);

Output:
9.78
9

Pada contoh tersebut, variabel myDouble memiliki nilai 9.78 dengan tipe data double. Kemudian, nilainya diubah menjadi tipe data int menggunakan (int).

Karena tipe data int tidak menyimpan angka di belakang koma, nilai 9.78 berubah menjadi 9. Jadi, angka desimalnya dihilangkan, bukan dibulatkan.
### Contoh Tambahan 3. Mengubah Nilai Desimal Menjadi Bilangan Bulat
Java

double nilai = 87.9;
int nilaiBulat = (int) nilai;
System.out.println("Nilai awal: " + nilai);
System.out.println("Nilai setelah casting: " + nilaiBulat);

Output: 
Nilai awal: 87.9
Nilai setelah casting: 87

Pada contoh ini, saya membuat variabel nilai dengan tipe data double dan nilai 87.9. Kemudian, nilai tersebut diubah menjadi int menggunakan (int). Angka di belakang koma akan dihilangkan sehingga hasilnya menjadi 87.
### Contoh Tambahan 4. Mengubah Berat Badan Menjadi Bilangan Bulat
Java

double beratBadan = 52.8;
int berat = (int) beratBadan;

System.out.println("Berat badan awal: " + beratBadan);
System.out.println("Berat badan setelah casting: " + berat);

Output : 
Berat badan awal: 52.8
Berat badan setelah casting: 52

menggunakan variabel beratBadan dengan tipe data double yang bernilai 52.8. Setelah diubah menjadi tipe data int, angka desimalnya dihilangkan sehingga hasilnya menjadi 52.
### Real-Life Example (Contoh dalam Kehidupan Nyata)
Type Casting juga bisa digunakan dalam perhitungan sehari-hari. Salah satu contohnya adalah menghitung persentase nilai yang diperoleh seseorang dari total nilai maksimal.

Dalam perhitungan ini, Type Casting digunakan agar hasil pembagian berupa angka desimal (double), bukan hanya bilangan bulat (int).
### Contoh Asli dari W3Schools
Java

// Menentukan nilai maksimal dalam permainan
int maxScore = 500;

// Nilai yang diperoleh pemain
int userScore = 423;

// Menghitung persentase nilai pemain
double percentage = (double) userScore / maxScore * 100.0d;

System.out.println("User's percentage is " + percentage);

Output :
User's percentage is 84.6

nilai maksimal dalam permainan adalah 500, sedangkan nilai yang diperoleh pemain adalah 423.

Untuk menghitung persentasenya, variabel userScore diubah terlebih dahulu dari tipe data int menjadi double menggunakan (double).

Setelah itu, Java menghitung nilai persentase dengan membagi nilai pemain dengan nilai maksimal, kemudian mengalikannya dengan 100.

Hasil akhirnya adalah 84.6%.
### Attribute
Beberapa elemen penting dalam Java Type Casting:

Type Casting: Proses mengubah suatu tipe data menjadi tipe data lainnya.

Widening Casting: Konversi tipe data yang lebih kecil ke tipe data yang lebih besar secara otomatis.

Narrowing Casting: Konversi tipe data yang lebih besar ke tipe data yang lebih kecil secara manual.

Automatic Casting: Proses konversi yang dilakukan secara otomatis oleh Java.

Manual Casting: Proses konversi yang dilakukan dengan menuliskan tipe data tujuan di dalam tanda kurung.

(int): Contoh penulisan casting untuk mengubah nilai menjadi int.

(double): Contoh penulisan casting untuk mengubah nilai menjadi double.
### Contoh Tambahan 5. Menghitung Rata-Rata Nilai Siswa
Java

int nilai1 = 80;
int nilai2 = 85;
int nilai3 = 90;

double rataRata = (double) (nilai1 + nilai2 + nilai3) / 3;

System.out.println("Nilai 1: " + nilai1);
System.out.println("Nilai 2: " + nilai2);
System.out.println("Nilai 3: " + nilai3);
System.out.println("Rata-rata nilai: " + rataRata);

Output : 
Nilai 1: 80
Nilai 2: 85
Nilai 3: 90
Rata-rata nilai: 85.0

Pada contoh ini, saya menghitung rata-rata dari tiga nilai siswa. Semua nilai awalnya menggunakan tipe data int. Kemudian, hasil penjumlahan diubah menjadi double sebelum dibagi 3. Tujuannya agar hasil perhitungan dapat menampilkan angka desimal jika diperlukan.
### 
# JAVA OPERATORS
### Definisi
Java Operators adalah simbol atau tanda yang digunakan untuk melakukan operasi pada variabel maupun nilai di dalam program Java.

Operator digunakan untuk membantu melakukan berbagai perhitungan, membandingkan nilai, memberikan nilai pada variabel, serta menentukan kondisi tertentu dalam program.

Contohnya, operator + digunakan untuk menjumlahkan dua buah nilai.
### Contoh Asli dari W3Schools
Java

int x = 100 + 50;

System.out.println(x);

Output : 
150

Pada contoh tersebut, menggunakan operator + untuk menjumlahkan angka 100 dan 50. Hasil penjumlahannya adalah 150, kemudian disimpan ke dalam variabel x.
### Menggunakan Operator untuk Menjumlahkan Variabel dan Nilai
Selain digunakan untuk menjumlahkan dua angka secara langsung, operator + juga bisa digunakan untuk menjumlahkan variabel dengan nilai tertentu atau menjumlahkan dua variabel sekaligus.
### Contoh Asli dari W3Schools
Java

int sum1 = 100 + 50;
int sum2 = sum1 + 250;
int sum3 = sum2 + sum2;

System.out.println(sum1);
System.out.println(sum2);
System.out.println(sum3);

Output :
150
400
800

Pada contoh ini, menggunakan operator + untuk melakukan beberapa penjumlahan.
- sum1 menghasilkan 150 dari penjumlahan 100 + 50.
- sum2 menghasilkan 400 dari penjumlahan 150 + 250.
- sum3 menghasilkan 800 dari penjumlahan 400 + 400.
Jadi, operator + tidak hanya digunakan untuk menjumlahkan angka secara langsung, tetapi juga bisa digunakan untuk menjumlahkan nilai yang tersimpan di dalam variabel.

# JAVA ARITHMETIC OPERATORS
### Definisi
Arithmetic Operators atau operator aritmatika adalah operator yang digunakan untuk melakukan operasi perhitungan matematika dalam pemrograman Java.

Operator ini biasanya digunakan untuk melakukan penjumlahan, pengurangan, perkalian, pembagian, mencari sisa hasil bagi, serta menambah dan mengurangi nilai suatu variabel.
### Jenis-Jenis Arithmetic Operators
Dalam Java, terdapat tujuh jenis operator aritmatika yang memiliki fungsi berbeda-beda.

1. Addition (+)
Digunakan untuk menjumlahkan dua nilai.
Contoh: 10 + 3 = 13

2. Subtraction (-)
Digunakan untuk mengurangi satu nilai dengan nilai lainnya.
Contoh: 10 - 3 = 7

3. Multiplication (*)
Digunakan untuk mengalikan dua nilai.
Contoh: 10 * 3 = 30

4. Division (/)
Digunakan untuk membagi satu nilai dengan nilai lainnya.
Contoh: 10 / 3 = 3 jika menggunakan tipe data integer.

5. Modulus (%)
Digunakan untuk mendapatkan sisa hasil pembagian.
Contoh: 10 % 3 = 1

6. Increment (++)
Digunakan untuk menambah nilai variabel sebanyak 1.
Contoh: x++

7. Decrement (--)
Digunakan untuk mengurangi nilai variabel sebanyak 1.
Contoh: x--
### Contoh Penggunaan Arithmetic Operators
### Contoh Asli dari W3Schools
Java

int x = 10;
int y = 3;

System.out.println(x + y);
System.out.println(x - y);
System.out.println(x * y);
System.out.println(x / y);
System.out.println(x % y);

int z = 5;
++z;
System.out.println(z);

--z;
System.out.println(z);

Output :
13
7
30
3
1
6
5

Pada contoh tersebut, saya menggunakan beberapa operator aritmatika dengan nilai x = 10 dan y = 3.
- x + y digunakan untuk menjumlahkan 10 + 3, hasilnya 13.
- x - y digunakan untuk mengurangi 10 - 3, hasilnya 7.
- x * y digunakan untuk mengalikan 10 × 3, hasilnya 30.
- x / y digunakan untuk membagi 10 ÷ 3, hasilnya 3.
- x % y digunakan untuk mencari sisa pembagian 10 ÷ 3, hasilnya 1.
- ++z digunakan untuk menambah nilai z dari 5 menjadi 6.
- --z digunakan untuk mengurangi nilai z dari 6 menjadi 5.

### Pembagian Bilangan Bulat dan Desimal
ketika membagi dua bilangan bertipe int, hasilnya juga akan berupa bilangan bulat.

Contohnya, 10 dibagi 3 akan menghasilkan 3, bukan 3,333.

Jika ingin mendapatkan hasil pembagian berupa angka desimal, kita bisa menggunakan tipe data double.
### Contoh Asli dari W3Schools
Java

int a = 10;
int b = 3;

System.out.println(a / b);

double c = 10.0d;
double d = 3.0d;

System.out.println(c / d);

Output :
3
3.3333333333333335

Pada contoh ini, saya melakukan pembagian menggunakan dua tipe data yang berbeda.

Pertama, variabel a dan b menggunakan tipe data int, sehingga hasil pembagian 10 dibagi 3 menjadi 3.

Kedua, variabel c dan d menggunakan tipe data double, sehingga hasil pembagian dapat menampilkan angka desimal.

Jadi, penggunaan tipe data juga berpengaruh terhadap hasil perhitungan dalam Java
### Incrementing and Decrementing
Incrementing dan Decrementing merupakan operasi yang sering digunakan dalam pemrograman, terutama untuk menghitung jumlah data, membuat penghitung, dan mengatur perulangan.
Increment (++) digunakan untuk menambah nilai variabel sebanyak 1.
Decrement (--) digunakan untuk mengurangi nilai variabel sebanyak 1.
### A. Increment
Increment digunakan ketika kita ingin menambah nilai suatu variabel sebanyak 1.
### Contoh Asli dari W3Schools:
Java

int x = 5;

++x;
System.out.println(x);

Output :
6

Pada contoh ini, nilai awal variabel x adalah 5. Setelah menggunakan operator ++x, nilainya bertambah 1 sehingga menjadi 6.
### B. Decrement
Decrement digunakan ketika kita ingin mengurangi nilai suatu variabel sebanyak 1.
### Contoh Asli dari W3Schools:
Java

int x = 5;

--x;
System.out.println(x);

Output :
4

nilai awal variabel x adalah 5. Setelah menggunakan operator --x, nilainya berkurang 1 sehingga menjadi 4.
### C. Menggunakan Increment dan Decrement Secara Bersamaan
Kita juga bisa menggunakan operator increment dan decrement pada variabel yang sama.
### Contoh Asli dari W3Schools:
Java

int x = 5;

++x;
--x;

System.out.println(x);

Output:
5

nilai awal x adalah 5. Kemudian, operator increment menambah nilainya menjadi 6. Setelah itu, operator decrement mengurangi nilainya kembali menjadi 5.

Jadi, nilai akhirnya kembali seperti nilai awal.
### 6. Real-Life Example: Counting People (Menghitung Jumlah Orang)
Dalam kehidupan sehari-hari, operator increment dan decrement bisa digunakan untuk menghitung jumlah orang yang masuk dan keluar dari suatu ruangan.

Operator ++ digunakan untuk menambah jumlah orang ketika ada yang masuk, sedangkan operator -- digunakan untuk mengurangi jumlah orang ketika ada yang keluar.
### Contoh Asli dari W3Schools
Java

int peopleInRoom = 0;

// 3 orang masuk ke ruangan
peopleInRoom++;
peopleInRoom++;
peopleInRoom++;

System.out.println(peopleInRoom);

// 1 orang keluar dari ruangan
peopleInRoom--;

System.out.println(peopleInRoom);

Output :
3
2

, jumlah orang di dalam ruangan awalnya adalah 0. Kemudian, ada tiga orang yang masuk sehingga jumlahnya bertambah menjadi 3.

Setelah itu, satu orang keluar dari ruangan. Dengan menggunakan operator decrement, jumlah orang berkurang menjadi 2.

Jadi, jumlah orang yang masih berada di dalam ruangan adalah 2 orang.
### CONTOH JAVA ARITHMETIC OPERATORS
### 1. Contoh Penjumlahan (Addition)
Program ini digunakan untuk menjumlahkan dua bilangan menggunakan operator +.
Java

public class Main {
    public static void main(String[] args) {
        int angka1 = 15;
        int angka2 = 10;

        int hasil = angka1 + angka2;

        System.out.println("Hasil penjumlahan: " + hasil);
    }
}

Output :
Hasil penjumlahan: 25

Variabel angka1 dan angka2 dijumlahkan menggunakan operator +, sehingga hasilnya adalah 25.
### 2. Contoh Pengurangan (Subtraction)
Program ini digunakan untuk mengurangi dua bilangan menggunakan operator -.
Java

public class Main {
    public static void main(String[] args) {
        int uang = 50000;
        int belanja = 20000;

        int sisa = uang - belanja;

        System.out.println("Sisa uang: " + sisa);
    }
}

Output :
Sisa uang: 30000

Uang sebesar 50.000 dikurangi biaya belanja sebesar 20.000, sehingga tersisa 30.000.
### Contoh Perkalian (Multiplication)
Program ini digunakan untuk mengalikan dua bilangan menggunakan operator *.
Java

public class Main {
    public static void main(String[] args) {
        int harga = 5000;
        int jumlah = 4;

        int total = harga * jumlah;

        System.out.println("Total harga: " + total);
    }
}

Output :
Total harga: 20000

Harga satu barang sebesar 5.000 dikalikan dengan jumlah barang sebanyak 4, sehingga totalnya 20.000.
### 4. Contoh Pembagian (Division)
Program ini digunakan untuk membagi dua bilangan menggunakan operator /.
Java

public class Main {
    public static void main(String[] args) {
        int totalNilai = 300;
        int jumlahPelajaran = 5;

        int rataRata = totalNilai / jumlahPelajaran;

        System.out.println("Nilai rata-rata: " + rataRata);
    }
}

Output : 
Nilai rata-rata: 60

Total nilai 300 dibagi dengan 5 mata pelajaran, sehingga diperoleh rata-rata 60.
### 5. Contoh Modulus (Sisa Pembagian)
Program ini digunakan untuk mencari sisa hasil pembagian menggunakan operator %.
Java

public class Main {
    public static void main(String[] args) {
        int jumlahKue = 17;
        int jumlahOrang = 5;

        int sisaKue = jumlahKue % jumlahOrang;

        System.out.println("Sisa kue: " + sisaKue);
    }
}
Output :
Sisa kue: 2

Sebanyak 17 kue dibagikan kepada 5 orang secara merata. Setiap orang mendapatkan 3 kue dan tersisa 2 kue.

# ASSIGNMENT OPERATORS (Operator Penugasan)
### Definisi
Assignment Operators adalah operator yang digunakan untuk memberikan nilai pada variabel atau mengubah nilai variabel yang sudah ada.

Contohnya, operator = digunakan untuk memasukkan nilai 10 ke dalam variabel bernama x.
### contoh
Java

int x = 10;

Pada contoh di atas, variabel x memiliki nilai 10.

Operator += digunakan untuk menambahkan nilai ke variabel yang sudah ada.
### contoh
Java

int x = 10;
x += 5;

Artinya, nilai x yang awalnya 10 ditambah 5, sehingga hasil akhirnya menjadi 15.
### Jenis-Jenis Assignment Operators
- = : Memberikan nilai pada variabel.
- += : Menambahkan nilai variabel.
- -= : Mengurangi nilai variabel.
- *= : Mengalikan nilai variabel.
- /= : Membagi nilai variabel.
- %= : Menghitung sisa hasil pembagian.
- &= : Melakukan operasi AND pada nilai variabel.
- |= : Melakukan operasi OR pada nilai variabel.
- ^= : Melakukan operasi XOR pada nilai variabel.
- >>= : Menggeser bit ke arah kanan.
- <<= : Menggeser bit ke arah kiri.

Assignment Operators membuat penulisan kode menjadi lebih singkat. Misalnya, x += 5 memiliki arti yang sama dengan x = x + 5. Bedanya, x += 5 lebih singkat dan mudah dibaca.

### Real-Life Example: Mencatat Tabungan
Assignment Operators juga bisa digunakan dalam kehidupan sehari-hari. Contohnya, operator += dapat digunakan untuk menghitung jumlah tabungan ketika kita menambahkan uang ke dalam rekening.
### contoh
Java

int savings = 100;
savings += 50;
System.out.println("Total savings: " + savings);

Output :
Total savings: 150
### 5 contoh Assignment Operators
### 1. Memberikan Nilai (=)
Digunakan untuk memberikan nilai ke dalam sebuah variabel.

Java

int umur = 17;
System.out.println(umur);

Output : 
17
### 2. Menambahkan Nilai (+=)
Digunakan untuk menambahkan angka ke nilai variabel sebelumnya

Java

Menambahkan Nilai (+=)
Digunakan untuk menambahkan angka ke nilai variabel sebelumnya

Output :
15000
### 3. Mengurangi Nilai (-=)
Digunakan untuk mengurangi nilai variabel dengan angka tertentu.

Java

int saldo = 50000;
saldo -= 10000;
System.out.println(saldo);

Output : 
40000
### 4. Mengalikan Nilai (*=)
Digunakan untuk mengalikan nilai variabel dengan angka tertentu.

Java

int jumlah = 5;
jumlah *= 3;
System.out.println(jumlah);

Output :
15
### 5. Membagi Nilai (/=)
Digunakan untuk membagi nilai variabel dengan angka tertentu.

Java

int apel = 20;
apel /= 4;
System.out.println(apel);

Output :
5

# JAVA COMPARISON OPERATORS (Operator Perbandingan)
### Definisi
Comparison Operators adalah operator yang digunakan untuk membandingkan dua nilai atau variabel. Operator ini berguna untuk mengetahui hubungan antara dua nilai dan membantu program dalam mengambil keputusan.

Hasil dari perbandingan hanya ada dua, yaitu true (benar) atau false (salah). Kedua hasil tersebut disebut dengan nilai Boolean.

Contohnya, operator > digunakan untuk memeriksa apakah angka 5 lebih besar dari 3.
### contoh 
Java

int x = 5;
int y = 3;
System.out.println(x > y);

Output :
True

Hasilnya true karena angka 5 memang lebih besar dari 3.
### Jenis-Jenis Comparison Operators
- == : Memeriksa apakah dua nilai sama.
- != : Memeriksa apakah dua nilai berbeda.
- > : Memeriksa apakah nilai pertama lebih besar dari nilai kedua.
- < : Memeriksa apakah nilai pertama lebih kecil dari nilai kedua.
- >= : Memeriksa apakah nilai pertama lebih besar atau sama dengan nilai kedua.
- <= : Memeriksa apakah nilai pertama lebih kecil atau sama dengan nilai kedua.

### Real-Life Examples (Contoh dalam Kehidupan Sehari-hari)
Comparison Operators sering digunakan dalam situasi sehari-hari. Misalnya, untuk memeriksa apakah seseorang sudah cukup umur untuk memilih dalam pemilu.
### contoh 1. Memeriksa umur
Java

int age = 18;

System.out.println(age >= 18);
System.out.println(age < 18);

Output :
true
false

Hasil pertama true karena umur 18 sudah memenuhi batas minimal. Sedangkan hasil kedua false karena umur 18 tidak kurang dari 18.
### contoh 2. Memeriksa panjang password
Java

int passwordLength = 5;

System.out.println(passwordLength >= 8);
System.out.println(passwordLength < 8);

Output :
false
true

Hasil pertama false karena panjang password hanya 5 karakter, belum mencapai batas minimal 8 karakter. Sedangkan hasil kedua true karena 5 memang kurang dari 8.
### 5 contoh Comparison Operators
### 1. Equal to (==)
Digunakan untuk memeriksa apakah dua nilai memiliki angka yang sama.

Java

int a = 10;
int b = 10;

System.out.println(a == b);

Output : 
True
### 2. Not Equal (!=)
Digunakan untuk memeriksa apakah dua nilai berbeda.

Java

int a = 15;
int b = 10;

System.out.println(a != b);

Output :
True
### 3. Greater Than (>)
Digunakan untuk memeriksa apakah nilai pertama lebih besar dari nilai kedua.

Java

int nilaiA = 90;
int nilaiB = 75;

System.out.println(nilaiA > nilaiB);

Output : 
True
### 4. Less Than (<)
Digunakan untuk memeriksa apakah nilai pertama lebih kecil dari nilai kedua.

Java

int hargaA = 5000;
int hargaB = 10000;

System.out.println(hargaA < hargaB);

Output : 
True
### 5. Greater Than or Equal To (>=)
Digunakan untuk memeriksa apakah nilai pertama lebih besar atau sama dengan nilai kedua.

Java

int umur = 17;

System.out.println(umur >= 17);

Output : 
True

# JAVA LOGICAL OPERATORS
### Definisi
Logical Operators adalah operator yang digunakan untuk menggabungkan dua atau lebih kondisi dalam program. Operator ini membantu program menentukan apakah suatu kondisi bernilai benar (true) atau salah (false).

Logical Operators biasanya digunakan bersama Comparison Operators untuk memeriksa beberapa kondisi sekaligus.
### Jenis-Jenis Logical Operators
- && (Logical AND) : Menghasilkan true jika kedua kondisi bernilai benar. Jika salah satunya salah, hasilnya false.
- || (Logical OR) : Menghasilkan true jika salah satu atau kedua kondisi bernilai benar. Hasilnya false jika keduanya salah.
- ! (Logical NOT) : Membalikkan hasil suatu kondisi. Jika awalnya true, hasilnya menjadi false, begitu juga sebaliknya.

# Real-Life Example: Login Check (Pengecekan Login)
Logical Operators bisa digunakan dalam kehidupan sehari-hari, misalnya untuk memeriksa status login dan hak akses pengguna. Dengan operator ini, program bisa menentukan apakah seseorang sudah login, termasuk admin, atau memiliki izin untuk masuk.
### contoh 
Java

boolean isLoggedIn = true;
boolean isAdmin = false;

System.out.println("Regular user: " + (isLoggedIn && !isAdmin));
System.out.println("Has access: " + (isLoggedIn || isAdmin));
System.out.println("Not logged in: " + (!isLoggedIn));

Output :
Regular user: true
Has access: true
Not logged in: false

- Regular user menghasilkan true karena pengguna sudah login dan bukan admin.
- Has access menghasilkan true karena pengguna sudah login.
- Not logged in menghasilkan false karena pengguna sudah login.
### 5 Contoh Logical Operators
### 1. Logical AND (&&)
Digunakan untuk memeriksa dua kondisi. Hasilnya true jika kedua kondisi terpenuhi.

Java

int umur = 20;
int tinggi = 170;

System.out.println(umur >= 18 && tinggi >= 160);

Output :
True

### 2. Logical OR (||)
Digunakan untuk memeriksa dua kondisi. Hasilnya true jika salah satu kondisi terpenuhi.

Java 

int nilai = 80;
int kehadiran = 60;

System.out.println(nilai >= 75 || kehadiran >= 80);

Output :
True
### 3. Logical NOT (!)
Digunakan untuk membalikkan hasil dari suatu kondisi.

Java

boolean hujan = true;

System.out.println(!hujan);

Output : 
False
### 4. Menggabungkan AND dan OR (&& dan ||)
Digunakan untuk memeriksa beberapa kondisi sekaligus dengan menggabungkan operator AND dan OR.

Java

int nilai = 85;
boolean tugasSelesai = true;

System.out.println(nilai >= 75 && tugasSelesai || nilai >= 90);

Output :
True
### 5. Menggabungkan NOT dan AND (! dan &&)
Digunakan untuk memeriksa dua kondisi, sekaligus membalikkan salah satu kondisi.

Java

boolean sudahLogin = true;
boolean akunDiblokir = false;

System.out.println(sudahLogin && !akunDiblokir);

Output :
True

# JAVA OPERATOR PRECEDENCE (Urutan Prioritas Operator Java)
Java Operator Precedence adalah aturan yang menentukan operator mana yang harus dikerjakan terlebih dahulu ketika dalam satu perhitungan terdapat beberapa operator.

Contohnya, perkalian akan dikerjakan lebih dulu daripada penjumlahan. Jadi, Java tidak menghitung semua operasi secara berurutan dari kiri ke kanan, tetapi mengikuti aturan prioritas operator.
### contoh w3school
Java

int result1 = 2 + 3 * 4;
int result2 = (2 + 3) * 4;

System.out.println(result1);
System.out.println(result2);

Output :
14
20

Pada perhitungan 2 + 3 * 4, perkalian dikerjakan terlebih dahulu karena memiliki prioritas lebih tinggi daripada penjumlahan.
- 2 + 3 * 4 = 2 + 12 = 14
- (2 + 3) * 4 = 5 * 4 = 20
Jika ingin penjumlahan dikerjakan terlebih dahulu, kita bisa menggunakan tanda kurung ( ).
### Order of Operations (Urutan Pengerjaan Operator)
Berikut urutan prioritas beberapa operator Java, mulai dari yang paling tinggi hingga paling rendah:
- () : Tanda kurung, dikerjakan paling pertama.
- *, /, % : Perkalian, pembagian, dan sisa hasil pembagian.
- +, - : Penjumlahan dan pengurangan.
- >, <, >=, <= : Operator perbandingan.
- ==, != : Memeriksa apakah dua nilai sama atau berbeda.
- && : Logical AND.
- || : Logical OR.
- = : Memberikan nilai ke variabel.
### Another Example (Contoh Lain)
Penjumlahan dan pengurangan dengan tingkat prioritas yang sama akan dikerjakan dari kiri ke kanan, kecuali jika menggunakan tanda kurung.

Java

int result1 = 10 - 2 + 5;
int result2 = 10 - (2 + 5);

System.out.println(result1);
System.out.println(result2);

Output : 
13
3

- 10 - 2 + 5 = 8 + 5 = 13, karena dihitung dari kiri ke kanan.
- 10 - (2 + 5) = 10 - 7 = 3, karena bagian di dalam tanda kurung dikerjakan terlebih dahulu.
Tanda kurung selalu memiliki prioritas paling tinggi. Gunakan tanda kurung untuk mengatur bagian mana yang ingin dihitung terlebih dahulu.
### 5 Contoh Java Operator Precedence
### 1. Perkalian Sebelum Penjumlahan
Perkalian dikerjakan lebih dahulu daripada penjumlahan.

Java 

int hasil = 5 + 3 * 2;
System.out.println(hasil);

Output : 
11
### 2. Pembagian Sebelum Pengurangan
Pembagian dikerjakan lebih dahulu daripada pengurangan.

Java

int hasil = 20 - 12 / 3;
System.out.println(hasil);

Output :
16
### 3. Menggunakan Tanda Kurung
Tanda kurung membuat operasi di dalamnya dikerjakan terlebih dahulu.

Java

int hasil = (5 + 3) * 2;
System.out.println(hasil);

Output :
16
### 4. Penjumlahan dan Pengurangan
Jika operator memiliki tingkat prioritas yang sama, perhitungan dilakukan dari kiri ke kanan.

Java

int hasil = 15 - 5 + 10;
System.out.println(hasil);

Output :
20
### 5. Menggabungkan Beberapa Operator
Java akan mengerjakan perkalian terlebih dahulu, kemudian penjumlahan dan pengurangan.

Java

int hasil = 20 + 5 * 2 - 10;
System.out.println(hasil);

Output : 
20

# JAVA OPERATORS CODE CHALLENGE
### Definisi
Program ini digunakan untuk menghitung total harga barang dengan cara menjumlahkan harga barang dan biaya pengiriman.
### Instruksi
Di dalam main(), lakukan langkah-langkah berikut:
1. Buat dua variabel bertipe int dengan nama itemPrice dan shippingCost, lalu masukkan nilainya.
2. Buat variabel baru bernama sum dengan tipe data int.
3. Jumlahkan nilai itemPrice dan shippingCost, kemudian simpan hasilnya ke dalam variabel sum.
4. Tampilkan hasil total biaya menggunakan System.out.println().
Petunjuk: Gunakan operator penjumlahan (+) untuk menghitung total harga.
### 5 Contoh Java Operators Code Challenge
### 1. Menghitung Total Harga Barang
Program ini digunakan untuk menghitung jumlah uang yang harus dibayar ketika membeli barang, termasuk biaya pengirimannya.

Java 

public class Main {
    public static void main(String[] args) {
        int itemPrice = 50000;
        int shippingCost = 10000;

        int sum = itemPrice + shippingCost;

        System.out.println("Total cost: " + sum);
    }
}

Output :
Total cost: 60000

Variabel itemPrice berisi harga barang sebesar 50.000, sedangkan shippingCost berisi biaya pengiriman sebesar 10.000. Kedua nilai tersebut dijumlahkan menggunakan operator +, kemudian hasilnya disimpan ke dalam variabel sum. Jadi, total uang yang harus dibayar adalah 60.000.
### 2. Menghitung Total Harga Dua Barang
Program ini digunakan untuk menjumlahkan harga dua barang yang dibeli.

Java

public class Main {
    public static void main(String[] args) {
        int itemPrice = 25000;
        int secondItem = 15000;

        int sum = itemPrice + secondItem;

        System.out.println("Total price: " + sum);
    }
}

Output :
Total price: 40000

Variabel itemPrice berisi harga barang pertama sebesar 25.000 dan secondItem berisi harga barang kedua sebesar 15.000. Kedua harga tersebut dijumlahkan, sehingga total harga yang harus dibayar adalah 40.000.
### 3. Menghitung Total Belanja
Program ini digunakan untuk menghitung total belanja dari dua jenis barang yang berbeda.

Java

public class Main {
    public static void main(String[] args) {
        int foodPrice = 30000;
        int drinkPrice = 10000;

        int sum = foodPrice + drinkPrice;

        System.out.println("Total shopping: " + sum);
    }
}

Output :
Total shopping: 40000

Variabel foodPrice menyimpan harga makanan sebesar 30.000, sedangkan drinkPrice menyimpan harga minuman sebesar 10.000. Kedua harga tersebut dijumlahkan untuk mendapatkan total belanja sebesar 40.000.
### 4. Menghitung Total Uang Tabungan
Program ini digunakan untuk mengetahui jumlah tabungan setelah mendapatkan tambahan uang.

Java

public class Main {
    public static void main(String[] args) {
        int savings = 100000;
        int additionalMoney = 50000;

        int sum = savings + additionalMoney;

        System.out.println("Total savings: " + sum);
    }
}

Output :
Total savings: 150000

Variabel savings berisi uang tabungan sebesar 100.000, kemudian ada tambahan uang sebesar 50.000 yang disimpan dalam additionalMoney. Kedua nilai tersebut dijumlahkan sehingga total tabungan sekarang menjadi 150.000.
### 5. Menghitung Total Biaya Makan
Program ini digunakan untuk menghitung total biaya makan berdasarkan harga makanan dan minuman yang dipesan.

Java

public class Main {
    public static void main(String[] args) {
        int foodCost = 20000;
        int drinkCost = 8000;

        int sum = foodCost + drinkCost;

        System.out.println("Total cost: " + sum);
    }
}

Output :
Total cost: 28000

Variabel foodCost menyimpan harga makanan sebesar 20.000 dan drinkCost menyimpan harga minuman sebesar 8.000. Setelah kedua nilai dijumlahkan menggunakan operator +, hasilnya adalah 28.000. Jadi, total biaya yang perlu dibayar untuk makanan dan minuman tersebut adalah 28.000.












































