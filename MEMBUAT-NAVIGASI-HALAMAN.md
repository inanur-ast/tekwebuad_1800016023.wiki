**## Membuat Navigasi Angular**

1.Pertama buka cmd kemudian masuk pada folder yang sudah dibuat kemarin “tekweb”, kemudian ketikan ng serve untuk membuka web localhost:4200.
2.Setelah itu ketikan “ ng generate component pages/home”
![https://user-images.githubusercontent.com/62318055/77916218-ed60fe00-72c2-11ea-95d2-63e55ec44543.PNG](1)


3.Membuat link URL yang kan digunakan untuk mengarahkan ke halam yang akan dibuat nanti.




4.Kemudian ketikkan “ng generate component pages/home”.lalu di folder tekweb-src-app akan ada tambahan folder yaitu home.


5.Membuat atau mengatur routing di app-routing-module.ts dengan menambahkan codingan pada app-routing-module.ts 

sehingga nanti ketika home diklik akan muncul tampilan dari home-component.html pada browser tampilannya yaitu :


6.Kemudian membuat router untuk mengarahkan HOME dan STUDENT ke halamanya masing-masing. Kemudian tambahkan StudentComponent pada app-routing-module.ts dan app-module.ts



sehingga nanti ketika Student diklik akan muncul tampilan dari student-component.html pada browser tampilannya yaitu :

7.Setelah itu tambahkan “routerLinks = “ “ pada file halaman-utama.html bagian home dan student sehingga nanti ketika link HOME dan STUDENT di klik dapat langsung berubah.


8.Membuat folder lagi “ ng generate component pages/teacher”


9.Setelah itu, tambahkan link URL pada halaman-utama.html untuk TEACHER.

10.Kemudian membuat router untuk mengarahkan TEACHER ke halamanya . Kemudian tambahkan TeacherComponent pada app-routing-module.ts dan app-module.ts



sehingga nanti ketika Teacher diklik akan muncul tampilan dari teacher-component.html pada browser tampilannya yaitu :


