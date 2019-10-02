Di AJN Framework, bekerja dengan web service (REST API) sangatlah simple dan fleksibel. 
Format yang Didukung

Format file yang didukung dalam web service di AJN Framework adalah:

1. JSON
1. XML
1. Excel (XLS File)

**Bagaimana Membuatnya?**

Untuk bekerja di webservice sangat mudah. Berikut adalah tahapan pembuatan file web service (API).

1. Tentukan di modul mana akan dibuat, missal modul `api`
1. Tentukan path untuk membuat file webservice termasuk jenisnya (jenis disimpan di ekstensi)
1. File fisik web service menggunakan `slug1`, jadi kalua URL web service yang kita buat memiliki path yang cukup dalam, fie web service yang dibaca adalah `slug1`

Contoh:

(a)  http://domain/api/siswa.json

(b)  http://domain/api/siswa/123.json

Kedua link api di atas mempunyai 2 fungsi berbeda. Untuk contoh (a) digunakan untuk mengambil data siswa, adapun yang (b) untuk melihat detail siswa dengan id `123`. Meskipun secara pola URL berbeda, tapi pada intinya akan memanggil file yang sama, yakni `json.siswa.php`.

Dengan kata lain untuk membuat web service cukup membuat sebuah file baru dengan nama

`extensi.namafileslug1.php`

Pola ini berlaku untuk kedalaman slug berapapun, semisal `http://domain/myweb/api/service/data/siswa/12345678.json`. Tetap saja file web servicenya adalah `json.service.php`. Namun terkait web service yang terbagi-bagi dalam sub, buat saja pengecekan kondisi di dalam file web service yang akan memanggil file lain.

**Apa Bisa Membuat Web Service Otomatis?**

Web Service otomatis? Tentu saja bisa, yang penting sudah mengaktifkan seting database maka web service otomatis langsug bisa dipakai.

Berikut adalah aturan untuk web service otomatis

### http://domain/module/data.json

**_GET (Request Method GET)_**

Akan menampilkan semua field yang ada di table/view `view_module`, `tbl_module`, atau `module`. Adapun parameter yang berlaku di request ini adalah

* **fields** : digunakan untuk filter field apa saja yang diambil

Gunakan dash ( - ) sebagai pengganti as.

Contoh: http://domain/siswa/data.json?fields=nis,nama,gender

* **params** : digunakan untuk filter kondisi query (where)

Simbol yang berlaku:

- `:` untuk pengganti  `=` 

Contoh: http://domain/siswa/data.json?params=nis:123

- `??` untuk `AND`

Contoh: http://domain/siswa/data.json?params=nis:123??kelas:2a

- `//` untuk `OR`

Contoh: http://domain/siswa/data.json?params=nis:123//nama:ari
* **group** : digunakan untuk grouping data (group by)

Contoh: http://domain/siswa/data.json?group=kelas
* **sort** : digunakan untuk mengurutkan data (order by)

Contoh: http://domain/siswa/data.json?sort=kelas-ascending,nama-ascending
* **count** : digunakan untuk menampilkan jumlah data yang ditampilkan (limit)

Contoh: http://domain/siswa/data.json?count=10

* **format** : melakukan formatting terhadap data.

Format yang didukung:

- `date(format--field_tanggal)` : format menggunakan format PHP

- `number(field_number[,*ndec])` : akan diformat menjadi format angka Indonesia

**_POST (Request Method POST)_**

Digunakan untuk melakukan input/tambah data baru. Adapun parameter yang dikirim sebagai POST data adalah sesuai nama field di tabel

### http://domain/module/post.json

**_POST (Request Method POST)_**

Digunakan untuk melakukan input/tambah data baru ke table `module`. Adapun parameter yang dikirim sebagai POST data adalah sesuai nama field di tabel

### http://domain/siswa/id/123.json

**_GET (Request Method GET)_**

Mengambil data dari table `siswa `yang id nya `123 `(field id harus “id” diikuti nama table, dalam kasus ini idsiswa)

_PUT (Request Method PUT)_

Melakukan update table `siswa `yang id nya `123`, adapun data yang diupdate adalah yang dikirim pada request data PUT

**_DELETE (Request Method DELETE)_**

Menghapus data dari table `siswa `yang id nya `123`

### http://domain/siswa/data/nis/123.json

**_GET (Request Method GET)_**

Mengambil data dari table `siswa `yang nis nya `123 `(field id harus “id” diikuti nama table, dalam kasus ini idsiswa)

**_PUT (Request Method PUT)_**

Melakukan update table `siswa `yang nis nya `123`, adapun data yang diupdate adalah yang dikirim pada request data PUT

**_DELETE (Request Method DELETE)_**

Menghapus data dari table `siswa `yang nis nya `123`

Catatan: nis adalah field yang ada didalam table siswa, silahkan diganti sesuai kebutuhan
