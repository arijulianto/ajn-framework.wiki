Untuk tahapan instalasi. Silahkan lakukan clone atau download master project AJN Framework di Github.

## Installasi AJN Framework
* Download framework versi terbaru di [sini](https://github.com/arijulianto/ajn-framework/archive/master.zip)
* Extract `ajn-framework-master.zip` ke folder yang diinginkan (htdocs atau www atau lokasi lain yang diinginkan)
* Atau dengan clone `git clone https://github.com/arijulianto/ajn-framework.git`
* Ubah <project-folder> dengan nama folder sesuai nama folder project (ketika tahap development selesai)

## Setting Website
**1. `.htaccess` file**
```
RewriteBase /<project-folder>/
```
Ubah file `.htaccess` pada baris `RewritePath` ubah `ajn-framework` dengan nama folder sesuai project Anda.

Note: Jika disimpan di root utama (public_html atau htdocs atau www atau yang lainnya) cukup gunakan `/` pada `RewritePath`, misalnya seperti berikut
```
RewriteBase /myweb/
```
**2. `website.php` file**
```
define('SITE_DIR', '<project-folder>');
```
Buka file `<project-folder>/_system/config/website.php` dan ganti <project folder> dengan nama folder yang diinginkan, misalnya menjadi seperti berikut
```
define('SITE_DIR', 'myweb');
```

## Database
Buka file`<project-folder>/_system/config/database.php`
```
// The name of the database
define('DB_NAME', '');

// database username
define('DB_USER', 'root');

// database password
define('DB_PASSWORD', '');

// hostname
define('DB_HOST', 'localhost');

// database type
define('DB_TYPE', 'mysql');
```

Note:
* `DB_NAME`: nama database yang akan digunakan. Harap isi dengan `''` jika tidak ingin melakukan koneksi ke database (website statis)
* `DB_USER`: username untuk login (otentifkasi) ke database
* `DB_PASSWORD`" password dari username login database
* `DB_HOST`: server database yang digunakan (`localhost` untuk database MySQL, IP Address untuk remote database)
* `DB_TYPE`: tipe database yang akan digunakan (pilihan `mysql` untuk MySQL, `sqlsrv` untuk SQL Server)

Done. Website sudah ready ^_^
