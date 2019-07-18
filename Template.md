Secara default AJN Framework memiliki template standar, yakni `default`, jika ingin membuat template baru silahkan ikuti tutorial berikut.

1. Buat folder baru di `_template`, misalnya `mytemplate`
2. Buat file di folder yang tadi kita buat (`_template/mytemplate`): `header.php`, `footer.php`
3. Buat folder untuk menyimpan assets template di folder yang tadi kita buat (`_template/mytemplate`): `images`, `css` dan `js` (boleh ditambahkan yang lainnya, misal `fonts` atau yang lainnya sesuai kebutuhan)

File `header.php` dan `footer.php` akan otomatis di-load ketika memanggil modul, jadi gambarannya kira-kira seperti berikut.

-------- konten header.php
======== modul
-------- konten footer.php

Terakhir ubah seting `_system/config/website.php` dengan mengubah nilai `$conf['template']` menjadi nama folder temmplate baru kita (dalam contoh tadi, `mytemplate`)

Note:
* Jika menggunakan ekstensi `.htm`,  maka file `header.php` dan `footer.php` tidak akan di-load (hanya modul saja)
* Jika mengguakan ekstensi `.json` otomatis file akan terdeteksi sebagai mime `application/json`
* Jika mengguakan ekstensi `.xml` otomatis file akan terdeteksi sebagai mime `text/xml`
* Jika mengguakan ekstensi `.xls` otomatis file akan terdeteksi sebagai mime `application/vnd.ms-excel`