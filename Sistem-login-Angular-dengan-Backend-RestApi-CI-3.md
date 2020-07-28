kali ini kita akan membuat sistem login yang backendnya diproses oleh RestApi CodeIgniter 3. untuk tool yang digunakan ada NodeJs, Angular dan Xampp.
1. pertama buka CMD Nodejs jalankan perintah **ng new Angular** kemudian pilih css, kenapa angular ? ini adalah nama projek saya. isi folder angular seperti ini 
![image](https://user-images.githubusercontent.com/62320775/88703158-8ea77600-d136-11ea-9c36-b58bc82320f7.png)

2. kemudian pindah ke folder Angular caranya **cd Angular** kemudian jalankan perintah **ng serve** ini berguna untuk developer agar bisa mengakses server angular atau menandakan bahwa sudah tersambung ke server angular.

3. selanjutnya kita perlu menambahkan UI, jalankan perintah **ng g c buku-alamat** , maka akan munul file seperti dibawah ini di dalam folder buku-alamat. peritah **ng g c buku-alamat** juga bisa di jalankan dengan versi panjangnya yaitu** "ng generate component ....... "**
![image](https://user-images.githubusercontent.com/62320775/88699499-a16b7c00-d131-11ea-8ccf-dbd961ba0ba5.png)

4. kita juga akan membuat UI untuk form Login, jalankan perintah **ng g c login** jika berhasil makan folder login akan berisi file berikut ini 
![image](https://user-images.githubusercontent.com/62320775/88700555-0ffd0980-d133-11ea-8611-dfbe55b2d103.png)

5. selanjutnya kita akan membuat komponen detail alamat, **caranya ng g c detail-alamat** ini kan menghasilkan folder dan isinya seperti dibawah ini 
![image](https://user-images.githubusercontent.com/62320775/88701697-9239fd80-d134-11ea-8568-da824ba0bc6d.png)

6. kita perlu membuat dialog konfirmasi, caranya ** ng g c dialog-konfirmasi** ini juga seara otomatis akan menambahkan folder dialog-konfirmasi dan sinya seperti berikut 
![image](https://user-images.githubusercontent.com/62320775/88702031-fa88df00-d134-11ea-848a-bba99ad0a111.png)

7. kemudian buat komponen tambah alamat, **caranya ng g c tambah-alamat** isi foldernya seperti ini 
![image](https://user-images.githubusercontent.com/62320775/88702300-57849500-d135-11ea-87e0-992f60499996.png)

8. kemudian buat folder material caranya sama seperti sebelumnya, dan buat file didalamnya bernama material.ts 

9. kemudian buat komponen service api ,**_ ng g c service api_** pastikan hasilnya seperti berikut ini 
![image](https://user-images.githubusercontent.com/62320775/88702560-afbb9700-d135-11ea-96a7-aa28578e72a9.png)

10. kemudian buka file app.module.ts dan impor material desain yang akankita gunakan , jalankan seperti kode dibawah ini 
![image](https://user-images.githubusercontent.com/62320775/88703335-c6aeb900-d136-11ea-81a0-2d3a5e42e9b8.png)
![image](https://user-images.githubusercontent.com/62320775/88703374-d4fcd500-d136-11ea-916a-d34126a49a30.png)

11. kita juga perlu mengimport komponen yang akan kita gunakan ini di file material.ts , jalankan kode dibawah ini 
![image](https://user-images.githubusercontent.com/62320775/88703629-24db9c00-d137-11ea-8cf4-717989bea694.png)
![image](https://user-images.githubusercontent.com/62320775/88703691-39b82f80-d137-11ea-99a8-da4722056455.png)

12. kemudian kita kan membuat halaman untuk buku-alamat yang akan ditampilkan di home, buka file buku-alamat.coumponent.html anda dapat mencarinya di folder buku-alamat. dan ketik kode dibawah ini 
![image](https://user-images.githubusercontent.com/62320775/88704329-2194e000-d138-11ea-89f5-d34dce54cc52.png)
kemudian kita perlu mengatur cssnya buka file buku-alamat.coumponent.css ketik kode dibawah ini
![image](https://user-images.githubusercontent.com/62320775/88704516-60c33100-d138-11ea-93b0-ec959f0a95fd.png)

13. agar bisa melakukan perintah CRUD kita perlu melakukan konfigurasi 












 
