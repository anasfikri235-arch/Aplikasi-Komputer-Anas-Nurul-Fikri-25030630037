# Menggambar Plot 3D dengan EMT
Ini adalah pengantar tentang plot 3D di Euler. Kita memerlukan plot 3D untuk memvisualisasikan fungsi dua variabel.


Euler menggambar fungsi semacam ini menggunakan algoritma pengurutan (sorting algorithm) untuk menyembunyikan bagian
yang berada di latar belakang. Secara umum, Euler menggunakan proyeksi sentral. Tampilan bawaannya adalah dari kuadran
x-y positif menuju titik asal x=y=z=0, tetapi angle=0° melihat dari arah sumbu-y. Sudut pandang dan ketinggian tampilan
dapat diubah.


Euler dapat menggambar


* 
permukaan dengan bayangan (shading) serta garis ketinggian (level lines) atau rentang ketinggian (level ranges),

* 
awan titik (clouds of points),

* 
kurva parametrik,

* 
permukaan implisit.


Plot 3D dari suatu fungsi menggunakan perintah plot3d. Cara termudah adalah memplot ekspresi dalam x dan y. Parameter r
mengatur rentang plot di sekitar titik (0,0).


\>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6\*pi):


![images/TugasAplikom5Anas25030630037-001.png](images/TugasAplikom5Anas25030630037-001.png)

\>plot3d("x^2+x\*sin(y)",-5,5,0,6\*pi):


![images/TugasAplikom5Anas25030630037-002.png](images/TugasAplikom5Anas25030630037-002.png)

Silakan lakukan modifikasi agar gambar "talang bergelombang" tersebut tidak lurus melainkan melengkung/melingkar, baik
melingkar secara mendatar maupun melingkar turun/naik (seperti papan peluncur pada kolam renang. Temukan rumusnya.


1. Talang bergelombang melingkar secara mendatar:


\>theta = linspace(0, 2\*pi, 120); r = linspace(1, 3, 60)'; ...  
\>   x = r\*cos(theta); y = r\*sin(theta); ...  
\>   z = (r - 2)^2 + (r - 2)\*sin(6\*theta); ...  
\>   plot3d(x, y, z, \>hue, \>spectral, grid=[12, 24], angle=35°, height=35°):


![images/TugasAplikom5Anas25030630037-003.png](images/TugasAplikom5Anas25030630037-003.png)

2. Talang bergelombang melingkar turun (papan peluncur kolam renang / waterslide):


\>theta = linspace(0, 3\*pi, 180); u = linspace(-1, 1, 40)'; R = 3; ...  
\>   x = (R + u)\*cos(theta); ...  
\>   y = (R + u)\*sin(theta); ...  
\>   z = 6 - 0.5\*theta + 0.35\*u^2 + 0.15\*u\*sin(4\*theta); ...  
\>   plot3d(x, y, z, \>hue, \>spectral, grid=[10, 30], angle=40°, height=25°):


![images/TugasAplikom5Anas25030630037-004.png](images/TugasAplikom5Anas25030630037-004.png)

# Fungsi Dua Variabel

Untuk grafik suatu fungsi, gunakan


* 
ekspresi sederhana dalam x dan y,

* 
nama fungsi dua variabel,

* 
atau matriks data.


Tampilan bawaannya berupa jaring kawat terisi (filled wire grid) dengan warna berbeda pada kedua sisinya. Perhatikan
bahwa jumlah interval kisi bawaan adalah 10, tetapi plot menggunakan jumlah bawaan 40x40 persegi panjang untuk membentuk
permukaan. Nilai ini dapat diubah.


* 
n=40, n=[40,40]: jumlah garis kisi pada masing-masing arah

* 
grid=10, grid=[10,10]: jumlah garis kisi pada masing-masing arah.


Kita menggunakan pengaturan bawaan n=40 dan grid=10.


\>plot3d("x^2+y^2"):


![images/TugasAplikom5Anas25030630037-005.png](images/TugasAplikom5Anas25030630037-005.png)

Interaksi pengguna dimungkinkan dengan parameter &gt;user. Pengguna dapat menekan tombol-tombol berikut.


* 
kiri, kanan, atas, bawah: memutar sudut pandang

* 
+,-: memperbesar (zoom in) atau memperkecil (zoom out) tampilan

* 
a: menghasilkan gambar anaglif (lihat di bawah)

* 
l: mengaktifkan/mematikan pemutaran sumber cahaya (lihat di bawah)

* 
spasi: mengembalikan ke tampilan bawaan

* 
enter (return): mengakhiri interaksi


\>plot3d("exp(-x^2+y^2)",\>user, ...  
\>     title="Putar dengan tombol panah (tekan enter untuk selesai)"):


![images/TugasAplikom5Anas25030630037-006.png](images/TugasAplikom5Anas25030630037-006.png)

Rentang plot untuk fungsi dapat ditentukan dengan


* 
a,b: rentang nilai x

* 
c,d: rentang nilai y

* 
r: persegi simetris di sekitar (0,0).

* 
n: jumlah subinterval untuk plot.


Terdapat beberapa parameter untuk menskalakan fungsi atau mengubah tampilan grafik.


fscale: menskalakan nilai fungsi (bawaannya adalah &lt;fscale).


scale: angka atau vektor 1x2 untuk menskalakan ke arah x dan y.


frame: jenis bingkai (bawaan 1).


\>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3,\>user):


![images/TugasAplikom5Anas25030630037-007.png](images/TugasAplikom5Anas25030630037-007.png)

Sudut pandang dapat diubah dengan berbagai cara.


* 
distance: jarak pandang ke plot.

* 
zoom: nilai perbesaran (zoom).

* 
angle: sudut terhadap sumbu-y negatif dalam radian.

* 
height: ketinggian pandangan dalam radian.


Nilai bawaan dapat diperiksa atau diubah dengan fungsi view(). Fungsi ini mengembalikan parameter dalam urutan di atas.


\>view


    [5,  2.6,  2,  0.4]

Jarak yang lebih dekat membutuhkan zoom yang lebih kecil. Efeknya menyerupai lensa sudut lebar (wide angle).


Pada contoh berikut, angle=0 dan height=0 melihat dari arah sumbu-y negatif. Label sumbu untuk y disembunyikan dalam
kasus ini.


\>plot3d("x^2+y",distance=3,zoom=1,angle=pi/2,height=0):


![images/TugasAplikom5Anas25030630037-008.png](images/TugasAplikom5Anas25030630037-008.png)

Plot selalu mengarah ke pusat kubus plot. Anda dapat memindahkan pusatnya dengan parameter center.


\>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20°,height=20°, ...  
\>     center=[0.4,0,0],zoom=5):


![images/TugasAplikom5Anas25030630037-009.png](images/TugasAplikom5Anas25030630037-009.png)

Plot diskalakan agar muat ke dalam kubus satuan untuk ditampilkan. Jadi tidak perlu mengubah distance atau zoom
bergantung pada ukuran plot. Namun, label tetap merujuk pada ukuran sebenarnya.


Jika Anda menonaktifkan ini dengan scale=false, Anda perlu memastikan agar plot tetap muat di dalam jendela gambar,
dengan mengubah jarak pandang atau zoom, serta memindahkan pusatnya.


\>plot3d("5\*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50°, ...  
\>     center=[0,0,-2],frame=3):


![images/TugasAplikom5Anas25030630037-010.png](images/TugasAplikom5Anas25030630037-010.png)

Plot polar juga tersedia. Parameter polar=true menggambar plot polar. Fungsi tersebut tetap harus berupa fungsi dari x
dan y. Parameter "fscale" menskalakan fungsi dengan skalanya sendiri. Jika tidak, fungsi diskalakan agar muat ke dalam
kubus.


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar, ...  
\>   fscale=2,\>hue,n=100,zoom=4,\>contour,color=blue):


![images/TugasAplikom5Anas25030630037-011.png](images/TugasAplikom5Anas25030630037-011.png)

\>function f(r) := exp(-r/2)\*cos(r); ...  
\>   plot3d("f(x^2+y^2)",\>polar,scale=[1,1,0.4],r=pi,frame=3,zoom=4):


![images/TugasAplikom5Anas25030630037-012.png](images/TugasAplikom5Anas25030630037-012.png)

Parameter rotate memutar suatu fungsi dalam x mengelilingi sumbu-x.


* 
rotate=1: Menggunakan sumbu-x

* 
rotate=2: Menggunakan sumbu-z


\>plot3d("x^2+1",a=-1,b=1,rotate=true,grid=5):


![images/TugasAplikom5Anas25030630037-013.png](images/TugasAplikom5Anas25030630037-013.png)

\>plot3d("x^2+1",a=-1,b=1,rotate=2,grid=5):


![images/TugasAplikom5Anas25030630037-014.png](images/TugasAplikom5Anas25030630037-014.png)

\>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):


![images/TugasAplikom5Anas25030630037-015.png](images/TugasAplikom5Anas25030630037-015.png)

\>plot3d("x\*sin(x)",a=0,b=6pi,rotate=2):


![images/TugasAplikom5Anas25030630037-016.png](images/TugasAplikom5Anas25030630037-016.png)

Berikut adalah plot dengan tiga fungsi.


\>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):


![images/TugasAplikom5Anas25030630037-017.png](images/TugasAplikom5Anas25030630037-017.png)

# Plot Kontur

Untuk plot tersebut, Euler menambahkan garis-garis kisi. Sebagai gantinya, dimungkinkan untuk menggunakan garis
ketinggian (level lines) dan corak satu warna (hue) atau corak warna spektral. Euler dapat menggambar ketinggian fungsi
pada plot dengan bayangan (shading). Pada semua plot 3D, Euler dapat menghasilkan anaglif merah/sian.


* 
&gt;hue: Mengaktifkan pencahayaan/bayangan sebagai pengganti jaring kawat.

* 
&gt;contour: Menggambar garis kontur otomatis pada plot.

* 
level=... (atau levels): Vektor nilai untuk garis-garis kontur.


Nilai bawaannya adalah level="auto", yang menghitung beberapa garis ketinggian secara otomatis. Seperti yang terlihat
pada plot, ketinggian tersebut sebenarnya berupa rentang ketinggian.


Gaya bawaan dapat diubah. Untuk plot kontur berikut, kita menggunakan kisi yang lebih halus sebesar 100x100 titik,
menskalakan fungsi dan plot, serta menggunakan sudut pandang yang berbeda.


\>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin", ...  
\>    \>contour,\>spectral,fscale=1,scale=1.1,angle=45°,height=20°):


![images/TugasAplikom5Anas25030630037-018.png](images/TugasAplikom5Anas25030630037-018.png)

\>plot3d("exp(x\*y)",angle=100°,\>contour,color=green):


![images/TugasAplikom5Anas25030630037-019.png](images/TugasAplikom5Anas25030630037-019.png)

Bayangan bawaan menggunakan warna abu-abu. Namun rentang warna spektral juga tersedia.


* 
&gt;spectral: Menggunakan skema spektral bawaan

* 
color=...: Menggunakan warna khusus atau skema spektral


Untuk plot berikut, kita menggunakan skema spektral bawaan dan menambah jumlah titik untuk mendapatkan tampilan yang
sangat halus.


\>plot3d("x^2+y^2",\>spectral,\>contour,n=100):


![images/TugasAplikom5Anas25030630037-020.png](images/TugasAplikom5Anas25030630037-020.png)

Alih-alih garis ketinggian otomatis, kita juga dapat mengatur nilai garis ketinggiannya. Ini akan menghasilkan garis
ketinggian tipis alih-alih rentang ketinggian.


\>plot3d("x^2-y^2",0,5,0,5,level=-1:0.1:1,color=redgreen):


![images/TugasAplikom5Anas25030630037-021.png](images/TugasAplikom5Anas25030630037-021.png)

Pada plot berikut, kita menggunakan dua pita ketinggian yang sangat lebar dari -0,1 hingga 1, dan dari 0,9 hingga 1.
Ini dimasukkan sebagai matriks dengan batas ketinggian sebagai kolomnya.


Selain itu, kita melapisi kisi dengan 10 interval di setiap arah.


\>plot3d("x^2+y^3",level=[-0.1,0.9;0,1], ...  
\>     \>spectral,angle=30°,grid=10,contourcolor=gray):


![images/TugasAplikom5Anas25030630037-022.png](images/TugasAplikom5Anas25030630037-022.png)

Pada contoh berikut, kita memplot himpunan di mana


Kita menggunakan satu garis tipis untuk garis ketinggian tersebut.


\>plot3d("x^y-y^x",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):


![images/TugasAplikom5Anas25030630037-023.png](images/TugasAplikom5Anas25030630037-023.png)

Dimungkinkan untuk menampilkan bidang kontur di bawah plot. Warna dan jarak terhadap plot dapat ditentukan.


\>plot3d("x^2+y^4",\>cp,cpcolor=green,cpdelta=0.2):


![images/TugasAplikom5Anas25030630037-024.png](images/TugasAplikom5Anas25030630037-024.png)

Berikut adalah beberapa gaya lainnya. Kita selalu mematikan bingkai, dan menggunakan berbagai skema warna untuk plot
dan kisinya.


\>figure(2,2); ...  
\>   expr="y^3-x^2"; ...  
\>   figure(1);  ...  
\>     plot3d(expr,<frame,\>cp,cpcolor=spectral); ...  
\>   figure(2);  ...  
\>     plot3d(expr,<frame,\>spectral,grid=10,cp=2); ...  
\>   figure(3);  ...  
\>     plot3d(expr,<frame,\>contour,color=gray,nc=5,cp=3,cpcolor=greenred); ...  
\>   figure(4);  ...  
\>     plot3d(expr,<frame,\>hue,grid=10,\>transparent,\>cp,cpcolor=gray); ...  
\>   figure(0):


![images/TugasAplikom5Anas25030630037-025.png](images/TugasAplikom5Anas25030630037-025.png)

Terdapat beberapa skema spektral lainnya, yang diberi nomor dari 1 hingga 9. Namun Anda juga dapat menggunakan
color=nilai, di mana nilainya adalah


* 
spectral: untuk rentang dari biru ke merah

* 
white: untuk rentang yang lebih samar/pudar

* 
yellowblue,purplegreen,blueyellow,greenred

* 
blueyellow, greenpurple,yellowblue,redgreen


\>figure(3,3); ...  
\>   for i=1:9;  ...  
\>     figure(i); plot3d("x^2+y^2",spectral=i,\>contour,\>cp,<frame,zoom=4);  ...  
\>   end; ...  
\>   figure(0):


![images/TugasAplikom5Anas25030630037-026.png](images/TugasAplikom5Anas25030630037-026.png)

Sumber cahaya dapat diubah dengan menekan tombol l dan tombol kursor selama interaksi pengguna. Sumber cahaya juga dapat
diatur menggunakan parameter.


* 
light: arah datangnya cahaya

* 
amb: cahaya sekitar (ambient light) antara 0 dan 1


Perhatikan bahwa program tidak membedakan sisi-sisi plot. Tidak ada bayangan jatuh (shadows). Untuk itu Anda
memerlukan Povray.


\>plot3d("-x^2-y^2", ...  
\>     hue=true,light=[0,1,1],amb=0,user=true, ...  
\>     title="Tekan l dan tombol kursor (enter untuk keluar)"):


![images/TugasAplikom5Anas25030630037-027.png](images/TugasAplikom5Anas25030630037-027.png)

Parameter color mengubah warna permukaan. Warna garis ketinggian juga dapat diubah.


\>plot3d("-x^2-y^2",color=rgb(0.2,0.2,0),hue=true,frame=false, ...  
\>     zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):


![images/TugasAplikom5Anas25030630037-028.png](images/TugasAplikom5Anas25030630037-028.png)

Nilai color 0 memberikan efek pelangi khusus.


\>plot3d("x^2/(x^2+y^2+1)",color=0,hue=true,grid=10):


![images/TugasAplikom5Anas25030630037-029.png](images/TugasAplikom5Anas25030630037-029.png)

Permukaannya juga dapat dibuat transparan.


\>plot3d("x^2+y^2",\>transparent,grid=10,wirecolor=red):


![images/TugasAplikom5Anas25030630037-030.png](images/TugasAplikom5Anas25030630037-030.png)

# Plot Implisit

Terdapat juga plot implisit dalam tiga dimensi. Euler menghasilkan irisan-irisan melalui objek tersebut. Fitur plot3d
mencakup plot implisit. Plot ini menampilkan himpunan nol dari fungsi tiga variabel.


Solusi dari


dapat divisualisasikan dalam irisan yang sejajar dengan bidang x-y, bidang x-z, dan bidang y-z.


* 
implicit=1: irisan sejajar dengan bidang y-z

* 
implicit=2: irisan sejajar dengan bidang x-z

* 
implicit=4: irisan sejajar dengan bidang x-y


Jumlahkan nilai-nilai ini jika diinginkan. Pada contoh ini kita memplot


\>plot3d("x^2+y^3+z\*y-1",r=5,implicit=3):


![images/TugasAplikom5Anas25030630037-031.png](images/TugasAplikom5Anas25030630037-031.png)

\>c=1; d=1; ...  
\>   expr="((x^2+y^2-"+c+"^2)^2+(z^2-1)^2)\*((y^2+z^2-"+c+"^2)^2+(x^2-1)^2)\*((z^2+x^2-"+c+"^2)^2+(y^2-1)^2)-"+d; ...  
\>   plot3d(expr,r=2,<frame,\>implicit,n=25):


![images/TugasAplikom5Anas25030630037-032.png](images/TugasAplikom5Anas25030630037-032.png)

\>plot3d("x^2+y^2+4\*x\*z+z^3",\>implicit,r=2,zoom=2.5):


![images/TugasAplikom5Anas25030630037-033.png](images/TugasAplikom5Anas25030630037-033.png)

# Memplot Data 3D

Sama seperti plot2d, plot3d juga menerima data. Untuk objek 3D, Anda perlu menyediakan matriks nilai x, y, dan z, atau
tiga fungsi maupun ekspresi fx(x,y), fy(x,y), fz(x,y).


Karena x, y, z adalah matriks, kita mengasumsikan bahwa (t,s) berjalan melalui kisi persegi. Akibatnya, Anda dapat
memplot bayangan persegi panjang di dalam ruang.


Anda dapat menggunakan bahasa matriks Euler untuk menghasilkan koordinat secara efektif.


Pada contoh berikut, kita menggunakan vektor nilai t dan vektor kolom nilai s untuk memparameterisasi permukaan bola.
Pada gambar tersebut kita dapat menandai wilayah tertentu, dalam kasus ini adalah wilayah kutub.


\>t=linspace(0,2pi,180); s=linspace(-pi/2,pi/2,90)'; ...  
\>   x=cos(s)\*cos(t); y=cos(s)\*sin(t); z=sin(s); ...  
\>   plot3d(x,y,z,\>hue, ...  
\>   color=blue,<frame,grid=[10,20], ...  
\>   values=s,contourcolor=red,level=[90°-24°;90°-22°], ...  
\>   scale=1.4,height=50°):


![images/TugasAplikom5Anas25030630037-034.png](images/TugasAplikom5Anas25030630037-034.png)

Berikut adalah contoh yang merupakan grafik dari suatu fungsi.


\>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t,s,t\*s,grid=10):


![images/TugasAplikom5Anas25030630037-035.png](images/TugasAplikom5Anas25030630037-035.png)

Namun, kita dapat membuat berbagai macam permukaan. Berikut adalah permukaan yang sama sebagai fungsi


\>plot3d(t\*s,t,s,angle=180°,grid=10):


![images/TugasAplikom5Anas25030630037-036.png](images/TugasAplikom5Anas25030630037-036.png)

Dengan usaha lebih, kita dapat menghasilkan banyak permukaan.


Pada contoh berikut kita membuat tampilan berbayang dari bola yang terdistorsi. Koordinat biasa untuk bola adalah


dengan


Kita mendistorsi ini dengan faktor


\>t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)'; ...  
\>   d=1+0.2\*(cos(4\*t)+cos(8\*s)); ...  
\>   plot3d(cos(t)\*cos(s)\*d,sin(t)\*cos(s)\*d,sin(s)\*d,hue=1, ...  
\>     light=[1,0,1],frame=0,zoom=5):


![images/TugasAplikom5Anas25030630037-037.png](images/TugasAplikom5Anas25030630037-037.png)

Tentu saja, awan titik (point cloud) juga dimungkinkan. Untuk memplot data titik di dalam ruang, kita memerlukan tiga
vektor untuk koordinat titik-titik tersebut.


Gayanya sama persis seperti pada plot2d dengan points=true;


\>n=500;  ...  
\>     plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):


![images/TugasAplikom5Anas25030630037-038.png](images/TugasAplikom5Anas25030630037-038.png)

Dimungkinkan juga untuk memplot kurva dalam ruang 3D. Dalam kasus ini, lebih mudah untuk menghitung terlebih dahulu
titik-titik kurva tersebut. Untuk kurva di bidang, kita menggunakan urutan koordinat dan parameter wire=true.


\>t=linspace(0,8pi,500); ...  
\>   plot3d(sin(t),cos(t),t/10,\>wire,zoom=3):


![images/TugasAplikom5Anas25030630037-039.png](images/TugasAplikom5Anas25030630037-039.png)

\>t=linspace(0,4pi,1000); plot3d(cos(t),sin(t),t/2pi,\>wire, ...  
\>   linewidth=3,wirecolor=blue):


![images/TugasAplikom5Anas25030630037-040.png](images/TugasAplikom5Anas25030630037-040.png)

\>X=cumsum(normal(3,100)); ...  
\>    plot3d(X[1],X[2],X[3],\>anaglyph,\>wire):


![images/TugasAplikom5Anas25030630037-041.png](images/TugasAplikom5Anas25030630037-041.png)

EMT juga dapat memplot dalam mode anaglif. Untuk melihat plot semacam ini, Anda memerlukan kacamata merah/sian.


\> plot3d("x^2+y^3",\>anaglyph,\>contour,angle=30°):


![images/TugasAplikom5Anas25030630037-042.png](images/TugasAplikom5Anas25030630037-042.png)

Sering kali, skema warna spektral digunakan untuk plot. Hal ini menekankan ketinggian fungsi tersebut.


\>plot3d("x^2\*y^3-y",\>spectral,\>contour,zoom=3.2):


![images/TugasAplikom5Anas25030630037-043.png](images/TugasAplikom5Anas25030630037-043.png)

Euler dapat memplot permukaan terparameterisasi juga, ketika parameternya merupakan nilai x, y, dan z dari bayangan
kisi persegi panjang di dalam ruang.


Untuk demo berikut, kita menyiapkan parameter u dan v, lalu menghasilkan koordinat ruang darinya.


\>u=linspace(-1,1,10); v=linspace(0,2\*pi,50)'; ...  
\>   X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); ...  
\>   plot3d(X,Y,Z,\>anaglyph,<frame,\>wire,scale=2.3):


![images/TugasAplikom5Anas25030630037-044.png](images/TugasAplikom5Anas25030630037-044.png)

Berikut adalah contoh yang lebih rumit, yang terlihat megah dengan kacamata merah/sian.


\>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)';  ...  
\>   x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); ...  
\>    z=sin(u)+2\*cos(3\*v); ...  
\>   plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=2.8,\>anaglyph):


![images/TugasAplikom5Anas25030630037-045.png](images/TugasAplikom5Anas25030630037-045.png)

# Plot Statistik

Diagram batang (bar plots) juga dimungkinkan. Untuk ini, kita harus menyediakan


* 
x: vektor baris dengan n+1 elemen

* 
y: vektor kolom dengan n+1 elemen

* 
z: matriks nilai berukuran nxn.


z bisa lebih besar, tetapi hanya nilai nxn yang akan digunakan.


Pada contoh ini, pertama-tama kita menghitung nilainya. Kemudian kita menyesuaikan x dan y, sehingga vektor-vektor
tersebut berpusat pada nilai yang digunakan.


\>x=-1:0.1:1; y=x'; z=x^2+y^2; ...  
\>   xa=(x|1.1)-0.05; ya=(y|1.1)-0.05; ...  
\>   plot3d(xa,ya,z,bar=true):


    Function plot3dbars needs a vector for y
    framedsolid:
        plot3dbars(x,y',z,min(max(niv,totalmin(z)),totalmax(z)));
    Try "trace errors" to inspect local variables after errors.
    plot3d:
        =cp,=cplevel,=cpcolor,=cpdelta,=linewidth);

Dimungkinkan untuk membagi plot permukaan menjadi dua bagian atau lebih.


\>x=-1:0.1:1; y=x'; z=x+y; d=zeros(size(x)); ...  
\>   plot3d(x,y,z,disconnect=2:2:20):


![images/TugasAplikom5Anas25030630037-046.png](images/TugasAplikom5Anas25030630037-046.png)

Jika Anda memuat atau menghasilkan matriks data M dari sebuah berkas dan perlu memplotnya dalam 3D, Anda dapat
menskalakan matriks ke [-1,1] dengan scale(M), atau menskalakan matriks dengan &gt;zscale. Ini dapat dikombinasikan dengan
faktor penskalaan individual yang diterapkan sebagai tambahan.


\>i=1:20; j=i'; ...  
\>   plot3d(i\*j^2+100\*normal(20,20),\>zscale,scale=[1,1,1.5],angle=-40°,zoom=1.8):


![images/TugasAplikom5Anas25030630037-047.png](images/TugasAplikom5Anas25030630037-047.png)

\>Z=intrandom(5,100,6); v=zeros(5,6); ...  
\>   loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...  
\>   columnsplot3d(v',scols=1:5,ccols=[1:5]):


![images/TugasAplikom5Anas25030630037-048.png](images/TugasAplikom5Anas25030630037-048.png)

# Permukaan Benda Putar

\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>   style="#",color=red,<outline, ...  
\>   level=[-2;0],n=100):


![images/TugasAplikom5Anas25030630037-049.png](images/TugasAplikom5Anas25030630037-049.png)

\>ekspresi &= (x^2+y^2-1)^3-x^2\*y^3; $ekspresi


$$\left(y^2+x^2-1\right)^3-x^2\,y^3$$Kita ingin memutar kurva hati tersebut mengelilingi sumbu-y. Berikut adalah ekspresi yang mendefinisikan hati tersebut:


Selanjutnya kita tetapkan


\>function fr(r,a) &= ekspresi with [x=r\*cos(a),y=r\*sin(a)] | trigreduce; $fr(r,a)


$$\left(r^2-1\right)^3+\frac{\left(\sin \left(5\,a\right)-\sin \left(  3\,a\right)-2\,\sin a\right)\,r^5}{16}$$Hal ini memungkinkan pendefinisian fungsi numerik yang mencari nilai r jika a diketahui. Dengan fungsi tersebut kita
dapat memplot hati yang diputar sebagai permukaan parametrik.


\>function map f(a) := bisect("fr",0,2;a); ...  
\>   t=linspace(-pi/2,pi/2,100); r=f(t);  ...  
\>   s=linspace(pi,2pi,100)'; ...  
\>   plot3d(r\*cos(t)\*sin(s),r\*cos(t)\*cos(s),r\*sin(t), ...  
\>   \>hue,<frame,color=red,zoom=4,amb=0,max=0.7,grid=12,height=50°):


![images/TugasAplikom5Anas25030630037-052.png](images/TugasAplikom5Anas25030630037-052.png)

Berikut adalah plot 3D dari gambar di atas yang diputar mengelilingi sumbu-z. Kita mendefinisikan fungsi yang
mendeskripsikan objek tersebut.


\>function f(x,y,z) ...


    r=x^2+y^2;
    return (r+z^2-1)^3-r*z^3;
     endfunction
</pre>
\>plot3d("f(x,y,z)", ...  
\>   xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, ...  
\>   implicit=1,angle=-30°,zoom=2.5,n=[10,100,60],\>anaglyph):


![images/TugasAplikom5Anas25030630037-053.png](images/TugasAplikom5Anas25030630037-053.png)

# Plot 3D Khusus

Fungsi plot3d sangat bagus untuk dimiliki, tetapi tidak memenuhi semua kebutuhan. Selain rutin-rutin yang lebih dasar,
dimungkinkan untuk mendapatkan plot berbingkai dari objek apa pun yang Anda inginkan.


Meskipun Euler bukan program 3D, ia dapat menggabungkan beberapa objek dasar. Kita mencoba memvisualisasikan paraboloida
beserta bidang singgungnya.


\>function myplot ...


      y=-1:0.01:1; x=(-1:0.01:1)';
      plot3d(x,y,0.2*(x-0.1)/2,<scale,<frame,>hue, ..
        hues=0.5,>contour,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
Sekarang framedplot() menyediakan bingkainya, dan mengatur sudut pandangnya.


\>framedplot("myplot",[-1,1,-1,1,0,1],height=0,angle=-30°, ...  
\>     center=[0,0,-0.7],zoom=3):


![images/TugasAplikom5Anas25030630037-054.png](images/TugasAplikom5Anas25030630037-054.png)

Dengan cara yang sama, Anda dapat memplot bidang kontur secara manual. Perhatikan bahwa plot3d() mengatur jendela ke
fullwindow() secara bawaan, tetapi plotcontourplane() mengasumsikan hal tersebut.


\>x=-1:0.02:1.1; y=x'; z=x^2-y^4;

\>function myplot (x,y,z) ...  
\>  
<pre class="udf">      zoom(2);
      wi=fullwindow();
      plotcontourplane(x,y,z,level="auto",<scale);
      plot3d(x,y,z,>hue,<scale,>add,color=white,level="thin");
      window(wi);
      reset();
    endfunction
</pre>
\>myplot(x,y,z):


![images/TugasAplikom5Anas25030630037-055.png](images/TugasAplikom5Anas25030630037-055.png)

# Animasi

Euler dapat menggunakan bingkai (frames) untuk menghitung animasi terlebih dahulu.


Salah satu fungsi yang memanfaatkan teknik ini adalah rotate. Fungsi ini dapat mengubah sudut pandang dan menggambar
ulang plot 3D. Fungsi ini memanggil addpage() untuk setiap plot baru, lalu menganimasikan plot-plot tersebut.


Silakan pelajari kode sumber rotate untuk melihat detail lebih lanjut.


\>function testplot () := plot3d("x^2+y^3"); ...  
\>   rotate("testplot"); testplot():


![images/TugasAplikom5Anas25030630037-056.png](images/TugasAplikom5Anas25030630037-056.png)

# Menggambar Povray

Dengan bantuan berkas Euler povray.e, Euler dapat menghasilkan berkas Povray. Hasilnya sangat bagus untuk dilihat.


Anda perlu menginstal Povray (32bit atau 64bit) dari http://www.povray.org/, dan memasukkan sub-direktori "bin" dari
Povray ke dalam environment path, atau mengatur variabel "defaultpovray" dengan jalur lengkap yang mengarah ke
"pvengine.exe".


Antarmuka Povray pada Euler menghasilkan berkas Povray di direktori home pengguna, dan memanggil Povray untuk
memproses berkas-berkas ini. Nama berkas bawaannya adalah current.pov, dan direktori bawaannya adalah eulerhome(),
biasanya c:\Users\Username\Euler. Povray menghasilkan berkas PNG, yang dapat dimuat oleh Euler ke dalam buku catatan.
Untuk membersihkan berkas-berkas ini, gunakan povclear().


Fungsi pov3d memiliki prinsip yang sama dengan plot3d. Fungsi ini dapat menghasilkan grafik fungsi f(x,y), atau
permukaan dengan koordinat X,Y,Z dalam bentuk matriks, termasuk garis ketinggian opsional. Fungsi ini menjalankan
raytracer secara otomatis, dan memuat adegan tersebut ke dalam buku catatan Euler.


Selain pov3d(), terdapat banyak fungsi yang menghasilkan objek Povray. Fungsi-fungsi ini mengembalikan string yang
berisi kode Povray untuk objek tersebut. Untuk menggunakan fungsi-fungsi ini, mulai berkas Povray dengan povstart().
Kemudian gunakan writeln(...) untuk menulis objek ke berkas adegan. Terakhir, akhiri berkas dengan povend(). Secara
bawaan, raytracer akan berjalan, dan gambar PNG akan disisipkan ke dalam buku catatan Euler.


Fungsi-fungsi objek memiliki parameter bernama "look", yang memerlukan string berisi kode Povray untuk tekstur dan
penyelesaian akhir (finish) objek. Fungsi povlook() dapat digunakan untuk menghasilkan string ini. Fungsi ini memiliki
parameter untuk warna, transparansi, Phong Shading, dll.


Perhatikan bahwa semesta Povray memiliki sistem koordinat yang berbeda. Antarmuka ini menerjemahkan semua koordinat ke
sistem Povray. Jadi Anda dapat tetap berpikir dalam sistem koordinat Euler dengan z mengarah vertikal ke atas, serta
sumbu x, y, z mengikuti aturan tangan kanan.


Anda perlu memuat berkas povray.


\>load povray;


Pastikan direktori bin Povray ada di dalam path. Jika tidak, sunting variabel berikut sehingga berisi jalur menuju
berkas eksekusi povray.


\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Sebagai kesan pertama, kita memplot fungsi sederhana. Perintah berikut menghasilkan berkas povray di direktori pengguna
Anda, dan menjalankan Povray untuk melakukan ray tracing pada berkas ini.


Jika Anda menjalankan perintah berikut, GUI Povray akan terbuka, menjalankan berkas, dan menutup secara otomatis. Karena
alasan keamanan, Anda akan ditanya apakah Anda mengizinkan berkas exe berjalan. Anda dapat menekan cancel untuk
menghentikan pertanyaan lebih lanjut. Anda mungkin perlu menekan OK di jendela Povray untuk mengonfirmasi dialog awal
Povray.


\>plot3d("x^2+y^2",zoom=2):


![images/TugasAplikom5Anas25030630037-057.png](images/TugasAplikom5Anas25030630037-057.png)

\>pov3d("x^2+y^2",zoom=3);


![images/TugasAplikom5Anas25030630037-058.png](images/TugasAplikom5Anas25030630037-058.png)

Kita dapat membuat fungsi tersebut transparan dan menambahkan penyelesaian akhir lainnya. Kita juga dapat menambahkan
garis ketinggian pada plot fungsi.


\>pov3d("x^2+y^3",axiscolor=red,angle=-45°,\>anaglyph, ...  
\>     look=povlook(cyan,0.2),level=-1:0.5:1,zoom=3.8);


![images/TugasAplikom5Anas25030630037-059.png](images/TugasAplikom5Anas25030630037-059.png)

Terkadang perlu untuk mencegah penskalaan otomatis fungsi, dan menskalakan fungsi secara manual.


Kita memplot himpunan titik pada bidang kompleks di mana hasil kali jarak ke 1 dan -1 sama dengan 1.


\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=2, ...  
\>     angle=-120°,level=1/40,dlevel=0.005,light=[-1,1,1],height=10°,n=50, ...  
\>     <fscale,zoom=3.8);


![images/TugasAplikom5Anas25030630037-060.png](images/TugasAplikom5Anas25030630037-060.png)

# Memplot dengan Koordinat

Alih-alih fungsi, kita dapat memplot dengan koordinat. Seperti pada plot3d, kita memerlukan tiga matriks untuk
mendefinisikan objek.


Pada contoh ini kita memutar suatu fungsi mengelilingi sumbu-z.


\>function f(x) := x^3-x+1; ...  
\>   x=-1:0.01:1; t=linspace(0,2pi,50)'; ...  
\>   Z=x; X=cos(t)\*f(x); Y=sin(t)\*f(x); ...  
\>   pov3d(X,Y,Z,angle=40°,look=povlook(red,0.1),height=50°,axis=0,zoom=4,light=[10,5,15]);


![images/TugasAplikom5Anas25030630037-061.png](images/TugasAplikom5Anas25030630037-061.png)

Pada contoh berikut, kita memplot gelombang teredam. Kita menghasilkan gelombang tersebut dengan bahasa matriks Euler.


Kita juga menunjukkan bagaimana objek tambahan dapat ditambahkan ke adegan pov3d. Untuk pembuatan objek, lihat
contoh-contoh berikutnya. Perhatikan bahwa plot3d menskalakan plot sehingga muat ke dalam kubus satuan.


\>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...  
\>   x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3;  ...  
\>   pov3d(x,y,z,zoom=6,axis=0,height=30°,add=povsphere([0.5,0,0.25],0.15,povlook(red)), ...  
\>     w=500,h=300);


![images/TugasAplikom5Anas25030630037-062.png](images/TugasAplikom5Anas25030630037-062.png)

Dengan metode bayangan canggih dari Povray, titik yang sangat sedikit pun dapat menghasilkan permukaan yang sangat
halus. Hanya pada bagian batas dan bayangan saja trik ini mungkin terlihat jelas.


Untuk itu, kita perlu menambahkan vektor normal di setiap titik matriks.


\>Z &= x^2\*y^3


    
                                     2  3
                                    x  y
    

Persamaan permukaannya adalah [x,y,Z]. Kita menghitung dua turunan terhadap x dan y dari persamaan ini dan mengambil
hasil kali silangnya sebagai vektor normal.


\>dx &= diff([x,y,Z],x); dy &= diff([x,y,Z],y);


Kita mendefinisikan normal sebagai hasil kali silang dari turunan-turunan ini, dan mendefinisikan fungsi koordinatnya.


\>N &= crossproduct(dx,dy); NX &= N[1]; NY &= N[2]; NZ &= N[3]; N,


    
                                   3       2  2
                           [- 2 x y , - 3 x  y , 1]
    

Kita hanya menggunakan 25 titik.


\>x=-1:0.5:1; y=x';

\>pov3d(x,y,Z(x,y),angle=10°, ...  
\>     xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),<shadow);


![images/TugasAplikom5Anas25030630037-063.png](images/TugasAplikom5Anas25030630037-063.png)

Berikut adalah simpul Trefoil yang dibuat oleh A. Busser di Povray. Terdapat versi yang lebih baik dari ini di dalam
berkas contoh.


Lihat: Examples\Trefoil Knot | Trefoil Knot


Untuk tampilan yang bagus tanpa terlalu banyak titik, kita menambahkan vektor normal di sini. Kita menggunakan Maxima
untuk menghitung vektor normal bagi kita. Pertama, tiga fungsi untuk koordinat sebagai ekspresi simbolik.


\>X &= ((4+sin(3\*y))+cos(x))\*cos(2\*y); ...  
\>   Y &= ((4+sin(3\*y))+cos(x))\*sin(2\*y); ...  
\>   Z &= sin(x)+2\*cos(3\*y);


Kemudian dua vektor turunan terhadap x dan y.


\>dx &= diff([X,Y,Z],x); dy &= diff([X,Y,Z],y);


Sekarang vektor normalnya, yang merupakan hasil kali silang dari kedua turunan tersebut.


\>dn &= crossproduct(dx,dy);


Sekarang kita mengevaluasi semuanya secara numerik.


\>x:=linspace(-%pi,%pi,40); y:=linspace(-%pi,%pi,100)';


Vektor normal merupakan evaluasi dari ekspresi simbolik dn[i] untuk i=1,2,3. Sintaks untuk ini adalah
&amp;"ekspresi"(parameter). Ini adalah alternatif dari metode pada contoh sebelumnya, di mana kita mendefinisikan ekspresi
simbolik NX, NY, NZ terlebih dahulu.


\>pov3d(X(x,y),Y(x,y),Z(x,y),\>anaglyph,axis=0,zoom=5,w=450,h=350, ...  
\>     <shadow,look=povlook(blue), ...  
\>     xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));


![images/TugasAplikom5Anas25030630037-064.png](images/TugasAplikom5Anas25030630037-064.png)

Kita juga dapat menghasilkan kisi dalam 3D.


\>povstart(zoom=4); ...  
\>   x=-1:0.5:1; r=1-(x+1)^2/6; ...  
\>   t=(0°:30°:360°)'; y=r\*cos(t); z=r\*sin(t); ...  
\>   writeln(povgrid(x,y,z,d=0.02,dballs=0.05)); ...  
\>   povend();


![images/TugasAplikom5Anas25030630037-065.png](images/TugasAplikom5Anas25030630037-065.png)

Dengan povgrid(), kurva-kurva juga dimungkinkan.


\>povstart(center=[0,0,1],zoom=3.6); ...  
\>   t=linspace(0,2,1000); r=exp(-t); ...  
\>   x=cos(2\*pi\*10\*t)\*r; y=sin(2\*pi\*10\*t)\*r; z=t; ...  
\>   writeln(povgrid(x,y,z,povlook(red))); ...  
\>   writeAxis(0,2,axis=3); ...  
\>   povend();


![images/TugasAplikom5Anas25030630037-066.png](images/TugasAplikom5Anas25030630037-066.png)

# Objek Povray

Di atas, kita menggunakan pov3d untuk memplot permukaan. Antarmuka povray di Euler juga dapat menghasilkan objek
Povray. Objek-objek ini disimpan sebagai string di Euler, dan perlu ditulis ke berkas Povray.


Kita memulai keluaran dengan povstart().


\>povstart(zoom=4);


Pertama kita mendefinisikan tiga silinder, dan menyimpannya dalam bentuk string di Euler.


Fungsi povx() dll. cukup mengembalikan vektor [1,0,0], yang dapat digunakan sebagai gantinya.


\>c1=povcylinder(-povx,povx,1,povlook(red)); ...  
\>   c2=povcylinder(-povy,povy,1,povlook(yellow)); ...  
\>   c3=povcylinder(-povz,povz,1,povlook(blue)); ...  
\>  
String tersebut berisi kode Povray, yang tidak perlu kita pahami pada tahap ini.


\>c2


    cylinder { &lt;0,0,-1&gt;, &lt;0,0,1&gt;, 1
     texture { pigment { color rgb &lt;0.941176,0.941176,0.392157&gt; }  } 
     finish { ambient 0.2 } 
     }

Seperti yang Anda lihat, kita menambahkan tekstur pada objek dalam tiga warna berbeda.


Hal itu dilakukan oleh povlook(), yang mengembalikan string berisi kode Povray yang relevan. Kita dapat menggunakan
warna bawaan Euler, atau mendefinisikan warna kita sendiri. Kita juga dapat menambahkan transparansi, atau mengubah
cahaya sekitar (ambient light).


\>povlook(rgb(0.1,0.2,0.3),0.1,0.5)


     texture { pigment { color rgbf &lt;0.101961,0.2,0.301961,0.1&gt; }  } 
     finish { ambient 0.5 } 
    

Sekarang kita mendefinisikan objek irisan (intersection), dan menulis hasilnya ke dalam berkas.


\>writeln(povintersection([c1,c2,c3]));


Irisan dari tiga silinder sulit dibayangkan jika Anda belum pernah melihatnya sebelumnya.


\>povend;


![images/TugasAplikom5Anas25030630037-067.png](images/TugasAplikom5Anas25030630037-067.png)

Fungsi-fungsi berikut menghasilkan fraktal secara rekursif.


Fungsi pertama menunjukkan bagaimana Euler menangani objek Povray sederhana. Fungsi povbox() mengembalikan string yang
berisi koordinat kotak, tekstur, dan penyelesaian akhirnya.


\>function onebox(x,y,z,d) := povbox([x,y,z],[x+d,y+d,z+d],povlook());

\>function fractal (x,y,z,h,n) ...  
\>  
<pre class="udf">     if n==1 then writeln(onebox(x,y,z,h));
     else
       h=h/3;
       fractal(x,y,z,h,n-1);
       fractal(x+2*h,y,z,h,n-1);
       fractal(x,y+2*h,z,h,n-1);
       fractal(x,y,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z,h,n-1);
       fractal(x+2*h,y,z+2*h,h,n-1);
       fractal(x,y+2*h,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z+2*h,h,n-1);
       fractal(x+h,y+h,z+h,h,n-1);
     endif;
    endfunction
</pre>
\>povstart(fade=10,<shadow);

\>fractal(-1,-1,-1,2,4);

\>povend();


![images/TugasAplikom5Anas25030630037-068.png](images/TugasAplikom5Anas25030630037-068.png)

Operasi selisih (differences) memungkinkan pemotongan satu objek dari objek lainnya. Seperti irisan, ini merupakan
bagian dari objek CSG (Constructive Solid Geometry) pada Povray.


\>povstart(light=[5,-5,5],fade=10);


Untuk demonstrasi ini, kita mendefinisikan objek di Povray, alih-alih menggunakan string di Euler. Definisi langsung
ditulis ke dalam berkas.


Koordinat kotak sebesar -1 berarti [-1,-1,-1].


\>povdefine("mycube",povbox(-1,1));


Kita dapat menggunakan objek ini di dalam povobject(), yang mengembalikan string seperti biasa.


\>c1=povobject("mycube",povlook(red));


Kita membuat kubus kedua, lalu memutar dan menskalakannya sedikit.


\>c2=povobject("mycube",povlook(yellow),translate=[1,1,1], ...  
\>     rotate=xrotate(10°)+yrotate(10°), scale=1.2);


Kemudian kita mengambil selisih dari kedua objek tersebut.


\>writeln(povdifference(c1,c2));


Sekarang tambahkan tiga sumbu.


\>writeAxis(-1.2,1.2,axis=1); ...  
\>   writeAxis(-1.2,1.2,axis=2); ...  
\>   writeAxis(-1.2,1.2,axis=4); ...  
\>   povend();


![images/TugasAplikom5Anas25030630037-069.png](images/TugasAplikom5Anas25030630037-069.png)

# Fungsi Implisit

Povray dapat memplot himpunan di mana f(x,y,z)=0, sama seperti parameter implicit pada plot3d. Namun, hasilnya terlihat
jauh lebih baik.


Sintaks untuk fungsi-fungsi ini sedikit berbeda. Anda tidak dapat menggunakan keluaran dari ekspresi Maxima atau Euler.


\>c=0.1; d=0.1; ...  
\>   s="(pow(pow(x,2)+pow(y,2)-pow("+c+",2),2)+pow(pow(z,2)-1,2))\*(pow(pow(y,2)+pow(z,2)-pow("+c+",2),2)+pow(pow(x,2)-1,2))\*(pow(pow(z,2)+pow(x,2)-pow("+c+",2),2)+pow(pow(y,2)-1,2))-"+d; ...  
\>   povstart(angle=70°,height=50°,zoom=4); ...  
\>   writeln(povsurface(s,povlook(red))); ...  
\>   povend();


![images/TugasAplikom5Anas25030630037-070.png](images/TugasAplikom5Anas25030630037-070.png)

\>povstart(angle=25°,height=10°); 

\>writeln(povsurface("pow(x,2)+pow(y,2)\*pow(z,2)-1",povlook(blue),povbox(-2,2,"")));

\>povend();


![images/TugasAplikom5Anas25030630037-071.png](images/TugasAplikom5Anas25030630037-071.png)

\>povstart(angle=70°,height=50°,zoom=4);


Buat permukaan implisit. Perhatikan sintaks yang berbeda di dalam ekspresi tersebut.


\>writeln(povsurface("pow(x,2)\*y-pow(y,3)-pow(z,2)",povlook(green))); ...  
\>   writeAxes(); ...  
\>   povend();


![images/TugasAplikom5Anas25030630037-072.png](images/TugasAplikom5Anas25030630037-072.png)

# Objek Jaring (Mesh Object)

Pada contoh ini, kita menunjukkan cara membuat objek jaring (mesh object), dan menggambarnya dengan informasi tambahan.


Kita ingin memaksimalkan xy dengan syarat x+y=1 serta mendemonstrasikan persinggungan garis-garis ketinggiannya.


\>povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);


Kita tidak dapat menyimpan objek tersebut dalam string seperti sebelumnya karena ukurannya terlalu besar. Jadi kita
mendefinisikan objek di dalam berkas Povray menggunakan #declare. Fungsi povtriangle() melakukan ini secara otomatis.
Fungsi ini dapat menerima vektor normal sama seperti pov3d().


Perintah berikut mendefinisikan objek jaring, dan langsung menuliskannya ke dalam berkas.


\>x=0:0.02:1; y=x'; z=x\*y; vx=-y; vy=-x; vz=1;

\>mesh=povtriangles(x,y,z,"",vx,vy,vz);


Sekarang kita mendefinisikan dua cakram (discs), yang akan diiriskan dengan permukaan tersebut.


\>cl=povdisc([0.5,0.5,0],[1,1,0],2); ...  
\>   ll=povdisc([0,0,1/4],[0,0,1],2);


Tulis permukaan dikurangi dua cakram tersebut.


\>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));


Tulis kedua hasil irisan tersebut.


\>writeln(povintersection([mesh,cl],povlook(red))); ...  
\>   writeln(povintersection([mesh,ll],povlook(gray)));


Tulis sebuah titik pada nilai maksimumnya.


\>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2\*defaultpointsize));


Tambahkan sumbu-sumbu dan selesaikan.


\>writeAxes(0,1,0,1,0,1,d=0.015); ...  
\>   povend();


![images/TugasAplikom5Anas25030630037-073.png](images/TugasAplikom5Anas25030630037-073.png)

# Anaglif di Povray

Untuk menghasilkan anaglif bagi kacamata merah/sian, Povray harus dijalankan dua kali dari posisi kamera yang berbeda.
Ini menghasilkan dua berkas Povray dan dua berkas PNG, yang dimuat dengan fungsi loadanaglyph().


Tentu saja, Anda memerlukan kacamata merah/sian untuk melihat contoh-contoh berikut dengan baik.


Fungsi pov3d() memiliki sakelar sederhana untuk menghasilkan anaglif.


\>pov3d("-exp(-x^2-y^2)/2",r=2,height=45°,\>anaglyph, ...  
\>     center=[0,0,0.5],zoom=3.5);


![images/TugasAplikom5Anas25030630037-074.png](images/TugasAplikom5Anas25030630037-074.png)

Jika Anda membuat adegan dengan objek-objek, Anda perlu memasukkan pembuatan adegan tersebut ke dalam sebuah fungsi,
dan menjalankannya dua kali dengan nilai berbeda untuk parameter anaglif.


\>function myscene ...


      s=povsphere(povc,1);
      cl=povcylinder(-povz,povz,0.5);
      clx=povobject(cl,rotate=xrotate(90°));
      cly=povobject(cl,rotate=yrotate(90°));
      c=povbox([-1,-1,0],1);
      un=povunion([cl,clx,cly,c]);
      obj=povdifference(s,un,povlook(red));
      writeln(obj);
      writeAxes();
    endfunction
</pre>
Fungsi povanaglyph() melakukan semua ini. Parameternya seperti gabungan povstart() dan povend().


\>povanaglyph("myscene",zoom=4.5);


![images/TugasAplikom5Anas25030630037-075.png](images/TugasAplikom5Anas25030630037-075.png)

# Mendefinisikan Objek Sendiri

Antarmuka povray pada Euler berisi banyak objek. Namun Anda tidak terbatas pada objek-objek tersebut. Anda dapat
membuat objek sendiri yang menggabungkan objek lain, atau objek yang sepenuhnya baru.


Kita mendemonstrasikan sebuah torus. Perintah Povray untuk ini adalah "torus". Jadi kita mengembalikan string berisi
perintah ini beserta parameternya. Perhatikan bahwa torus selalu berpusat di titik asal.


\>function povdonat (r1,r2,look="") ...


      return "torus {"+r1+","+r2+look+"}";
    endfunction
</pre>
Berikut adalah torus pertama kita.


\>t1=povdonat(0.8,0.2)


    torus {0.8,0.2}

Mari kita gunakan objek ini untuk membuat torus kedua, yang ditranslasikan dan diputar.


\>t2=povobject(t1,rotate=xrotate(90°),translate=[0.8,0,0])


    object { torus {0.8,0.2}
     rotate 90 *x 
     translate &lt;0.8,0,0&gt;
     }

Sekarang kita menempatkan objek-objek ini ke dalam suatu adegan. Untuk tampilannya, kita menggunakan Phong Shading.
Catatan: perintah povend() memanggil program Povray. Jika terjadi kesalahan, gunakan povend(&lt;exit) agar jendela Povray tetap terbuka.


\>povstart(center=[0.4,0,0],angle=0°,zoom=3.8,aspect=1.5); ...  
\>   writeln(povobject(t1,povlook(green,phong=1))); ...  
\>   writeln(povobject(t2,povlook(green,phong=1))); ...  
\>   povend(h=320,w=480);


![images/TugasAplikom5Anas25030630037-076.png](images/TugasAplikom5Anas25030630037-076.png)

Berikut adalah contoh yang lebih terperinci. Kita menyelesaikan


dan menampilkan titik-titik layak (feasible points) beserta titik optimumnya dalam plot 3D.


\>A=[10,8,4;5,6,8;6,3,2;9,5,6];

\>b=[10,10,10,10]';

\>c=[1,1,1];


Pertama, mari kita periksa apakah contoh ini memiliki solusi.


\>x=simplex(A,b,c,\>max,\>check)'


    [0,  1,  0.5]

Ya, ada solusinya.


Selanjutnya kita mendefinisikan dua objek. Yang pertama adalah bidang


\>function oneplane (a,b,look="") ...


      return povplane(a,b,look)
    endfunction
</pre>
Kemudian kita mendefinisikan irisan dari semua setengah ruang (half spaces) dan sebuah kubus.


\>function adm (A, b, r, look="") ...


      ol=[];
      loop 1 to rows(A); ol=ol|oneplane(A[#],b[#]); end;
      ol=ol|povbox([0,0,0],[r,r,r]);
      return povintersection(ol,look);
    endfunction
</pre>
Sekarang kita dapat memplot adegan tersebut.


\>povstart(angle=120°,center=[0.5,0.5,0.5],zoom=3.5); ...  
\>   writeln(adm(A,b,2,povlook(green,0.4))); ...  
\>   writeAxes(0,1.3,0,1.6,0,1.5); ...  
\>  
Berikut adalah lingkaran di sekitar titik optimum.


\>writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')], ...  
\>     povlook(red,0.9)));


Dan sebuah panah menuju arah titik optimum.


\>writeln(povarrow(x,c\*0.5,povlook(red)));


Kita menambahkan teks ke layar. Teks hanyalah objek 3D. Kita perlu menempatkan dan memutarnya sesuai dengan sudut
pandang kita.


\>writeln(povtext("Linear Problem",[0,0.2,1.3],size=0.05,rotate=5°)); ...  
\>   povend();


![images/TugasAplikom5Anas25030630037-077.png](images/TugasAplikom5Anas25030630037-077.png)

# Contoh Lainnya

Anda dapat menemukan beberapa contoh Povray lainnya di Euler pada berkas-berkas berikut.


Lihat: Examples/Dandelin Spheres


Lihat: Examples/Donat Math


Lihat: Examples/Trefoil Knot


Lihat: Examples/Optimization by Affine Scaling


# 1.

Soal: Visualisasikan permukaan gelombang dua peubah yang didefinisikan oleh persamaan:
$$z = \sin\left(\sqrt{x^2 + y^2}\right) \cdot e^{-0.15(x^2 + y^2)}$$
pada daerah lingkaran berjari-jari $10$.


Penyelesaian: Gunakan koordinat polar $r$ dan $\theta$ agar riak melingkar yang teredam
menjauhi titik pusat dapat tergambar halus tanpa artefak kotak grid.


\>r=linspace(0,10,100); t=linspace(0,2\*pi,160)'; ...  
\>   x=r\*cos(t); y=r\*sin(t); z=sin(sqrt(x^2+y^2))\*exp(-0.15\*(x^2+y^2)); ...  
\>   plot3d(x,y,z,\>hue,\>spectral,grid=[15,30],angle=40°,height=35°):


![images/TugasAplikom5Anas25030630037-078.png](images/TugasAplikom5Anas25030630037-078.png)

Penjelasan Output:
Grafik menampilkan puncak pusat di $(0,0,0)$ yang dikelilingi cincin gelombang konsentris
naik-turun yang amplitudonya semakin mengecil seiring bertambahnya jarak radial $r$.


# 2.

Soal: Gambarkan kurva ruang parametrik berbentuk simpul tiga daun (trefoil knot) di $\mathbb{R}^3$
dengan persamaan parametrik:
$$x(t) = (\sin t + 2\sin 2t)\cos t, \quad y(t) = (\sin t + 2\sin 2t)\sin t, \quad z(t) = -\cos 3t, \quad 0 \le t \le 2\pi$$


Penyelesaian: Hitung koordinat $(x,y,z)$ untuk banyak titik pada interval $[0, 2\pi]$ lalu
gambar sebagai kurva kawat 3D agar saling silang lilitannya terlihat jelas.


\>t=linspace(0,2\*pi,800); ...  
\>   x=(sin(t)+2\*sin(2\*t))\*cos(t); ...  
\>   y=(sin(t)+2\*sin(2\*t))\*sin(t); ...  
\>   z=-cos(3\*t); ...  
\>   plot3d(x,y,z,\>wire,linewidth=2.5,wirecolor=red,zoom=2.5,angle=35°,height=25°):


![images/TugasAplikom5Anas25030630037-079.png](images/TugasAplikom5Anas25030630037-079.png)

Penjelasan Output:
Grafik menampilkan satu loop tertutup berbentuk simpul tiga daun yang saling melilit
di ruang 3D tanpa memotong dirinya sendiri, dengan variasi ketinggian antara $z = -1$ dan $z = 1$.


# 3.

Soal: Tunjukkan secara visual perilaku permukaan di sekitar titik asal $(0,0)$ untuk fungsi:
$$f(x,y) = \frac{x^2 y}{x^4 + y^2}$$


Penyelesaian: Plot permukaan pada rentang kecil di sekitar $(0,0)$ dengan garis kontur
agar terlihat alur cekungan dan punggung yang tajam sepanjang jalur parabola $y = x^2$.


\>plot3d("x^2\*y/(x^4+y^2)",r=1.5,\>hue,\>spectral,\>contour,n=100,angle=30°,height=25°):


![images/TugasAplikom5Anas25030630037-080.png](images/TugasAplikom5Anas25030630037-080.png)

Penjelasan Output:
Grafik memperlihatkan adanya alur curam yang mengarah ke titik asal; sepanjang garis lurus
melalui $(0,0)$ nilai menuju $0$, tetapi sepanjang kurva parabola $y = kx^2$ ketinggiannya
konstan di $\frac{k}{1+k^2}$, menunjukkan limit di $(0,0)$ bergantung pada lintasan.


# 4.

Soal: Visualisasikan permukaan berbentuk corong terbalik yang berputar mengelilingi sumbu-$z$:
$$z = \ln\left(\sqrt{x^2 + y^2}\right), \quad 0.2 \le \sqrt{x^2 + y^2} \le 4$$


Penyelesaian: Gunakan koordinat polar dengan radius minimum $r = 0.2$ agar logaritma natural
tidak mengalami singularitas di $r = 0$, lalu tampilkan dengan kontur ketinggian.


\>r=linspace(0.2,4,80); t=linspace(0,2\*pi,140)'; ...  
\>   x=r\*cos(t); y=r\*sin(t); z=log(r); ...  
\>   plot3d(x,y,z,\>hue,\>spectral,\>contour,grid=[12,24],angle=45°,height=25°):


![images/TugasAplikom5Anas25030630037-081.png](images/TugasAplikom5Anas25030630037-081.png)

Penjelasan Output:
Grafik menampilkan permukaan simetri putar yang menyempit tajam ke bawah menuju pusat
dan melebar perlahan ke arah luar, dengan garis kontur melingkar yang semakin renggang
seiring membesarnya jari-jari.


# 5.

Soal: Gambarkan kurva parametrik 3D berbentuk lissajous ruang yang didefinisikan oleh:
$$\mathbf{r}(t) = \left( \sin(3t), \; \sin(4t), \; \cos(5t) \right), \quad 0 \le t \le 2\pi$$


Penyelesaian: Bangkitkan parameter $t$ pada satu periode penuh lalu plot sebagai kurva
kawat 3D untuk mengamati pola kisi-kisi tiga dimensi yang terbentuk.


\>t=linspace(0,2\*pi,1000); ...  
\>   plot3d(sin(3\*t),sin(4\*t),cos(5\*t),\>wire,linewidth=2,wirecolor=green,zoom=2.2,angle=40°,height=30°):


![images/TugasAplikom5Anas25030630037-082.png](images/TugasAplikom5Anas25030630037-082.png)

Penjelasan Output:
Grafik menampilkan kurva 3D berliku simetris yang mengisi volume kotak $[-1,1]^3$ dengan
pola gelombang harmonik berbeda pada tiap sumbu ($3$, $4$, dan $5$ osilasi per putaran).


# 6.

Soal: Visualisasikan permukaan torus (donat) berjari-jari utama $R = 3$ dan jari-jari tabung $r = 1$
yang didefinisikan secara parametrik:
$$x = (3 + \cos v)\cos u, \quad y = (3 + \cos v)\sin u, \quad z = \sin v, \quad 0 \le u,v \le 2\pi$$


Penyelesaian: Bangkitkan grid sudut $(u,v)$ pada $[0, 2\pi]^2$ dan gunakan skala sumbu yang
proporsional agar bentuk cincin tertutup terlihat bulat sempurna.


\>u=linspace(0,2\*pi,120); v=linspace(0,2\*pi,60)'; ...  
\>   x=(3+cos(v))\*cos(u); y=(3+cos(v))\*sin(u); z=sin(v); ...  
\>   plot3d(x,y,z,\>hue,color=cyan,grid=[12,24],angle=35°,height=30°,scale=[1,1,0.5]):


![images/TugasAplikom5Anas25030630037-083.png](images/TugasAplikom5Anas25030630037-083.png)

Penjelasan Output:
Grafik menampilkan permukaan tertutup berbentuk cincin berlubang di tengah yang mengelilingi
sumbu-$z$ dengan radius pusat lingkaran $3$ dan ketebalan penampang melintang berdiameter $2$.


# 7.

Soal: Gambarkan permukaan pita Mobius satu sisi dengan parameter:
$$x = \left(2 + \frac{v}{2}\cos\frac{u}{2}\right)\cos u, \quad y = \left(2 + \frac{v}{2}\cos\frac{u}{2}\right)\sin u, \quad z = \frac{v}{2}\sin\frac{u}{2}$$
untuk $0 \le u \le 2\pi$ dan $-1 \le v \le 1$.


Penyelesaian: Definisikan vektor $u$ sebagai sudut keliling dan matriks kolom $v$ sebagai
lebar pita, lalu plot permukaan melintir setengah putaran tersebut.


\>u=linspace(0,2\*pi,120); v=linspace(-1,1,30)'; ...  
\>   x=(2+0.5\*v\*cos(u/2))\*cos(u); ...  
\>   y=(2+0.5\*v\*cos(u/2))\*sin(u); ...  
\>   z=0.5\*v\*sin(u/2); ...  
\>   plot3d(x,y,z,\>hue,\>spectral,grid=[12,24],angle=40°,height=30°,scale=[1,1,0.6]):


![images/TugasAplikom5Anas25030630037-084.png](images/TugasAplikom5Anas25030630037-084.png)

Penjelasan Output:
Grafik menampilkan pita melingkar yang mengalami puntiran $180^\circ$ sebelum tersambung
kembali, memperlihatkan permukaan non-orientabel yang hanya memiliki satu sisi dan satu tepi.


# 8.

Soal: Visualisasikan permukaan hiperboloida berdaun satu yang memiliki persamaan:
$$\frac{x^2}{4} + \frac{y^2}{4} - \frac{z^2}{9} = 1$$
untuk $-3 \le z \le 3$.


Penyelesaian: Gunakan parameterisasi hiperbolik $x = 2\cosh v \cos u$, $y = 2\cosh v \sin u$,
$z = 3\sinh v$ untuk $-1 \le v \le 1$ agar permukaan tergambar utuh tanpa lubang.


\>u=linspace(0,2\*pi,100); v=linspace(-1,1,60)'; ...  
\>   x=2\*cosh(v)\*cos(u); y=2\*cosh(v)\*sin(u); z=3\*sinh(v); ...  
\>   plot3d(x,y,z,\>hue,color=orange,grid=[12,24],angle=35°,height=20°):


![images/TugasAplikom5Anas25030630037-085.png](images/TugasAplikom5Anas25030630037-085.png)

Penjelasan Output:
Grafik menampilkan menara pendingin melengkung yang menyempit di bagian pinggang ($z = 0$)
membentuk lingkaran berjari-jari $2$ dan melebar simetris ke arah atas maupun bawah.


# 9.

Soal: Sketsalah grafik permukaan hiperboloida berdaun dua:
$$z^2 - x^2 - y^2 = 1$$
pada rentang $-2 \le x,y \le 2$.


Penyelesaian: Plot cabang atas $z = \sqrt{1 + x^2 + y^2}$ dan cabang bawah $z = -\sqrt{1 + x^2 + y^2}$
secara bersamaan menggunakan parameter `&gt;add` pada panggilan plot kedua.


\>plot3d("sqrt(1+x^2+y^2)",r=2,\>hue,color=blue,n=60,angle=35°,height=20°,zoom=2.2); ...  
\>   plot3d("-sqrt(1+x^2+y^2)",r=2,\>hue,color=cyan,n=60,\>add):


![images/TugasAplikom5Anas25030630037-086.png](images/TugasAplikom5Anas25030630037-086.png)

Penjelasan Output:
Grafik memperlihatkan dua mangkuk parabolik terpisah yang saling membelakangi, dengan titik
puncak masing-masing berada di $(0,0,1)$ dan $(0,0,-1)$ serta ruang kosong di antara keduanya.


# 10.

Soal: Gambarkan kerucut eliptik ganda yang dinyatakan oleh persamaan:
$$z^2 = x^2 + 4y^2$$
untuk $-2 \le z \le 2$.


Penyelesaian: Nyatakan dalam parameter sudut $u \in [0,2\pi]$ dan tinggi $v \in [-2,2]$ dengan
$x = v\cos u$, $y = 0.5v\sin u$, dan $z = v$.


\>u=linspace(0,2\*pi,100); v=linspace(-2,2,60)'; ...  
\>   x=v\*cos(u); y=0.5\*v\*sin(u); z=v; ...  
\>   plot3d(x,y,z,\>hue,\>spectral,grid=[12,24],angle=40°,height=25°):


![images/TugasAplikom5Anas25030630037-087.png](images/TugasAplikom5Anas25030630037-087.png)

Penjelasan Output:
Grafik menampilkan dua bagian kerucut berpenampang elips yang bertemu tepat pada satu titik
puncak di pusat koordinat $(0,0,0)$ dan membuka ke arah sumbu-$z$ positif serta negatif.


# 11.

Soal: Visualisasikan permukaan monkey saddle (pelana monyet) yang memiliki persamaan:
$$z = x^3 - 3xy^2$$
pada daerah cakram berjari-jari $1.5$.


Penyelesaian: Plot langsung ekspresi polinomial berderajat tiga tersebut dengan opsi garis
kontur untuk mengamati tiga lembah dan tiga punggung yang bertemu di titik asal.


\>plot3d("x^3 - 3\*x\*y^2",r=1.5,\>hue,\>spectral,\>contour,n=80,angle=35°,height=30°):


![images/TugasAplikom5Anas25030630037-088.png](images/TugasAplikom5Anas25030630037-088.png)

Penjelasan Output:
Grafik menampilkan permukaan pelana khusus yang memiliki tiga lekukan ke bawah (untuk dua kaki
dan satu ekor) yang dipisahkan secara simetris oleh tiga punggung bukit di sekitar $(0,0,0)$.


# 12.

Soal: Gambarkan permukaan Whitney umbrella (payung Whitney) yang didefinisikan secara parametrik:
$$x = uv, \quad y = u, \quad z = v^2, \quad -1.5 \le u,v \le 1.5$$


Penyelesaian: Bangkitkan grid matriks untuk $u$ dan $v$ lalu plot permukaan yang berpotongan
dengan dirinya sendiri sepanjang sumbu-$z$ positif.


\>u=linspace(-1.5,1.5,80); v=linspace(-1.5,1.5,80)'; ...  
\>   x=u\*v; y=ones(size(v))\*u; z=v^2\*ones(size(u)); ...  
\>   plot3d(x,y,z,\>hue,\>spectral,grid=[15,15],angle=45°,height=25°):


![images/TugasAplikom5Anas25030630037-089.png](images/TugasAplikom5Anas25030630037-089.png)

Penjelasan Output:
Grafik menampilkan permukaan berlipat simetris yang menyempit ke sebuah garis tunggal pada
sumbu-$z$ positif ($x=0, y=0, z \ge 0$), membentuk titik singularitas terjepit di pusat.


# 13.

Soal: Tunjukkan secara visual mengapa limit fungsi dua peubah berikut tidak ada di $(0,0)$:
$$\lim_{(x,y) \to (0,0)} \frac{xy}{x^2 + y^2}$$


Penyelesaian: Gunakan koordinat polar $x = r\cos t$ dan $y = r\sin t$ pada $r \in [0.05, 2]$
agar perilaku permukaan di sekitar lubang singularitas $(0,0)$ terlihat halus.


\>r=linspace(0.05,2,60); t=linspace(0,2\*pi,120)'; ...  
\>   x=r\*cos(t); y=r\*sin(t); z=(x\*y)/(x^2+y^2); ...  
\>   plot3d(x,y,z,\>hue,\>spectral,grid=[12,24],angle=35°,height=30°):


![images/TugasAplikom5Anas25030630037-090.png](images/TugasAplikom5Anas25030630037-090.png)

Penjelasan Output:
Grafik menunjukkan permukaan bergelombang melingkar yang memiliki puncak konstan $z = 0.5$ di
sepanjang garis $y = x$ dan lembah konstan $z = -0.5$ di sepanjang garis $y = -x$.


# 14.

Soal: Visualisasikan permukaan gelombang berdiri dua dimensi yang diberikan oleh fungsi:
$$z = \cos(x)\cos(y), \quad -2\pi \le x,y \le 2\pi$$


Penyelesaian: Plot fungsi trigonometri dua peubah pada persegi $[-2\pi, 2\pi]^2$ dengan
pewarnaan spektral untuk membedakan puncak dan lembah berkala.


\>plot3d("cos(x)\*cos(y)",a=-2\*pi,b=2\*pi,c=-2\*pi,d=2\*pi,\>hue,\>spectral,n=80,angle=35°,height=30°):


![images/TugasAplikom5Anas25030630037-091.png](images/TugasAplikom5Anas25030630037-091.png)

Penjelasan Output:
Grafik menampilkan susunan puncak dan lembah berbentuk seperti wadah telur yang tersusun
secara periodik dan simetris dengan nilai maksimum $z = 1$ dan minimum $z = -1$.


# 15.

Soal: Gambarkan kurva heliks silinder melingkar dengan fungsi vektor:
$$\mathbf{r}(t) = \left( 2\cos t, \; 2\sin t, \; \frac{t}{2} \right), \quad 0 \le t \le 8\pi$$


Penyelesaian: Hitung koordinat lintasan spiral untuk $4$ putaran penuh dan tampilkan sebagai
kurva kawat 3D berwarna biru.


\>t=linspace(0,8\*pi,600); ...  
\>   plot3d(2\*cos(t),2\*sin(t),0.5\*t,\>wire,linewidth=2,wirecolor=blue,zoom=2.5,angle=35°,height=25°):


![images/TugasAplikom5Anas25030630037-092.png](images/TugasAplikom5Anas25030630037-092.png)

Penjelasan Output:
Grafik menampilkan pegas spiral berjari-jari konstan $2$ yang melingkar naik sejajar sumbu-$z$
dengan jarak vertikal antar lilitan sebesar $\pi$ satuan.


# 16.

Soal: Visualisasikan kurva heliks toroidal (lilitan melingkar pada permukaan donat) dengan persamaan:
$$x(t) = (3 + \cos 10t)\cos t, \quad y(t) = (3 + \cos 10t)\sin t, \quad z(t) = \sin 10t, \quad 0 \le t \le 2\pi$$


Penyelesaian: Bangkitkan $1200$ titik parameter $t$ pada $[0, 2\pi]$ agar kumparan rapat di
sekeliling cincin utama tergambar mulus tanpa patah.


\>t=linspace(0,2\*pi,1200); ...  
\>   x=(3+cos(10\*t))\*cos(t); y=(3+cos(10\*t))\*sin(t); z=sin(10\*t); ...  
\>   plot3d(x,y,z,\>wire,linewidth=2,wirecolor=red,zoom=2.2,angle=35°,height=30°):


![images/TugasAplikom5Anas25030630037-093.png](images/TugasAplikom5Anas25030630037-093.png)

Penjelasan Output:
Grafik menampilkan lintasan kawat spiral tertutup yang melilit sebanyak $10$ kali mengelilingi
penampang torus sebelum kembali bertemu di titik awal.


# 17.

Soal: Sketsalah grafik permukaan silinder parabolik di ruang $\mathbb{R}^3$:
$$z = 4 - x^2, \quad -2 \le x \le 2, \; -3 \le y \le 3$$


Penyelesaian: Plot fungsi $z = 4 - x^2$ pada bidang persegi panjang; karena peubah $y$ tidak
muncul secara eksplisit, kurva parabola akan tergeser sejajar sumbu-$y$.


\>plot3d("4 - x^2",a=-2,b=2,c=-3,d=3,\>hue,color=cyan,grid=10,angle=40°,height=25°):


![images/TugasAplikom5Anas25030630037-094.png](images/TugasAplikom5Anas25030630037-094.png)

Penjelasan Output:
Grafik membentuk atap lengkung terowongan yang sejajar dengan sumbu-$y$, memiliki garis puncak
di sepanjang $x = 0, z = 4$ dan memotong bidang-$xy$ pada garis $x = -2$ dan $x = 2$.


# 18.

Soal: Gambarkan bidang singgung permukaan $z = x^2 + y^2$ tepat di titik $(1, 1, 2)$ beserta
paraboloida asalnya.


Penyelesaian: Bidang singgung di $(1,1,2)$ memiliki persamaan $z = 2x + 2y - 2$; plot keduanya
secara tumpang tindih menggunakan `&gt;add` untuk melihat titik persinggungan.


\>plot3d("x^2 + y^2",a=-1,b=2.5,c=-1,d=2.5,\>hue,color=orange,n=50,angle=35°,height=25°); ...  
\>   plot3d("2\*x + 2\*y - 2",a=0,b=2,c=0,d=2,\>hue,color=cyan,n=20,\>add):


![images/TugasAplikom5Anas25030630037-095.png](images/TugasAplikom5Anas25030630037-095.png)

Penjelasan Output:
Grafik menampilkan mangkuk paraboloida eliptik yang disentuh secara mulus dari sisi bawah
oleh sebuah bidang datar miring tepat pada koordinat $(1, 1, 2)$.


# 19.

Soal: Visualisasikan permukaan puncak eksponensial Gaussian dua dimensi:
$$z = 3e^{-(x^2 + y^2)}, \quad -2.5 \le x,y \le 2.5$$


Penyelesaian: Gunakan `plot3d` dengan opsi kontur untuk memperlihatkan bentuk lonceng 3D
simetris yang meluruh cepat mendekati nol di bagian tepi.


\>plot3d("3\*exp(-(x^2+y^2))",r=2.5,\>hue,\>spectral,\>contour,n=80,angle=35°,height=30°):


![images/TugasAplikom5Anas25030630037-096.png](images/TugasAplikom5Anas25030630037-096.png)

Penjelasan Output:
Grafik membentuk bukit lonceng mulus dengan tinggi maksimum $z = 3$ di pusat $(0,0)$ dan
garis-garis kontur berbentuk lingkaran konsentris yang rapat di lereng curam.


# 20.

Soal: Gambarkan permukaan kerang siput (helicoid / tangga spiral) yang didefinisikan oleh:
$$x = v\cos u, \quad y = v\sin u, \quad z = 0.5u, \quad 0 \le u \le 4\pi, \; -2 \le v \le 2$$


Penyelesaian: Bangkitkan grid sudut putar $u$ dan jarak radial $v$ untuk membentuk permukaan
minimal berbentuk bilah baling-baling berputar.


\>u=linspace(0,4\*pi,120); v=linspace(-2,2,40)'; ...  
\>   x=v\*cos(u); y=v\*sin(u); z=0.5\*ones(size(v))\*u; ...  
\>   plot3d(x,y,z,\>hue,\>spectral,grid=[12,24],angle=35°,height=25°):


![images/TugasAplikom5Anas25030630037-097.png](images/TugasAplikom5Anas25030630037-097.png)

Penjelasan Output:
Grafik menampilkan permukaan spiral ganda menyerupai tangga putar yang berotasi mengelilingi
sumbu-$z$ sebanyak dua putaran penuh.


# 21.

Soal: Tunjukkan perilaku visual permukaan fungsi rasional:
$$f(x,y) = \frac{xy(x^2 - y^2)}{x^2 + y^2}$$
di sekitar titik asal $(0,0)$.


Penyelesaian: Gunakan koordinat polar agar titik pusat $(0,0)$ terdefinisi mulus dan tampilkan
kelengkungan empat kelopak pada daerah berjari-jari $2$.


\>r=linspace(0,2,60); t=linspace(0,2\*pi,120)'; ...  
\>   x=r\*cos(t); y=r\*sin(t); z=r^2\*cos(t)\*sin(t)\*(cos(t)^2-sin(t)^2); ...  
\>   plot3d(x,y,z,\>hue,\>spectral,\>contour,grid=[12,24],angle=35°,height=30°):


![images/TugasAplikom5Anas25030630037-098.png](images/TugasAplikom5Anas25030630037-098.png)

Penjelasan Output:
Grafik memperlihatkan permukaan mulus yang bertemu di $(0,0,0)$ dengan empat punggung dan
empat lembah bergantian secara simetris mengelilingi titik pusat.


# 22.

Soal: Visualisasikan permukaan Enneper (salah satu permukaan minimal klasik) dengan persamaan:
$$x = u - \frac{u^3}{3} + uv^2, \quad y = v - \frac{v^3}{3} + u^2 v, \quad z = u^2 - v^2$$
untuk $-1.5 \le u,v \le 1.5$.


Penyelesaian: Hitung koordinat parametrik $(x,y,z)$ pada grid bujur sangkar $(u,v)$ dan
plot dengan pewarnaan spektral.


\>u=linspace(-1.5,1.5,70); v=linspace(-1.5,1.5,70)'; ...  
\>   x=ones(size(v))\*(u-u^3/3)+u\*v^2; ...  
\>   y=v\*(ones(size(u))+u^2)-(v^3/3)\*ones(size(u)); ...  
\>   z=ones(size(v))\*u^2 - v^2\*ones(size(u)); ...  
\>   plot3d(x,y,z,\>hue,\>spectral,grid=[14,14],angle=40°,height=25°):


![images/TugasAplikom5Anas25030630037-099.png](images/TugasAplikom5Anas25030630037-099.png)

Penjelasan Output:
Grafik menampilkan permukaan pelana berlipat yang melengkung simetris dengan tepi bergelombang
di keempat kuadran ruang tiga dimensi.


# 23.

Soal: Gambarkan perpotongan ruang antara permukaan silinder $x^2 + y^2 = 4$ dan bidang miring
$z = x + y + 3$ berupa kurva elips 3D.


Penyelesaian: Parametrisasikan lingkaran dasar $x = 2\cos t$, $y = 2\sin t$ sehingga tinggi
kurva pada bidang adalah $z = 2\cos t + 2\sin t + 3$, lalu plot sebagai kurva kawat 3D.


\>t=linspace(0,2\*pi,400); ...  
\>   x=2\*cos(t); y=2\*sin(t); z=x+y+3; ...  
\>   plot3d(x,y,z,\>wire,linewidth=2.5,wirecolor=blue,zoom=2.5,angle=35°,height=25°):


![images/TugasAplikom5Anas25030630037-100.png](images/TugasAplikom5Anas25030630037-100.png)

Penjelasan Output:
Grafik menampilkan lintasan tertutup berbentuk elips miring yang melayang di ruang $\mathbb{R}^3$
dengan proyeksi mendatar berupa lingkaran berjari-jari $2$.


# 24.

Soal: Visualisasikan permukaan kubah setengah bola atas berjari-jari $3$ dengan persamaan:
$$z = \sqrt{9 - x^2 - y^2}$$


Penyelesaian: Gunakan koordinat polar $x = 3\sin v \cos u$, $y = 3\sin v \sin u$, $z = 3\cos v$
untuk $0 \le v \le \frac{\pi}{2}$ agar tepi bawah setengah bola terpotong rapi pada $z = 0$.


\>u=linspace(0,2\*pi,100); v=linspace(0,pi/2,50)'; ...  
\>   x=3\*sin(v)\*cos(u); y=3\*sin(v)\*sin(u); z=3\*cos(v); ...  
\>   plot3d(x,y,z,\>hue,color=cyan,grid=[12,24],angle=35°,height=25°,scale=[1,1,0.7]):


![images/TugasAplikom5Anas25030630037-101.png](images/TugasAplikom5Anas25030630037-101.png)

Penjelasan Output:
Grafik menampilkan kubah setengah bola mulus yang bertumpu pada lingkaran $x^2 + y^2 = 9$ di
bidang-$xy$ dan mencapai ketinggian puncak di $(0,0,3)$.


# 25.

Soal: Sketsalah grafik permukaan puncak gunung kembar yang didefinisikan oleh fungsi:
$$z = 2e^{-((x-1)^2 + y^2)} + 2e^{-((x+1)^2 + y^2)}, \quad -3 \le x,y \le 3$$


Penyelesaian: Plot penjumlahan dua fungsi Gaussian yang terpisah pada sumbu-$x$ di $x = 1$
dan $x = -1$ beserta garis kontur ketinggiannya.


\>plot3d("2\*exp(-((x-1)^2+y^2)) + 2\*exp(-((x+1)^2+y^2))",r=3,\>hue,\>spectral,\>contour,n=80,angle=35°,height=30°):


![images/TugasAplikom5Anas25030630037-102.png](images/TugasAplikom5Anas25030630037-102.png)

Penjelasan Output:
Grafik memperlihatkan dua puncak bukit simetris di sekitar $(-1,0)$ dan $(1,0)$ yang dihubungkan
oleh lintasan punggung rendah (pelana) tepat di tengah titik asal $(0,0)$.


# 26.

Soal: Gambarkan kurva Viviani yang merupakan perpotongan bola $x^2 + y^2 + z^2 = 4$ dan silinder
$(x - 1)^2 + y^2 = 1$ menggunakan persamaan parametrik:
$$x(t) = 1 + \cos t, \quad y(t) = \sin t, \quad z(t) = 2\sin\left(\frac{t}{2}\right), \quad -2\pi \le t \le 2\pi$$


Penyelesaian: Hitung koordinat kurva pada interval $[-2\pi, 2\pi]$ agar lintasan angka delapan
di permukaan bola tertutup sempurna.


\>t=linspace(-2\*pi,2\*pi,600); ...  
\>   x=1+cos(t); y=sin(t); z=2\*sin(t/2); ...  
\>   plot3d(x,y,z,\>wire,linewidth=2.5,wirecolor=red,zoom=2.5,angle=35°,height=25°):


![images/TugasAplikom5Anas25030630037-103.png](images/TugasAplikom5Anas25030630037-103.png)

Penjelasan Output:
Grafik menampilkan kurva ruang tertutup menyerupai angka delapan yang melengkung di atas
permukaan bola berjari-jari $2$ dan menyilang dirinya sendiri di titik $(2,0,0)$.


# 27.

Soal: Visualisasikan permukaan kincir angin (pinwheel surface) yang diberikan oleh fungsi:
$$z = \sin(3\theta) \cdot r e^{-0.4r^2}, \quad 0 \le r \le 3, \; 0 \le \theta \le 2\pi$$
dalam koordinat polar.


Penyelesaian: Bangkitkan grid radial $r$ dan sudut $t$ lalu ubah ke koordinat Kartesius untuk
memplot enam bilah bukit dan lembah yang berputar.


\>r=linspace(0,3,70); t=linspace(0,2\*pi,140)'; ...  
\>   x=r\*cos(t); y=r\*sin(t); z=sin(3\*t)\*(r\*exp(-0.4\*r^2)); ...  
\>   plot3d(x,y,z,\>hue,\>spectral,grid=[12,24],angle=35°,height=30°):


![images/TugasAplikom5Anas25030630037-104.png](images/TugasAplikom5Anas25030630037-104.png)

Penjelasan Output:
Grafik menampilkan tiga bukit dan tiga lembah berselang-seling yang memancar dari pusat
seperti baling-baling dan merata kembali menuju nol di bagian luar.


# 28.

Soal: Sketsalah grafik permukaan catenoid (permukaan putar kurva katenari) dengan persamaan:
$$x = \cosh v \cos u, \quad y = \cosh v \sin u, \quad z = v, \quad 0 \le u \le 2\pi, \; -1.5 \le v \le 1.5$$


Penyelesaian: Gunakan fungsi hiperbolik `cosh(v)` sebagai jari-jari lingkaran pada setiap
ketinggian $z = v$ untuk mendapatkan permukaan minimal berpinggang ramping.


\>u=linspace(0,2\*pi,100); v=linspace(-1.5,1.5,60)'; ...  
\>   x=cosh(v)\*cos(u); y=cosh(v)\*sin(u); z=v\*ones(size(u)); ...  
\>   plot3d(x,y,z,\>hue,color=orange,grid=[12,24],angle=35°,height=20°):


![images/TugasAplikom5Anas25030630037-105.png](images/TugasAplikom5Anas25030630037-105.png)

Penjelasan Output:
Grafik menampilkan tabung melengkung ke dalam yang berjari-jari minimum $1$ pada bidang $z = 0$
dan melebar simetris ke arah ujung atas dan bawah.


# 29.

Soal: Tunjukkan secara visual keunikan permukaan fungsi:
$$z = \frac{x^3 y - x y^3}{x^2 + y^2}$$
dengan menggunakan garis kontur pada daerah cakram berjari-jari $2$.


Penyelesaian: Nyatakan fungsi dalam koordinat polar $z = r^2 \cos t \sin t (\cos^2 t - \sin^2 t)$
agar pembagian nol di titik asal terhindari dan garis kontur tergambar halus.


\>r=linspace(0,2,60); t=linspace(0,2\*pi,120)'; ...  
\>   x=r\*cos(t); y=r\*sin(t); z=0.25\*r^2\*sin(4\*t); ...  
\>   plot3d(x,y,z,\>hue,\>spectral,\>contour,grid=[12,24],angle=40°,height=30°):


![images/TugasAplikom5Anas25030630037-106.png](images/TugasAplikom5Anas25030630037-106.png)

Penjelasan Output:
Grafik memperlihatkan empat kelopak naik dan empat kelopak turun yang simetris mengelilingi
titik $(0,0,0)$ dengan garis-garis kontur berbentuk kelopak bunga.


# 30.

Soal: Visualisasikan permukaan kawah gunung berapi dengan persamaan:
$$z = (x^2 + y^2) e^{1 - x^2 - y^2}, \quad -2.5 \le x,y \le 2.5$$


Penyelesaian: Plot permukaan simetri putar tersebut pada cakram berjari-jari $2.5$ untuk
melihat cekungan di pusat yang dikelilingi cincin punggung maksimum.


\>plot3d("(x^2+y^2)\*exp(1-x^2-y^2)",r=2.5,\>hue,\>spectral,\>contour,n=80,angle=35°,height=30°):


![images/TugasAplikom5Anas25030630037-107.png](images/TugasAplikom5Anas25030630037-107.png)

Penjelasan Output:
Grafik menampilkan kawah sedalam $z = 0$ tepat di titik pusat $(0,0)$ yang dikelilingi oleh
bibir cincin puncak melingkar berjari-jari $1$ dengan ketinggian maksimum $z = 1$.


# 31.

Soal: Gambarkan kurva spiral logaritmik 3D yang merambat pada permukaan kerucut dengan persamaan:
$$x(t) = e^{0.1t}\cos t, \quad y(t) = e^{0.1t}\sin t, \quad z(t) = e^{0.1t}, \quad -4\pi \le t \le 2\pi$$


Penyelesaian: Hitung koordinat eksponensial untuk $t \in [-4\pi, 2\pi]$ lalu tampilkan sebagai
kurva kawat 3D berwarna biru.


\>t=linspace(-4\*pi,2\*pi,700); ...  
\>   r=exp(0.1\*t); ...  
\>   plot3d(r\*cos(t),r\*sin(t),r,\>wire,linewidth=2,wirecolor=blue,zoom=2.5,angle=35°,height=25°):


![images/TugasAplikom5Anas25030630037-108.png](images/TugasAplikom5Anas25030630037-108.png)

Penjelasan Output:
Grafik menampilkan lintasan spiral yang melilit rapat di dekat puncak bawah $(0,0,0)$ lalu
melebar dan naik secara eksponensial mengikuti selimut kerucut $x^2 + y^2 = z^2$.


# 32.

Soal: Visualisasikan permukaan tangga spiral halus (arctangent surface) yang didefinisikan oleh:
$$z = \operatorname{atan2}(y, x)$$
pada daerah cincin $0.2 \le \sqrt{x^2 + y^2} \le 2.5$.


Penyelesaian: Gunakan koordinat polar $x = r\cos t$, $y = r\sin t$, dan $z = t$ untuk
$0 \le t \le 2\pi$ agar lompatan sudut di sumbu-$x$ positif terlihat jelas.


\>r=linspace(0.2,2.5,50); t=linspace(0,2\*pi,120)'; ...  
\>   x=r\*cos(t); y=r\*sin(t); z=t\*ones(size(r)); ...  
\>   plot3d(x,y,z,\>hue,\>spectral,grid=[10,24],angle=35°,height=25°):


![images/TugasAplikom5Anas25030630037-109.png](images/TugasAplikom5Anas25030630037-109.png)

Penjelasan Output:
Grafik menampilkan bidang miring melingkar yang naik secara linear terhadap sudut putar $\theta$
dari $z = 0$ hingga $z = 2\pi$, membentuk tebing lompatan vertikal sepanjang $x &gt; 0, y = 0$.


# 33.

Soal: Sketsalah grafik permukaan silinder hiperbolik di ruang $\mathbb{R}^3$:
$$y^2 - x^2 = 1, \quad -2 \le x \le 2, \; -2 \le z \le 2$$


Penyelesaian: Plot kedua cabang permukaan $y = \sqrt{1 + x^2}$ dan $y = -\sqrt{1 + x^2}$ sebagai
fungsi parametrik $x = u$, $y = \pm\sqrt{1+u^2}$, $z = v$ menggunakan `&gt;add`.


\>u=linspace(-2,2,50); v=linspace(-2,2,40)'; ...  
\>   x=ones(size(v))\*u; y=ones(size(v))\*sqrt(1+u^2); z=v\*ones(size(u)); ...  
\>   plot3d(x,y,z,\>hue,color=cyan,n=40,angle=35°,height=25°,zoom=2.2); ...  
\>   plot3d(x,-y,z,\>hue,color=orange,n=40,\>add):


![images/TugasAplikom5Anas25030630037-110.png](images/TugasAplikom5Anas25030630037-110.png)

Penjelasan Output:
Grafik memperlihatkan dua dinding lengkung vertikal yang saling membelakangi sejajar sumbu-$z$,
dengan jarak terdekat antara kedua dinding sebesar $2$ satuan pada garis $x = 0$.


# 34.

Soal: Visualisasikan permukaan limas segiempat terbalik menggunakan fungsi nilai mutlak:
$$z = |x| + |y|, \quad -2 \le x,y \le 2$$


Penyelesaian: Plot langsung ekspresi `abs(x)+abs(y)` dengan garis kontur untuk memperlihatkan
kontur berbentuk belah ketupat (persegi miring) pada setiap ketinggian.


\>plot3d("abs(x)+abs(y)",a=-2,b=2,c=-2,d=2,\>hue,\>spectral,\>contour,n=80,angle=35°,height=25°):


![images/TugasAplikom5Anas25030630037-111.png](images/TugasAplikom5Anas25030630037-111.png)

Penjelasan Output:
Grafik membentuk corong limas bersisi empat datar yang meruncing tajam di titik $(0,0,0)$
dengan empat rusuk lurus sepanjang sumbu koordinat dan garis kontur berbentuk persegi miring.


# 35.

Soal: Gambarkan kurva ruang mahkota (crown curve) yang didefinisikan oleh fungsi vektor:
$$\mathbf{r}(t) = \left( 2\cos t, \; 2\sin t, \; \cos(4t) \right), \quad 0 \le t \le 2\pi$$


Penyelesaian: Hitung koordinat titik sepanjang lingkaran berjari-jari $2$ dengan osilasi
vertikal empat kali per putaran, lalu plot sebagai kurva kawat 3D.


\>t=linspace(0,2\*pi,500); ...  
\>   plot3d(2\*cos(t),2\*sin(t),cos(4\*t),\>wire,linewidth=2.5,wirecolor=red,zoom=2.5,angle=35°,height=25°):


![images/TugasAplikom5Anas25030630037-112.png](images/TugasAplikom5Anas25030630037-112.png)

Penjelasan Output:
Grafik menampilkan lintasan lingkaran bergelombang di atas permukaan silinder dengan empat
puncak di $z = 1$ dan empat lembah di $z = -1$ yang tersusun simetris.


# 36.

Soal: Visualisasikan permukaan kubah kosinus berbatas lingkaran:
$$z = \cos\left(\frac{\pi}{2}\sqrt{x^2 + y^2}\right), \quad \sqrt{x^2 + y^2} \le 1$$


Penyelesaian: Gunakan koordinat polar dengan radius $0 \le r \le 1$ agar dasar kubah menempel
rata dan mulus tepat pada lingkaran satuan di bidang-$xy$.


\>r=linspace(0,1,50); t=linspace(0,2\*pi,120)'; ...  
\>   x=r\*cos(t); y=r\*sin(t); z=cos(0.5\*pi\*r); ...  
\>   plot3d(x,y,z,\>hue,\>spectral,grid=[10,24],angle=35°,height=30°):


![images/TugasAplikom5Anas25030630037-113.png](images/TugasAplikom5Anas25030630037-113.png)

Penjelasan Output:
Grafik membentuk kubah cembung halus dengan tinggi puncak $z = 1$ di titik pusat $(0,0)$ yang
melandai dan menyentuh bidang $z = 0$ tepat pada lingkaran $x^2 + y^2 = 1$.


# 37.

Soal: Tunjukkan secara visual keunikan permukaan fungsi eksponensial terbalik:
$$z = e^{-1/(x^2 + y^2)}$$
pada daerah cakram berjari-jari $2$.


Penyelesaian: Gunakan koordinat polar untuk $0.05 \le r \le 2$ sehingga fungsi datar ekstrem
di sekitar titik asal $(0,0)$ dapat divisualisasikan tanpa pembagian nol.


\>r=linspace(0.05,2,60); t=linspace(0,2\*pi,120)'; ...  
\>   x=r\*cos(t); y=r\*sin(t); z=exp(-1/r^2); ...  
\>   plot3d(x,y,z,\>hue,\>spectral,\>contour,grid=[12,24],angle=35°,height=25°):


![images/TugasAplikom5Anas25030630037-114.png](images/TugasAplikom5Anas25030630037-114.png)

Penjelasan Output:
Grafik memperlihatkan cekungan dasar yang sangat rata menyentuh $z = 0$ di sekitar titik asal
(semua turunan parsialnya bernilai nol di $(0,0)$), lalu menanjak melingkar mendekati $z = 1$.


# 38.

Soal: Visualisasikan permukaan tanduk Gabriel (Gabriel's horn) pada interval $1 \le x \le 6$:
$$y^2 + z^2 = \frac{1}{x^2}$$


Penyelesaian: Parametrisasikan permukaan putar mengelilingi sumbu-$x$ dengan $x = u$,
$y = \frac{1}{u}\cos v$, dan $z = \frac{1}{u}\sin v$ untuk $1 \le u \le 6$ dan $0 \le v \le 2\pi$.


\>u=linspace(1,6,80); v=linspace(0,2\*pi,100)'; ...  
\>   x=ones(size(v))\*u; y=(1/u)\*cos(v); z=(1/u)\*sin(v); ...  
\>   plot3d(x,y,z,\>hue,color=orange,grid=[15,20],angle=40°,height=20°):


![images/TugasAplikom5Anas25030630037-115.png](images/TugasAplikom5Anas25030630037-115.png)

Penjelasan Output:
Grafik menampilkan corong terompet panjang yang melebar di mulut kiri ($x = 1$, jari-jari $1$)
dan menyempit secara asimtotik mendekati sumbu-$x$ ke arah kanan.


# 39.

Soal: Gambarkan perpotongan dua permukaan paraboloida $z = x^2 + y^2$ dan bidang miring $z = 2x + 3$
menggunakan kurva parametrik 3D.


Penyelesaian: Substitusi menghasilkan $(x - 1)^2 + y^2 = 4$, sehingga kurva dapat ditulis
sebagai $x = 1 + 2\cos t$, $y = 2\sin t$, dan $z = 5 + 4\cos t$ untuk $0 \le t \le 2\pi$.


\>t=linspace(0,2\*pi,400); ...  
\>   x=1+2\*cos(t); y=2\*sin(t); z=5+4\*cos(t); ...  
\>   plot3d(x,y,z,\>wire,linewidth=2.5,wirecolor=green,zoom=2.5,angle=35°,height=25°):


![images/TugasAplikom5Anas25030630037-116.png](images/TugasAplikom5Anas25030630037-116.png)

Penjelasan Output:
Grafik menampilkan lintasan elips tertutup di ruang $\mathbb{R}^3$ yang berpusat di $(1, 0, 5)$
dengan bayangan proyeksi pada bidang-$xy$ berupa lingkaran berpusat di $(1,0)$ berjari-jari $2$.


# 40.

Soal: Visualisasikan permukaan pelana gelombang melingkar yang didefinisikan oleh:
$$z = (x^2 - y^2) e^{-0.3(x^2 + y^2)}, \quad -3 \le x,y \le 3$$


Penyelesaian: Plot perkalian fungsi pelana hiperbolik dengan faktor peredam Gaussian agar
tampak dua puncak dan dua lembah yang melandai halus menuju nol di tepi.


\>plot3d("(x^2 - y^2)\*exp(-0.3\*(x^2+y^2))",r=3,\>hue,\>spectral,\>contour,n=80,angle=35°,height=30°):


![images/TugasAplikom5Anas25030630037-117.png](images/TugasAplikom5Anas25030630037-117.png)

# 41.

Soal: Renderlah permukaan gelombang dua peubah secara fotorealistik menggunakan POV-Ray
pada Euler Math Toolbox dengan persamaan:
$$z = \sin\left(\sqrt{x^2 + y^2}\right) \cdot e^{-0.15(x^2 + y^2)}$$
pada rentang $-5 \le x,y \le 5$.


Penyelesaian: Bangkitkan grid $(x,y)$ dan matriks ketinggian $z$, lalu gunakan `pov3d`
dengan pencahayaan `&gt;shadow` agar riak gelombang tampak nyata.


\>x=linspace(-5,5,80); y=linspace(-5,5,80)'; ...  
\>   z=sin(sqrt(x^2+y^2))\*exp(-0.15\*(x^2+y^2)); ...  
\>   pov3d(x,y,z,\>shadow,angle=40°,height=35°,zoom=2.2):


![images/TugasAplikom5Anas25030630037-118.png](images/TugasAplikom5Anas25030630037-118.png)

![images/TugasAplikom5Anas25030630037-119.png](images/TugasAplikom5Anas25030630037-119.png)

Penjelasan Output:
POV-Ray menghasilkan render 3D fotorealistik dengan bayangan dan pantulan cahaya
pada puncak serta lembah gelombang konsentris yang semakin meredam ke arah luar.


# 42.

Soal: Buatlah visualisasi POV-Ray untuk permukaan paraboloida hiperbolik (pelana kuda):
$$z = y^2 - x^2, \quad -2 \le x,y \le 2$$


Penyelesaian: Definisikan grid koordinat dan nilai $z = y^2 - x^2$, lalu panggil
`pov3d` untuk melihat kelengkungan pelana dengan pencahayaan tiga dimensi yang halus.


\>x=linspace(-2,2,70); y=linspace(-2,2,70)'; ...  
\>   z=y^2-x^2; ...  
\>   pov3d(x,y,z,\>shadow,angle=45°,height=30°,zoom=2.4):


![images/TugasAplikom5Anas25030630037-120.png](images/TugasAplikom5Anas25030630037-120.png)

![images/TugasAplikom5Anas25030630037-121.png](images/TugasAplikom5Anas25030630037-121.png)

Penjelasan Output:
Render POV-Ray memperlihatkan permukaan pelana dengan bayangan lembut yang menegaskan
lekukan ke atas sepanjang sumbu-$y$ dan lekukan ke bawah sepanjang sumbu-$x$.


# 43.

Soal: Renderlah permukaan torus (donat) dengan jari-jari utama $R = 3$ dan jari-jari
tabung $r = 1$ menggunakan POV-Ray:
$$x = (3 + \cos v)\cos u, \quad y = (3 + \cos v)\sin u, \quad z = \sin v, \quad 0 \le u,v \le 2\pi$$


Penyelesaian: Hitung matriks koordinat parametrik $(x,y,z)$ pada grid $(u,v)$ lalu
render menggunakan `pov3d` dengan bayangan `&gt;shadow`.


\>u=linspace(0,2\*pi,100); v=linspace(0,2\*pi,60)'; ...  
\>   x=(3+cos(v))\*cos(u); y=(3+cos(v))\*sin(u); z=sin(v); ...  
\>   pov3d(x,y,z,\>shadow,angle=35°,height=30°,zoom=2.2):


![images/TugasAplikom5Anas25030630037-122.png](images/TugasAplikom5Anas25030630037-122.png)

![images/TugasAplikom5Anas25030630037-123.png](images/TugasAplikom5Anas25030630037-123.png)

Penjelasan Output:
POV-Ray menampilkan cincin donat tertutup bertekstur halus dengan pencahayaan realistis
yang menonjolkan lengkungan melingkar di sekitar lubang tengah.


# 44.

Soal: Visualisasikan permukaan kubah gunung berapi secara fotorealistik dengan POV-Ray
berdasarkan persamaan:
$$z = (x^2 + y^2) e^{1 - x^2 - y^2}, \quad -2.5 \le x,y \le 2.5$$


Penyelesaian: Bangkitkan grid $x$ dan $y$, hitung nilai $z$, lalu render dengan `pov3d`
untuk memperlihatkan kawah pusat dan bibir cincin puncak secara detail.


\>x=linspace(-2.5,2.5,80); y=linspace(-2.5,2.5,80)'; ...  
\>   z=(x^2+y^2)\*exp(1-x^2-y^2); ...  
\>   pov3d(x,y,z,\>shadow,angle=35°,height=30°,zoom=2.3):


![images/TugasAplikom5Anas25030630037-124.png](images/TugasAplikom5Anas25030630037-124.png)

![images/TugasAplikom5Anas25030630037-125.png](images/TugasAplikom5Anas25030630037-125.png)

Penjelasan Output:
Grafik hasil render POV-Ray menampilkan cekungan kawah di tengah yang dikelilingi bibir
melingkar dengan gradasi bayangan yang jelas di sisi lereng dalam dan luar.


# 45.

Soal: Renderlah permukaan catenoid (permukaan putar katenari) menggunakan POV-Ray
dengan persamaan parametrik:
$$x = \cosh v \cos u, \quad y = \cosh v \sin u, \quad z = v, \quad 0 \le u \le 2\pi, \; -1.5 \le v \le 1.5$$


Penyelesaian: Susun grid parametrik $(x,y,z)$ menggunakan fungsi hiperbolik dan trigonometri,
kemudian render menggunakan `pov3d` dengan bayangan `&gt;shadow`.


\>u=linspace(0,2\*pi,100); v=linspace(-1.5,1.5,60)'; ...  
\>   x=cosh(v)\*cos(u); y=cosh(v)\*sin(u); z=v\*ones(size(u)); ...  
\>   pov3d(x,y,z,\>shadow,angle=35°,height=20°,zoom=2.4):


![images/TugasAplikom5Anas25030630037-126.png](images/TugasAplikom5Anas25030630037-126.png)

![images/TugasAplikom5Anas25030630037-127.png](images/TugasAplikom5Anas25030630037-127.png)

Penjelasan Output:
POV-Ray menghasilkan tampilan 3D realistis dari permukaan minimal berbentuk pinggang ramping
di $z = 0$ yang melebar simetris ke arah atas dan bawah.
Penjelasan Output:
Grafik menampilkan titik pelana di pusat $(0,0,0)$ yang diapit oleh dua bukit simetris di
sepanjang sumbu-$x$ dan dua cekungan lembah simetris di sepanjang sumbu-$y$.


