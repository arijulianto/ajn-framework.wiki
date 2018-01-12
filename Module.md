**Penting:**

**Membuat module = bikin folder baru + minimal ada file index.php**

`http://localhost/sitename/module/slug1/slug2/slug3/slugX[.html] (ekstensi optional)`

untuk `slug1`, `slug2`, `slug3`, dst pemanggilannya :=> `$slug1`, `$slug2`, `$slug3`, dst (pasti keluar)

Misal bikin module karyawan, cukup bikin folder `karyawan `dan buat sebuah file `index.php` di dalamnya, maka sudah bisa dipanggil di URL `http://domain/myweb/karyawan`

Jadi untuk pemanggilan link-link kebawahnya semua dikontrol di file `index.php` dengan melakukan include file. Berikut adalah beberapa pola URL dari sebuah module (dari sebuah web yg disimpan di folder `myweb`)

a. http://domain/myweb/module

b. http://domain/myweb/module/slug

c. http://domain/myweb/module/slug.html

d. http://domain/myweb/module/slug.(htm|xml|json)

**Keterangan**

pola a) adalah memanggil modul utama (file `index.php`)
pola b) memanggil file `index.php` juga. Naah `slug `disini tidak dibatasi kedalamannya, bisa `str1/str2/str3` dst bahkan diujungnya bisa dikasih 4 ekstensi:

* `.html` adalah ekstensi default URL dimana keberadaan ekstensi .html ini opsional alias tidak berpengaruh apa-apa, dalam hal ini pola b) dan c) adalah sama saja
* `.htm` adalah ekstensi untuk file HTML standalone tanpa memanggil header dan footer
* `.xml` adalah ekstensi untuk file XML
* `.json` adalah ekstensi untuk file JSON

Jadi ada 3 ekstensi file web service yaitu `htm`, `xml `dan `json`. Ketiganya cara buatnya sama yakni

**`ekstensi.namaSlug1.php`**

contoh: 
* `json.data.php` maka memanggilnya [http://domain/myweb/module/data.json](#)
* `htm.print.php` maka memanggilnya [http://domain/myweb/module/print.htm](#)
* `xml.display.php` juga memanggilnya [http://domain/myweb/module/display.xml](#)

yang unik adalah ketika kita menambahkan slug (sampai kedalaman berapapun) dapat langsung dipanggil. Contoh

**`http://domain/myweb/module/data/detail/123.json`**

dari sini kita ambil bagiannya saja

`module/data/detail/123.json`

Penjelasan cara memanggil bagian-bagiannya adalah seperti berikut

**Bagian                   Keterangan & Cara Panggil di PHP**

module	=>   nama modulnya (panggil dengan variabel constata `MODULE`) 

data 	=>   $slug1

detail 	=>   $slug2

123 	=>   $slug3

.json 	=>   ekstensi ($ext) 

Untuk slug ketika tambah lagi slash apaapun maka panggil saja `$slug4`, `$slug5` dst

Untuk membuat web service (JSON dan XML), data harus berupa array, dan lakukan echo dengan function `array2json($array) `atau `array2xml($array)`.

Contoh:

`echo array2json($output);`

atau (agar JSON tampil pretty)

`echo array2json($output, true);`

