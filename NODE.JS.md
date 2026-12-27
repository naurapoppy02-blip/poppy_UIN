### title : Node Modules, Node ES Modules, and Node NPM
### sorts : 1
### terms : Node.js, Node Modules, ES Modules, NPM
### owner : Naura Poppy Kirana
### description : Dokumentasi mengenai Node.js Modules, ES Modules, dan NPM (Node Package Manager), termasuk fungsi dan cara penggunaannya.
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

# NODE.JS ES MODULES
### Definisi
ES Modules atau ESM adalah sistem module pada JavaScript yang digunakan untuk membagi kode ke dalam beberapa file agar bisa digunakan kembali di file lainnya.

ES Modules mulai diperkenalkan pada ES6 (ES2015) dan sekarang sudah didukung oleh Node.js.

Sebelum ES Modules digunakan, Node.js lebih dulu menggunakan CommonJS sebagai sistem module dengan require() dan exports.

Sekarang, developer bisa memilih menggunakan CommonJS atau ES Modules sesuai kebutuhan proyek yang sedang dibuat.

ES Modules memiliki cara penulisan yang lebih terstruktur dan memudahkan JavaScript mengenali bagian kode yang digunakan. Salah satu kelebihannya adalah tree-shaking, yaitu proses menghapus kode yang tidak digunakan agar ukuran hasil program menjadi lebih kecil.
### CommonJS vs ES Modules
CommonJS dan ES Modules sama-sama digunakan untuk mengatur dan menggunakan kode dari file lain. Namun, keduanya memiliki beberapa perbedaan.
- File Extension: CommonJS biasanya menggunakan .js, sedangkan ES Modules menggunakan .mjs atau .js dengan pengaturan yang sesuai.
- Import Syntax: CommonJS menggunakan require(), sedangkan ES Modules menggunakan import.
- Export Syntax: CommonJS menggunakan module.exports atau exports, sedangkan ES Modules menggunakan export atau export default.
- Import Timing: CommonJS memanggil module saat program dijalankan, sedangkan ES Modules mengenali proses import sebelum kode dijalankan.
- Top-level Await: CommonJS tidak mendukung top-level await secara langsung, sedangkan ES Modules mendukungnya.
- File URL in Imports: ES Modules mengharuskan penulisan ekstensi file saat mengimpor file lokal, sedangkan CommonJS biasanya tidak mengharuskannya.

### Contoh: CommonJS Module
### File: math.js
JavaScript

function add(a, b) {
  return a + b;
}

function subtract(a, b) {
  return a - b;
}

module.exports = {
  add,
  subtract
};

### File: app.js
JavaScript

const math = require('./math');

console.log(math.add(5, 3));

Output :
8

Pada contoh ini, file math.js memiliki dua fungsi, yaitu add() untuk penjumlahan dan subtract() untuk pengurangan. Kedua fungsi tersebut diekspor menggunakan module.exports. Setelah itu, file app.js memanggil module tersebut menggunakan require() dan menjalankan fungsi add() untuk menjumlahkan angka 5 dan 3.
### Contoh: ES Module
### File: math.mjs







JavaScript

export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}
### File: app.mjs
JavaScript

import { add, subtract } from './math.mjs';

console.log(add(5, 3));

Output :
8

Fungsi add() dan subtract() dibuat di file math.mjs, kemudian diekspor menggunakan export. Di file app.mjs, kedua fungsi tersebut dipanggil menggunakan import. Dengan cara ini, kita bisa menggunakan fungsi dari file lain tanpa harus menulis ulang kodenya.
### Enabling ES Modules (Mengaktifkan ES Modules)
Ada beberapa cara untuk mengaktifkan ES Modules di Node.js, yaitu:
1. Using the .mjs File Extension (Menggunakan Ekstensi .mjs)
Cara paling sederhana untuk menggunakan ES Modules adalah dengan memberikan ekstensi .mjs pada file JavaScript.

Node.js akan langsung mengenali file dengan ekstensi .mjs sebagai ES Modules tanpa perlu pengaturan tambahan.

2. Setting "type": "module" in package.json
Cara lainnya adalah dengan menambahkan pengaturan "type": "module" ke dalam file package.json.
### Contohnya :
JSON

{
  "name": "my-package",
  "version": "1.0.0",
  "type": "module"
}

Dengan pengaturan tersebut, file JavaScript yang menggunakan ekstensi .js di dalam package tersebut akan dianggap sebagai ES Modules.

3. Using the --input-type=module Flag
Kita juga bisa mengaktifkan ES Modules melalui terminal menggunakan perintah --input-type=module.
### Contohnya:
BASH

node --input-type=module script.js

Perintah ini digunakan untuk menjalankan kode JavaScript dengan sistem ES Modules melalui input standar atau kode yang diberikan secara langsung melalui terminal.

### Import and Export Syntax (Cara Mengimpor dan Mengekspor Module)
ES Modules menyediakan beberapa cara untuk mengirimkan dan mengambil kode dari file lain. Kita bisa memilih cara yang sesuai dengan kebutuhan program.
### Export Syntax (Cara Mengekspor)
### 1. Named Exports
Named Exports digunakan jika kita ingin mengekspor beberapa fungsi, variabel, atau nilai dari satu file. Setiap bagian yang diekspor memiliki nama masing-masing.
### Contoh:
JavaScript

// Mengekspor beberapa fungsi
export function sayHello() {
  console.log('Hello');
}

export function sayGoodbye() {
  console.log('Goodbye');
}

JavaScript

function add(a, b) {
  return a + b;
}

function subtract(a, b) {
  return a - b;
}

export { add, subtract };

erdapat fungsi sayHello() dan sayGoodbye() yang langsung diekspor menggunakan export. Sementara itu, fungsi add() dan subtract() dibuat terlebih dahulu, lalu diekspor bersama-sama di bagian akhir menggunakan export { }.
### 2. Default Export
Default Export digunakan untuk mengekspor satu fungsi, class, atau objek utama dari sebuah file. Setiap file hanya bisa memiliki satu default export.
### Contoh:
JavaScript

// Mengekspor satu fungsi utama
export default function() {
  console.log('I am the default export');
}

bisa menggunakan nama fungsi terlebih dahulu

JavaScript

function mainFunction() {
  return 'Main functionality';
}

export default mainFunction;

fungsi mainFunction() diekspor menggunakan export default. Artinya, fungsi tersebut bisa dipanggil dari file lain sebagai export utama tanpa harus menggunakan nama yang sama persis saat mengimpornya.
### 3. Mixed Exports
Mixed Exports adalah cara mengekspor named export dan default export secara bersamaan dalam satu file.
### Contoh:
JavaScript

// Named export
export const VERSION = '1.0.0';

function main() {
  console.log('Main function');
}

// Default export
export { main as default };

variabel VERSION diekspor sebagai named export, sedangkan fungsi main() dijadikan default export. Dengan begitu, satu file bisa menyediakan beberapa bagian kode yang dapat digunakan sesuai kebutuhan.

### Import Syntax (Cara Mengimpor)
### 1. Importing Named Exports
Digunakan untuk mengambil fungsi atau variabel tertentu yang sudah diekspor menggunakan Named Exports.
### Contoh:
JavaScript

import { sayHello, sayGoodbye } from './greetings.mjs';

sayHello();

Bisa mengganti nama fungsi saat mengimpornya menggunakan as.

JavaScript

import { add as sum, subtract as minus } from './math.mjs';

console.log(sum(5, 3));

Output : 
8

Selain itu, kita bisa mengimpor semua named exports sekaligus menggunakan tanda *.

JavaScript

import * as math from './math.mjs';

console.log(math.add(7, 4));

Output :
11

Named Exports memungkinkan kita mengambil fungsi tertentu dari file lain. Jika ingin mengganti nama fungsi, kita bisa menggunakan as. Sedangkan import * as math digunakan untuk mengambil semua named exports dan mengelompokkannya ke dalam objek bernama math.
### 2. Importing Default Exports
Digunakan untuk mengambil fungsi atau nilai yang diekspor menggunakan export default.
### Contoh:
JavaScript

import mainFunction from './main.mjs';

mainFunction();

Kita juga bisa menggunakan nama lain saat mengimpornya.

JavaScript

import anyNameYouWant from './main.mjs';

anyNameYouWant();

Pada contoh ini, fungsi utama dari file main.mjs dipanggil menggunakan import. Nama yang digunakan saat mengimpor tidak harus sama dengan nama fungsi aslinya karena yang diambil adalah default export dari file tersebut.
### Importing Both Default and Named Exports
Kita juga bisa mengimpor default export dan named export secara bersamaan dari satu file.
### Contoh:
JavaScript

import main, { VERSION } from './main.mjs';

console.log(VERSION);
main();

Output :

1.0.0
Main function

main digunakan untuk mengambil default export, sedangkan VERSION digunakan untuk mengambil named export. Keduanya bisa dipanggil dalam satu pernyataan import.
### Dynamic Imports (Import Dinamis)
Dynamic Imports adalah cara untuk memanggil module hanya ketika dibutuhkan. Jadi, module tidak harus dipanggil langsung di bagian atas file, tetapi bisa dimuat saat program sedang berjalan.

Cara ini berguna jika kita ingin memuat module berdasarkan kondisi tertentu atau ketika fitur tersebut benar-benar diperlukan.
### Contoh: Dynamic Imports
JavaScript 

// app.mjs
async function loadModule(moduleName) {
  try {
    // Memanggil module secara dinamis
    const module = await import(`./${moduleName}.mjs`);
    return module;
  } catch (error) {
    console.error(`Failed to load ${moduleName}:`, error);
  }
}

// Memilih module berdasarkan kondisi
const moduleName = process.env.NODE_ENV === 'production' ? 'prod' : 'dev';

loadModule(moduleName).then(module => {
  module.default();
});

fungsi loadModule() digunakan untuk memanggil module sesuai nama yang diberikan. Program akan memilih module prod jika berjalan dalam mode production, sedangkan jika tidak, program akan memilih module dev.

Fungsi import() digunakan untuk memanggil module secara dinamis. Karena proses tersebut berjalan secara asynchronous, kita menggunakan await untuk menunggu sampai module berhasil dimuat.

Kita juga bisa menggunakan cara yang lebih sederhana dengan await

JavaScript

(async () => {
  const mathModule = await import('./math.mjs');

  console.log(mathModule.add(10, 5));
})();

Output : 
15
### Use Case (Kegunaan):
- Memuat kode hanya saat dibutuhkan.
- Membagi kode menjadi beberapa bagian agar lebih mudah dikelola.
- Memanggil module berdasarkan kondisi tertentu.
- Membantu mengurangi kode yang harus dimuat sejak awal.

### Top-level Await
Top-level Await adalah fitur ES Modules yang memungkinkan kita menggunakan await langsung di bagian utama file tanpa harus memasukkannya ke dalam fungsi async.

Berbeda dengan CommonJS, ES Modules sudah mendukung penggunaan await secara langsung pada tingkat module.
### Contoh: Top-level Await
### File: data-loader.mjs
JavaScript

console.log('Loading data...');

// Mengambil data dari API
const response = await fetch('https://jsonplaceholder.typicode.com/todos/1');

const data = await response.json();

console.log('Data loaded!');

export { data };

program mengambil data dari sebuah API menggunakan fetch(). Kata await digunakan untuk menunggu proses pengambilan data sampai selesai sebelum melanjutkan ke baris kode berikutnya.

Setelah data berhasil diterima, hasilnya diubah menjadi format JSON dan disimpan ke dalam variabel data. Kemudian, data tersebut diekspor agar bisa digunakan oleh file lain.

Ketika file lain mengimpor module ini, proses import akan menunggu sampai operasi await di dalam module selesai.

Top-level Await biasanya digunakan untuk:
- Mengambil pengaturan program dari file atau sumber lainnya.
- Menghubungkan program ke database sebelum menjalankan fungsi tertentu.
- Memanggil module berdasarkan kondisi tertentu.
- Menyiapkan data yang dibutuhkan sebelum module digunakan.

### Best Practices (Cara Terbaik Menggunakan ES Modules)
Saat menggunakan ES Modules di Node.js, ada beberapa hal yang perlu diperhatikan agar kode lebih rapi dan mudah digunakan.
### 1. Be Clear About File Extensions (Gunakan Ekstensi File dengan Jelas)
Saat mengimpor file lokal, sebaiknya selalu tuliskan ekstensi file secara lengkap.
### Contoh yang benar :
JavaScript

import { someFunction } from './utils.mjs';
### contoh yang kurang tepat
JavaScript

import { someFunction } from './utils';

Pada ES Modules di Node.js, penulisan ekstensi file lokal perlu dicantumkan agar Node.js bisa menemukan file yang ingin dipanggil dengan benar.
### 2. Use Directory Indexes Properly (Gunakan File Index dengan Benar)
Jika memiliki beberapa module dalam satu folder, kita bisa membuat file index.mjs untuk menggabungkan dan mengekspor module tersebut.
### Contoh:
### File: utils/index.mjs
JavaScript

export * from './string-utils.mjs';
export * from './number-utils.mjs';
### File: app.mjs
JavaScript

import { formatString, add } from './utils/index.mjs';

file index.mjs digunakan untuk menggabungkan export dari dua file berbeda, yaitu string-utils.mjs dan number-utils.mjs. Dengan begitu, kita cukup mengimpor fungsi yang dibutuhkan melalui satu file index.mjs.
### 3. Choose the Right Export Style (Pilih Cara Export yang Sesuai)
Gunakan Named Exports jika ingin mengekspor beberapa fungsi atau nilai. Sedangkan Default Exports lebih cocok digunakan jika hanya ada satu fungsi atau class utama yang ingin dibagikan.
### Contoh Named Exports
JavaScript

export function validate() {
  // Memeriksa data
}

export function format() {
  // Mengatur format data
}
### Contoh Default Exports:
JavaScript

export default class UserService {
  // Mengelola data pengguna
}

Kedua cara tersebut memiliki kegunaan yang berbeda. Named Exports cocok untuk file yang berisi banyak fungsi, sedangkan Default Exports cocok untuk file yang memiliki satu fungsi atau class utama.
### 4. Handle the Transition from CommonJS (Menggabungkan CommonJS dan ES Modules)
Jika sebuah proyek menggunakan CommonJS dan ES Modules secara bersamaan, kita perlu memahami cara keduanya saling terhubung.

Hal  yang perlu diperhatikan:
- ES Modules bisa mengimpor module CommonJS menggunakan default import.
- CommonJS bisa memanggil ES Modules menggunakan import() secara dinamis.
- Gunakan fitur bantuan dari package module jika diperlukan untuk menghubungkan kedua sistem tersebut.
### Contoh: Mengimpor CommonJS ke ES Modules
JavaScript

import fs from 'fs';
### Contoh: Mengimpor ES Modules ke CommonJS
JavaScript

(async () => {
  const { default: myEsmModule } = await import('./my-esm-module.mjs');
})();

Contoh pertama menunjukkan bahwa module bawaan CommonJS seperti fs bisa dipanggil menggunakan import di ES Modules. Sedangkan contoh kedua menunjukkan cara memanggil ES Modules dari file CommonJS menggunakan import().
### 5. Dual Package Hazard
Dual Package Hazard adalah masalah yang bisa muncul ketika sebuah package menyediakan versi CommonJS dan ES Modules sekaligus. Dalam kondisi tertentu, kedua versi tersebut bisa dimuat sebagai module yang berbeda sehingga menyebabkan data atau objek yang seharusnya sama menjadi terpisah.

Untuk mengatur hal tersebut, kita bisa menggunakan bagian "exports" di dalam package.json.
### Contoh:
JSON

{
  "name": "my-package",
  "exports": {
    ".": {
      "import": "./index.mjs",
      "require": "./index.cjs"
    }
  }
}

package menyediakan dua file utama. Jika pengguna memanggil package menggunakan import, Node.js akan menggunakan index.mjs. Sedangkan jika menggunakan require(), Node.js akan menggunakan index.cjs.

Dengan cara ini, package bisa mendukung pengguna CommonJS maupun ES Modules.

Node.js Support: ES Modules sudah didukung di Node.js sejak versi 12 dan memiliki dukungan yang lebih baik pada versi 14 ke atas. Untuk versi yang lebih lama, terkadang diperlukan alat tambahan seperti Babel.

### 5 contoh ES Modules
### 1. Membuat Module Penjumlahan
Contoh ini digunakan untuk membuat fungsi penjumlahan di satu file, kemudian menggunakannya di file lain.
### File: math.mjs
JavaScript

export function add(a, b) {
  return a + b;
}
### File: app.mjs
JavaScript

import { add } from './math.mjs';

console.log(add(10, 5));

Output : 
15

Pada file math.mjs, terdapat fungsi add() yang digunakan untuk menjumlahkan dua angka. Fungsi tersebut diekspor menggunakan export, kemudian dipanggil di file app.mjs menggunakan import. Jadi, kita bisa menggunakan fungsi penjumlahan tanpa perlu menulis ulang kodenya.

### 2. Membuat Module Sapaan
Contoh ini digunakan untuk membuat fungsi yang menampilkan sapaan kepada seseorang.
### File: greeting.mjs
export function sayHello(name) {
  return `Halo, ${name}! Selamat belajar Node.js.`;
}
### File: app.mjs
JavaScript

import { sayHello } from './greeting.mjs';

console.log(sayHello('Naura'));

Output :
Halo, Naura! Selamat belajar Node.js.

Pada file greeting.mjs, fungsi sayHello() digunakan untuk membuat sapaan berdasarkan nama yang diberikan. Fungsi tersebut kemudian diimpor ke file app.mjs. Saat dipanggil dengan nama Naura, program akan menampilkan sapaan sesuai nama tersebut.

### 3. Menggunakan Default Export
Contoh ini menunjukkan cara mengekspor satu fungsi utama menggunakan export default.
### File: biodata.mjs
JavaScript

export default function showBiodata() {
  console.log('Nama: Naura');
  console.log('Kelas: XII RPL');
}
### File: app.mjs
JavaScript

import showBiodata from './biodata.mjs';

showBiodata();

Output :
Nama: Naura
Kelas: XII RPL

Pada file biodata.mjs, fungsi showBiodata() digunakan untuk menampilkan informasi biodata. Fungsi tersebut diekspor menggunakan export default, lalu dipanggil melalui file app.mjs. Karena menggunakan default export, kita bisa memberikan nama sendiri saat mengimpor fungsi tersebut.

### 4. Mengimpor Beberapa Fungsi Sekaligus
Contoh ini digunakan untuk mengambil beberapa fungsi dari satu file dan menjalankannya sesuai kebutuhan.
### File: calculator.mjs
JavaScript

export function multiply(a, b) {
  return a * b;
}

export function divide(a, b) {
  return a / b;
}
### File: app.mjs
JavaScript

import { multiply, divide } from './calculator.mjs';

console.log('Perkalian:', multiply(5, 4));
console.log('Pembagian:', divide(20, 5));

Output :
Perkalian: 20
Pembagian: 4

Pada file calculator.mjs, terdapat dua fungsi, yaitu multiply() untuk perkalian dan divide() untuk pembagian. Kedua fungsi tersebut diekspor menggunakan Named Exports. Kemudian, file app.mjs mengimpor keduanya sekaligus dan menjalankan masing-masing fungsi untuk mendapatkan hasil perhitungan.

### 5. Menggunakan Dynamic Import
Contoh ini menunjukkan cara memanggil module ketika dibutuhkan menggunakan import().
### File: message.mjs
JavaScript

export default function showMessage() {
  console.log('Module berhasil dipanggil!');
}
### File: app.mjs
JavaScript

async function runApp() {
  const message = await import('./message.mjs');

  message.default();
}

runApp();

Output :
Module berhasil dipanggil!

Pada file message.mjs, terdapat fungsi showMessage() yang diekspor menggunakan export default. Kemudian, file app.mjs memanggil module tersebut menggunakan import() di dalam fungsi async. Kata await digunakan untuk menunggu sampai module selesai dimuat sebelum fungsi di dalamnya dijalankan.

# NODE.JS NPM
### Definisi
NPM (Node Package Manager) adalah pengelola paket yang digunakan untuk Node.js. NPM berfungsi untuk mengunduh, menginstal, mengelola, dan menggunakan berbagai paket atau modul dalam proyek Node.js.

Website www.npmjs.com menyediakan ribuan paket gratis yang bisa diunduh dan digunakan oleh para developer.

NPM akan otomatis terinstal di komputer saat kita menginstal Node.js. Jadi, jika Node.js sudah terinstal, NPM juga sudah siap digunakan.
# Apa Itu Package?
Package atau paket dalam Node.js adalah kumpulan file yang dibutuhkan untuk menjalankan sebuah modul.

Modul sendiri merupakan kumpulan kode JavaScript yang bisa digunakan kembali dalam sebuah proyek. Dengan adanya modul, kita tidak perlu menulis kode dari awal karena bisa menggunakan kode yang sudah dibuat oleh developer lain.
# Mengunduh Package
Mengunduh package menggunakan NPM sangat mudah.

Kita hanya perlu membuka Command Prompt (CMD) atau terminal, kemudian mengetikkan perintah NPM untuk mengunduh package yang diinginkan.

Contohnya, kita ingin mengunduh package bernama upper-case.

### Perintah untuk mengunduh package:
Bash 

npm install upper-case

Setelah perintah dijalankan, package upper-case akan otomatis diunduh dan diinstal.

NPM juga akan membuat folder bernama node_modules untuk menyimpan package yang sudah diinstal.

Semua package yang diinstal berikutnya akan disimpan di dalam folder tersebut.

Contoh struktur folder proyek:

C:\Users\My Name\
    └── node_modules\
        └── upper-case
# Menggunakan Package
Setelah package berhasil diinstal, kita bisa langsung menggunakannya di dalam program Node.js.

Caranya adalah dengan memanggil package menggunakan require(), sama seperti ketika kita menggunakan modul lainnya.

Contoh:

JavaScript

let uc = require('upper-case');

Kode tersebut digunakan untuk memanggil package upper-case agar bisa digunakan dalam program.

Berikut contoh program Node.js yang mengubah tulisan "Hello World!" menjadi huruf kapital menggunakan package upper-case.
### Contoh program:
JavaScript

let http = require('http');
let uc = require('upper-case');

http.createServer(function (req, res) {
  res.writeHead(200, {'Content-Type': 'text/html'});
  res.write(uc.upperCase("Hello World!"));
  res.end();
}).listen(8080);

- require('http') digunakan untuk memanggil modul HTTP bawaan Node.js.
- require('upper-case') digunakan untuk memanggil package upper-case.
- http.createServer() digunakan untuk membuat server.
- res.writeHead() digunakan untuk mengatur status dan tipe konten yang dikirim ke browser.
- uc.upperCase("Hello World!") digunakan untuk mengubah tulisan menjadi huruf kapital.
- res.end() digunakan untuk mengakhiri respons dari server.
- listen(8080) digunakan untuk menjalankan server pada port 8080.

Simpan kode tersebut dengan nama file demo_uppercase.js, kemudian jalankan melalui terminal:

Bash

node demo_uppercase.js

Setelah server berjalan, buka browser dan kunjungi:

http://localhost:8080

Hasil yang ditampilkan:

HELLO WORLD!
### Global Packages
Global Packages adalah package yang diinstal secara global sehingga bisa digunakan dari direktori mana saja di komputer.

Biasanya, package global digunakan untuk menjalankan berbagai perintah melalui Command Prompt atau terminal (CLI).
### Cara menginstal package secara global:
Bash

npm install -g package-name

### Contoh: Menginstal package http-server
Bash

npm install -g http-server

Setelah berhasil diinstal, kita bisa menjalankan package tersebut dari direktori mana saja dengan perintah:

Bash

http-server

Pada beberapa sistem operasi, instalasi package secara global membutuhkan izin administrator atau root.

Pada sistem Unix/Linux/macOS, kita bisa menggunakan sudo sebelum perintah instalasi jika diperlukan.
### Updating Packages (Memperbarui Package)
Updating Packages adalah proses memperbarui package yang sudah terinstal ke versi yang lebih baru.

Pembaruan dilakukan agar package yang digunakan tetap menggunakan versi terbaru dan mendapatkan perbaikan atau fitur tambahan.
### 1. Memperbarui package tertentu
Bash

npm update package-name

Perintah ini digunakan untuk memperbarui satu package sesuai nama yang ditentukan.
### 2. Memperbarui semua package dalam proyek
Bash

npm update

Perintah ini digunakan untuk memperbarui semua package yang ada di dalam proyek sesuai aturan versi pada package.json.
### 3. Memeriksa package yang sudah usang
Bash

npm outdated

Perintah ini digunakan untuk melihat package yang memiliki versi lebih baru dan belum diperbarui.

Untuk memperbarui NPM ke versi terbaru, gunakan perintah:

Bash

npm install -g npm@latest
### Uninstalling a Package (Menghapus Package)
Uninstalling a Package adalah proses menghapus package yang sudah tidak dibutuhkan lagi dari proyek Node.js.

NPM menyediakan perintah uninstall untuk menghapus package dengan mudah.
### 1. Menghapus package dari proyek
Bash

npm uninstall package-name

Perintah ini digunakan untuk menghapus package tertentu dari proyek.
### 2. Menghapus package global
Bash

npm uninstall -g package-name

Perintah ini digunakan untuk menghapus package yang sebelumnya diinstal secara global.
### 3. Menghapus package beserta dependensinya dari daftar package proyek
Bash

npm uninstall --save package-name

Perintah ini digunakan untuk menghapus package sekaligus memperbarui file package.json agar package tersebut tidak lagi tercatat sebagai dependency.

Pada NPM versi lama, kita mungkin perlu menggunakan --save-dev untuk menghapus package yang terdaftar sebagai development dependency.

### 5 Contoh Program Node.js NPM
### 1. Menggunakan Package Upper-Case
Contoh ini menggunakan package upper-case untuk mengubah tulisan menjadi huruf kapital.
### Kode program:
JavaScript

const uc = require('upper-case');

let nama = "belajar node.js";

console.log(uc.upperCase(nama));

Output :
BELAJAR NODE.JS

- equire('upper-case') digunakan untuk memanggil package upper-case.
- let nama digunakan untuk menyimpan teks yang akan diubah.
- uc.upperCase(nama) digunakan untuk mengubah semua huruf menjadi kapital.
- console.log() digunakan untuk menampilkan hasil ke terminal.
### 2. Menggunakan Package Lower-Case
Contoh ini menggunakan package lower-case untuk mengubah semua huruf menjadi huruf kecil.
### Kode program:
JavaScript

const lowerCase = require('lower-case');

let kalimat = "BELAJAR JAVASCRIPT";

console.log(lowerCase.lowerCase(kalimat));

Output :
belajar javascript

- require('lower-case') digunakan untuk memanggil package lower-case.
- let kalimat digunakan untuk menyimpan teks.
- lowerCase.lowerCase(kalimat) digunakan untuk mengubah semua huruf menjadi huruf kecil.
- console.log() digunakan untuk menampilkan hasilnya.
### 3. Menggunakan Package Chalk
Contoh ini menggunakan package chalk untuk memberikan warna pada tulisan yang ditampilkan di terminal.
### Instal package:
Bash

npm install chalk
### Kode program (ES Module):
JavaScript

import chalk from 'chalk';

console.log(chalk.green('Program berhasil dijalankan!'));
console.log(chalk.red('Terjadi kesalahan!'));
console.log(chalk.blue('Selamat belajar Node.js!'));

Output :
Tulisan akan ditampilkan dengan warna berbeda di terminal:
- Hijau untuk pesan berhasil.
- Merah untuk pesan kesalahan.
- Biru untuk pesan informasi.

- import chalk from 'chalk' digunakan untuk memanggil package Chalk.
- chalk.green() digunakan untuk memberikan warna hijau pada tulisan.
- chalk.red() digunakan untuk memberikan warna merah.
- chalk.blue() digunakan untuk memberikan warna biru.
- console.log() digunakan untuk menampilkan tulisan di terminal.
### 4. Menggunakan Package Nodemon
Contoh ini menggunakan package nodemon untuk menjalankan ulang program Node.js secara otomatis ketika terdapat perubahan pada file.
### Instal package:
Bash

npm install -g nodemon
### Kode program:
JavaScript

console.log("Belajar Node.js menggunakan NPM");

console.log("Ini adalah contoh penggunaan Nodemon");
### Perintah menjalankan program:
Bash

nodemon app.js

Output :
Belajar Node.js menggunakan NPM
Ini adalah contoh penggunaan Nodemon

- console.log() digunakan untuk menampilkan tulisan ke terminal.
- npm install -g nodemon digunakan untuk menginstal Nodemon secara global.
- nodemon app.js digunakan untuk menjalankan file app.js menggunakan Nodemon.
- Jika file mengalami perubahan dan disimpan, Nodemon akan menjalankan ulang program secara otomatis.
### 5. Menggunakan Package Validator
Contoh ini menggunakan package validator untuk memeriksa apakah sebuah alamat email memiliki format yang valid.
### Instal package:
Bash

npm install validator
### Kode program (CommonJS):
JavaScript

const validator = require('validator');

let email = "belajar@gmail.com";

if (validator.isEmail(email)) {
    console.log("Email valid");
} else {
    console.log("Email tidak valid");
}

Output :
Email valid

- require('validator') digunakan untuk memanggil package Validator.
- let email digunakan untuk menyimpan alamat email.
- validator.isEmail(email) digunakan untuk memeriksa apakah format email valid.
- if digunakan untuk menjalankan perintah jika kondisi bernilai benar.
- else digunakan jika kondisi tidak terpenuhi.
- console.log() digunakan untuk menampilkan hasil pemeriksaan.
Sebelum menjalankan contoh, Pastikan package yang digunakan sudah diinstal terlebih dahulu menggunakan npm install nama-package. Contoh Chalk di atas menggunakan ES Module (import), sedangkan contoh lainnya menggunakan CommonJS (require). Jangan mencampurkan keduanya tanpa konfigurasi yang sesuai.









