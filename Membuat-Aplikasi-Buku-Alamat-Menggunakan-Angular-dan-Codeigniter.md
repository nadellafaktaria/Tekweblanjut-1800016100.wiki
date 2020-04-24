LANGKAH-LANGKAH 
1. Instal terlebih dahulu NodeJS dan Angular.
2. Untuk membuat project baru Angular, bukalah Command Prompt (CMD) lalu ketikkan ng new buku-alamat. Pada saat akan 
   proses pembuatan project akan muncul pertanyaan Would you like to add Angular routing? (y/N) maka ketik y lalu enter 
   untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.
3. kemudian akan muncul pertanyaan .(setiap muncul pertanyaan tekan y lalu 
   enter). pilih CSS lalu tekan enter kembali.
   ![image](https://user-images.githubusercontent.com/62317603/80213577-9224f000-8663-11ea-8429-cc2e4f8faef1.png)
4. Selanjutnya masukan kedalam folder aplikasi Angular dengan menggunakan perintah cd buku-alamat dan untuk menjalankan 
   project maka gunakan perintah ng serve seperti pada gambar berikut.
   ![5](https://user-images.githubusercontent.com/62317603/80211518-14131a00-8660-11ea-8a6a-610ee82971e7.PNG)
5. Struktur file pada Angular adalah sebagai berikut.
   app-routing-module.ts untuk mengatur navigasi.
   app.component.css untuk membuat style desain user interface
   app.component.html untuk membuat desain user interface.
   app.component.spec.ts
   app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
   app.module.ts adalah file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan 
   component yang digunakan.
6. lalu berikutnya untuk Memasang Template sebagai berikut;
   Menambahkan material desain ke dalam project Angular dengan perintah ng add @angular/material, untuk material desain 
   dapat diakses melalui http://material.angular.io.
   Menambahkan material desain ke dalam project Angular dengan perintah ng add @angular/material, untuk material desain 
   dapat diakses melalui http://material.angular.io.
   ![ng add 1](https://user-images.githubusercontent.com/62317603/80213431-5b4eda00-8663-11ea-8fcb-42f227d9dfc4.PNG)
7. Memasukkan modul suatu komponen material desain kedalam modul app.module.ts dengan cara membuka file app.module.ts pada 
   Notepad++ lalu import komponen modul material desain seperti pada script program berikut.
   ![app module](https://user-images.githubusercontent.com/62317603/80213855-0495d000-8664-11ea-9475-1d87841946ce.PNG)
8. Selanjutnya Modul komponen Toolbar telah di import pada tahap pertama. Selanjutnya adalah men-import komponen material 
   desain kedalam file app.component.html (buka melalui Notepad++).
   ![app component](https://user-images.githubusercontent.com/62317603/80214281-c4831d00-8664-11ea-9f58-1eb61b2fa180.PNG)
9. Membuat Toolbar sebagai berikut;
   Bukalah file app.component.css pada Notepad++ kemudian tambahkan script.
   ![app compontCSS](https://user-images.githubusercontent.com/62317603/80215142-2d1ec980-8666-11ea-9550-03648d6b7a9d.PNG)
   berikutnya tanambahkan didalam modul yaitu komponen Button pada file app.module.ts  
   ![image](https://user-images.githubusercontent.com/62317603/80215225-4cb5f200-8666-11ea-97f0-125ed12046a8.png)
   lalu tambahkan juga Menambahkan komponen Button pada file app.component.html didalam Toolbar .
   ![image](https://user-images.githubusercontent.com/62317603/80215284-65bea300-8666-11ea-9d14-f571068cb4ef.png)
10.Membuat Card Daftar Alamat Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah 
   Card, List, Icon, dan Button.
   app.module.ts
   ![image](https://user-images.githubusercontent.com/62317603/80215483-bafab480-8666-11ea-8e70-73ff546292bf.png)
11.untuk membuat membuat desain card pada file app.component.html
    ![app component 4](https://user-images.githubusercontent.com/62317603/80215645-07de8b00-8667-11ea-88ee- 
    3dc3c4ae1432.PNG)
12. Selanjutnya menambahkan CSS pada file app.component.css.
    ![app comCSS 2](https://user-images.githubusercontent.com/62317603/80215804-48d69f80-8667-11ea-98ce-2d546aeb1ea1.PNG)
13. Membuat list menu sebagai berikut;
    Menambahkan kode pada file app.module.ts
    ![app module 2](https://user-images.githubusercontent.com/62317603/80215985-92bf8580-8667-11ea-8ac4-e7006147aa62.PNG)
14.Menambahkan kode pada file app.component.html
   ![app component 4](https://user-images.githubusercontent.com/62317603/80216147-cc908c00-8667-11ea-894c- 
   a5a1d5c72621.PNG)
15.menampilan pada localhost:4200
   ![aa](https://user-images.githubusercontent.com/62317603/80216287-06fa2900-8668-11ea-89c5-fa30aa4ae1b7.PNG)
16. Selanjutnya Dialog Penambahan Alamatsebagai berikut;
    ![app module 4](https://user-images.githubusercontent.com/62317603/80217021-3493a200-8669-11ea-9c09-00361ae38b40.PNG)
17. Membuat component baru untuk membuat desain dialog.
    buka CMD ;
    ![ng generate comporate tambah-alamat](https://user-images.githubusercontent.com/62317603/80216808-d5ce2880-8668-11ea- 
    87ee-1a246acbbc80.PNG)
    Tambahkan komponen pada atribut EntryComponents yang ada pada file app.module.ts 
    ![app module 5](https://user-images.githubusercontent.com/62317603/80216529-5d676780-8668-11ea-8d90-8b092a7c3db7.PNG)
    Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut.
    ![tambah-alamat component html 18](https://user-images.githubusercontent.com/62317603/80217259-9b18c000-8669-11ea- 
    9a84-07f6d011619f.PNG)
    selanjutnya menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.
    ![image](https://user-images.githubusercontent.com/62317603/80217451-ea5ef080-8669-11ea-93a3-34c8c4ac01cd.png)
    Kemudian tambahkan perintah (click)="tambahAlamat()" pada file app.component.html untuk memanggil fungsi buatAlamat()
    ![image](https://user-images.githubusercontent.com/62317603/80217586-272ae780-866a-11ea-8eca-45c536e46271.png)
18. lalu cek kembali tampilan pada localhost:4200 seperti gambar berikut.
    ![aa2](https://user-images.githubusercontent.com/62317603/80217737-678a6580-866a-11ea-9e3a-6291b31b72b9.PNG)
19. Membuat Dialog Detail Alamat sebagai berikut ;
    cek kembali di cmd apakah terjadi eror atau tidak pada kodingan sebagai berikut;
    ![image](https://user-images.githubusercontent.com/62317603/80217886-9c96b800-866a-11ea-9720-4e0ade48b31f.png)
    setelah itu tambahkan kode HTML berikut ini pada file detail-alamat.component.html 
    ![image](https://user-images.githubusercontent.com/62317603/80218129-fe572200-866a-11ea-8d74-7fec0d69bd0c.png)
    Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts.
    ![image](https://user-images.githubusercontent.com/62317603/80218232-1af35a00-866b-11ea-93b8-6abb59e25b51.png)
    Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.
    ![image](https://user-images.githubusercontent.com/62317603/80218547-876e5900-866b-11ea-8330-3dbeba2e10ef.png)
20. selanjutnya Membuat Dialog Konfirmasi Hapus Data
    Buatlah komponen dialog-konfirmasi menggunakan perintah ng g c dialog-konfirmasi. 
    ![image](https://user-images.githubusercontent.com/62317603/80218756-c8666d80-866b-11ea-9ac4-420bf3c4bda1.png)
    Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.
    ![image](https://user-images.githubusercontent.com/62317603/80219050-36129980-866c-11ea-97aa-e8e26a2b1e7a.png)
    selanjutnya import komponen DialogKonfirmasiComponent pada file app.component.ts dan tambahkan fungsi untuk 
    menampilkan dialog.
    ![image](https://user-images.githubusercontent.com/62317603/80219069-3b6fe400-866c-11ea-8364-b53e442789c3.png)
    Tambahkan kode HTML pada file dialog-konfirmasi.html.
    ![image](https://user-images.githubusercontent.com/62317603/80219199-5a6e7600-866c-11ea-9589-fee29302d543.png)
    ![image](https://user-images.githubusercontent.com/62317603/80219225-60fced80-866c-11ea-8b21-5799fd55f82f.png)
    sehingga tampilan nya akan berubah sebagai berikut 
    ![image](https://user-images.githubusercontent.com/62317603/80219414-999cc700-866c-11ea-9330-7de2f67016ee.png)
21. Membuat API menggunakan Codeigniter dan disarankan menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat 
    digunakan untuk keperluan pembuatan API. Unduh file dari repositori github 
    https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada 
    XAMPP. Ubah nama folder menjadi rest-api.
22. Mengatur Koneksi HTTP Angular Sekarang kita tinggalkan dulu aplikasi API Codeigniter.
    ![image](https://user-images.githubusercontent.com/62317603/80219538-d10b7380-866c-11ea-9c3a-0d23722152e3.png)
    ![image](https://user-images.githubusercontent.com/62317603/80219620-eed8d880-866c-11ea-8fa1-83c281480d6f.png)
    ![image](https://user-images.githubusercontent.com/62317603/80219638-f5ffe680-866c-11ea-8606-7140b3d79029.png)
    ![image](https://user-images.githubusercontent.com/62317603/80219681-0617c600-866d-11ea-97ef-e7891965210b.png)
    ![image](https://user-images.githubusercontent.com/62317603/80219722-13cd4b80-866d-11ea-8cb5-499c60956d7d.png)
23. Untuk Menampilkan Data Server sebagai berikut ;
    Buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. 
    Buatlah database baru dengan nama buku_alamat.
    ![image](https://user-images.githubusercontent.com/62317603/80220003-6c9ce400-866d-11ea-8bfd-d2f97b1b9956.png)
    ![gg](https://user-images.githubusercontent.com/62317603/80220169-a53cbd80-866d-11ea-9cdf-1e5b63cf20ca.PNG)
    ![image](https://user-images.githubusercontent.com/62317603/80220264-c2718c00-866d-11ea-931e-eda32a8eb23d.png)
24. Menampilkan Data pada Aplikasi Angular
    ![image](https://user-images.githubusercontent.com/62317603/80220367-e503a500-866d-11ea-90f4-1fd533295848.png)
    ![image](https://user-images.githubusercontent.com/62317603/80220380-eaf98600-866d-11ea-9f98-695709d63a21.png)
    ![image](https://user-images.githubusercontent.com/62317603/80220402-f5b41b00-866d-11ea-915c-7ac16fe989f7.png)
25. Menambahkan Data Baru
    ![image](https://user-images.githubusercontent.com/62317603/80220495-1ed4ab80-866e-11ea-8add-8f8fc92c316f.png)
    ![image](https://user-images.githubusercontent.com/62317603/80220510-2431f600-866e-11ea-8d2f-2885c4cfaa0b.png)
    ![image](https://user-images.githubusercontent.com/62317603/80220526-2d22c780-866e-11ea-9fd5-7b43ce5a1420.png)
    ![image](https://user-images.githubusercontent.com/62317603/80220564-3b70e380-866e-11ea-910e-4189e9eb62b8.png)
26. Membuat List Daftar Alamat Otomatis Diperbaru
    ![image](https://user-images.githubusercontent.com/62317603/80220665-60fded00-866e-11ea-8893-157944818937.png)
27. Menampilkan Data
    ![image](https://user-images.githubusercontent.com/62317603/80220732-7d018e80-866e-11ea-92b9-b0976cd79ada.png)
    ![image](https://user-images.githubusercontent.com/62317603/80220951-c8b43800-866e-11ea-8e4d-56aa482a1a70.png)
    ![image](https://user-images.githubusercontent.com/62317603/80220972-d23da000-866e-11ea-8a3f-ad82d58ee763.png)
28.Menghapus Data
   ![image](https://user-images.githubusercontent.com/62317603/80221084-fd27f400-866e-11ea-97fa-66228dd525d8.png)
29. Mendistribusikan Aplikasi ke Website sebagai berikut;
    Jalankan perintah ng build --base-href ./. Perintah tersebut akan menciptakan folder dist pada proyek Angular.
    ![image](https://user-images.githubusercontent.com/62317603/80221216-29dc0b80-866f-11ea-8f84-5f546c6f12ce.png)
   File-file dibawah ini merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya 
   web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada 
   Xampp. Pastikan nama folder pada htdocs adalah buku-alamat.
   ![image](https://user-images.githubusercontent.com/62317603/80221280-3fe9cc00-866f-11ea-8125-4c85e84968ef.png)

SEKIAN TERIMAKASIH :)