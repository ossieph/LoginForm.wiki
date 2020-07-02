Membuat Form Login

1. Pertama membuat database dengan nama tekweb, kemudian membuat tabel admin seperti gambar dibawah ini:


2. Kemuadian melakukan konfigurasi koneksi database pada framework CodeIgniter, dengan membuka file database.php yang ada pada direktori app/config 
   /database.php.


   Pada bagian hostname => 'localhost', username=>'root', password=>'', dan database=>'tekweb'

3. Selanjutnya membuat form login codeigniternya. Membuat file di dalam direktori app/controller kemudian diberi nama filenya dnegan login.php. 
   pada Controller ini yang berfungsi menampilakn  form login, verifikasi username dan password.



   Pada code diatas terdapat fungsi contract untuk menjalankan fungsi pertama pada saat class dijalankan, fungsi contract ini diaktifkan pada  
   direktori Model.
   Kemudian pada fungsi indexnya me-load fungsi dengan nama v_login.php. Pada file v_login.php ini yang menampilkan tampilan dari form login.

4. Membuat file v_login.php yang berada di direktori app/view dengan code seperti dibawah ini :



5. Kemudian membuat file m_login.php pada direktori app/models


6. Membuat halaman home, dengan cara membuat file admin.php terlebih dahulu pada direktori app/controller, codenya seperti gambar dibawah ini:



7. Selanjutnya membuat file v_admin.php di dalam direktori app/view karena pada function admin.php indexnya me-load file view dengan nama 
   v_admin.php.



8. Kemudian menjalankan form loginnta dengan mengetikkan link localhost/ossie/index.php/login kemudian mengisi username : wawa dan password : wawa 
   seperti gambar dibawah ini:


   Jika username dan password tersedia pada database yang dibuat diatas makan akan muncul halaman yang berisi "Login Berhasil" seperti gambar 
   dibawah ini:



9. Saat memasukan username dan password yang mana datanya tidak terdapat di database yang dibuat diatas maka akan muncul eror:




