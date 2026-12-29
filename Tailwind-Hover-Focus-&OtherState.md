### date  : 26-12-28
### title : Hover, Focus, & Other States
### group : Tailwind CSS
### sorts : 1
### terms : programming
### owner : Naura Poppy Kirana
### description : Memahami penggunaan interactive states pada Tailwind CSS, meliputi Hover, Focus, dan berbagai state lainnya  untuk mengatur tampilan elemen berdasarkan interaksi pengguna.


# STATE INTERAKTIF: HOVER, FOCUS, & OTHER STATES
### General
Tailwind CSS memungkinkan kita mengatur tampilan elemen berdasarkan kondisi tertentu, seperti saat kursor diarahkan ke elemen (hover), saat elemen dipilih atau diklik (focus), dan kondisi lainnya.

Caranya hampir sama seperti penggunaan responsive design di Tailwind CSS, yaitu dengan menambahkan awalan tertentu pada class yang digunakan.

Contohnya, kita bisa mengubah warna tombol saat kursor diarahkan ke tombol tersebut atau memberikan efek tertentu saat sebuah kolom input dipilih.

Tidak semua state bisa digunakan pada setiap utility secara langsung. Hal ini dilakukan agar ukuran file tetap ringan. Namun, Tailwind CSS sudah menyediakan beberapa kombinasi state yang paling sering digunakan.

Jika ingin menggunakan state yang belum tersedia, kita bisa menambahkannya sendiri melalui variant plugin.
### 1. Hover
hover: digunakan untuk memberikan perubahan tampilan pada elemen ketika kursor diarahkan ke elemen tersebut.

Contohnya, warna tombol akan berubah ketika kursor diarahkan ke tombol.

HTML

<button class="bg-red-500 hover:bg-red-700 ...">
  Hover me
</button>

Secara default, variant hover sudah tersedia untuk beberapa utility utama, seperti:
- backgroundColor
- backgroundOpacity
- borderColor
- borderOpacity
- boxShadow
- gradientColorStops
- opacity
- rotate
- scale
- skew
- textColor
- textDecoration
- textOpacity
- translate

Jika ingin mengaktifkan variant hover pada utility lain, kita bisa mengaturnya melalui bagian variants di file tailwind.config.js.

JavaScript

// tailwind.config.js
module.exports = {
  // ...
  variants: {
    extend: {
      padding: ['hover'],
    }
  },
}
### 2. Focus
focus: digunakan untuk memberikan perubahan tampilan pada elemen ketika elemen tersebut mendapatkan fokus.

Contohnya, saat kolom input diklik atau dipilih, akan muncul efek tertentu seperti garis atau bayangan di sekitar kolom tersebut.

HTML

<input class="focus:ring-2 focus:ring-blue-600 ...">

Secara default, variant focus sudah tersedia untuk beberapa utility utama, seperti:
- accessibility
- backgroundColor
- backgroundOpacity
- borderColor
- borderOpacity
- boxShadow
- gradientColorStops
- opacity
- outline
- placeholderColor
- placeholderOpacity
- ringColor
- ringOffsetColor
- ringOffsetWidth
- ringOpacity
- ringWidth
- rotate
- scale
- skew
- textColor
- textDecoration
- textOpacity
- translate

Jika ingin mengaktifkan variant focus pada utility lain, kita bisa mengaturnya melalui bagian variants di file tailwind.config.js.

JavaScript

// tailwind.config.js
module.exports = {
  // ...
  variants: {
    extend: {
      maxHeight: ['focus'],
    }
  },
}
### 3. Active
active: digunakan untuk memberikan perubahan tampilan pada elemen ketika elemen tersebut sedang aktif, misalnya saat tombol ditekan.

Contohnya, warna tombol akan berubah ketika pengguna menekan tombol tersebut.

HTML

<button class="bg-green-500 active:bg-green-700 ...">
  Click me
</button>

Secara default, variant active belum diaktifkan untuk utility utama mana pun.

Jika ingin menggunakannya, kita bisa mengatur variant active melalui bagian variants di file tailwind.config.js.

JavaScript

// tailwind.config.js
module.exports = {
  // ...
  variants: {
    extend: {
      backgroundColor: ['active'],
    }
  },
}
### 4. Group-hover
group-hover: digunakan untuk mengubah tampilan elemen anak ketika kursor diarahkan ke elemen induknya.

Caranya, tambahkan class group pada elemen induk, kemudian tambahkan group-hover: pada utility elemen anak yang ingin diubah tampilannya.

HTML

<div class="group border-indigo-500 hover:bg-white hover:shadow-lg hover:border-transparent ...">
  <p class="text-indigo-600 group-hover:text-gray-900 ...">New Project</p>
  <p class="text-indigo-500 group-hover:text-gray-500 ...">Create a new project from a variety of starting templates.</p>
</div>

Secara default, variant group-hover sudah tersedia untuk beberapa utility utama, seperti:
- backgroundColor
- backgroundOpacity
- borderColor
- borderOpacity
- boxShadow
- opacity
- textColor
- textDecoration
- textOpacity

Jika ingin mengaktifkan variant group-hover pada utility lain, kita bisa mengaturnya melalui bagian variants di file tailwind.config.js.

JavaScript

// tailwind.config.js
module.exports = {
  // ...
  variants: {
    extend: {
      divideColor: ['group-hover'],
    }
  },
}
### 5. Group-focus
group-focus: memiliki cara kerja yang hampir sama dengan group-hover, tetapi perubahan tampilan terjadi ketika elemen induk mendapatkan fokus.

Contohnya, warna ikon di dalam tombol akan berubah ketika tombol tersebut mendapatkan fokus.

HTML

<button class="group bg-yellow-500 focus:bg-yellow-600 ...">
  <svg class="text-white group-focus:text-yellow-300 ..."></svg>
  Bookmark
</button>

Secara default, variant group-focus belum diaktifkan untuk utility utama mana pun.

Jika ingin menggunakannya, kita bisa mengatur variant tersebut melalui bagian variants di file tailwind.config.js.

JavaScript

// tailwind.config.js
module.exports = {
  // ...
  variants: {
    extend: {
      backgroundColor: ['group-focus'],
    }
  },
}
### 6. Focus-within
focus-within: digunakan untuk memberikan perubahan tampilan pada elemen ketika elemen tersebut atau salah satu elemen di dalamnya mendapatkan fokus.

Contohnya, warna teks pada sebuah form akan berubah ketika kolom input di dalamnya dipilih.

HTML

<form>
  <div class="text-gray-400 focus-within:text-gray-600 ...">
    <div class="...">
      <svg fill="currentColor"></svg>
    </div>
    <input class="focus:ring-2 focus:ring-gray-300 ...">
  </div>
</form>

Secara default, variant focus-within sudah tersedia untuk beberapa utility utama, seperti:

- accessibility
- backgroundColor
- backgroundOpacity
- borderColor
- borderOpacity
- boxShadow
- opacity
- outline
- ringColor
- ringOffsetColor
- ringOffsetWidth
- ringOpacity
- ringWidth
- textColor
- textDecoration
- textOpacity
- zIndex
Jika ingin mengaktifkan variant focus-within pada utility lain, kita bisa mengaturnya melalui bagian variants di file tailwind.config.js.

JavaScript

// tailwind.config.js
module.exports = {
  // ...
  variants: {
    extend: {
      scale: ['focus-within'],
    }
  },
}
### 7. Focus-visible
focus-visible: digunakan untuk memberikan perubahan tampilan pada elemen ketika elemen mendapatkan fokus melalui penggunaan keyboard.

Berbeda dengan focus, variant ini hanya memberikan efek ketika pengguna menggunakan keyboard untuk memilih atau berpindah ke suatu elemen.

Contohnya, efek garis atau bayangan pada tombol akan muncul ketika tombol dipilih menggunakan keyboard.

HTML

<button class="focus:ring-2 focus:ring-red-500 ...">
  Ring on focus
</button>

<button class="focus:outline-none focus-visible:ring-2 focus-visible:ring-rose-500 ...">
  Ring on focus-visible
</button>

Perlu diketahui bahwa focus-visible membutuhkan bantuan JavaScript dan PostCSS polyfill agar dapat berjalan dengan baik di berbagai browser.

Saat ini, Chrome, Edge, dan Firefox sudah mendukung focus-visible secara langsung. Namun, agar dukungannya lebih baik, kita disarankan memasang dan mengatur polyfill JavaScript serta PostCSS.

JavaScript

// postcss.config.js
module.exports = {
  plugins: {
    tailwindcss: {},
    'postcss-focus-visible': {},
    autoprefixer: {}
  }
}

Secara default, variant focus-visible belum diaktifkan untuk utility utama mana pun.

Jika ingin menggunakannya, kita bisa mengatur variant tersebut melalui bagian variants di file tailwind.config.js.

JavaScript

// tailwind.config.js
module.exports = {
  // ...
  variants: {
    extend: {
      textDecoration: ['focus-visible'],
    }
  },
}
### 8. Motion-safe
motion-safe: digunakan untuk menerapkan efek gerakan atau animasi hanya ketika pengguna tidak mengaktifkan pengaturan pengurangan gerakan (Reduce Motion) pada perangkatnya.

Contohnya, tombol hanya akan membesar ketika kursor diarahkan ke tombol tersebut jika pengguna tidak mengaktifkan pengaturan Reduce Motion.

HTML

<button class="transform motion-safe:hover:scale-110 ...">
  Hover me
</button>

Berbeda dengan variant lainnya, motion-safe bisa digabungkan dengan variant responsive dan variant lain seperti hover. Urutan penulisannya adalah variant responsive terlebih dahulu, kemudian motion-safe, lalu variant lainnya.

HTML

<div class="sm:motion-safe:hover:animate-spin">
  <!-- ... -->
</div>

Secara default, variant motion-safe belum diaktifkan untuk utility utama mana pun.

Jika ingin menggunakannya, kita bisa mengatur variant tersebut melalui bagian variants di file tailwind.config.js.

JavaScript

// tailwind.config.js
module.exports = {
  // ...
  variants: {
    extend: {
      animation: ['motion-safe'],
    }
  },
}
### 9. Motion-reduce
motion-reduce: digunakan untuk menerapkan perubahan pada elemen ketika pengguna mengaktifkan pengaturan pengurangan gerakan (Reduce Motion) pada perangkatnya.

Contohnya, tombol biasanya akan membesar ketika kursor diarahkan ke tombol tersebut. Namun, jika pengguna mengaktifkan pengaturan Reduce Motion, efek animasi tersebut akan dinonaktifkan.

HTML

<button class="transform hover:scale-110 motion-reduce:transform-none ...">
  Hover me
</button>

Sama seperti motion-safe, variant motion-reduce juga bisa digabungkan dengan variant responsive dan variant lainnya seperti hover. Urutan penulisannya adalah variant responsive terlebih dahulu, kemudian motion-reduce, lalu variant lainnya.

HTML

<div class="sm:motion-reduce:hover:animate-none">
  <!-- ... -->
</div>

Secara default, variant motion-reduce belum diaktifkan untuk utility utama mana pun.

Jika ingin menggunakannya, kita bisa mengatur variant tersebut melalui bagian variants di file tailwind.config.js.

JavaScript

// tailwind.config.js
module.exports = {
  // ...
  variants: {
    extend: {
      animation: ['motion-reduce'],
    }
  },
}
### 10. Disabled
disabled: digunakan untuk memberikan perubahan tampilan pada elemen ketika elemen tersebut dalam keadaan tidak aktif atau dinonaktifkan.

Contohnya, tombol yang dinonaktifkan akan memiliki tingkat transparansi lebih rendah sehingga terlihat berbeda dari tombol yang masih bisa digunakan.

HTML

<button class="disabled:opacity-50 ...">
  Submit
</button>

<button class="disabled:opacity-50 ..." disabled>
  Submit
</button>

Secara default, variant disabled belum diaktifkan untuk utility utama mana pun.

Jika ingin menggunakannya, kita bisa mengatur variant tersebut melalui bagian variants di file tailwind.config.js.

JavaScript

// tailwind.config.js
module.exports = {
  // ...
  variants: {
    extend: {
      opacity: ['disabled'],
    }
  },
}
### 11. Visited
visited: digunakan untuk memberikan perubahan tampilan pada link yang sebelumnya sudah pernah dikunjungi oleh pengguna.

Contohnya, warna link akan berubah setelah link tersebut diklik dan dikunjungi.

HTML

<a href="#" class="text-blue-600 visited:text-purple-600 ...">Link</a>

Secara default, variant visited belum diaktifkan untuk utility utama mana pun.

Jika ingin menggunakannya, kita bisa mengatur variant tersebut melalui bagian variants di file tailwind.config.js.

JavaScript

// tailwind.config.js
module.exports = {
  // ...
  variants: {
    extend: {
      textColor: ['visited'],
    }
  },
}
### 12. Checked
checked: digunakan untuk memberikan perubahan tampilan pada elemen radio button atau checkbox ketika elemen tersebut sudah dipilih atau dicentang.

Contohnya, warna checkbox akan berubah ketika pengguna mencentangnya.

HTML

<input type="checkbox" class="appearance-none checked:bg-blue-600 checked:border-transparent ...">

Secara default, variant checked belum diaktifkan untuk utility utama mana pun.

Jika ingin menggunakannya, kita bisa mengatur variant tersebut melalui bagian variants di file tailwind.config.js.

JavaScript

// tailwind.config.js
module.exports = {
  // ...
  variants: {
    extend: {
      backgroundColor: ['checked'],
      borderColor: ['checked'],
    }
  },
}
### 13. First-child
first: digunakan untuk memberikan perubahan tampilan pada elemen yang menjadi anak pertama dari elemen induknya.

Variant ini biasanya digunakan ketika elemen dibuat secara berulang menggunakan perulangan (loop).

Contohnya, elemen pertama akan mendapatkan efek rotasi sebesar 45 derajat.

HTML

<div class="...">
  <div v-for="item in items" class="transform first:rotate-45 ...">
    {{ item }}
  </div>
</div>

Perlu diperhatikan bahwa utility first: harus ditambahkan pada elemen anak, bukan pada elemen induknya.

Secara default, variant first-child belum diaktifkan untuk utility utama mana pun.

Jika ingin menggunakannya, kita bisa mengatur variant tersebut melalui bagian variants di file tailwind.config.js.

JavaScript

// tailwind.config.js
module.exports = {
  // ...
  variants: {
    extend: {
      borderWidth: ['first'],
    }
  },
}
### 14. Last-child
last: digunakan untuk memberikan perubahan tampilan pada elemen yang menjadi anak terakhir dari elemen induknya.

Variant ini biasanya digunakan ketika elemen dibuat secara berulang menggunakan perulangan (loop).

Contohnya, elemen terakhir akan mendapatkan efek rotasi sebesar 45 derajat.

HTML

<div class="...">
  <div v-for="item in items" class="transform last:rotate-45 ...">
    {{ item }}
  </div>
</div>

Sama seperti first:, utility last: harus ditambahkan pada elemen anak, bukan pada elemen induknya.

Secara default, variant last-child belum diaktifkan untuk utility utama mana pun.

Jika ingin menggunakannya, kita bisa mengatur variant tersebut melalui bagian variants di file tailwind.config.js.

JavaScript

// tailwind.config.js
module.exports = {
  // ...
  variants: {
    extend: {
      borderWidth: ['last'],
    }
  },
}
### 15. Odd-child
odd: digunakan untuk memberikan perubahan tampilan pada elemen anak yang memiliki urutan ganjil, seperti elemen pertama, ketiga, kelima, dan seterusnya.

Variant ini biasanya digunakan ketika elemen dibuat secara berulang menggunakan perulangan (loop).

Contohnya, elemen dengan urutan ganjil akan mendapatkan efek rotasi sebesar 45 derajat.

HTML

<div class="...">
  <div v-for="item in items" class="transform odd:rotate-45 ...">
    {{ item }}
  </div>
</div>

Perlu diperhatikan bahwa utility odd: harus ditambahkan pada elemen anak, bukan pada elemen induknya.

Secara default, variant odd-child belum diaktifkan untuk utility utama mana pun.

Jika ingin menggunakannya, kita bisa mengatur variant tersebut melalui bagian variants di file tailwind.config.js.

JavaScript

// tailwind.config.js
module.exports = {
  // ...
  variants: {
    extend: {
      backgroundColor: ['odd'],
    }
  },
}
### 16. Even-child
even: digunakan untuk memberikan perubahan tampilan pada elemen anak yang memiliki urutan genap, seperti elemen kedua, keempat, keenam, dan seterusnya.

Variant ini biasanya digunakan ketika elemen dibuat secara berulang menggunakan perulangan (loop).

Contohnya, elemen dengan urutan genap akan mendapatkan efek rotasi sebesar 45 derajat.

HTML

<div class="...">
  <div v-for="item in items" class="transform even:rotate-45 ...">
    {{ item }}
  </div>
</div>

Sama seperti first: dan last:, utility even: harus ditambahkan pada elemen anak, bukan pada elemen induknya.

Secara default, variant even-child belum diaktifkan untuk utility utama mana pun.

Jika ingin menggunakannya, kita bisa mengatur variant tersebut melalui bagian variants di file tailwind.config.js.

JavaScript

// tailwind.config.js
module.exports = {
  // ...
  variants: {
    extend: {
      backgroundColor: ['even'],
    }
  },
}
### 17. Combining with responsive prefixes
Variant state juga bisa digabungkan dengan responsive prefix. Dengan begitu, kita bisa mengatur tampilan elemen berdasarkan state tertentu pada ukuran layar yang berbeda.

Untuk menggunakan variant state pada ukuran layar tertentu, tambahkan responsive prefix terlebih dahulu sebelum state prefix.

Contohnya, warna tombol akan berubah menjadi hijau saat kursor diarahkan ke tombol pada tampilan biasa, tetapi akan berubah menjadi biru ketika berada pada ukuran layar sm.

HTML

<button class="... hover:bg-green-500 sm:hover:bg-blue-500">
  <!-- ... -->
</button>
### 18. Generating variants for custom utilities
Kita juga bisa membuat variant state sendiri untuk class CSS yang dibuat secara khusus.

Caranya adalah dengan menggunakan directive @variants dan menuliskan variant yang ingin digunakan.

Contohnya, kita ingin membuat class .banana yang memiliki warna teks kuning dan bisa digunakan dengan variant group-hover, hover, serta focus.

### Kode CSS yang ditulis:

CSS

@variants group-hover, hover, focus {
  .banana {
    color: yellow;
  }
}
### Hasil CSS yang dihasilkan:

CSS

.banana {
  color: yellow;
}

.group:hover .group-hover\:banana {
  color: yellow;
}

.hover\:banana:hover {
  color: yellow;
}

.focus\:banana:focus {
  color: yellow;
}

Dengan menggunakan directive @variants, kita bisa membuat beberapa variant untuk class CSS sendiri tanpa harus menuliskan setiap aturan secara terpisah.

Untuk informasi lebih lanjut, kita bisa melihat dokumentasi tentang directive @variants.
### 19. Creating custom variants
Kita bisa membuat variant sendiri untuk kondisi atau state yang belum didukung oleh Tailwind CSS secara default.

Caranya adalah dengan membuat custom variant plugin.

Contohnya, kode berikut digunakan untuk menambahkan dukungan variant required, yaitu variant yang diterapkan pada elemen dengan atribut required.

JavaScript

// tailwind.config.js
const plugin = require('tailwindcss/plugin')

module.exports = {
  plugins: [
    plugin(function({ addVariant, e }) {
      addVariant('required', ({ modifySelectors, separator }) => {
        modifySelectors(({ className }) => {
          return `.${e(`required${separator}${className}`)}:required`
        })
      })
    })
  ]
}

Dengan cara ini, kita bisa menambahkan variant sendiri sesuai kebutuhan ketika variant tersebut belum tersedia di Tailwind CSS.

Untuk mempelajari lebih lanjut, kita bisa melihat dokumentasi tentang variant plugin.
### 20. Default variants reference
Tailwind CSS tidak menyediakan semua variant untuk setiap utility secara langsung. Hal ini dilakukan agar ukuran file tetap lebih ringan.

Jika ingin mengatur variant mana saja yang bisa digunakan dalam sebuah project, kita bisa mengaturnya melalui konfigurasi variants.

Berikut adalah contoh konfigurasi default variant pada Tailwind CSS:

JavaScript

// Default configuration
module.exports = {
  // ...
  variants: {
    accessibility: ['responsive', 'focus-within', 'focus'],
    alignContent: ['responsive'],
    alignItems: ['responsive'],
    alignSelf: ['responsive'],
    animation: ['responsive'],
    appearance: ['responsive'],
    backdropBlur: ['responsive'],
    backdropBrightness: ['responsive'],
    backdropContrast: ['responsive'],
    backdropFilter: ['responsive'],
    backdropGrayscale: ['responsive'],
    backdropHueRotate: ['responsive'],
    backdropInvert: ['responsive'],
    backdropOpacity: ['responsive'],
    backdropSaturate: ['responsive'],
    backdropSepia: ['responsive'],
    backgroundAttachment: ['responsive'],
    backgroundBlendMode: ['responsive'],
    backgroundClip: ['responsive'],
    backgroundColor: ['responsive', 'dark', 'group-hover', 'focus-within', 'hover', 'focus'],
    backgroundImage: ['responsive'],
    backgroundOpacity: ['responsive', 'dark', 'group-hover', 'focus-within', 'hover', 'focus'],
    backgroundPosition: ['responsive'],
    backgroundRepeat: ['responsive'],
    backgroundSize: ['responsive'],
    backgroundOrigin: ['responsive'],
    blur: ['responsive'],
    borderCollapse: ['responsive'],
    borderColor: ['responsive', 'dark', 'group-hover', 'focus-within', 'hover', 'focus'],
    borderOpacity: ['responsive', 'dark', 'group-hover', 'focus-within', 'hover', 'focus'],
    borderRadius: ['responsive'],
    borderStyle: ['responsive'],
    borderWidth: ['responsive'],
    boxDecorationBreak: ['responsive'],
    boxShadow: ['responsive', 'group-hover', 'focus-within', 'hover', 'focus'],
    boxSizing: ['responsive'],
    brightness: ['responsive'],
    clear: ['responsive'],
    container: ['responsive'],
    contrast: ['responsive'],
    cursor: ['responsive'],
    display: ['responsive'],
    divideColor: ['responsive', 'dark'],
    divideOpacity: ['responsive', 'dark'],
    divideStyle: ['responsive'],
    divideWidth: ['responsive'],
    dropShadow: ['responsive'],
    fill: ['responsive'],
    filter: ['responsive'],
    flex: ['responsive'],
    flexDirection: ['responsive'],
    flexGrow: ['responsive'],
    flexShrink: ['responsive'],
    flexWrap: ['responsive'],
    float: ['responsive'],
    fontFamily: ['responsive'],
    fontSize: ['responsive'],
    fontSmoothing: ['responsive'],
    fontStyle: ['responsive'],
    fontVariantNumeric: ['responsive'],
    fontWeight: ['responsive'],
    gap: ['responsive'],
    gradientColorStops: ['responsive', 'dark', 'hover', 'focus'],
    grayscale: ['responsive'],
    gridAutoColumns: ['responsive'],
    gridAutoFlow: ['responsive'],
    gridAutoRows: ['responsive'],
    gridColumn: ['responsive'],
    gridColumnEnd: ['responsive'],
    gridColumnStart: ['responsive'],
    gridRow: ['responsive'],
    gridRowEnd: ['responsive'],
    gridRowStart: ['responsive'],
    gridTemplateColumns: ['responsive'],
    gridTemplateRows: ['responsive'],
    height: ['responsive'],
    hueRotate: ['responsive'],
    inset: ['responsive'],
    invert: ['responsive'],
    isolation: ['responsive'],
    justifyContent: ['responsive'],
    justifyItems: ['responsive'],
    justifySelf: ['responsive'],
    letterSpacing: ['responsive'],
    lineHeight: ['responsive'],
    listStylePosition: ['responsive'],
    listStyleType: ['responsive'],
    margin: ['responsive'],
    maxHeight: ['responsive'],
    maxWidth: ['responsive'],
    minHeight: ['responsive'],
    minWidth: ['responsive'],
    mixBlendMode: ['responsive'],
    objectFit: ['responsive'],
    objectPosition: ['responsive'],
    opacity: ['responsive', 'group-hover', 'focus-within', 'hover', 'focus'],
    order: ['responsive'],
    outline: ['responsive', 'focus-within', 'focus'],
    overflow: ['responsive'],
    overscrollBehavior: ['responsive'],
    padding: ['responsive'],
    placeContent: ['responsive'],
    placeItems: ['responsive'],
    placeSelf: ['responsive'],
    placeholderColor: ['responsive', 'dark', 'focus'],
    placeholderOpacity: ['responsive', 'dark', 'focus'],
    pointerEvents: ['responsive'],
    position: ['responsive'],
    resize: ['responsive'],
    ringColor: ['responsive', 'dark', 'focus-within', 'focus'],
    ringOffsetColor: ['responsive', 'dark', 'focus-within', 'focus'],
    ringOffsetWidth: ['responsive', 'focus-within', 'focus'],
    ringOpacity: ['responsive', 'dark', 'focus-within', 'focus'],
    ringWidth: ['responsive', 'focus-within', 'focus'],
    rotate: ['responsive', 'hover', 'focus'],
    saturate: ['responsive'],
    scale: ['responsive', 'hover', 'focus'],
    sepia: ['responsive'],
    skew: ['responsive', 'hover', 'focus'],
    space: ['responsive'],
    stroke: ['responsive'],
    strokeWidth: ['responsive'],
    tableLayout: ['responsive'],
    textAlign: ['responsive'],
    textColor: ['responsive', 'dark', 'group-hover', 'focus-within', 'hover', 'focus'],
    textDecoration: ['responsive', 'group-hover', 'focus-within', 'hover', 'focus'],
    textOpacity: ['responsive', 'dark', 'group-hover', 'focus-within', 'hover', 'focus'],
    textOverflow: ['responsive'],
    textTransform: ['responsive'],
    transform: ['responsive'],
    transformOrigin: ['responsive'],
    transitionDelay: ['responsive'],
    transitionDuration: ['responsive'],
    transitionProperty: ['responsive'],
    transitionTimingFunction: ['responsive'],
    translate: ['responsive', 'hover', 'focus'],
    userSelect: ['responsive'],
    verticalAlign: ['responsive'],
    visibility: ['responsive'],
    whitespace: ['responsive'],
    width: ['responsive'],
    wordBreak: ['responsive'],
    zIndex: ['responsive', 'focus-within', 'focus']
  }
}

Config di atas merupakan pengaturan variant bawaan Tailwind CSS. Jika ingin mengubah variant yang tersedia, kita bisa menyesuaikannya melalui file tailwind.config.js.

### Attributes
State variants adalah prefix pada Tailwind CSS yang digunakan untuk mengatur tampilan elemen berdasarkan kondisi tertentu. Prefix ini ditambahkan sebelum utility class.

Beberapa state variants yang tersedia, yaitu:

- hover: – Mengatur tampilan elemen saat kursor diarahkan ke elemen tersebut.
- focus: – Mengatur tampilan elemen saat elemen mendapatkan fokus.
- active: – Mengatur tampilan elemen saat sedang aktif, misalnya ketika tombol ditekan.
- group-hover: – Mengubah tampilan elemen anak ketika elemen induknya terkena hover.
- group-focus: – Mengubah tampilan elemen anak ketika elemen induknya mendapatkan fokus.
- focus-within: – Mengatur tampilan elemen ketika elemen tersebut atau salah satu elemen di dalamnya mendapatkan fokus.
- focus-visible: – Mengatur tampilan elemen ketika mendapatkan fokus melalui penggunaan keyboard.
- motion-safe: – Menerapkan utility ketika pengguna tidak mengaktifkan pengaturan pengurangan gerakan.
- motion-reduce: – Menerapkan utility ketika pengguna mengaktifkan pengaturan pengurangan gerakan.
- disabled: – Mengatur tampilan elemen ketika berada dalam kondisi nonaktif.
- visited: – Mengatur tampilan tautan yang sudah pernah dikunjungi.
- checked: – Mengatur tampilan radio button atau checkbox yang sedang dipilih.
- first: – Mengatur tampilan elemen yang menjadi anak pertama.
- last: – Mengatur tampilan elemen yang menjadi anak terakhir.
- odd: – Mengatur tampilan elemen yang berada pada urutan ganjil.
- even: – Mengatur tampilan elemen yang berada pada urutan genap.
### . Examples
### Contoh 1 – Hover

Mengubah warna latar belakang tombol ketika kursor diarahkan ke tombol.

HTML

<button class="bg-red-500 hover:bg-red-700">
  Hover me
</button>

### Contoh 2 – Focus

Memberikan efek ring pada input ketika elemen tersebut mendapatkan fokus.

HTML

<input class="focus:ring-2 focus:ring-blue-600">

### Contoh 3 – Active

Mengubah warna latar belakang tombol ketika tombol sedang ditekan.

HTML

<button class="bg-green-500 active:bg-green-700">
  Click me
</button>

### Contoh 4 – Disabled

Mengurangi tingkat transparansi tombol ketika tombol berada dalam kondisi nonaktif.

HTML

<button class="disabled:opacity-50" disabled>
  Submit
</button>

### Contoh 5 – Visited

Mengubah warna tautan ketika tautan tersebut sudah pernah dikunjungi.

HTML

<a href="#" class="text-blue-600 visited:text-purple-600">
  Link
</a>

### Security and Privacy
Pada materi ini tidak terdapat pembahasan khusus mengenai keamanan dan privasi. Materi lebih berfokus pada pengaturan tampilan elemen berdasarkan kondisi atau interaksi pengguna.
### Technical Summary
Tailwind CSS menyediakan state variants untuk mengatur tampilan elemen berdasarkan kondisi tertentu, seperti hover, focus, active, dan disabled.

State variants digunakan dengan menambahkan prefix sebelum utility class. Selain itu, pengguna dapat mengatur variant yang tersedia melalui bagian variants pada file tailwind.config.js.

Tailwind CSS juga memungkinkan pengguna membuat variant sendiri menggunakan directive @variants atau custom variant plugin.
### Specifications
Beberapa ketentuan penggunaan state variants pada Tailwind CSS, yaitu:
- State variant ditulis sebagai prefix sebelum utility class, contohnya hover:bg-red-700.
- Tidak semua variant tersedia secara default untuk setiap utility.
- Variant yang tersedia dapat diatur melalui file tailwind.config.js.
- State variant dapat digabungkan dengan responsive prefix, seperti sm:hover:bg-blue-500.
- Prefix responsive harus ditulis sebelum state variant.
- Custom variant dapat dibuat menggunakan @variants atau variant plugin.
- Variant motion-safe dan motion-reduce dapat digabungkan dengan responsive variant maupun variant lain, seperti hover.

### Compatibility (Kompatibilitas)
Pada materi ini, pembahasan kompatibilitas browser secara khusus terdapat pada variant focus-visible.
- Chrome, Edge, dan Firefox mendukung focus-visible secara native.
- Untuk mendapatkan dukungan browser yang lebih luas, diperlukan polyfill JavaScript dan PostCSS.
- Plugin PostCSS postcss-focus-visible harus diletakkan setelah Tailwind CSS dalam daftar plugin PostCSS.
- Pengaturan focus-visible juga dapat dilakukan melalui bagian variants pada tailwind.config.js.

Contoh konfigurasi PostCSS:

JavaScript

// postcss.config.js
module.exports = {
  plugins: {
    tailwindcss: {},
    'postcss-focus-visible': {},
    autoprefixer: {}
  }
}

### References
1. Hover, Focus, & Other States – Tailwind CSS v2
2. Configuring Variants – Tailwind CSS v2
3. Variants Directive – Tailwind CSS v2
4. Variant Plugins – Tailwind CSS v2
