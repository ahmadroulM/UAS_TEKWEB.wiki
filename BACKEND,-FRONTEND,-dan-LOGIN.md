# MEMBUAT APLIKASI ANGULAR
  kita akan memulai dari membuat beberapa halaman/component pada angular,tampilan design dan UI
1. **Membuat folder/projek angular**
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
  * **Memasang Template**
    Menambahkan material desain ke dalam project Angular dengan perintah ng add @angular/material, untuk material desain dapat diakses melalui http://material.angular.io. Jika server sebelumnya masih berjalan, tekan Ctrl+C untuk menghentikan server Angular yang berjalan dan prosesnya seperti gambar berikut ini.
![](https://user-images.githubusercontent.com/62319241/88676962-e9c97080-d116-11ea-836c-c35cedf897d1.PNG)
  * **Membuat Module**
    untuk membuat aplikasi module maka buka cmd lalu ketik `ng d module aplikasi-produk`, maka akan menunjukan hasil sebagai berikut jika di buka 
    menggunakan aplikasi edit text.
![](https://user-images.githubusercontent.com/62317240/88475997-f7d49100-cf5e-11ea-81e3-503270eebcf6.PNG)
  * **Membuat Halaman Baru**
    1. buka file projek-uas lalu open terminal di dalam folder tersebut , ketik `ng g c login` untuk menambah folder login seperti gambar berikut.
![](https://user-images.githubusercontent.com/62317240/88476103-d6c07000-cf5f-11ea-910c-93601ea012a5.PNG)
    2. buka file tersebut menggunakan aplikasi edit text.
![](https://user-images.githubusercontent.com/62317240/88476113-f788c580-cf5f-11ea-8324-8d7dc1dd07be.PNG)
    3. membuat halaman baru untuk halaman utama aplikasi-produk. Jalankan perintah ng g c aplikasi-produk, perintah ini membuat komponen baru yang secara otomatis akan masuk kedalam modul AplikasiProdukModule. Sesuai dengan desain yang akan dibuat, terdapat dua halaman untuk aplikasi-produk yaitu tambah-produk dan detail-produk.Untuk menambahkan halaman tambah-produk dan detail-produk silahkan tambahkan menggunakan cmd dengan perintak `ng g c aplikasi-produk/tambah-produk` dan `ng g c aplikasi-produk/detail-produk.`
![](https://user-images.githubusercontent.com/62317240/88476144-4c2c4080-cf60-11ea-9d57-ac45c472f113.PNG)
    4. Agar kita tidak menyisipkan perintah import yang terlalu banyak dan berulang-ulang,maka kita perlu membuat file khusus untuk memasang material 
      desain yang nantinya dapat di masukkan kedalam modul-modul yang kita buat.
       * Buatlah folder dalam app dengan nama material lalu didalamnya buatlah file bernama material.ts dan isi dengan kode seperti ini
![](https://user-images.githubusercontent.com/62317240/88476353-f0fb4d80-cf61-11ea-8d76-b3b8cd3b4353.PNG)
       * Buka file app.module.ts dan import modul-modul material design.
![](https://user-images.githubusercontent.com/62317240/88476452-a201e800-cf62-11ea-993a-d9382ce96bfe.PNG)
       * Lakukan hal serupa untuk modul AplikasiProdukModule agar komponen material desain dapat berjalan disemua file yang telah di import. Tambahkan 
         entryComponents dengan TambahProdukComponent dan DetailProdukComponent.
![](https://user-images.githubusercontent.com/62317240/88477076-4c7c0a00-cf67-11ea-909b-8449eec458ca.PNG)
  * **Mengatur Routing**
    * buka file **app.component.html** , dalam hal ini file HTML merukan badan utama dalam pembentukan suatu projek ini. koding sebagai berikut
![](https://user-images.githubusercontent.com/62317240/88479031-a7692d80-cf76-11ea-8b50-c2f4f0c3cb9b.PNG)
    * buka file **app.routing-module.ts** sesuaikan kode tersebut dengan projek yang akan di bikin.
![](https://user-images.githubusercontent.com/62317240/88479069-ed25f600-cf76-11ea-86f1-ae748f7e1f3a.PNG)
    * Karena router ini dimasukkan dalam module AppModule maka itu artinya halaman **login.component.html** akan ditampilkan didalam yang berada didalam 
     **app.component.ts**. Jalankan aplikasi maka muncul tampilan berikut.
![](https://user-images.githubusercontent.com/62317240/88479333-8a355e80-cf78-11ea-8a4e-c90290d8ae34.PNG)
  * **Mengatur aplikasi routing**
     * Buka file **app-routing.module.ts** dan sesuaikan kode .
![](https://user-images.githubusercontent.com/62317240/88479534-f2387480-cf79-11ea-9596-c004bb6688fd.PNG)
     * Tambahkan router pada AplikasiProdukModule. Buka file aplikasi-produk/aplikasi-produk.module.ts dan sesuaikan kode.
![](https://user-images.githubusercontent.com/62317240/88479752-a2f34380-cf7b-11ea-9839-a4cb0c52478c.PNG)
    *  Update file aplikasi- produk.module.ts menjadi seperti berikut.
![](https://user-images.githubusercontent.com/62317240/88480230-f3b86b80-cf7e-11ea-9737-c21425946239.PNG)
    * Update file aplikasi-produksi.component.html dengan kode berikut.
![](https://user-images.githubusercontent.com/62317240/88481446-c0c5a600-cf85-11ea-88ab-6f720225ad27.PNG)
    * Akses path **localhost:4200/aplikasi-produk** maka akan muncul tampilan berikut.
![](https://user-images.githubusercontent.com/62317240/88481799-bdcbb500-cf87-11ea-8a1a-4aa8eab64c4d.PNG)
 * **Mendesign UI login**
    * 