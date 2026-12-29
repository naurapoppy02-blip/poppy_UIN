### title : Node.js Modules
### group : Node.js
### sorts : 1
### terms : programming
### owner : Naura Poppy Kirana
### description : Dokumentasi mengenai Node.js Modules, termasuk fungsi dan cara penggunaannya.


# NODE.JS MODULES
### Definisi
Module adalah bagian dari kode program yang dipisahkan ke dalam beberapa file agar kode lebih rapi dan mudah digunakan kembali. Dengan adanya module, kita tidak perlu menulis semua kode dalam satu file saja.
### Module memiliki beberapa kegunaan, yaitu:
- Mengatur kode: Membagi kode ke dalam beberapa file supaya lebih mudah dibaca dan dikelola.
- Menggunakan kembali kode: Kode yang sudah dibuat bisa digunakan lagi di file lain tanpa harus menulis ulang.
- Memisahkan fungsi: Setiap file bisa memiliki tugas atau fungsi masing-masing.
- Menghindari bentrok nama: Mencegah nama variabel atau fungsi saling bertabrakan.
- Memudahkan perawatan kode: Jika ada bagian yang ingin diperbaiki, kita bisa langsung mengubah file yang berkaitan.
Node.js memiliki dua sistem module, yaitu CommonJS (sistem module yang sudah lama digunakan) dan ES Modules (sistem module berdasarkan standar ECMAScript).
### Core Built-in Modules (Module Bawaan Node.js)
Node.js sudah menyediakan beberapa module bawaan yang bisa langsung digunakan tanpa perlu menginstal module tambahan.
### beberapa module bawaan yang sering digunakan:
- fs : Digunakan untuk membaca, membuat, mengubah, dan menghapus file.
- http : Digunakan untuk membuat server dan menangani permintaan HTTP.
- path : Digunakan untuk mengatur dan mengolah alamat atau lokasi file.
- os : Digunakan untuk mendapatkan informasi tentang sistem operasi.
- events : Digunakan untuk menangani kejadian atau event dalam program.
- util : Menyediakan berbagai fungsi bantuan untuk mempermudah pekerjaan dalam kode.
- stream : Digunakan untuk mengolah data secara bertahap.
- crypto : Digunakan untuk keperluan keamanan, seperti enkripsi dan hashing.
- url : Digunakan untuk membaca dan mengolah alamat URL.
- querystring : Digunakan untuk mengolah data yang terdapat pada bagian query URL.
Untuk menggunakan module bawaan, kita bisa memakai fungsi require().
### Contoh: Menggunakan Module Bawaan
JavaScript

const http = require('http');

Kode tersebut digunakan untuk memanggil module http agar fitur-fiturnya bisa digunakan di dalam program.

Setelah module dipanggil, kita bisa menggunakan fitur yang tersedia, misalnya untuk membuat server.
### Contoh: Membuat HTTP Server Sederhana
JavaScript

http.createServer((req, res) => {
  res.writeHead(200, {'Content-Type': 'text/html'});
  res.end('Hello World!');
}).listen(8080);

Kode di atas digunakan untuk membuat server sederhana menggunakan module http. Ketika server dijalankan, browser bisa mengaksesnya melalui port 8080 dan akan menampilkan tulisan Hello World!.
### Creating and Exporting Modules (Membuat dan Mengekspor Module)
Di Node.js, file yang memiliki ekstensi .js bisa digunakan sebagai module. Kita juga bisa membuat module sendiri, lalu mengirimkan fungsi, class, atau objek dari satu file agar bisa digunakan di file lainnya.

Ada beberapa cara untuk mengekspor module, yaitu:
### 1. Exporting Multiple Items (Mengekspor Beberapa Item)
Jika ingin mengirimkan beberapa fungsi atau nilai dari satu file, kita bisa menggunakan objek exports.
### Contoh: utils.js
JavaScript

// Membuat beberapa fungsi
const getCurrentDate = () => new Date().toISOString();

const formatCurrency = (amount, currency = 'USD') => {
  return new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: currency
  }).format(amount);
};

// Mengekspor beberapa fungsi
exports.getCurrentDate = getCurrentDate;
exports.formatCurrency = formatCurrency;

// Cara lain menggunakan module.exports
// module.exports = { getCurrentDate, formatCurrency };

Pada contoh di atas, terdapat dua fungsi, yaitu getCurrentDate dan formatCurrency.
- getCurrentDate digunakan untuk mendapatkan tanggal dan waktu saat ini.
- formatCurrency digunakan untuk mengubah angka menjadi format mata uang.
Kedua fungsi tersebut kemudian diekspor menggunakan exports agar bisa dipanggil dan digunakan di file JavaScript lainnya.
### 2. Exporting a Single Item (Mengekspor Satu Item)
Jika hanya ingin mengekspor satu fungsi, class, atau objek, kita bisa menggunakan module.exports.
### Contoh: logger.js
JavaScript

class Logger {
  constructor(name) {
    this.name = name;
  }

  log(message) {
    console.log(`[${this.name}] ${message}`);
  }

  error(error) {
    console.error(`[${this.name}] ERROR:`, error.message);
  }
}

// Mengekspor satu class
module.exports = Logger;

Kode di atas membuat sebuah class bernama Logger yang memiliki dua method, yaitu log() dan error().
- log() digunakan untuk menampilkan pesan biasa.
- error() digunakan untuk menampilkan pesan kesalahan.
Setelah class selesai dibuat, module.exports = Logger digunakan agar class tersebut bisa dipanggil dari file lain.
### 3. Using Your Modules (Menggunakan Module yang Sudah Dibuat)
Setelah module dibuat dan diekspor, kita bisa menggunakannya di file lain dengan bantuan fungsi require().

Untuk memanggil module buatan sendiri, gunakan lokasi file dengan awalan ./ atau ../.
### Contoh: app.js
JavaScript

const http = require('http');
const path = require('path');

// Memanggil module yang sudah dibuat
const { getCurrentDate, formatCurrency } = require('./utils');
const Logger = require('./logger');

// Membuat objek Logger
const logger = new Logger('App');

// Membuat server
const server = http.createServer((req, res) => {
  try {
    logger.log(`Request received for ${req.url}`);

    res.writeHead(200, { 'Content-Type': 'text/html' });
    res.write(`<h1>Welcome to our app!</h1>`);
    res.write(`<p>Current date: ${getCurrentDate()}</p>`);
    res.write(`<p>Formatted amount: ${formatCurrency(99.99)}</p>`);
    res.end();
  } catch (error) {
    logger.error(error);
    res.writeHead(500, { 'Content-Type': 'text/plain' });
    res.end('Internal Server Error');
  }
});

// Menjalankan server
const PORT = process.env.PORT || 3000;
server.listen(PORT, () => {
  logger.log(`Server running at http://localhost:${PORT}`);
});

Pada contoh ini, file app.js menggunakan module bawaan dan module yang sudah dibuat sebelumnya.
- http digunakan untuk membuat server.
- path digunakan untuk mengolah lokasi file.
- utils digunakan untuk mengambil fungsi tanggal dan format mata uang.
- logger digunakan untuk menampilkan pesan dan informasi kesalahan.
Setelah semua module dipanggil, program membuat server yang menampilkan halaman sederhana berisi tanggal saat ini dan format mata uang. Server kemudian dijalankan menggunakan port 3000, kecuali jika ada port lain yang sudah ditentukan melalui process.env.PORT.
### Module Loading and Caching (Proses Pemanggilan dan Penyimpanan Module)
Node.js memiliki fitur caching, yaitu menyimpan module yang sudah pernah dipanggil. Jadi, ketika module yang sama dipanggil kembali menggunakan require(), Node.js akan menggunakan module yang sudah tersimpan sebelumnya.

Hal ini membuat proses pemanggilan module berikutnya menjadi lebih cepat karena tidak perlu memuat ulang module dari awal.
### Module Resolution (Cara Node.js Menemukan Module)
Ketika kita menggunakan require() untuk memanggil module, Node.js akan mencari module tersebut berdasarkan urutan berikut:
1. Core Node.js Modules: Node.js akan mencari module bawaan terlebih dahulu, seperti fs dan http.
2. Node Modules: Jika bukan module bawaan, Node.js akan mencari module yang terpasang di folder node_modules.
3. Local Files: Jika memanggil file lokal menggunakan awalan ./ atau ../, Node.js akan mencari file sesuai lokasi yang ditentukan.
4.  ### contoh Menjalankan Program
node demo_module.js

Setelah program berhasil dijalankan, buka browser dan kunjungi alamat berikut:

http://localhost:8080

Jika server berjalan dengan benar, hasil program akan ditampilkan di browser.

### Module Organization (Mengatur Module)
- Buat setiap module dengan tugas yang jelas agar tidak terlalu banyak fungsi dalam satu file.
- Gunakan nama file dan folder yang mudah dipahami.
- Kelompokkan file yang memiliki fungsi atau kegunaan yang berhubungan.
- Gunakan index.js sebagai file utama untuk menghubungkan beberapa module dalam satu folder.

### Export Patterns (Cara Mengekspor Module)
- Gunakan named exports jika ingin mengekspor beberapa fungsi atau nilai dari satu file.
- Gunakan module.exports jika ingin mengekspor satu class atau satu item.
- Berikan penjelasan pada fungsi atau module agar orang lain lebih mudah memahami kegunaannya.
- Perhatikan proses awal saat module dijalankan agar tidak terjadi kesalahan.
### 5 Contoh Node.js Modules
1. Menggunakan Module fs (File System)
Module fs digunakan untuk membuat, membaca, dan mengelola file. Contohnya, kita bisa membuat file baru yang berisi tulisan tertentu.

JavaScript

const fs = require('fs');

fs.writeFileSync('catatan.txt', 'Halo, selamat belajar Node.js!');
console.log('File berhasil dibuat');

Output : 
File berhasil dibuat

module fs digunakan untuk membuat file bernama catatan.txt. Tulisan di dalam file tersebut adalah "Halo, selamat belajar Node.js!". Setelah file berhasil dibuat, program akan menampilkan pesan bahwa file sudah berhasil dibuat.
### 2. Menggunakan Module os (Operating System)
Module os digunakan untuk mendapatkan informasi tentang sistem operasi yang sedang digunakan.

JavaScript

const os = require('os');

console.log('Platform:', os.platform());
console.log('Arsitektur:', os.arch());

Output (bisa berbeda tergantung pada perangkat)
Platform: win32
Arsitektur: x64

module os digunakan untuk mengetahui sistem operasi dan jenis arsitektur komputer. os.platform() menampilkan platform yang digunakan, sedangkan os.arch() menampilkan arsitektur perangkat.
### 3. Menggunakan Module path
Module path digunakan untuk mengatur dan mendapatkan informasi dari lokasi file atau folder.

JavaScript

const path = require('path');

const fileName = 'belajar.js';

console.log('Nama file:', path.basename(fileName));
console.log('Ekstensi:', path.extname(fileName));

Output :
Nama file: belajar.js
Ekstensi: .js

module path digunakan untuk mengambil nama file dan jenis ekstensinya. path.basename() digunakan untuk mendapatkan nama file, sedangkan path.extname() digunakan untuk mengetahui ekstensi file tersebut.
### 4. Membuat Module Sendiri Menggunakan module.exports
Selain menggunakan module bawaan, kita juga bisa membuat module sendiri agar fungsinya bisa digunakan di file lain.

### File: matematika.js
JavaScript

function tambah(a, b) {
    return a + b;
}

module.exports = tambah;

### File app.js
const tambah = require('./matematika');

console.log('Hasil penjumlahan:', tambah(10, 5));

Output :
Hasil penjumlahan: 15

Pada contoh ini, kita membuat fungsi tambah() di file matematika.js untuk menjumlahkan dua angka. Fungsi tersebut kemudian diekspor menggunakan module.exports. Setelah itu, file app.js memanggil fungsi tersebut menggunakan require() sehingga bisa digunakan tanpa harus menulis ulang kodenya.
### 5. Menggunakan Module http (Membuat Server)
Module http digunakan untuk membuat server yang bisa menerima permintaan dari browser dan memberikan respons kepada pengguna.

JavaScript

const http = require('http');

const server = http.createServer((req, res) => {
    res.writeHead(200, {'Content-Type': 'text/plain'});
    res.end('Selamat datang di website saya!');
});

server.listen(3000, () => {
    console.log('Server berjalan di port 3000');
});
### Output di terminal :
Server berjalan di port 3000
### Output di browser:
Selamat datang di website saya!

module http digunakan untuk membuat server sederhana. Ketika server dijalankan, pengguna bisa membuka alamat http://localhost:3000 melalui browser. Server kemudian menampilkan tulisan "Selamat datang di website saya!".

module di Node.js memiliki fungsi yang berbeda-beda. Ada module bawaan seperti fs, os, path, dan http, serta module buatan sendiri yang bisa digunakan kembali di file lain. Dengan module, kita bisa membuat kode program menjadi lebih rapi dan tidak perlu menulis fungsi yang sama berulang kali.






