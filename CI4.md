1. Download terlebih dahulu Framework CI4. Setelah selesai download Framework CI4, kemudian pindahkan file pada xampp dan htdocs.

![1](https://user-images.githubusercontent.com/62318365/86524528-dcb5ba80-bea5-11ea-92a4-3f09fa4dbda3.PNG)

2. Membuka cmd, ketik perintah c:\xampp\php\php spark serve  untuk mengetes hasil instalasi framework CI4. Seperti berikut ini :

![2](https://user-images.githubusercontent.com/62318365/86525555-d1b55700-beb2-11ea-9dd0-48686c2703bd.PNG)

3. Hasil install

![3](https://user-images.githubusercontent.com/62318365/86525596-56a07080-beb3-11ea-889e-7152e20afbaf.PNG)

4. Membuat database yang bernama ci, dan membuat tabel user yang berisi kolom username dan password.

![4](https://user-images.githubusercontent.com/62318365/86525630-dcbcb700-beb3-11ea-839c-ddc140608c7b.PNG)

5. Mengisi pada kolom email dan password.

![5](https://user-images.githubusercontent.com/62318365/86525785-cadc1380-beb5-11ea-8c86-c63826f868d8.PNG)

6. Membuka folder ci4app-app-Config, kemudian pada file App.php di edit.

![6](https://user-images.githubusercontent.com/62318365/86525817-3b833000-beb6-11ea-8c74-7889384cfcae.PNG)

![7](https://user-images.githubusercontent.com/62318365/86525852-74230980-beb6-11ea-93a4-6215c28bc8c4.PNG)
7. Mengedit file Database.php

![8](https://user-images.githubusercontent.com/62318365/86525881-c532fd80-beb6-11ea-859b-b09e34021bc5.PNG)

8. Mengubah nama file env menjadi (.env)

![9](https://user-images.githubusercontent.com/62318365/86525902-1cd16900-beb7-11ea-90f2-3163192f1f25.PNG)

9. Membuat file login.php , untuk tampilan awal login.

![13](https://user-images.githubusercontent.com/62318365/86531764-3f32a900-beee-11ea-8c90-0706da7fcef0.PNG)

10. Membuat file My_user pada folder Models. Kemudian isi file tersebut seperti berikut :

![14](https://user-images.githubusercontent.com/62318365/86532313-32fd1a80-bef3-11ea-8f20-632223b62b84.PNG)

11. Membuat file Controllers bernama Login.php , pada folder Controllers

![15](https://user-images.githubusercontent.com/62318365/86532885-6641a880-bef7-11ea-9d11-9b7864b754f5.PNG)

12. Membuat file user_form pada folder Views, yang berisi koding boostrap

![16](https://user-images.githubusercontent.com/62318365/86532530-faf6d700-bef4-11ea-9e38-8e47eff004de.PNG

13. Membuat login form pada file user_form

![17](https://user-images.githubusercontent.com/62318365/86533691-0d750e80-befd-11ea-980d-42c75b94aaa8.PNG)

14. Hasilnya 

![18](https://user-images.githubusercontent.com/62318365/86532868-48744380-bef7-11ea-9cfe-7dd8b6a5d873.PNG)

15. Membuat fungsi login_action, berguna untuk mencocokan isi database dengan inputan.

![19](https://user-images.githubusercontent.com/62318365/86533682-ecacb900-befc-11ea-976f-fc33cb05f2fe.PNG)

16. Membuat file user_views pada folder Views, yang berfungsi untuk tampilan setelah login berhasil

![20](https://user-images.githubusercontent.com/62318365/86534446-b6723800-bf02-11ea-89bc-3814a7bf1a45.PNG)

17. Membuat Controllers user.php

![21](https://user-images.githubusercontent.com/62318365/86534644-19180380-bf04-11ea-99f2-d972d2d2760c.PNG)

18. Memberikan alert pada login form, apabila menginputkan email dan password salah.

![22](https://user-images.githubusercontent.com/62318365/86534987-4a460300-bf07-11ea-9929-4df1e46c3f84.PNG)

19.Hasil setelah login

![23](https://user-images.githubusercontent.com/62318365/86869656-264e1180-c101-11ea-807c-0ca63f747cd6.PNG)




