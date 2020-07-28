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

13. agar bisa melakukan perintah CRUD kita perlu melakukan konfigurasi dengan cara membuat fungsi pemanggilannya , lakukan seperti kode dibawah ini

![image](https://user-images.githubusercontent.com/62320775/88705204-653c1980-d139-11ea-8498-07f78852f008.png)
![image](https://user-images.githubusercontent.com/62320775/88705270-7c7b0700-d139-11ea-9d56-ee5b650aaa9c.png)
![image](https://user-images.githubusercontent.com/62320775/88705303-86046f00-d139-11ea-98dd-e887d8bf6264.png)

14. kemudian kita lakukan konfigurasi di komponen detail-alamat, buka file detail-alamat.coumponent.html lakukan konfigurasi seperti di bawah ini, anda dapat menemukan file ini di folder detail-alamat.
![image](https://user-images.githubusercontent.com/62320775/88705629-02974d80-d13a-11ea-9558-27864b171150.png)

15. kita perlu melakukan konfigurasi di file dialog-konfirmasi.coumponent.html , lakukan seperti dibawah ini
![image](https://user-images.githubusercontent.com/62320775/88705834-44c08f00-d13a-11ea-8319-8b0deb7dcf59.png)

16. lakukan juga konfigurasi di file dialog-konfigurasi.coumponent.ts , lakukan seperti dibawah ini
![image](https://user-images.githubusercontent.com/62320775/88706022-7df8ff00-d13a-11ea-9d86-a19ae9a29481.png)

17. kemudain kita akan melakukan konfigurasi di form login yaitu fungsi validasi user, jika terdaftar dalam database maka akan diarahkan ke home, pertama buka file login.coumponent.html, lakukan seperti dibawah ini
![image](https://user-images.githubusercontent.com/62320775/88706235-c9131200-d13a-11ea-971e-1bbc54fada78.png)

18. kemudian kita lakukan konfigurasi di fungsi tambah-alamat , buka file tambah-alamat.coumponent.html, buat seperti dibawah ini
![image](https://user-images.githubusercontent.com/62320775/88706627-50f91c00-d13b-11ea-95f4-b5936dc92462.png)
![image](https://user-images.githubusercontent.com/62320775/88706735-71c17180-d13b-11ea-951c-eba410407375.png)

19. lakukan konfigurasi di file tambah-alamat.coumponent.ts
![image](https://user-images.githubusercontent.com/62320775/88706856-a1707980-d13b-11ea-99c9-95c2af2f3365.png)

20. selanjutnya kita akan melakukan konfigurasi di file api.service.ts , lakukan seperti di bawah ini
![image](https://user-images.githubusercontent.com/62320775/88707046-e4325180-d13b-11ea-99f2-fa697bf9962a.png)

21. kemudian kita konfigurasi di file app-routing.module.ts ini berguna agar user dapat berpindah halaman , ketik kode dibawah ini
![image](https://user-images.githubusercontent.com/62320775/88707411-64f14d80-d13c-11ea-931c-c9a0d011c115.png)
![image](https://user-images.githubusercontent.com/62320775/88707442-6f134c00-d13c-11ea-88c9-8b2abbcc6e95.png)

22. kita lakukan perobaan apakah semua sudah berjalan dengan baik , kita akan mengakses localhost jadi pastikan xampp anda berjalan , angular akan berjalan dengan port 4200 . masukan url berikul di web broswer anda http://localhost/login hasilnya seperti berikut .
![image](https://user-images.githubusercontent.com/62320775/88707785-f1037500-d13c-11ea-83c3-3888e48d0b3f.png)

## **membuat Rest-api dengan CodeIgniter 3 **

23. kita akan membutuhkan tool seperti CodeIgniter dan database, untuk databse kita dapat membuatnya dengan akses localhost/phpmyadmin/ , tentunya sudah menyalakan xampp . buat database bernama **buku-alamat ** kemudian buat tabel dengan nama **alamat** untuk tabel alamat masukan kolom-kolom seperti dibawah ini .

![image](https://user-images.githubusercontent.com/62320775/88708435-d7166200-d13d-11ea-8c7f-b7195f9ec8ca.png)

24. kemudian buat Rest Api , anda dapat mendownload CodeIgniter 3 disitus resmi nya , akses link berikut : https://codeignter.com/download
 setelah berhasil mendownload ekstra file tersebut, buat folder baru dalam htdocs bernama 'admin' kemudian pindah folder angular kedalan folder 'admin' , kemudain file Codeigniter tadi juga dipindah ke folder admin dan rename menjadi rest-api .

![image](https://user-images.githubusercontent.com/62320775/88708972-ac78d900-d13e-11ea-92f3-08b53b1bafc3.png)

25. kemudian kita perlu melakukan konfigurasi agar dapat memanggil database buku-alamat yang kita buat tadi, buka file databse.php dan ubah seperti dibawah ini . fle berada di admine -> rest-api -> aplication -> config
![image](https://user-images.githubusercontent.com/62320775/88709133-ea75fd00-d13e-11ea-93ff-7f6918bb1afd.png)

kemudian edit file autoload.php menjadi seperti berikut 

![image](https://user-images.githubusercontent.com/62320775/88709417-4a6ca380-d13f-11ea-8caf-25e9ddc08927.png)

26. kemudian buat file Api.php dan simpan di folder controller, Api.php berfungsi untuk menghubungkan projek buku-alamat ke database, agar bisa melakukan perintah CRUD . ketik kode berikut ini

![image](https://user-images.githubusercontent.com/62320775/88709706-bbac5680-d13f-11ea-89ad-70f0cc5e7051.png)
![image](https://user-images.githubusercontent.com/62320775/88709741-c6ff8200-d13f-11ea-8fbd-3d634b0bee64.png)

27. kemudian lakukan perobaan dengan menambahkan data 
![image](https://user-images.githubusercontent.com/62320775/88709949-0fb73b00-d140-11ea-91f2-e41bee620b61.png)

fungsi menambahkan data berhasil menambahkan data

![image](https://user-images.githubusercontent.com/62320775/88710143-6886d380-d140-11ea-8b10-cce4e12bb824.png).

28. Detail Alamat

![image](https://user-images.githubusercontent.com/62320775/88711076-cff15300-d141-11ea-9b9c-91603bc252e7.png)

29. hapus data

![image](https://user-images.githubusercontent.com/62320775/88711186-016a1e80-d142-11ea-8ffb-235dd7ef1b58.png)















 
