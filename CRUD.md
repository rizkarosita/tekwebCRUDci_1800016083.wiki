### Pada pembuatan kali ini kita menggunakan Bootstrap dan JQuery agar tampilan lebih rapi. Langkah-langkah yang harus dilakukan yaitu:

#### Menyiapkan apa yang dibutuhkan

1. Menyiapkan CodeIgniter 4 yang sudah di download kemarin dan namai folder tersebut dengan nama **Login - CRUD** Di dalam folder tersebut sudah terdapat fungsi-fungsi Login. Jadi jika ingin dicek maka dengan url localhost:8080/user

   ![image](https://user-images.githubusercontent.com/62317649/87430315-3e48f800-c60f-11ea-9c51-8b61a8bf2cd6.png)

2. Menyiapkan JQuery v3.4.1 bisa pakai yang online dengan link https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.11.2/css/all.min.css . Karena kita akan menggunakan JQuery secara online jadi tidak perlu untuk di download.

3. Menyiapkan Bootstrap v4.4.x. bisa pakai yang online dengan link https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css . Karena kita akan menggunakan JQuery secara online jadi tidak perlu untuk di download.

#### Membuat fungsi untuk menampilkan data dari database

1. Kita akan gunakan project yang kemarin, jadi langkah selanjutnya dengan membuat file baru dengan nama *User_login.php* di App/Controllers

   ![image](https://user-images.githubusercontent.com/62317649/87495657-1f347f80-c67c-11ea-8d37-d30f5358f739.png)

2. Setelah itu kita juga membuat file baru di folder App/Models berikan nama file *User_model.php*

   ![image](https://user-images.githubusercontent.com/62317649/87495788-6cb0ec80-c67c-11ea-8b0f-3e0dfad2a7e1.png)

3. Kemudian buat file baru di folder App/Views berikan nama file tersebut *User_views.php*

   ![image](https://user-images.githubusercontent.com/62317649/87495893-aa157a00-c67c-11ea-9a4e-9276441bfff0.png)

4. Jika sudah kita buka file *User_login.php* di App/Controllers dan diisikan code seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/87500291-4db75800-c686-11ea-8c05-afe99463e0b0.png)

   ![image](https://user-images.githubusercontent.com/62317649/87500330-61fb5500-c686-11ea-9bb6-6df3fd1f809e.png)

   Untuk method $data = array( ...  yang berisikan 'email','password','firstname','lastname' itu merupakan isi dari database yang sudah dibuat minggu lalu yang sedikit ada perubahan, jadi pada *array(* diisikan sesuai dengan isi database masing-masing.

5. Selanjutnya kita buka file *User_model.php* untuk diisikan code seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/87499225-eac4c180-c683-11ea-9280-264a9a72dc58.png)

   Code di atas terdapat beberapa fungsi untuk melakukan proses CRUD. Seperti **public function getUser()** fungsi untuk mendapatkan data dari sebuah database, **public function saveUser($data)** fungsi untuk menyimpan sebuah data nantinya, **public function updateUser($data, $id)** fungsi untuk memperbarui data yang telah ditambahkan atau dikurangi, dan **public function deleteUser($id)** fungsi untuk menghapus sebuah data.

6.  Lalu kita buka file *User_views.php* untuk diisikan code seperti di bawah ini

    ![image](https://user-images.githubusercontent.com/62317649/87501996-b274b180-c68a-11ea-9fbe-4f93de62abf5.png)

    Untuk tampilan dibagian header, sedangkan di bawah ini tampilan untuk menampilkan isi database

    ![image](https://user-images.githubusercontent.com/62317649/87502102-ed76e500-c68a-11ea-8afe-a5be1b5c0075.png)

    Di bawah ini tampilan untuk *Add User*

    ![image](https://user-images.githubusercontent.com/62317649/87502195-2c0c9f80-c68b-11ea-9a19-fdff58ff86b3.png)

    ![4](https://user-images.githubusercontent.com/62317649/87502384-a3423380-c68b-11ea-9f1b-c893af76ec48.PNG)

    Di bawah ini tampilan untuk *Edit User*

    ![image](https://user-images.githubusercontent.com/62317649/87502440-c4a31f80-c68b-11ea-9dfd-f3fb4b0a3cf7.png)

    ![5](https://user-images.githubusercontent.com/62317649/87502523-f320fa80-c68b-11ea-826a-961d666118fa.PNG)

    Di bawah ini tampilan untuk *Delete User*

    ![image](https://user-images.githubusercontent.com/62317649/87502575-0f249c00-c68c-11ea-870f-ef77d618ea54.png)

    Di bawah ini tampilan untuk get edit dan get delete

    ![image](https://user-images.githubusercontent.com/62317649/87502681-6460ad80-c68c-11ea-8824-7ade80d1de0a.png)

  