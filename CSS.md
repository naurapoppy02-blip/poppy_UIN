# CSS BACKGROUNDS
### Definisi
CSS Backgrounds adalah properti CSS yang digunakan untuk memberikan efek atau tampilan latar belakang pada elemen HTML.

Dengan CSS Backgrounds, kita bisa mengatur warna latar belakang, menambahkan gambar sebagai background, mengatur posisi gambar, mengatur pengulangan gambar, dan mengatur tingkat transparansi.
### CSS background-color
Properti background-color digunakan untuk menentukan warna latar belakang pada suatu elemen HTML.
### Contoh
Mengatur warna latar belakang halaman menjadi biru muda:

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

Kita bisa memberikan warna latar belakang yang berbeda pada elemen seperti `<h1>`, `<p>`, dan `<div>`.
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

# CSS Background Image
### Definisi
background-image adalah properti CSS yang digunakan untuk menambahkan gambar sebagai latar belakang suatu elemen HTML.

Secara default, gambar latar belakang akan diulang (repeat) sehingga menutupi seluruh area elemen.
### Contoh 1: Menambahkan Background Image pada Halaman
CSS

body {
  background-image: url("paper.gif");
}
### Contoh 2: Menambahkan Background Image yang Kurang Sesuai
CSS

body {
  background-image: url("bgdesert.jpg");
}

Saat menggunakan gambar sebagai background, pilih gambar yang tidak mengganggu keterbacaan teks.

Gambar latar belakang juga dapat diterapkan pada elemen tertentu, seperti elemen <p>
### Contoh 3: Menambahkan Background Image pada Elemen Paragraf
CSS

p {
  background-image: url("paper.gif");
}

### 5 Contoh CSS background-image
### 1: Background Image pada Seluruh Halaman
CSS

body {
  background-image: url("background.jpg");
}

ode tersebut digunakan untuk menambahkan gambar background.jpg sebagai latar belakang seluruh halaman website. Gambar akan ditampilkan pada bagian belakang konten halaman.
### 2: Background Image pada Heading
CSS

h1 {
  background-image: url("paper.gif");
}

Kode tersebut digunakan untuk memberikan gambar paper.gif sebagai latar belakang pada semua elemen heading. Gambar hanya akan muncul pada area elemen heading.
### 3: Background Image pada Paragraf
CSS

p {
  background-image: url("pattern.png");
}

Kode tersebut digunakan untuk menambahkan gambar pattern.png sebagai latar belakang pada elemen paragraf. Dengan begitu, setiap paragraf akan memiliki gambar sebagai background.
### 4. Background Image pada Div
CSS

div {
  background-image: url("nature.jpg");
}

Kode tersebut digunakan untuk menjadikan gambar nature.jpg sebagai latar belakang pada semua elemen. Gambar akan ditampilkan di belakang konten yang terdapat di dalam elemen tersebut.
### 5. Background Image pada Class
CSS

.container {
  background-image: url("wallpaper.jpg");
}

Kode tersebut digunakan untuk menambahkan gambar wallpaper.jpg sebagai latar belakang pada elemen HTML yang memiliki class container. Properti ini hanya berlaku pada elemen yang menggunakan class tersebut.

# CSS Background Image Repeat
### Definisi
Properti background-repeat digunakan untuk mengatur apakah gambar background akan diulang atau tidak, serta menentukan arah pengulangannya.

Secara default, gambar background akan diulang secara horizontal (ke samping) dan vertikal (ke bawah) hingga memenuhi seluruh area elemen.

Namun, ada beberapa gambar yang kurang cocok jika diulang ke segala arah karena tampilannya bisa menjadi aneh. Oleh karena itu, kita bisa mengatur arah pengulangan gambar menggunakan background-repeat.
### Contoh
CSS

body {
  background-image: url("gradient_bg.png");
}
### CSS background-repeat Horizontally
Jika ingin gambar background diulang hanya secara horizontal (ke samping), gunakan properti background-repeat: repeat-x;.

Dengan begitu, gambar tidak akan diulang ke bawah, tetapi hanya ke kanan dan kiri.
### Contoh
CSS

body {
  background-image: url("gradient_bg.png");
  background-repeat: repeat-x;
}

Jika ingin gambar diulang hanya secara vertikal (ke bawah), gunakan background-repeat: repeat-y;.

### CSS background-repeat: no-repeat
Properti background-repeat juga bisa digunakan untuk menampilkan gambar background hanya satu kali tanpa pengulangan.

Caranya dengan menggunakan background-repeat: no-repeat;.
### Contoh
CSS

body {
  background-image: url("img_tree.png");
  background-repeat: no-repeat;
}

Pada contoh di atas, gambar background ditampilkan satu kali saja. Namun, gambar berada di posisi yang sama dengan teks sehingga bisa mengganggu keterbacaan. Untuk mengatasinya, kita bisa mengatur posisi gambar menggunakan properti background-position.

### CSS background-position
Properti background-position digunakan untuk mengatur posisi awal gambar background di dalam suatu elemen.

Secara default, gambar background akan ditempatkan di pojok kiri atas elemen.
### Contoh
Mengatur posisi gambar background di pojok kanan atas:

CSS

body {
  background-image: url("img_tree.png");
  background-repeat: no-repeat;
  background-position: right top;
}

### 5 Contoh CSS background-repeat dan background-position
### Contoh 1: Background Diulang ke Segala Arah
CSS

body {
  background-image: url("pattern.png");
  background-repeat: repeat;
}

Kode tersebut membuat gambar pattern.png diulang secara horizontal dan vertikal hingga memenuhi seluruh area background halaman website. Nilai repeat merupakan pengaturan pengulangan gambar secara default.
### Contoh 2: Background Diulang Secara Horizontal
CSS

body {
  background-image: url("gradient.png");
  background-repeat: repeat-x;
}

Kode tersebut membuat gambar gradient.png diulang hanya ke arah horizontal atau ke samping. Gambar tidak akan diulang ke bawah.
### Contoh 3: Background Diulang Secara Vertikal
CSS

body {
  background-image: url("pattern.png");
  background-repeat: repeat-y;
}

Kode tersebut membuat gambar pattern.png diulang hanya ke arah vertikal atau ke bawah. Pengulangan gambar tidak terjadi ke arah samping.
### Contoh 4: Background Tidak Diulang
CSS

body {
  background-image: url("img_tree.png");
  background-repeat: no-repeat;
}

Membuat gambar img_tree.png hanya ditampilkan satu kali sebagai background. Gambar tidak akan diulang ke samping maupun ke bawah.
### Contoh 5: Mengatur Posisi Background
CSS

body {
  background-image: url("img_tree.png");
  background-repeat: no-repeat;
  background-position: right top;
}

Menampilkan gambar img_tree.png tanpa pengulangan dan meletakkannya di pojok kanan atas halaman website. Properti background-position: right top; digunakan untuk menentukan posisi gambar di sebelah kanan atas.

# CSS Background Attachment
### Definisi
Properti background-attachment digunakan untuk mengatur apakah gambar background tetap berada di posisi yang sama saat halaman digulir (scroll) atau ikut bergerak bersama isi halaman.

Properti ini memiliki dua nilai yang sering digunakan, yaitu:
- fixed: Membuat gambar background tetap diam pada posisinya meskipun halaman digulir ke atas atau ke bawah.
- scroll: Membuat gambar background ikut bergerak saat halaman digulir. Nilai ini merupakan pengaturan default.
### Contoh 1: Background Tetap (Fixed)
CSS

body {
  background-image: url("img_tree.png");
  background-repeat: no-repeat;
  background-position: right top;
  background-attachment: fixed;
}

Kode tersebut membuat gambar img_tree.png sebagai background halaman website. Gambar ditampilkan satu kali, berada di pojok kanan atas, dan tetap pada posisinya meskipun halaman digulir ke atas atau ke bawah.
### Contoh 2: Background Ikut Bergerak (Scroll)
CSS

body {
  background-image: url("img_tree.png");
  background-repeat: no-repeat;
  background-position: right top;
  background-attachment: scroll;
}

Kode tersebut membuat gambar img_tree.png sebagai background halaman website. Gambar ditampilkan satu kali di pojok kanan atas dan akan ikut bergerak saat halaman digulir ke atas atau ke bawah.
### 5 Contoh CSS background-attachment
### Contoh 1: Background Tetap (Fixed)
CSS

body {
  background-image: url("background.jpg");
  background-attachment: fixed;
}

Kode tersebut membuat gambar background.jpg tetap berada di posisi yang sama meskipun halaman website digulir ke atas atau ke bawah.
### Contoh 2: Background Ikut Bergerak (Scroll)
CSS

body {
  background-image: url("nature.jpg");
  background-attachment: scroll;
}

Membuat gambar nature.jpg ikut bergerak bersama halaman website ketika pengguna menggulir halaman ke atas atau ke bawah.
### Contoh 3: Background Fixed pada Elemen Div
CSS

div {
  background-image: url("mountain.jpg");
  background-attachment: fixed;
}

Mengatur gambar mountain.jpg agar tetap pada posisinya saat halaman digulir. Background ini diterapkan pada elemen div.
### Contoh 4: Background Scroll pada Elemen Section
CSS

section {
  background-image: url("sky.jpg");
  background-attachment: scroll;
}

Kode tersebut membuat gambar sky.jpg menjadi background pada elemen <section>. Gambar akan ikut bergerak saat halaman digulir.
### Contoh 5: Background Fixed dengan Posisi Tertentu
CSS

body {
  background-image: url("img_tree.png");
  background-repeat: no-repeat;
  background-position: right top;
  background-attachment: fixed;
}

Menampilkan gambar img_tree.png satu kali di pojok kanan atas halaman. Gambar tidak akan ikut bergerak ketika halaman digulir karena menggunakan background-attachment: fixed;.

# CSS Background Shorthand Property
### Definisi
Properti background merupakan properti singkat (shorthand) yang digunakan untuk mengatur beberapa properti background sekaligus dalam satu baris kode CSS.

Dengan menggunakan properti ini, kita tidak perlu menuliskan setiap pengaturan background secara terpisah. Kode CSS menjadi lebih singkat dan mudah dibaca.

Misalnya, jika kita ingin mengatur warna background, gambar, pengulangan, dan posisi gambar, kita bisa menuliskannya seperti berikut:
### Contoh
CSS

body {
  background-color: #ffffff;
  background-image: url("img_tree.png");
  background-repeat: no-repeat;
  background-position: right top;

  Kode di atas bisa disingkat menggunakan properti background menjadi:
  ### contoh
  CSS

  body {
  background: #ffffff url("img_tree.png") no-repeat right top;
}

Kedua kode tersebut memiliki fungsi yang sama, yaitu memberikan warna putih sebagai background halaman, menambahkan gambar img_tree.png, membuat gambar tidak berulang, dan menempatkannya di pojok kanan atas.

Perbedaannya hanya terletak pada penulisannya. Kode pertama menggunakan beberapa properti secara terpisah, sedangkan kode kedua menggunakan satu properti background sehingga lebih praktis.

Properti background merupakan gabungan dari beberapa properti CSS berikut:
- background-color: Mengatur warna latar belakang suatu elemen.
- background-image: Menambahkan gambar sebagai latar belakang.
- background-position: Mengatur posisi gambar background.
- background-size: Mengatur ukuran gambar background.
- background-repeat: Mengatur apakah gambar background akan diulang atau tidak.
- background-attachment: Mengatur apakah gambar background tetap diam atau ikut bergerak saat halaman digulir.
- background-origin: Mengatur area yang menjadi patokan posisi gambar background.
- background-clip: Mengatur area tempat warna atau gambar background ditampilkan.

### 5 Contoh CSS Background Shorthand
### Contoh 1: Background dengan Warna
CSS

body {
  background: lightblue;
}

Digunakan untuk memberikan warna biru muda sebagai latar belakang seluruh halaman website. Dengan properti background, kita bisa langsung mengatur warna tanpa harus menuliskan background-color secara terpisah.
### Contoh 2: Background dengan Gambar
CSS

body {
  background: url("nature.jpg");
}

Kode tersebut digunakan untuk menambahkan gambar nature.jpg sebagai latar belakang halaman website. Gambar akan menjadi background dari elemen '<body>.'
### Contoh 3: Background dengan Warna dan Gambar
CSS

body {
  background: #ffffff url("background.jpg");
}

digunakan untuk mengatur warna putih sekaligus menambahkan gambar background.jpg sebagai latar belakang halaman. Warna putih menjadi warna background, sedangkan gambar ditampilkan di atas warna tersebut.
### Contoh 4: Background dengan Gambar Tanpa Pengulangan
CSS

body {
  background: url("wallpaper.jpg") no-repeat;
}

Digunakan untuk menampilkan gambar wallpaper.jpg sebagai background halaman tanpa pengulangan. Gambar hanya ditampilkan satu kali dan tidak akan diulang ke samping maupun ke bawah.
### Contoh 5: Background dengan Pengaturan Lengkap
CSS

body {
  background: #ffffff url("img_tree.png") no-repeat right top fixed;
}

Kode tersebut menggabungkan beberapa pengaturan background sekaligus. Background menggunakan warna putih, menampilkan gambar img_tree.png tanpa pengulangan, meletakkan gambar di pojok kanan atas, dan membuat gambar tetap pada posisinya meskipun halaman digulir.


