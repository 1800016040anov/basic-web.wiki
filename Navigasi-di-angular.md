## langkah langkah praktikum  membuat navigasi untuk aplikasi web menggunakan angular <br>
tujuan praktikum : kita akan membuat link dari url dari halaman utama untuk menampilkan beberapa konten dari halaman berikutnya <br>
bukalah cmd lalu cari folder simpanan project kemarin, kemudian tuliskan perintah ng serve <br>
https://user-images.githubusercontent.com/62321882/78122215-a3008e00-7436-11ea-90d0-9bba9bdb05f2.png <br>
kemudian tunggu hingga compilenya sukses , lalu anda dapat mengikuti instruksi berikutnya <br>

 kemudian buatlah halaman baru( ada 2 cara untuk membuat halaman baru) <br>
##>> melalui git bash (otomatis) 
-klik kanan pada folder project lalu klik git bash here  <br>
-kemudian tuliskan perintah  ng generate component page/nama halaman <br>
https://user-images.githubusercontent.com/62321882/78121993-5026d680-7436-11ea-93e2-344fcd7ae8fc.png <br>
-setelah itu setting route seperti gambar dibawah ini <br>
https://user-images.githubusercontent.com/62321882/78122428-f1ae2800-7436-11ea-99b7-f33a506e12a3.png<br>
dan untuk membuat penamaan link pada halaman utama dengan , masuk pada halaman app >> komponent.html lalu tuliskan perintah dibawah <br>
https://user-images.githubusercontent.com/62321882/78122618-376af080-7437-11ea-9016-771bae034a10.png <br>
maka hasilnya akan seperti dibawah ini <br>
(https://user-images.githubusercontent.com/62321882/78122702-536e9200-7437-11ea-8651-400f91eaa821.png <br>

##>> kemudian dengan cara  manual yakni : <br>
1.  masuk ke src>> app>> pages>> kemudian buat  folder baru <br>
2. buat file file yang diperlukan(copas dari halaman yang dibuat tadi)  yakni <br>
namafile.component.html  <br>
namafile.component.spec.ts <br>
namafile.component.ts <br>
namafile.component.css <br>
3.jika anda mencopy ubahlah ubahlah nama file hasil copyan  sesuai dengan nama filenya barunya baik itu nama class import component dsb <br>
4. kemudian setelah filenya siap ikuti langkah langkah diatas 
dan finish <br>
https://user-images.githubusercontent.com/62321882/78124274-a8aba300-7439-11ea-965e-5a9ef6a9d0c8.png <br>


kesimpulan tampilan page home merupakan hasil dari panggilan homecomponent.ts yang diatur oleh routing dari home component.ts ini mengambbil template dari homecomponent.html <br>