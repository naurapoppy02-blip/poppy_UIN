### tittle : Node.js Es Modules
### group  : Node.js
### sorts  : 2
### terms  : programming
### owner  : Naura Poppy Kirana
### description : Dokumentasi mengenai Node.js ES Modules, termasuk fungsi dan cara penggunannya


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
