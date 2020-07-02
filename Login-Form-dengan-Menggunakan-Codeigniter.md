Membuat Form Login

1. Pertama membuat database dengan nama tekweb, kemudian membuat tabel admin seperti gambar dibawah ini:
  
  

2. Kemuadian melakukan konfigurasi koneksi database pada framework CodeIgniter, dengan membuka file database.php yang ada pada direktori app/config 
   /database.php.

   ![1](https://user-images.githubusercontent.com/62318886/86310207-a844c300-bc47-11ea-9c3f-a5c1319a0530.PNG)

   Pada bagian hostname => 'localhost', username=>'root', password=>'', dan database=>'tekweb'

3. Selanjutnya membuat form login codeigniternya. Membuat file di dalam direktori app/controller kemudian diberi nama filenya dnegan login.php. 
   pada Controller ini yang berfungsi menampilakn  form login, verifikasi username dan password.

   ![4](https://user-images.githubusercontent.com/62318886/86310074-60be3700-bc47-11ea-964f-9d2a3c041145.PNG)

   ![5 1](https://user-images.githubusercontent.com/62318886/86310076-6287fa80-bc47-11ea-92b7-c62b102fcb89.PNG)

   Pada code diatas terdapat fungsi contract untuk menjalankan fungsi pertama pada saat class dijalankan, fungsi contract ini diaktifkan pada  
   direktori Model.
   Kemudian pada fungsi indexnya me-load fungsi dengan nama v_login.php. Pada file v_login.php ini yang menampilkan tampilan dari form login.

4. Membuat file v_login.php yang berada di direktori app/view dengan code seperti dibawah ini :

   ![6](https://user-images.githubusercontent.com/62318886/86310293-e3df8d00-bc47-11ea-9f6d-03f97cbddd0e.PNG)

5. Kemudian membuat file m_login.php pada direktori app/models

   ![7](https://user-images.githubusercontent.com/62318886/86310295-e5a95080-bc47-11ea-9615-6efe3f0a5d38.PNG)

6. Membuat halaman home, dengan cara membuat file admin.php terlebih dahulu pada direktori app/controller, codenya seperti gambar dibawah ini:

  ![8](https://user-images.githubusercontent.com/62318886/86310299-e6da7d80-bc47-11ea-8180-298aa2b8982a.PNG)

7. Selanjutnya membuat file v_admin.php di dalam direktori app/view karena pada function admin.php indexnya me-load file view dengan nama 
   v_admin.php.

   ![9](https://user-images.githubusercontent.com/62318886/86310301-e80baa80-bc47-11ea-98ba-509e2371ea35.PNG)

8. Kemudian menjalankan form loginnya dengan mengetikkan link localhost/ossie/index.php/login kemudian mengisi username : wawa dan password : wawa 
   seperti gambar dibawah ini:

   ![10](https://user-images.githubusercontent.com/62318886/86310385-27d29200-bc48-11ea-96a5-48045f66873d.PNG)

   Jika username dan password tersedia pada database yang dibuat diatas makan akan muncul halaman yang berisi "Login Berhasil" seperti gambar 
   dibawah ini:

   ![11](https://user-images.githubusercontent.com/62318886/86310387-2903bf00-bc48-11ea-8894-26dbd6e186fc.PNG)

9. Saat memasukan username dan password yang mana datanya tidak terdapat di database yang dibuat diatas maka akan muncul eror:

   ![12](https://user-images.githubusercontent.com/62318886/86310390-2b661900-bc48-11ea-8e68-bd63c96b16eb.PNG)

   ![13](https://user-images.githubusercontent.com/62318886/86310392-2c974600-bc48-11ea-9569-26973ff0cde0.PNG)

 

