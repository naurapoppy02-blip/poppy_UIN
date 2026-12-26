# CSS BACKGROUNDS
### Definisi
CSS Backgrounds adalah properti CSS yang digunakan untuk memberikan efek atau tampilan latar belakang pada elemen HTML.

Dengan CSS Backgrounds, kita bisa mengatur warna latar belakang, menambahkan gambar sebagai background, mengatur posisi gambar, mengatur pengulangan gambar, dan mengatur tingkat transparansi.
### CSS background-color
Properti background-color digunakan untuk menentukan warna latar belakang pada suatu elemen HTML.
### Contoh
Mengatur warna latar belakang halaman menjadi biru muda:

CSS

body {
  background-color: lightblue;
}

- body digunakan untuk memilih seluruh bagian halaman HTML.
- background-color digunakan untuk mengatur warna latar belakang.
- lightblue merupakan warna biru muda yang digunakan sebagai background.

Dalam CSS, warna biasanya ditulis menggunakan beberapa format:
- Nama warna: Contohnya red, blue, green, dan yellow.
- HEX: Contohnya #ff0000 untuk warna merah.
- RGB: Contohnya rgb(255, 0, 0) untuk warna merah.
### Other Elements (Elemen Lainnya)
Properti background-color tidak hanya digunakan pada elemen body, tetapi juga bisa digunakan pada elemen HTML lainnya.

Kita bisa memberikan warna latar belakang yang berbeda pada elemen seperti <h1>, <p>, dan <div>.
### Contoh
CSS

h1 {
  background-color: green;
}

div {
  background-color: lightblue;
}

p {
  background-color: yellow;
}

- h1 digunakan untuk memberikan warna latar belakang hijau pada elemen judul.
- div digunakan untuk memberikan warna latar belakang biru muda pada elemen div.
- p digunakan untuk memberikan warna latar belakang kuning pada elemen paragraf.
Dengan begitu, setiap elemen HTML bisa memiliki warna latar belakang yang berbeda.
### Opacity / Transparency (Tingkat Transparansi)
Properti opacity digunakan untuk mengatur tingkat transparansi suatu elemen HTML.

Nilai opacity berada di antara 0.0 sampai 1.0.

Semakin kecil nilainya, semakin transparan elemen tersebut. Sebaliknya, semakin besar nilainya, semakin jelas atau tidak transparan tampilannya.

Contoh tingkat transparansi:
- opacity: 1 berarti 100% terlihat atau tidak transparan.
- opacity: 0.6 berarti 60% terlihat.
- opacity: 0.3 berarti 30% terlihat.
- opacity: 0.1 berarti 10% terlihat.
### contoh
CSS

div {
  background-color: green;
  opacity: 0.3;
}

- div digunakan untuk memilih elemen div.
- background-color: green digunakan untuk memberikan warna latar belakang hijau.
- opacity: 0.3 digunakan untuk membuat elemen menjadi transparan dengan tingkat keterlihatan 30%.

Jika menggunakan opacity pada suatu elemen, semua isi di dalam elemen tersebut, termasuk teks dan gambar, juga akan ikut menjadi transparan. Akibatnya, tulisan di dalam elemen bisa terlihat samar dan sulit dibaca.
### Transparency using RGBA (Transparansi Menggunakan RGBA)
Jika kita hanya ingin membuat warna latar belakang menjadi transparan tanpa membuat teks atau isi elemen ikut transparan, kita bisa menggunakan format warna RGBA.

RGBA merupakan pengembangan dari RGB yang memiliki tambahan nilai alpha untuk mengatur tingkat transparansi warna.
### Format penulisan RGBA:
CSS

rgba(red, green, blue, alpha)

- red digunakan untuk menentukan nilai warna merah.
- green digunakan untuk menentukan nilai warna hijau.
- blue digunakan untuk menentukan nilai warna biru.
- alpha digunakan untuk mengatur tingkat transparansi warna, dengan nilai 0.0 sampai 1.0.

Contoh tingkat transparansi RGBA:
- 1.0 berarti 100% tidak transparan.
- 0.6 berarti 60% tidak transparan.
- 0.3 berarti 30% tidak transparan.
- 0.1 berarti 10% tidak transparan.
### contoh
CSS

div {
  background: rgba(0, 128, 0, 0.3);
}

- div digunakan untuk memilih elemen div.
- background digunakan untuk mengatur latar belakang elemen.
- rgba(0, 128, 0, 0.3) digunakan untuk memberikan warna hijau dengan tingkat transparansi 30% (70% transparan).
- Teks atau isi di dalam elemen div tetap terlihat normal karena transparansi hanya diterapkan pada warna background.

### 5 Contoh CSS Backgrounds
### 1. Mengatur Warna Background Halaman
Contoh ini menggunakan background-color untuk memberikan warna latar belakang pada halaman website.
### Kode program:
HTML

<!DOCTYPE html>
<html>
<head>
<style>
body {
  background-color: lightblue;
}
</style>
</head>
<body>

<h1>Belajar CSS</h1>
<p>Ini adalah contoh background berwarna biru muda.</p>

</body>
</html>

- body digunakan untuk memilih seluruh halaman website.
- background-color: lightblue digunakan untuk memberikan warna biru muda pada latar belakang halaman.
- <h1> digunakan untuk menampilkan judul.
- <p> digunakan untuk menampilkan paragraf.
### 2. Memberikan Warna Background Berbeda pada Setiap Elemen
Contoh ini menggunakan background-color untuk memberikan warna berbeda pada elemen HTML.
### Kode program:
HTML

<!DOCTYPE html>
<html>
<head>
<style>
h1 {
  background-color: green;
}

p {
  background-color: yellow;
}

div {
  background-color: lightblue;
}
</style>
</head>
<body>

<h1>Selamat Datang</h1>

<p>Ini adalah paragraf pertama.</p>

<div>Ini adalah bagian div.</div>

</body>
</html>

- h1 diberikan background berwarna hijau.
- p diberikan background berwarna kuning.
- div diberikan background berwarna biru muda.
- Setiap elemen memiliki warna latar belakang sesuai dengan aturan CSS yang dibuat.
### 3. Mengatur Transparansi Background Menggunakan Opacity
Contoh ini menggunakan opacity untuk membuat elemen terlihat transparan.
### Kode program:
HTML

<!DOCTYPE html>
<html>
<head>
<style>
div {
  background-color: green;
  opacity: 0.5;
  padding: 20px;
}
</style>
</head>
<body>

<div>
  <h2>Belajar CSS</h2>
  <p>Contoh penggunaan opacity.</p>
</div>

</body>
</html>
Penjelasan:
- background-color: green digunakan untuk memberikan warna hijau pada background.
- opacity: 0.5 digunakan untuk membuat elemen memiliki tingkat keterlihatan 50%.
- padding: 20px digunakan untuk memberikan jarak antara isi elemen dan tepinya.
- Seluruh isi di dalam div, termasuk judul dan paragraf, ikut menjadi transparan.
4. Mengatur Transparansi Background Menggunakan RGBA
Contoh ini menggunakan RGBA untuk membuat background transparan tanpa memengaruhi teks di dalamnya.

Kode program:
<!DOCTYPE html>
<html>
<head>
<style>
div {
  background-color: rgba(0, 128, 0, 0.3);
  padding: 20px;
}
</style>
</head>
<body>

<div>
  <h2>Belajar CSS Background</h2>
  <p>Teks ini tetap terlihat jelas.</p>
</div>

</body>
</html>

- rgba(0, 128, 0, 0.3) digunakan untuk memberikan warna hijau dengan transparansi 70%.
- Angka 0 pertama merupakan nilai warna merah.
- Angka 128 merupakan nilai warna hijau.
- Angka 0 berikutnya merupakan nilai warna biru.
- Angka 0.3 merupakan nilai transparansi warna.
- padding: 20px digunakan untuk memberikan jarak di dalam elemen.
- Teks tetap terlihat jelas karena transparansi hanya diterapkan pada warna background.
### 5. Menggabungkan Background Color dan RGBA pada Beberapa Elemen
Contoh ini menggabungkan warna background biasa dan warna transparan menggunakan RGBA.
### Kode program:
<!DOCTYPE html>
<html>
<head>
<style>
body {
  background-color: lightblue;
}

h1 {
  background-color: blue;
  color: white;
  padding: 15px;
}

div {
  background-color: rgba(255, 255, 255, 0.5);
  padding: 20px;
}
</style>
</head>
<body>

<h1>Website Belajar CSS</h1>

<div>
  <p>Selamat datang di halaman belajar CSS.</p>
  <p>Kita sedang mempelajari CSS Backgrounds.</p>
</div>

</body>
</html>

- body digunakan untuk memberikan warna biru muda pada seluruh halaman.
- h1 diberikan background berwarna biru.
- color: white digunakan untuk mengubah warna tulisan judul menjadi putih.
- padding: 15px memberikan jarak di dalam elemen judul.
- rgba(255, 255, 255, 0.5) memberikan background putih dengan transparansi 50% pada elemen div.
- padding: 20px memberikan jarak antara teks dan tepi elemen div.

CSS Backgrounds digunakan untuk mengatur tampilan latar belakang elemen HTML. Kita bisa mengubah warna background menggunakan background-color, mengatur transparansi menggunakan opacity, atau menggunakan RGBA agar hanya warna latar belakang yang transparan tanpa memengaruhi isi elemennya.



