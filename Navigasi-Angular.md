# Langkah-langkah membuat Navigasi Angular

Pastikan PC anda telah terinstall nodejs,angular, dan git.

1. Buat komponen dengan perintah ng **generate component pages/praktikum1** praktikum2, dan praktikum 3.
   ![(1)ng g component prak123](https://user-images.githubusercontent.com/62320758/78166230-a61b6e80-7476-11ea-8fbb-b5d46ca48bf6.PNG)

2. Cek dalam folder src->app dst. maka akan muncul folder tambahan yang tadi telah dibuat
   ![(1)](https://user-images.githubusercontent.com/62320758/78166530-24781080-7477-11ea-99df-08fda8bbe51d.PNG)

3. Lalu buka **app-routing.module.ts .** tampilannya sepertiberikut :
   ![(3) app-rouitng-module-ts](https://user-images.githubusercontent.com/62320758/78166852-a9fbc080-7477-11ea-88c5-4cf23685fd4f.PNG)

   * lalu tambahkan import folder yang telah dibuat, copy dari **apss.module.ts** lalu paste seperti berikut:
   ![(5)app-module-ts](https://user-images.githubusercontent.com/62320758/78168503-4030e600-747a-11ea-8e07-382a1ac7d29f.PNG)
   ![(4)+app-routing-module-ts](https://user-images.githubusercontent.com/62320758/78168313-ea5c3e00-7479-11ea-9a85-2cbb0b3d06d2.PNG)

5. Lalu buka halaman utama yang telah kita buat.
![(6)](https://user-images.githubusercontent.com/62320758/78168817-bfbeb500-747a-11ea-9d88-c7a748f6885a.PNG)

6. Tambahkan routerLink

   seperti tampilan berikut : 

   ![(7)](https://user-images.githubusercontent.com/62320758/78168849-cc430d80-747a-11ea-82e3-282918c575da.PNG)

7. Tambahkan navigasi untuk kembali dengan menambahkan <a href="" routerLink="/">Kembali</a>
	<router-outlet></router-outlet> diakhir html, tampilannya seperti berikut:

   ![(8)](https://user-images.githubusercontent.com/62320758/78168933-e11fa100-747a-11ea-9468-26a8507e3c8f.PNG)

8. Edit masing-masing halaman agar terlihat perbedaannya
   ![prak1](https://user-images.githubusercontent.com/62320758/78169334-6905ab00-747b-11ea-8e22-25e4ea31254f.PNG)
   ![prak3](https://user-images.githubusercontent.com/62320758/78169339-6b680500-747b-11ea-96ec-f72d75c9fc3e.PNG)
   ![prrak2](https://user-images.githubusercontent.com/62320758/78169341-6c993200-747b-11ea-84b5-967a96b82341.PNG)

9. Jalankan https://localhost:4200/ pada browser, tampilannya seperti berikut:

   ![Uploading halaman-utamafiks.PNG…]()
   ![hal1prak1](https://user-images.githubusercontent.com/62320758/78169067-0f04e580-747b-11ea-96c2-0452e7087c1e.PNG)
   ![hal2prak2](https://user-images.githubusercontent.com/62320758/78169075-11673f80-747b-11ea-8c41-7c48830904f9.PNG)
   ![hal3prak3](https://user-images.githubusercontent.com/62320758/78169086-13c99980-747b-11ea-9829-08ca722a7f0b.PNG)
   ![kembali](https://user-images.githubusercontent.com/62320758/78169418-8cc8f100-747b-11ea-8592-456529609ab4.PNG)


10. Lakukan push ke github, 
   ![git init](https://user-images.githubusercontent.com/62320758/78169544-c1d54380-747b-11ea-954a-9592875a755c.PNG)
   ![git status](https://user-images.githubusercontent.com/62320758/78169557-c568ca80-747b-11ea-8fc8-2fb8dcd93a5d.PNG)

11. Tampilannya akan seperti berikut
    ![FIX](https://user-images.githubusercontent.com/62320758/78177047-aec87080-7487-11ea-89e2-870a8c13897d.PNG)






