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
    menggunakan aplikasi edit text.![](https://user-images.githubusercontent.com/62317240/88475997-f7d49100-cf5e-11ea-81e3-503270eebcf6.PNG)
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
    * Bagian ini membahas tentang teknik impelentasi desain UI menggunakan material design. Bukalah file login.component.ts dan sesuaikan kode menjadi seperti berikut.

![](https://user-images.githubusercontent.com/62317240/88483601-13598f00-cf93-11ea-8778-82aad1463497.PNG)

Berikutnya bukalah file login.component.html lalu isilah dengan kode seperti berikut.

![](https://user-images.githubusercontent.com/62317240/88483655-71867200-cf93-11ea-9b67-3e6ab189e4b3.PNG)

Jangan lupa untuk menambahkan modul FormsModule pada app.module.ts agar [(ngModel)] dapat berjalan.

![](https://user-images.githubusercontent.com/62317240/88483675-a72b5b00-cf93-11ea-9796-a7e2ac9da88c.PNG)

Hasil perubahan kode diatas adalah sebagai berikut.

![](https://user-images.githubusercontent.com/62317240/88483799-739d0080-cf94-11ea-94c2-f00a49c2e073.PNG)

Coba ketikkan admin pada kolom username dan password sembarang lalu klik MASUK. Maka akan otomatis diarahkan ke halaman Aplikasi Produk.

![](https://user-images.githubusercontent.com/62317240/88484114-94665580-cf96-11ea-85c2-a8e6351d96f9.PNG)

Desain UI Aplikasi Produk

Bukalah file apliaksi-produk.component.css dan isi dengan kode berikut.

![](https://user-images.githubusercontent.com/62317240/88484873-2f156300-cf9c-11ea-93f0-2afb4076fd83.PNG)

Membuat desain card pada file aplikasi-produk.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu perlu menambahkan gambar dengan nama produk.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat. Setalah itu tambahkan menu Detail, Edit dan Delete dengan kode seperti berikut.

![](https://user-images.githubusercontent.com/62317240/88486463-d946b800-cfa7-11ea-930c-20f0112dde99.PNG)

Pastikan anda sudah melakukan import variabel MaterialDesign dan memasangnya pada aplikasi-produk.module.ts seperti pada langkah memasang UI design di Aplikasi Produk langkah sebelumnya.

Ketikkan perintah ng serve pada CMD untuk mengecek apakah ada script code yang error, jika muncul seperti gambar berikut maka berhasil di compiling.

![](https://user-images.githubusercontent.com/62317240/88405059-ef624600-cdf8-11ea-8b48-aba968b1efad.PNG)

Bukalah browser lalu ketikkan localhost:4200/aplikasi-produk maka akan menghasilkan tampilan seperti berikut dengan penambahan kode di langkah sebelumnya.

![](https://user-images.githubusercontent.com/62317240/88486886-31cb8480-cfab-11ea-8bb6-5c1dac189379.PNG)

Dialog Penambahan Produk

Membuat desain HTML untuk menambahkan produk baru. Pada file tambah-produk/tambah-produk.component.html buatlah kode HTML berikut.

![](https://user-images.githubusercontent.com/62317240/88487280-d77ff300-cfad-11ea-9edd-dfef8075d361.PNG)

Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file aplikasi-produk.component.ts.
Tambahkan perintah (click)="tambahProduk()" pada file aplikasi-produk.component.html untuk memanggil fungsi buatProduk() yang sudah dibuat pada langkah sebelumnya.

![](https://user-images.githubusercontent.com/62317240/88487324-4e1cf080-cfae-11ea-899e-610988db4a03.PNG)

Bukalah browser dan tampilan pada localhost:4200/aplikasi-produk lalu klik pada Tambah Produk maka akan muncul seperti gambar berikut.

![](https://user-images.githubusercontent.com/62317240/88487387-cdaabf80-cfae-11ea-90c4-6d3fd829ec6f.PNG)

Dialog Detail Produk

Tambahkan kode HTML berikut ini pada file detail-alamat.component.html seperti gambar berikut.
Tambahkan juga komponen DetailProdukComponent pada file aplikasi-produk.component.ts dan buat juga fungsi untuk membuka dialog seperti gambar berikut.

https://user-images.githubusercontent.com/62317240/88487401-ee731500-cfae-11ea-9acd-ea60e3bac842.PNG

Kemudian panggil fungsi detailProduk() melalui tombol DETAIL pada list menu di file aplikasi-produk.component.html.

![](https://user-images.githubusercontent.com/62317240/88487418-1c585980-cfaf-11ea-93a6-e5531820c5a2.PNG)

Bukalah browser lalu ketikkan localhost:4200/aplikasi-produk, setelah itu klik titik tiga di sebelah kanan lalu klik pada Detail maka akan muncul tampilan seperti gambar berikut.

![](https://user-images.githubusercontent.com/62317240/88487450-66d9d600-cfaf-11ea-8fb0-c1aaff524a43.PNG)

Membuat Dialog Konfirmasi Hapus Data

Membuat komponen dialog-konfirmasi menggunakan perintah ng g c aplikasi-produk/dialog-konfirmasi. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.

![](https://user-images.githubusercontent.com/62317240/88487469-8c66df80-cfaf-11ea-9648-f5e783968917.PNG)

Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file aplikasi-produk.module.ts. Kemudian import komponen DialogKonfirmasiComponent pada file aplikasi-produk.component.ts dan tambahkan fungsi untuk menampilkan dialog.

Pada file aplikasi-produk.module.ts dan aplikasi-produk.component.ts.

![](https://user-images.githubusercontent.com/62317240/88487501-c801a980-cfaf-11ea-9532-307e9fa36189.PNG)![](https://user-images.githubusercontent.com/62317240/88487500-c637e600-cfaf-11ea-8351-98b37737952d.PNG)
Kode untuk fungsi untuk menampilkan dialog pada file aplikasi-produk.component.ts.
Tambahkan kode HTML pada file dialog-konfirmasi.html.

![](https://user-images.githubusercontent.com/62317240/88487630-1cf1ef80-cfb1-11ea-862e-4acbcd575713.PNG)

Menambahkan fungsi konfirmasiHapus() pada file aplikasi-produk.component.html untuk memanggil tindakan hapus saat pengguna menekan tombol Delete seperti berikut.
Menambahkan fungsi konfirmasi() pada file dialog-konfirmasi.component.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.

![](![](https://user-images.githubusercontent.com/62317240/88487640-33984680-cfb1-11ea-9811-a5a8ad456f29.PNG))

Bukalah browser lalu ketikkan localhost:4200/aplikasi-produk, kemudian klik titik tiga disebelah kanan dan klik pada Delete maka akan muncul tampilan atau alert seperti gambar berikut.

![](https://user-images.githubusercontent.com/62317240/88487692-840fa400-cfb1-11ea-8f87-98cbacf224b8.PNG)

Membuat Rest-Api Menggunakan CodeIgniter 4
Membuat API menggunakan Codeigniter 4 Pada tahap ini pastikan PC/Komputer memiliki Apache web service dengan menggunakan aplikasi XAMPP yang dapat membantu membuat web service dengan mudah.

Untuk menampilkan data server buatlah database. Untuk melakukan hal ini, buatlah data dummy pada MySQL database. Buka aplikasi phpMyAdmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama aplikasi_produk dan buatlah tabel dengan nama admin.



Buatlah data sample dengan mengeksekusi kode SQL berikut INSERT INTO aplikasi_produk.admin (id, nama, merek, kode_produk, harga, tgl_kadaluarsa, deskripsi) VALUES (NULL, 'Ristra Med Soap', 'Ristra', 'SKR4189', '45000', '2022-12-22', 'Sabun pembersih wajah dengan formula pH balanced');.



Downloadlah Codeigniter 4 jika belum memilikinya, karena saya sudah mendownloadnya maka langsung esktrak folder yang sudah di download dan ganti nama folder dengan restapi dan pindahkan ke dalam folder xampp/htdocs.


Aturlah terlebih dahulu koneksi ke databasenya, pada file app/config/database.php. Pada database tersebut sesuaikan dengan nama database yang telah dibuat tadi yaitu aplikasi_produk.



Kemudian ubah nama file env menjadi .env dan ubah juga pada bagian CI_ENVIRONMENT = production menjadi CI_ENVIRONMENT = development untuk mengetahui error pada saat proses koneksi.



Kemudian buatlah file dengan nama aplikasiprodukModel.php pada folder app/Models seperti di bawah ini sesuaikan dengan isi tabel yang telah dibuat sebelumnya.



Selanjutnya membuat file pada folder Controller dengan nama file produk.php. Pada restful api ini memuat fungsi get/produk, get/produk/{id}, post/produk, put/produk/{id}, dan delete/produk/{id}.



Kemudian kita akan melakukan konfigurasi file app/Config/Routes.php menjadi seperti berikut.



Sebelum melakukan testing bukalah CMD terlebih dahulu, lalu masuk ke dalam folder xampp\htdocs\restapi kemudian ketikkan perintah php spark serve untuk menjalankan CI4 dan mendeteksi error pada isi kodingan di restapi.



Lalu cek pada browser dengan mengetikkan localhost:8080/produk jika muncul seperti berikut maka koneksi berhasil.


Selanjutnya kita akan melakukan testing melalui aplikasi POSTMAN, jika belum mempunyai maka downloadlah terlebih dahulu pada link https://www.postman.com dan sesuaikan dengan versi PC.

Pertama kita akan menampilkan seluruh isi database dengan menggunakan GET. Ketikan URL berikut pada kolom URL Postman https://localhost:8080/produk, pilih method GET, kemudian klik tombol Send. Apabila muncul tampilan seperti berikut maka status berhasil.



Kedua kita akan menampilkan data dari database sesuai id yang dipilih, karena di langkah sebelumnya isi table databasenya hanya satu data maka bisa menambahkan 1-2 data baru lagi guna untuk mengetes koneksi. Ketikan URL berikut pada kolom URL Postman https://localhost:8080/produk/3, pilih method POST, kemudian klik tombol SendApabila muncul tampilan seperti berikut maka status berhasil.


Ketiga kita akan menampilkan seluruh isi database dengan menggunakan POST. Ketikan URL berikut pada kolom URL Postman https://localhost:8080/produk lalu pilih method POST => Body => form-urlencoded => Masukan KEY dan VALUE => dan klik Send.Apabila muncul tampilan seperti berikut maka status berhasil.



Kemudian di cek dalam database apakah berhasil terjadi penambahan data. Jika berhasil maka akan bertambah seperti berikut pada baris ke empat.

Selanjutnya akan menampilkan data setelah di update dengan method PUT. Ketikan URL berikut pada kolom URL Postman https://localhost:8080/produk/1 lalu pilih method PUT => Body => form-urlencoded => Masukan KEY dan VALUE => dan klik Send. Maka akan muncul tampilan seperti berikut dengan mengupdate data yang ber id = 1.
Kemudian di cek dalam database apakah berhasil terjadi pengubahan data. Jika berhasil maka akan bertambah seperti berikut pada baris ke satu.



Terakhir kita akan menampilkan data setelah di hapus dengan method DELETE. Ketikan URL berikut pada kolom URL Postman https://localhost:8080/produk/3 lalu pilih method DELETE, kemudian klik Send.



Kemudian di cek dalam database apakah berhasil terjadi penghapusan data. Jika berhasil maka akan berkurang satu data dimana data yang dihapus adalah data yang ber id = 3.



Mengatur Koneksi HTTP Angular
Pertama, kita perlu untuk memasang modul HTTP pada file app.module.ts seperti tampak pada kode berikut.



Berikutnya adalah membuat file api.service.ts dengan menjalankan perintah ng g service api melalui CMD.



Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Ketikkan kode berikut ini pada file api.service.ts.



Membuat fungsi pada file api.service.ts. Perhatikan kode berikut.



Setelah itu, memanggil data pada server melalui komponen file aplikasi-produk.component.ts. Tambahkan kode berikut ini pada file aplikasi-produk.component.ts.

![92](https://user-images.githubusercontent.com/62317240/88637443-5bd49200-d0e4-11ea-9180-92abce5221b4.PNG)
Jalankan aplikasi Angular dan periksa halaman console pada browser, pastikan XAMPP sudah di start dan ketikkan Ctrl+Shift+I untuk membuka console. Fokus pada bagian Network dan ketika Ctrl+R lalu klik pada bagian status jika sukses maka akan muncul tulisan OK dan perhatikan gambar berikut.


