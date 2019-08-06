# Database

Database yang digunakan di AJN Framework sudah menggunakan konsep OOP menggunakan PDO. Adapun beberapa database yang didukung diantaranya:

* MySQL
* SQLite
* SQL Server (partial)
* PostreSQL (segera)

Adapun penggunaannya dijelaskan seperti berikut

**_Raw Query_**

```
$db->query("SQL Query seperti SELECT INSERT UPDATE DELETE");
```

Format di atas hanya akan menjalankan SQL Query. Adapun query yang dimaksud berupa query SELECT, UPDATE, INSERT dan DELETE.

_Menampilkan Data Hasil Query (Single Data)_

```
$data = $db->query("SELECT iduser, nama, gender, alamat from tbl_user WHERE iduser='7'")->result();
```

Output berupa array (1 dimensi) untuk hasil 1 row saja (jika hasil lebih dari 1 row akan diambil yg pertama saja). Contoh output:

```
[
    iduser: 7,
    nama: "Ari Julianto", 
    gender: "L"
]
```

_Menampilkan Data Hasil Query (Multi Data)_

```
$data = $db->query("SELECT iduser, nama, gender, alamat from tbl_user")->results();
```

Output berupa array (multi dimensi) untuk hasil lebih dari 1 row. Contoh output:

```
[
  [
      iduser: 2,
      nama: "Andi Rahman", 
      gender: "L"
  ], 
  [
      iduser: 11,
      nama: "Yuli Andriani", 
      gender: "P"
  ] 
]
```

Perlu dicatat, untuk hasil query (output), bisa dikeluarkan dengan menambahkan method:

`result()` jika output yang diambil hanya satu (hasil query hanya 1 row, jika lebih diambil yang pertama)

`results()` untuk output hasil query lebih dari 1 data (banyak data)

**_Insert_**

_Insert 1 Data_

```
$newID = $db->insert('table', [array_data])->getLastInsertId();
```

`array_data` merupakan array dari data yg akan diinsert dgn format: key sebagai nama field,  value sebagai data yang disimpannya

Output berupa integer dari ID yang baru diinsert. Contoh format `array_data`
```
[
    nama: "Dian Anic", 
    gender: "P"
]
```

Contoh output format: `22`

_Insert Banyak Data Sekaligus_

```
$newID = $db->insertBatch('table', [array_data2])->getAllLastInsertId();
```

Output berupa array yang berisi array bernilai id sebanyak data yg diinsert. Contoh format `array_data2`:

```
[
  [
    nama: "Dian Anic", 
    gender: "P"
  ],
  [
    nama: "Indri Rahmani", 
    gender: "P"
  ], 
  [
    nama: "Andre Rahayu", 
    gender: "L"
  ]
]
```

Contoh output hasil insert:

```
[23, 24, 25]
```

**_Update_**

```
$cek = $db->update('table', [array_data], [array_where])->affectedRows();
```

Outputnya berupa integer yang menunjukkan jumlah data yang berhasil di-update

**_Delete_**

```
$del = $db->delete('table', [array_data], [array_where])->affectedRows();
```

Outputnya berupa integer yang menunjukkan jumlah data yang berhasil di-hapus

Untuk Update dan Delete, `array_where` bersifat opsional, namun ingat dengan MENGHAPUS TANPA WHERE AKAN MENGHAPUS SELURUH DATA di tabel tang dipilih. Adapun untuk format `array_data` sama seperti pada Insert, yakni key sebagai nama field dan value sebagai data yang disimpannya
