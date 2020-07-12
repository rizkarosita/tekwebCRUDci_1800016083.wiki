### Mengatur Database

1. Buka SQLyog, kemudian buka database yang telah dibuat dalam pembuatan Login kemarin. Lalu *alter table* user untuk mengedit yang perlu kita tambahkan dalam pengaturan database kali ini. Kita tambahkan kolom nama *user_id*,*user_name*, dan *user_email*

   ![image](https://user-images.githubusercontent.com/62317649/87248067-95b95d80-c481-11ea-8219-851d9158751c.png)

2. Kemudian kita isikan 3 kolom baru tersebut seperti di bawah ini, lalu jangan lupa untuk simpan/save

   ![1](https://user-images.githubusercontent.com/62317649/87248213-7838c380-c482-11ea-9e0d-19c2ad928ce8.PNG)

3. Setelah itu download bootstrap untuk tampilan data dari database lebih rapi. Jika sudah ekstrak file tersebut dan paste dalam folder *public*. Tidak lupa dengan JQuery yang juga di simpan dalam folder *public*

    ![image](https://user-images.githubusercontent.com/62317649/87248838-06627900-c486-11ea-9da7-f0aa024216d2.png)

### Membuat fungsi untuk menampilkan data

1. Kita buka kembali file *my_user* berada di App/Models dan tambahkan beberapa code seperti di bawah ini yang memiliki fungsi untuk menampilkan data yang ada di database.

   ![image](https://user-images.githubusercontent.com/62317649/87248286-ec736700-c482-11ea-865a-ea4f8f36c266.png)

2. Jika sudah, kita buka file *User.php* pada App/Controllers. Lalu ubah code **public function index()** sebelumnya menjadi seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/87248681-feeea000-c484-11ea-8c17-6da58d13cc60.png)

3. Lalu kita membuat file aru di dalam folder *Views* dengan nama **user_view.php** yang erisikan code seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/87248933-432e7000-c486-11ea-9dc1-3a5b8b0eaa4a.png)