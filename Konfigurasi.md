Konfigurasi utama pada AJN Framework adalah terletak pada security folder, setting website dan setting database. 

**1. Security Folder**

Yang dimaksud security folder disini adalah keamanan script website kita yang ketika di-copy paste langsung jalan, harus ada sedikit trik agar bisa running work. Dalam hal ini lokasi pengaturan folder ada di dua lokasi yakni

* File `.htacess`
* File `<project-folder>/_system/config/website.php`

**2. Database**

AJN Framework mendukung beberapa jenis database

* MySQL
* SQL Server (partial)
* SQLite (segera)

Agar project ANda terhubung dengan database, lakukan konfigurasi berikut

* File `<project-folder>/_system/config/database.php`