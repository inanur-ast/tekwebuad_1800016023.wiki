**## Membuat Navigasi Angular**

1.Pertama buka cmd kemudian masuk pada folder yang sudah dibuat kemarin “tekweb”, kemudian ketikan ng serve untuk membuka web localhost:4200.
2.Setelah itu ketikan “ ng generate component pages/home”.

![1](https://user-images.githubusercontent.com/62318055/77916218-ed60fe00-72c2-11ea-95d2-63e55ec44543.PNG)

3.Membuat link URL yang kan digunakan untuk mengarahkan ke halam yang akan dibuat nanti.
![3](https://user-images.githubusercontent.com/62318055/77916151-d02c2f80-72c2-11ea-9c08-fb274d3a16a8.PNG)
![2](https://user-images.githubusercontent.com/62318055/77916160-d3272000-72c2-11ea-80ae-77750ec68f91.PNG)

4.Kemudian ketikkan “ng generate component pages/home”.lalu di folder tekweb-src-app akan ada tambahan folder yaitu home.

![4](https://user-images.githubusercontent.com/62318055/77916165-d5897a00-72c2-11ea-89d5-b5625b21b6ee.PNG)

5.Membuat atau mengatur routing di app-routing-module.ts dengan menambahkan codingan pada app-routing-module.ts 

![5](https://user-images.githubusercontent.com/62318055/77916068-b25eca80-72c2-11ea-90fa-9bb1e3d9344b.PNG)

sehingga nanti ketika home diklik akan muncul tampilan dari home-component.html pada browser tampilannya yaitu :

![6](https://user-images.githubusercontent.com/62318055/77917134-5a28c800-72c4-11ea-984c-efd3d99e64d1.png)

6.Kemudian membuat router untuk mengarahkan HOME dan STUDENT ke halamanya masing-masing. Kemudian tambahkan StudentComponent pada app-routing-module.ts dan app-module.ts

![7](https://user-images.githubusercontent.com/62318055/77917402-bbe93200-72c4-11ea-9b0d-0d1ed934bdab.png)

![8](https://user-images.githubusercontent.com/62318055/77917517-db805a80-72c4-11ea-9adc-a46f9591bf6f.png)

sehingga nanti ketika Student diklik akan muncul tampilan dari student-component.html pada browser tampilannya yaitu :

![9](https://user-images.githubusercontent.com/62318055/77917662-0b2f6280-72c5-11ea-92f4-d6b53c0b0667.png)

7.Setelah itu tambahkan “routerLinks = “ “ pada file halaman-utama.html bagian home dan student sehingga nanti ketika link HOME dan STUDENT di klik dapat langsung berubah.

![10](https://user-images.githubusercontent.com/62318055/77917813-35812000-72c5-11ea-8cd9-6409ef07dcdd.png)

8.Membuat folder lagi “ ng generate component pages/teacher”

![11](https://user-images.githubusercontent.com/62318055/77916148-cefb0280-72c2-11ea-86bd-b27b14dcf676.PNG)

9.Setelah itu, tambahkan link URL pada halaman-utama.html untuk TEACHER.

![12](https://user-images.githubusercontent.com/62318055/77916057-affc7080-72c2-11ea-969f-8b983d12cec5.PNG)

10.Kemudian membuat router untuk mengarahkan TEACHER ke halamanya . Kemudian tambahkan TeacherComponent pada app-routing-module.ts dan app-module.ts

![13](https://user-images.githubusercontent.com/62318055/77916048-ad9a1680-72c2-11ea-8623-643a56943269.PNG)

![14](https://user-images.githubusercontent.com/62318055/77918142-acb6b400-72c5-11ea-9a81-622661f263b8.PNG)

sehingga nanti ketika Teacher diklik akan muncul tampilan dari teacher-component.html pada browser tampilannya yaitu :

![15](https://user-images.githubusercontent.com/62318055/77916215-eb973a80-72c2-11ea-9cea-ff18ad375678.PNG)
