# MEMBUAT FRONTEND
  kita akan memulai dari membuat beberapa halaman/component pada angular,tampilan design dan UI
1. Membuat folder/projek angular
  *  pastikan sudah mendownload dan menginstall [Node js](https://nodejs.org/en/download/) dan [Angular](https://cli.angular.io/)
  *  kemudian open cmd/terminal ketik `ng new angular-login` untuk membuat projek angular.
![](https://user-images.githubusercontent.com/62319241/88667289-5dfe1700-d10b-11ea-9e0b-411f20159489.PNG)
  * kemudian dalam cmd silahkan masuk ke dalam folder projeck `cd xampp\htdocs\angular-login`, dan ketik `ng serve` untuk menghubungkan projeck dengan 
    server angular.![](https://user-images.githubusercontent.com/62319241/88667293-5fc7da80-d10b-11ea-8cbe-8d106adb13cc.PNG)
   * Sebelum memulai lebih lanjut untuk membuat aplikasi, terlebih dahulu kita harus paham struktur file pada Angular. Struktur file pada Angular adalah 
    sebagai berikut.

    1. app-routing-module.ts untuk mengatur navigasi.
    2. app.component.css untuk membuat style desain user interface
    3. app.component.html untuk membuat desain user interface.
    4. app.component.spec.ts
    5. app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
    6. app.module.ts adalah file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.
  * Memasang Template
    Menambahkan material desain ke dalam project Angular dengan perintah ng add @angular/material, untuk material desain dapat diakses melalui http://material.angular.io. Jika server sebelumnya masih berjalan, tekan Ctrl+C untuk menghentikan server Angular yang berjalan dan prosesnya seperti gambar berikut ini.
    ![](https://user-images.githubusercontent.com/62319241/88676962-e9c97080-d116-11ea-836c-c35cedf897d1.PNG)
  * Membuat Module
    untuk membuat aplikasi module maka buka cmd lalu ketik `ng d module aplikasi-produk`
   ![](https://user-images.githubusercontent.com/62317240/88475997-f7d49100-cf5e-11ea-81e3-503270eebcf6.PNG)