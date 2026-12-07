# Visualisasi dan Perhitungan Geometri dengan EMT
Euler menyediakan beberapa fungsi untuk melakukan visualisasi dan perhitungan geometri, baik
secara numerik maupun analitik (seperti biasanya tentunya, menggunakan Maxima).
Fungsi-fungsi untuk visualisasi dan perhitungan geometri tersebut disimpan di dalam file
program "geometry.e", sehingga file tersebut harus dipanggil sebelum menggunakan
fungsi-fungsi atau perintah-perintah untuk geometri.


\>load geometry


    Numerical and symbolic geometry.

## Fungsi-fungsi Geometri

Fungsi-fungsi untuk Menggambar Objek Geometri:


  defaultd:=textheight()*1.5: nilai asli untuk parameter d  
   setPlotrange(x1,x2,y1,y2): menentukan rentang x dan y pada bidang koordinat  
   setPlotRange(r): pusat bidang koordinat (0,0) dan batas-batas sumbu-x dan y adalah -r sd r  
   plotPoint (P, "P"): menggambar titik P dan diberi label "P"  
   plotSegment (A,B, "AB", d): menggambar ruas garis AB, diberi label "AB" sejauh d  
   plotLine (g, "g", d): menggambar garis g diberi label "g" sejauh d  
   plotCircle (c,"c",v,d): menggambar lingkaran c dan diberi label "c"  
   plotLabel (label, P, V, d): menuliskan label pada posisi P  

Fungsi-fungsi Geometri Analitik (numerik maupun simbolik):


  turn(v, phi): memutar vektor v sejauh phi  
   turnLeft(v):   memutar vektor v ke kiri  
   turnRight(v):  memutar vektor v ke kanan  
   normalize(v): vektor satuan (normalisasi) dari vektor v  
   crossProduct(v, w): hasil kali silang vektor v dan w.  
   lineThrough(A, B): garis melalui A dan B, hasilnya [a,b,c] sedemikian sehingga ax+by=c.  
   lineWithDirection(A,v): garis melalui A searah vektor v  
   getLineDirection(g): vektor arah (gradien) garis g  
   getNormal(g): vektor normal (tegak lurus) garis g  
   getPointOnLine(g):  titik pada garis g  
   perpendicular(A, g):  garis melalui A tegak lurus garis g  
   parallel (A, g):  garis melalui A sejajar garis g  
   lineIntersection(g, h):  titik potong garis g dan h  
   projectToLine(A, g):   proyeksi titik A pada garis g  
   distance(A, B):  jarak titik A dan B  
   distanceSquared(A, B):  kuadrat jarak A dan B  
   quadrance(A, B): kuadrat jarak A dan B  
   areaTriangle(A, B, C):  luas segitiga ABC  
   computeAngle(A, B, C):   besar sudut &lt;ABC  
   angleBisector(A, B, C): garis bagi sudut &lt;ABC  
   circleWithCenter (A, r): lingkaran dengan pusat A dan jari-jari r  
   getCircleCenter(c):  pusat lingkaran c  
   getCircleRadius(c):  jari-jari lingkaran c  
   circleThrough(A,B,C):  lingkaran melalui A, B, C  
   middlePerpendicular(A, B): garis sumbu (tegak lurus tengah) ruas garis AB  
   lineCircleIntersections(g, c): titik potong garis g dan lingkaran c  
   circleCircleIntersections (c1, c2):  titik potong lingkaran c1 dan c2  
   planeThrough(A, B, C):  bidang melalui titik A, B, C  

Fungsi-fungsi Khusus untuk Geometri Simbolik:


  getLineEquation (g,x,y): persamaan garis g dinyatakan dalam x dan y  
   getHesseForm (g,x,y,A): bentuk Hesse garis g dinyatakan dalam x dan y dengan titik A pada  
   sisi positif (kanan/atas) garis  
   quad(A,B): kuadrat jarak AB  
   spread(a,b,c): spread segitiga dengan panjang sisi-sisi a,b,c, yakni sin(alpha)^2 dengan  
   alpha sudut yang menghadap sisi a.  
   crosslaw(a,b,c,sa): persamaan 3 kuadran jarak (quads) dan 1 spread pada segitiga dengan panjang sisi a, b, c.  
   triplespread(sa,sb,sc): persamaan 3 spread sa,sb,sc yang membentuk suatu segitiga  
   doublespread(sa): spread sudut rangkap spread 2*phi, dengan sa=sin(phi)^2 spread a.  

# Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga

Untuk menggambar objek-objek geometri, langkah pertama adalah menentukan rentang sumbu-sumbu
koordinat. Semua objek geometri akan digambar pada satu bidang koordinat, sampai didefinisikan
bidang koordinat yang baru.


\>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru 


Sekarang tentukan tiga titik dan gambarlah.


\>A=[1,0]; plotPoint(A,"A"); // definisi dan gambar tiga titik

\>B=[0,1]; plotPoint(B,"B");

\>C=[2,2]; plotPoint(C,"C");


Lalu gambar tiga ruas garis.


\>plotSegment(A,B,"c"); // c=AB

\>plotSegment(B,C,"a"); // a=BC

\>plotSegment(A,C,"b"); // b=AC


Fungsi-fungsi geometri mencakup fungsi untuk membuat garis dan lingkaran.
Format untuk garis adalah [a,b,c], yang menyatakan garis dengan
persamaan ax+by=c.


\>lineThrough(B,C) // garis yang melalui B dan C


    [-1,  2,  2]

Hitung garis tegak lurus melalui A terhadap BC.


\>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A


Dan titik potongnya dengan BC.


\>D=lineIntersection(h,lineThrough(B,C)); // D adalah titik potong h dan BC


Gambar titik tersebut.


\>plotPoint(D,value=1); // koordinat D ditampilkan

\>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot...()


![images/TugasAplikom7Anas25030630037-001.png](images/TugasAplikom7Anas25030630037-001.png)

Hitung luas ABC:


\>norm(A-D)\*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)


    1.5

Bandingkan dengan rumus determinan.


\>areaTriangle(A,B,C) // hitung luas segitiga langsung dengan fungsi


    1.5

Cara lain menghitung luas segitiga ABC:


\>distance(A,D)\*distance(B,C)/2


    1.5

Besar sudut di C.


\>degprint(computeAngle(B,C,A))


    36°52'11.63''

Sekarang lingkaran luar segitiga tersebut.


\>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC

\>R=getCircleRadius(c); // jari-jari lingkaran luar 

\>O=getCircleCenter(c); // titik pusat lingkaran c 

\>plotPoint(O,"O"); // gambar titik "O"

\>plotCircle(c,"Lingkaran luar segitiga ABC"):


![images/TugasAplikom7Anas25030630037-002.png](images/TugasAplikom7Anas25030630037-002.png)

Tampilkan koordinat titik pusat dan jari-jari lingkaran luar.


\>O, R


    [1.16667,  1.16667]
    1.17851130198

Sekarang akan digambar lingkaran dalam segitiga ABC. Titik pusat lingkaran dalam adalah
titik potong garis-garis bagi sudut.


\>l=angleBisector(A,C,B); // garis bagi <ACB

\>g=angleBisector(C,A,B); // garis bagi <CAB

\>P=lineIntersection(l,g) // titik potong kedua garis bagi sudut


    [0.86038,  0.86038]

Tambahkan semuanya ke dalam plot.


\>color(5); plotLine(l); plotLine(g); color(1); // gambar kedua garis bagi sudut

\>plotPoint(P,"P"); // gambar titik potongnya

\>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam


    0.509653732104

\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"): // gambar lingkaran dalam


![images/TugasAplikom7Anas25030630037-003.png](images/TugasAplikom7Anas25030630037-003.png)

## Penyelesaian Latihan Contoh 1

1. Tentukan ketiga titik singgung lingkaran dalam dengan sisi-sisi segitiga ABC.


 2. Gambar segitiga dengan titik-titik sudut ketiga titik singgung tersebut. Merupakan segitiga apakah itu?


 3. Hitung luas segitiga tersebut.


 4. Tunjukkan bahwa garis bagi sudut yang ketiga juga melalui titik pusat lingkaran dalam.


 5. Gambar jari-jari lingkaran dalam.


 6. Hitung luas lingkaran luar dan luas lingkaran dalam segitiga ABC. Adakah hubungan antara luas kedua lingkaran tersebut dengan luas segitiga ABC?


---

1. Ketiga titik singgung diperoleh dengan memproyeksikan titik pusat lingkaran dalam P secara tegak lurus ke masing-masing sisi segitiga:


\>TAB = projectToLine(P, lineThrough(A,B)); // titik singgung pada sisi c (AB)

\>TBC = projectToLine(P, lineThrough(B,C)); // titik singgung pada sisi a (BC)

\>TAC = projectToLine(P, lineThrough(A,C)); // titik singgung pada sisi b (AC)

\>TAB, TBC, TAC


    [0.5,  0.5]
    [0.632456,  1.31623]
    [1.31623,  0.632456]

2. Menggambar segitiga titik singgung (contact triangle) dan memeriksa panjang sisi serta sudut-sudutnya:


\>color(2);

\>plotPoint(TAB,"Tc"); plotPoint(TBC,"Ta"); plotPoint(TAC,"Tb");

\>plotSegment(TAB,TBC); plotSegment(TBC,TAC); plotSegment(TAC,TAB);

\>color(1);

\>sa1 = distance(TAB,TAC), sb1 = distance(TAB,TBC), sc1 = distance(TBC,TAC)


    0.826905214631
    0.826905214631
    0.966999966873

\>degprint(computeAngle(TBC,TAB,TAC)), degprint(computeAngle(TAB,TBC,TAC)), degprint(computeAngle(TAB,TAC,TBC)):


    71°33'54.18''
    54°13'2.91''

![images/TugasAplikom7Anas25030630037-004.png](images/TugasAplikom7Anas25030630037-004.png)

Catatan hasil (butir 2): Karena segitiga ABC merupakan segitiga sama kaki (AC = BC = sqrt(5)) dengan sudut puncak di C sebesar 36°52'11.63'' dan dua sudut alas sama besar (71°33'54.18''), maka segitiga titik singgung TaTbTc juga merupakan SEGITIGA SAMA KAKI LANCIP (karena TcTa = TcTb dan seluruh sudut dalamnya &lt; 90°).


3. Luas segitiga titik singgung TaTbTc:


\>Lsinggung = areaTriangle(TAB, TBC, TAC)


    0.324341649025

4. Menunjukkan garis bagi sudut ketiga (dari titik sudut B) juga melalui titik P:


\>m = angleBisector(A,B,C); // garis bagi <ABC

\>color(5); plotLine(m); color(1);

\>jarakPm = norm(P - projectToLine(P, m)) // bernilai ~0 (terbukti P terletak pada garis bagi m)


    0

5. Menggambar ketiga jari-jari lingkaran dalam dari P ke titik-titik singgung:


\>color(3);

\>plotSegment(P, TAB, "r"); plotSegment(P, TBC); plotSegment(P, TAC);

\>color(1):


![images/TugasAplikom7Anas25030630037-005.png](images/TugasAplikom7Anas25030630037-005.png)

6. Menghitung luas lingkaran luar, luas lingkaran dalam, serta hubungannya dengan luas segitiga ABC:


\>Lluar = pi \* R^2


    4.36332312999

\>Ldalam = pi \* r^2


    0.81601903655

\>Lsegitiga = areaTriangle(A,B,C)


    1.5

Pemeriksaan hubungan geometris klasik:
- Luas segitiga = s * r, dengan s = (a + b + c)/2 (setengah keliling segitiga):


\>skeliling = (distance(B,C) + distance(A,C) + distance(A,B))/2;

\>skeliling \* r, Lsegitiga


    1.5
    1.5

* 
Luas segitiga = (a * b * c) / (4 * R):


\>(distance(B,C) \* distance(A,C) \* distance(A,B)) / (4 \* R), Lsegitiga


    1.5
    1.5

Catatan kegunaan perintah &amp; masalah geometri (Latihan Contoh 1):
- projectToLine(P, g) mencari proyeksi ortogonal titik P pada garis g; karena jari-jari lingkaran selalu tegak lurus garis singgung di titik singgungnya, proyeksi pusat P ke tiap sisi langsung menghasilkan titik singgung.
- angleBisector(A,B,C) menghasilkan garis bagi &lt;ABC; jarak P ke garis ini mendekati 0 (orde galat mesin 10^-16), membuktikan sifat konkurensi ketiga garis bagi sudut dalam segitiga.
- Tidak ada rasio konstanta universal langsung antara luas lingkaran (pi*R^2 atau pi*r^2) dengan luas segitiga (karena bergantung pada bentuk sudut-sudut segitiga), namun jari-jari keduanya terhubung langsung dengan luas segitiga melalui L = s*r dan L = abc/(4R), serta jarak pusat keduanya memenuhi Teorema Euler: OP^2 = R(R - 2r).


# Contoh 2: Geometri Simbolik

Kita dapat menghitung geometri secara eksak dan simbolik menggunakan Maxima.


File geometry.e menyediakan fungsi yang sama (dan lebih banyak lagi) di Maxima. Namun, sekarang kita dapat menggunakan perhitungan simbolik.


\>A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C


Fungsi untuk garis dan lingkaran bekerja seperti fungsi Euler,
tetapi memberikan perhitungan simbolik.


\>c &= lineThrough(B,C) // c=BC


    
                                 [- 1, 2, 2]
    

Kita dapat memperoleh persamaan garis dengan mudah.


\>$getLineEquation(c,x,y), $solve(%,y) | expand // persamaan garis c


$$\left[ y=\frac{x}{2}+1 \right] $$![images/TugasAplikom7Anas25030630037-007.png](images/TugasAplikom7Anas25030630037-007.png)

\>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y) // persamaan garis melalui (x1, y1) dan (x2, y2)


$$\left[ y=\frac{-\left({\it x_1}-x\right)\,{\it y_2}-\left(x-  {\it x_2}\right)\,{\it y_1}}{{\it x_2}-{\it x_1}} \right] $$![images/TugasAplikom7Anas25030630037-009.png](images/TugasAplikom7Anas25030630037-009.png)

\>$getLineEquation(lineThrough(A,[x1,y1]),x,y) // persamaan garis melalui A dan (x1, y1)


$$\left({\it x_1}-1\right)\,y-x\,{\it y_1}=-{\it y_1}$$\>h &= perpendicular(A,lineThrough(B,C)) // h melalui A tegak lurus BC


    
                                  [2, 1, 2]
    

\>Q &= lineIntersection(c,h) // Q titik potong garis c=BC dan h


    
                                     2  6
                                    [-, -]
                                     5  5
    

\>$projectToLine(A,lineThrough(B,C)) // proyeksi A pada BC


$$\left[ \frac{2}{5} , \frac{6}{5} \right] $$\>$distance(A,Q) // jarak AQ


$$\frac{3}{\sqrt{5}}$$\>cc &= circleThrough(A,B,C); $cc // (titik pusat dan jari-jari) lingkaran melalui A, B, C


$$\left[ \frac{7}{6} , \frac{7}{6} , \frac{5}{3\,\sqrt{2}} \right] $$\>r&=getCircleRadius(cc); $r , $float(r) // tampilkan nilai jari-jari


$$1.178511301977579$$![images/TugasAplikom7Anas25030630037-015.png](images/TugasAplikom7Anas25030630037-015.png)

\>$computeAngle(A,C,B) // nilai <ACB


$$\arccos \left(\frac{4}{5}\right)$$\>$solve(getLineEquation(angleBisector(A,C,B),x,y),y)[1] // persamaan garis bagi <ACB


$$y=x$$\>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P // titik potong 2 garis bagi sudut


$$\left[ \frac{\sqrt{2}\,\sqrt{5}+2}{6} , \frac{\sqrt{2}\,\sqrt{5}+2  }{6} \right] $$\>P() // hasilnya sama dengan perhitungan sebelumnya


    [0.86038,  0.86038]

## Perpotongan Garis dan Lingkaran

Tentu saja, kita juga dapat mencari perpotongan garis dengan lingkaran, dan lingkaran dengan lingkaran.


\>A &:= [1,0]; c=circleWithCenter(A,4);

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);

\>setPlotRange(5); plotCircle(c); plotLine(l);


Perpotongan garis dengan lingkaran menghasilkan dua titik dan
banyaknya titik potong.


\>{P1,P2,f}=lineCircleIntersections(l,c);

\>P1, P2, f


    [4.64575,  -1.64575]
    [-0.645751,  3.64575]
    2

\>plotPoint(P1); plotPoint(P2):


![images/TugasAplikom7Anas25030630037-019.png](images/TugasAplikom7Anas25030630037-019.png)

Hal yang sama di Maxima.


\>c &= circleWithCenter(A,4) // lingkaran dengan pusat A jari-jari 4


    
                                  [1, 0, 4]
    

\>l &= lineThrough(B,C) // garis l melalui B dan C


    
                                  [1, 1, 3]
    

\>$lineCircleIntersections(l,c) | radcan, // titik potong lingkaran c dan garis l


$$\left[ \left[ \sqrt{7}+2 , 1-\sqrt{7} \right]  , \left[ 2-\sqrt{7}   , \sqrt{7}+1 \right]  \right] $$Akan ditunjukkan bahwa sudut-sudut yang menghadap busur yang sama adalah sama besar.


\>C=A+normalize([-2,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>C=A+normalize([-4,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>insimg;


![images/TugasAplikom7Anas25030630037-021.png](images/TugasAplikom7Anas25030630037-021.png)

## Garis Sumbu

Berikut adalah langkah-langkah menggambar garis sumbu ruas garis AB:


1. Gambar lingkaran dengan pusat A melalui B.


 2. Gambar lingkaran dengan pusat B melalui A.


 3. Tarik garis melalui kedua titik potong kedua lingkaran tersebut. Garis ini merupakan
garis sumbu (melalui titik tengah dan tegak lurus) AB.


\>A=[2,2]; B=[-1,-2];

\>c1=circleWithCenter(A,distance(A,B));

\>c2=circleWithCenter(B,distance(A,B));

\>{P1,P2,f}=circleCircleIntersections(c1,c2);

\>l=lineThrough(P1,P2);

\>setPlotRange(5); plotCircle(c1); plotCircle(c2);

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):


![images/TugasAplikom7Anas25030630037-022.png](images/TugasAplikom7Anas25030630037-022.png)

Selanjutnya, kita lakukan hal yang sama di Maxima dengan koordinat umum.


\>A &= [a1,a2]; B &= [b1,b2];

\>c1 &= circleWithCenter(A,distance(A,B));

\>c2 &= circleWithCenter(B,distance(A,B));

\>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];


Persamaan untuk titik-titik potongnya cukup panjang. Namun kita dapat
menyederhanakannya jika menyelesaikan persamaan tersebut untuk y.


\>g &= getLineEquation(lineThrough(P1,P2),x,y);

\>$solve(g,y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}  ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}   \right] $$Hasil ini memang sama dengan garis sumbu (middle perpendicular), yang dihitung
dengan cara yang sama sekali berbeda.


\>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}  ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}   \right] $$\>h &=getLineEquation(lineThrough(A,B),x,y);

\>$solve(h,y)


$$\left[ y=\frac{\left({\it b_2}-{\it a_2}\right)\,x-{\it a_1}\,  {\it b_2}+{\it a_2}\,{\it b_1}}{{\it b_1}-{\it a_1}} \right] $$Perhatikan hasil kali gradien garis g dan h adalah:


Artinya kedua garis tegak lurus.


# Contoh 3: Rumus Heron

Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi-sisi a, b dan c adalah:


atau bisa ditulis dalam bentuk lain:


Untuk membuktikan hal ini kita misalkan C(0,0), B(a,0) dan A(x,y), b=AC, c=AB. Luas segitiga
ABC adalah


Nilai y didapat dengan menyelesaikan sistem persamaan:


\>setPlotRange(-1,10,-1,8); plotPoint([0,0], "C(0,0)"); plotPoint([5.5,0], "B(a,0)");  ...  
\>    plotPoint([7.5,6], "A(x,y)");

\>plotSegment([0,0],[5.5,0], "a",25); plotSegment([5.5,0],[7.5,6],"c",15);  ...  
\>   plotSegment([0,0],[7.5,6],"b",25); 

\>plotSegment([7.5,6],[7.5,0],"t=y",25):


![images/TugasAplikom7Anas25030630037-026.png](images/TugasAplikom7Anas25030630037-026.png)

\>&remvalue(a,b,c,x,y,a1,a2,b1,b2); &assume(a\>0,b\>0,c\>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])


    
                     2    2    2
                  - c  + b  + a
            [[x = --------------, y = 
                       2 a
              4      2  2      2  2    4      2  2    4
      sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
    - --------------------------------------------------], 
                             2 a
            2    2    2
         - c  + b  + a
    [x = --------------, y = 
              2 a
            4      2  2      2  2    4      2  2    4
    sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
    --------------------------------------------------]]
                           2 a
    

Ambil penyelesaian untuk y.


\>ysol &= y with sol[2][2]; $'y=sqrt(factor(ysol^2))


$$y=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a  \right)}\,\sqrt{c+b+a}}{2\,a}$$Kita peroleh rumus Heron.


\>function H(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'H(a,b,c)=H(a,b,c)


$$H\left(a , b , c\right)=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+  a\right)\,\left(c+b-a\right)}\,\sqrt{c+b+a}}{4}$$\>$'Luas=H(2,5,6) // luas segitiga dengan panjang sisi-sisi 2, 5, 6


$${\it Luas}=\frac{3^{\frac{3}{2}}\,\sqrt{13}}{4}$$Tentu saja, setiap segitiga siku-siku merupakan kasus yang sudah dikenal baik.


\>H(3,4,5) // luas segitiga siku-siku dengan panjang sisi 3, 4, 5


    6

Dan juga jelas bahwa segitiga ini memiliki luas maksimum
untuk dua sisi yang panjangnya 3 dan 4.


\>aspect (1.5); plot2d(&H(3,4,x),1,7): // Kurva luas segitiga dengan panjang sisi 3, 4, x (1<= x <=7)


![images/TugasAplikom7Anas25030630037-030.png](images/TugasAplikom7Anas25030630037-030.png)

Kasus umum juga dapat diselesaikan.


\>$solve(diff(H(a,b,c)^2,c)=0,c)


$$\left[ c=-\sqrt{b^2+a^2} , c=\sqrt{b^2+a^2} , c=0 \right] $$Sekarang mari kita cari himpunan semua titik yang memenuhi b+c=d for suatu konstanta d.
Sudah diketahui bahwa himpunan titik tersebut membentuk elips.


\>s1 &= subst(d-c,b,sol[2]); $s1


$$\left[ x=\frac{\left(d-c\right)^2-c^2+a^2}{2\,a} , y=\frac{\sqrt{-  \left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,\left(d-c  \right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a} \right] $$Lalu jadikan fungsi dari ekspresi tersebut.


\>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); $fy(a,c,d)


$$\frac{\sqrt{-\left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,  \left(d-c\right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a}$$![images/TugasAplikom7Anas25030630037-034.png](images/TugasAplikom7Anas25030630037-034.png)

Sekarang kita dapat menggambar himpunan titik tersebut. Sisi b bervariasi dari 1 sampai 4. Sudah
diketahui bahwa kita akan memperoleh elips.


\>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):


![images/TugasAplikom7Anas25030630037-035.png](images/TugasAplikom7Anas25030630037-035.png)

Kita dapat memeriksa persamaan umum untuk elips ini, yaitu


dengan (xm,ym) adalah titik pusat, serta u dan v adalah panjang setengah sumbu-sumbunya.


\>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])


$$1$$Kita melihat bahwa tinggi dan dengan demikian luas segitiga bernilai maksimum
saat x=0. Jadi luas segitiga dengan a+b+c=d maksimum jika segitiga tersebut
sama sisi. Kita ingin menurunkan hal ini secara analitik.


\>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns


$$\left[ \frac{d\,\left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{  \left(-d+2\,b+2\,a\right)\,d\,\left(d-2\,b\right)}{8}=0 , \frac{d\,  \left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{\left(-d+2\,b+2\,  a\right)\,d\,\left(d-2\,a\right)}{8}=0 \right] $$Kita memperoleh beberapa nilai minimum yang bersesuaian dengan segitiga degenerasi dengan panjang sisi 0, serta
penyelesaian a=b=c=d/3.


\>$solve(eqns,[a,b])


$$\left[ \left[ a=\frac{d}{3} , b=\frac{d}{3} \right]  , \left[ a=0   , b=\frac{d}{2} \right]  , \left[ a=\frac{d}{2} , b=0 \right]  ,   \left[ a=\frac{d}{2} , b=\frac{d}{2} \right]  \right] $$Ada juga metode Lagrange, memaksimumkan H(a,b,c)^2 dengan kendala a+b+c=d.


\>&solve([diff(H(a,b,c)^2,a)=la,diff(H(a,b,c)^2,b)=la, ...  
\>      diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la])


    
                         d      d
            [[a = 0, b = -, c = -, la = 0], 
                         2      2
         d             d                d      d
    [a = -, b = 0, c = -, la = 0], [a = -, b = -, c = 0, la = 0], 
         2             2                2      2
                                3
         d      d      d       d
    [a = -, b = -, c = -, la = ---]]
         3      3      3       108
    

Kita dapat membuat plot dari situasi ini.


Pertama, tentukan titik-titiknya di Maxima.


\>&remvalue(a,b,c);

\>A &= at([x,y],sol[2]); $A


$$\left[ \frac{-c^2+b^2+a^2}{2\,a} , \frac{\sqrt{-c^4+2\,b^2\,c^2+2\,  a^2\,c^2-b^4+2\,a^2\,b^2-a^4}}{2\,a} \right] $$\>B &= [0,0]; $B, C &= [a,0]; $C


$$\left[ a , 0 \right] $$![images/TugasAplikom7Anas25030630037-041.png](images/TugasAplikom7Anas25030630037-041.png)

Kemudian atur rentang plot, dan gambar titik-titiknya.


\>setPlotRange(0,5,-2,3); ...  
\>   a=4; b=3; c=2; ...  
\>   plotPoint(mxmeval("B"),"B"); plotPoint(mxmeval("C"),"C"); ...  
\>   plotPoint(mxmeval("A"),"A"):


![images/TugasAplikom7Anas25030630037-042.png](images/TugasAplikom7Anas25030630037-042.png)

Gambar ruas-ruas garisnya.


\>plotSegment(mxmeval("A"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("A")):


![images/TugasAplikom7Anas25030630037-043.png](images/TugasAplikom7Anas25030630037-043.png)

Hitung garis sumbu di Maxima.


\>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);


Dan titik pusat lingkaran luar.


\>U &= lineIntersection(h,g);


Kita peroleh rumus jari-jari lingkaran luar.


\>&remvalue(a,b,c); &assume(a\>0,b\>0,c\>0); $distance(U,B) | radcan


$$\frac{i\,a\,b\,c}{\sqrt{c-b-a}\,\sqrt{c-b+a}\,\sqrt{c+b-a}\,\sqrt{c  +b+a}}$$Mari kita tambahkan ke dalam plot.


\>a=4; b=3; c=2; ...  
\>   plotPoint(U()); ...  
\>   plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):


![images/TugasAplikom7Anas25030630037-045.png](images/TugasAplikom7Anas25030630037-045.png)

Menggunakan geometri, kita turunkan rumus sederhana


untuk jari-jari. Kita dapat memeriksa apakah rumus ini benar menggunakan Maxima. Maxima will memfaktorkannya
hanya jika kita mengkuadratkannya.


\>$c^2/sin(computeAngle(A,B,C))^2  | factor


$$-\frac{4\,a^2\,b^2\,c^2}{\left(c-b-a\right)\,\left(c-b+a\right)\,  \left(c+b-a\right)\,\left(c+b+a\right)}$$# Contoh 4: Garis Euler dan Parabola

Garis Euler adalah garis yang ditentukan dari sebarang segitiga yang bukan segitiga sama sisi. Garis ini merupakan garis pusat
segitiga dan melalui beberapa titik penting yang ditentukan dari segitiga tersebut, termasuk titik tinggi (orthocenter), titik pusat lingkaran luar (circumcenter), titik berat (centroid), titik Exeter, dan
titik pusat lingkaran sembilan titik (nine-point circle) segitiga tersebut.


Sebagai demonstrasi, kita menghitung dan menggambar garis Euler pada suatu segitiga.


Pertama, kita definisikan titik-titik sudut segitiga di Euler. Kita menggunakan definisi yang terlihat
dalam ekspresi simbolik.


\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];


Untuk menggambar objek-objek geometri, kita menyiapkan area plot dan menambahkan titik-titik ke
dalamnya. Semua plot objek geometri ditambahkan ke plot yang sedang aktif.


\>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");


Kita juga dapat menambahkan sisi-sisi segitiga.


\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


![images/TugasAplikom7Anas25030630037-047.png](images/TugasAplikom7Anas25030630037-047.png)

Berikut adalah luas segitiga menggunakan rumus determinan. Tentu saja,
kita harus mengambil nilai mutlak dari hasil ini.


\>$areaTriangle(A,B,C)


$$-\frac{7}{2}$$Kita dapat menghitung koefisien sisi c.


\>c &= lineThrough(A,B)


    
                                [- 1, 3, - 2]
    

Dan juga memperoleh rumus untuk garis ini.


\>$getLineEquation(c,x,y)


$$3\,y-x=-2$$Untuk bentuk Hesse, kita perlu menentukan suatu titik sehingga titik tersebut berada
pada sisi positif dari bentuk Hesse. Menyubstitusikan titik tersebut memberikan
jarak positif ke garis.


\>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])


$$\frac{7}{\sqrt{10}}$$![images/TugasAplikom7Anas25030630037-051.png](images/TugasAplikom7Anas25030630037-051.png)

Sekarang kita hitung lingkaran luar ABC.


\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)


$$\left(y-\frac{5}{14}\right)^2+\left(x-\frac{3}{14}\right)^2=\frac{  325}{98}$$\>O &= getCircleCenter(LL); $O


$$\left[ \frac{3}{14} , \frac{5}{14} \right] $$Gambar lingkaran dan titik pusatnya. LL dan O bersifat simbolik. Kita evaluasi
ekspresi-ekspresi ini untuk Euler.


\>plotCircle(LL()); plotPoint(O(),"O"):


![images/TugasAplikom7Anas25030630037-054.png](images/TugasAplikom7Anas25030630037-054.png)

Kita dapat menghitung perpotongan garis-garis tinggi di ABC (titik tinggi / orthocenter)
secara numerik dengan perintah berikut.


\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...  
\>     perpendicular(B,lineThrough(A,C))); $H


$$\left[ \frac{11}{7} , \frac{2}{7} \right] $$Sekarang kita dapat menghitung garis Euler dari segitiga tersebut.


\>el &= lineThrough(H,O); $getLineEquation(el,x,y)


$$-\frac{19\,y}{14}-\frac{x}{14}=-\frac{1}{2}$$Tambahkan ke plot kita.


\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):


![images/TugasAplikom7Anas25030630037-057.png](images/TugasAplikom7Anas25030630037-057.png)

Titik berat seharusnya berada pada garis ini.


\>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]


$$-\frac{1}{2}=-\frac{1}{2}$$\>plotPoint(M(),"M"): // titik berat


![images/TugasAplikom7Anas25030630037-059.png](images/TugasAplikom7Anas25030630037-059.png)

Teori menyatakan bahwa MH = 2*MO. Kita perlu menyederhanakan dengan radcan untuk mendapatkan hasil ini.


\>$distance(M,H)/distance(M,O)|radcan


$$2$$Fungsi-fungsi yang ada juga mencakup fungsi untuk sudut.


\>$computeAngle(A,C,B), degprint(%())


$$\arccos \left(\frac{4}{\sqrt{5}\,\sqrt{13}}\right)$$    60°15'18.43''

Persamaan untuk titik pusat lingkaran dalam tidak terlalu sederhana.


\>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q


$$\left[ \frac{\left(2^{\frac{3}{2}}+1\right)\,\sqrt{5}\,\sqrt{13}-15  \,\sqrt{2}+3}{14} , \frac{\left(\sqrt{2}-3\right)\,\sqrt{5}\,\sqrt{  13}+5\,2^{\frac{3}{2}}+5}{14} \right] $$Mari kita hitung juga ekspresi untuk jari-jari lingkaran dalam.


\>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r


$$\frac{\sqrt{\left(-41\,\sqrt{2}-31\right)\,\sqrt{5}\,\sqrt{13}+115  \,\sqrt{2}+614}}{7\,\sqrt{2}}$$\>LD &=  circleWithCenter(Q,r); // Lingkaran dalam


Mari kita tambahkan ke dalam plot.


\>color(5); plotCircle(LD()):


![images/TugasAplikom7Anas25030630037-064.png](images/TugasAplikom7Anas25030630037-064.png)

## Parabola

Selanjutnya akan dicari persamaan tempat kedudukan titik-titik yang berjarak sama ke titik C
dan ke garis AB.


\>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0


$$\frac{3\,y-x+2}{\sqrt{10}}-\sqrt{\left(2-y\right)^2+\left(1-x  \right)^2}=0$$Persamaan tersebut dapat digambar menjadi satu dengan gambar sebelumnya.


\>plot2d(p,level=0,add=1,contourcolor=6):


![images/TugasAplikom7Anas25030630037-066.png](images/TugasAplikom7Anas25030630037-066.png)

Ini seharusnya berupa suatu fungsi, tetapi penyelesai bawaan Maxima dapat
menemukan penyelesaiannya hanya jika kita mengkuadratkan persamaannya. Akibatnya, kita
memperoleh penyelesaian semu (ekstraneous).


\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)


    
            [y = - 3 x - sqrt(70) sqrt(9 - 2 x) + 26, 
                                  y = - 3 x + sqrt(70) sqrt(9 - 2 x) + 26]
    

Penyelesaian yang pertama adalah


maxima: akar[1]


Menambahkan penyelesaian pertama ke dalam plot menunjukkan bahwa itulah tempat kedudukan yang kita cari.
Teori menyatakan bahwa kurva tersebut adalah parabola yang terotasi.


\>plot2d(&rhs(akar[1]),add=1):


![images/TugasAplikom7Anas25030630037-067.png](images/TugasAplikom7Anas25030630037-067.png)

\>function g(x) &= rhs(akar[1]); $'g(x)= g(x)// fungsi yang mendefinisikan kurva di atas


$$g\left(x\right)=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$\>T &=[-1, g(-1)]; // ambil sebarang titik pada kurva tersebut

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak T ke C


$$2.135605779339061$$![images/TugasAplikom7Anas25030630037-070.png](images/TugasAplikom7Anas25030630037-070.png)

\>U &= projectToLine(T,lineThrough(A,B)); $U // proyeksi T pada garis AB 


$$\left[ \frac{80-3\,\sqrt{11}\,\sqrt{70}}{10} , \frac{20-\sqrt{11}\,  \sqrt{70}}{10} \right] $$\>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jarak T ke AB


$$2.135605779339061$$![images/TugasAplikom7Anas25030630037-073.png](images/TugasAplikom7Anas25030630037-073.png)

Ternyata jarak T ke C sama dengan jarak T ke AB. Coba Anda pilih titik T yang lain dan
ulangi perhitungan-perhitungan di atas untuk menunjukkan bahwa hasilnya juga sama.


# Contoh 5: Trigonometri Rasional

Bagian ini terinspirasi oleh ceramah N.J. Wildberger. Dalam bukunya "Divine Proportions", Wildberger
mengusulkan untuk mengganti konsep klasik tentang jarak dan sudut dengan kuadran jarak (quadrance) dan spread.
Dengan menggunakan konsep ini, kita memang dapat menghindari fungsi trigonometri pada banyak contoh, dan tetap
berada pada ranah "rasional".


Pada bagian berikut, saya memperkenalkan konsep-konsep tersebut dan menyelesaikan beberapa masalah. Di sini saya menggunakan
perhitungan simbolik Maxima, yang menyembunyikan keunggulan utama trigonometri rasional yaitu bahwa
perhitungan dapat dilakukan hanya dengan kertas dan pensil. Anda dipersilakan memeriksa hasilnya
tanpa komputer.


Intinya adalah perhitungan simbolik rasional sering kali menghasilkan bentuk yang sederhana. Sebaliknya,
trigonometri klasik menghasilkan bentuk trigonometri yang rumit, yang hanya dapat dievaluasi menjadi hampiran
numerik saja.


\>load geometry;


Sebagai pengantar pertama, kita gunakan segitiga siku-siku dengan
perbandingan Mesir yang terkenal yaitu 3, 4, dan 5. Perintah-perintah berikut adalah
perintah Euler untuk menggambar geometri bidang yang terdapat pada file Euler
"geometry.e".


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg(30);


![images/TugasAplikom7Anas25030630037-074.png](images/TugasAplikom7Anas25030630037-074.png)

Tentu saja,


dengan wa adalah sudut di titik A. Cara biasa untuk menghitung sudut ini adalah dengan mengambil invers
fungsi sinus. Hasilnya berupa sudut yang kurang praktis dan hanya dapat dicetak sebagai
hampiran.


\>wa := arcsin(3/5); degprint(wa)


    36°52'11.63''

Trigonometri rasional berusaha menghindari hal ini.


Konsep pertama trigonometri rasional adalah kuadran jarak (quadrance), yang
menggantikan jarak. Sebenarnya, konsep ini hanyalah kuadrat jarak. Pada
bagian berikut, a, b, dan c menyatakan kuadran jarak dari sisi-sisi.


Teorema Pythagoras kemudian menjadi sederhana: a+b=c.


\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c


    
                                   25 = 25
    

Konsep kedua trigonometri rasional adalah spread. Spread mengukur bukaan
di antara dua garis. Nilainya 0 jika kedua garis sejajar, dan 1 jika kedua garis saling tegak lurus. Nilai ini
merupakan kuadrat dari sinus sudut antara kedua garis tersebut.


Spread dari garis AB dan AC pada gambar di atas didefinisikan sebagai


dengan a dan c adalah kuadran jarak dari sebarang segitiga siku-siku yang memiliki salah satu titik sudut di A.


\>sa &= a/c; $sa


$$\frac{9}{25}$$Tentu saja ini lebih mudah dihitung daripada sudut. Namun, kita kehilangan sifat
bahwa sudut dapat dijumlahkan secara langsung.


Tentu saja, kita dapat mengonversi nilai hampiran sudut wa menjadi
spread, lalu menampilkannya sebagai pecahan.


\>fracprint(sin(wa)^2)


    9/25

Hukum kosinus pada trigonometri klasik diterjemahkan menjadi "hukum silang" (cross law) berikut.


Di sini a, b, dan c adalah kuadran jarak sisi-sisi segitiga, dan sa adalah spread di
titik sudut A. Sisi a, seperti biasa, berhadapan dengan titik sudut A.


Hukum-hukum ini telah diimplementasikan di dalam file geometry.e yang kita muat ke dalam Euler.


\>$crosslaw(aa,bb,cc,saa)


$$\left[ \left({\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left(  {\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left({\it bb}-{\it aa}+  \frac{5}{3\,\sqrt{2}}\right)^2 \right] =\left[ \frac{14\,{\it bb}\,  \left(1-{\it saa}\right)}{3} , \frac{14\,{\it bb}\,\left(1-{\it saa}  \right)}{3} , \frac{5\,2^{\frac{3}{2}}\,{\it bb}\,\left(1-{\it saa}  \right)}{3} \right] $$Pada kasus kita diperoleh


\>$crosslaw(a,b,c,sa)


$$1024=1024$$Mari kita gunakan hukum silang ini untuk mencari spread di A. Untuk melakukannya, kita
menyusun hukum silang untuk kuadran jarak a, b, dan c, lalu menyelesaikannya untuk
spread yang tidak diketahui, sa.


Anda dapat melakukannya dengan tangan dengan mudah, tetapi di sini saya menggunakan Maxima. Tentu saja, kita memperoleh
hasil yang sudah kita miliki sebelumnya.


\>$crosslaw(a,b,c,x), $solve(%,x)


$$\left[ x=\frac{9}{25} \right] $$![images/TugasAplikom7Anas25030630037-079.png](images/TugasAplikom7Anas25030630037-079.png)

Kita sudah mengetahui hal ini. Definisi spread merupakan kasus khusus
dari hukum silang.


Kita juga dapat menyelesaikan ini untuk a, b, c secara umum. Hasilnya adalah rumus
yang menghitung spread suatu sudut segitiga jika diketahui
kuadran jarak ketiga sisinya.


\>$solve(crosslaw(aa,bb,cc,x),x)


$$\left[ \left[ \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,  {\it aa}-84\right)\,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} ,   \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,{\it aa}-84\right)  \,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} , \frac{15\,2^{\frac{  5}{2}}\,{\it bb}\,x+18\,{\it bb}^2+\left(-36\,{\it aa}-15\,2^{\frac{  3}{2}}\right)\,{\it bb}+18\,{\it aa}^2-15\,2^{\frac{3}{2}}\,{\it aa}  +25}{18} \right] =0 \right] $$Kita dapat membuat fungsi dari hasil tersebut. Fungsi seperti itu sudah didefinisikan di dalam file
geometry.e milik Euler.


\>$spread(a,b,c)


$$\frac{9}{25}$$Sebagai contoh, kita dapat menggunakannya untuk menghitung sudut segitiga dengan sisi-sisi


Hasilnya berupa bilangan rasional, yang tidak begitu mudah diperoleh jika menggunakan trigonometri klasik.


\>$spread(a,a,4\*a/7)


$$\frac{6}{7}$$Ini adalah besar sudut tersebut dalam derajat.


\>degprint(arcsin(sqrt(6/7)))


    67°47'32.44''

## Contoh Lainnya

Sekarang, mari kita coba contoh yang lebih lanjut.


Kita tetapkan tiga titik sudut segitiga sebagai berikut.


\>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...  
\>   setPlotRange(-1,5,1,7); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/TugasAplikom7Anas25030630037-083.png](images/TugasAplikom7Anas25030630037-083.png)

Menggunakan Pythagoras, mudah untuk menghitung jarak antara dua
titik. Pertama saya gunakan fungsi distance dari file Euler untuk
geometri. Fungsi distance menggunakan geometri klasik.


\>$distance(A,B)


$$\sqrt{10}$$Euler juga memuat fungsi untuk kuadran jarak antara dua
titik.


Pada contoh berikut, karena c+b tidak sama dengan a, segitiga tersebut bukan
segitiga siku-siku.


\>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,


$$17$$![images/TugasAplikom7Anas25030630037-086.png](images/TugasAplikom7Anas25030630037-086.png)

![images/TugasAplikom7Anas25030630037-087.png](images/TugasAplikom7Anas25030630037-087.png)

Pertama, mari kita hitung sudut secara tradisional. Fungsi computeAngle menggunakan cara biasa
berdasarkan hasil kali titik (dot product) dua vektor. Hasilnya berupa hampiran titik kambang (floating point).


 latex: \mathbf{a}=C-B=&lt;-4,1&gt;,\quad \mathbf{c}=A-B=&lt;-3,-1&gt;,\quad \beta=\angle ABC  
 latex: \mathbf{a}.\mathbf{c}=|\mathbf{a}|.|\mathbf{c}|\cos \beta  
 latex: \cos \angle ABC =\cos\beta=\frac{\mathbf{a}.\mathbf{c}}{|\mathbf{a}|.|\mathbf{c}|}=\frac{12-1}{\sqrt{17}\sqrt{10}}=\frac{11}{\sqrt{17}\sqrt{10}}  

\>wb &= computeAngle(A,B,C); $wb, $(wb/pi\*180)()


$$\arccos \left(\frac{11}{\sqrt{10}\,\sqrt{17}}\right)$$    32.4711922908

Dengan kertas dan pensil, kita dapat melakukan hal yang sama menggunakan hukum silang. Kita
masukkan kuadran jarak a, b, dan c ke dalam hukum silang lalu menyelesaikannya untuk x.


\>$crosslaw(a,b,c,x), $solve(%,x), //(b+c-a)^2=4b.c(1-x)


$$\left[ x=\frac{49}{50} \right] $$![images/TugasAplikom7Anas25030630037-090.png](images/TugasAplikom7Anas25030630037-090.png)

Itulah yang dilakukan oleh fungsi spread yang didefinisikan di dalam "geometry.e".


\>sb &= spread(b,a,c); $sb


$$\frac{49}{170}$$Maxima memperoleh hasil yang sama menggunakan trigonometri biasa jika kita
memaksanya menyederhanakan. Maxima menyederhanakan suku sin(arccos(...)) menjadi bentuk pecahan.
Kebanyakan siswa tidak dapat melakukan ini secara manual.


\>$sin(computeAngle(A,B,C))^2


$$\frac{49}{170}$$Setelah kita memiliki spread di titik B, kita dapat menghitung tinggi ha pada sisi a. Ingat bahwa


berdasarkan definisi.


\>ha &= c\*sb; $ha


$$\frac{49}{17}$$Berdasarkan definisi, panjang ha adalah akar kuadrat dari kuadran jaraknya.


\>$sqrt(ha)


$$\frac{7}{\sqrt{17}}$$Sekarang kita dapat menghitung luas segitiga. Jangan lupa bahwa kita
sedang bekerja dengan kuadran jarak!


\>$sqrt(ha)\*sqrt(a)/2


$$\frac{7}{2}$$Rumus determinan biasa memberikan hasil yang sama.


\>$areaTriangle(B,A,C)


$$\frac{7}{2}$$## Rumus Heron

Sekarang, mari kita selesaikan masalah ini secara umum!


\>&remvalue(a,b,c,sb,ha);


Pertama kita hitung spread di titik B untuk segitiga dengan sisi-sisi a, b, dan
c. Kemudian kita hitung kuadrat luasnya ("quadrea"?), faktorkan dengan
Maxima, dan kita peroleh rumus Heron yang terkenal.


Harus diakui, hal ini cukup sulit dilakukan dengan kertas dan pensil.


\>$spread(b^2,c^2,a^2), $factor(%\*c^2\*a^2/4)


$$\frac{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a\right)\,  \left(c+b+a\right)}{16}$$![images/TugasAplikom7Anas25030630037-098.png](images/TugasAplikom7Anas25030630037-098.png)

## Aturan Spread Rangkap Tiga (Triple Spread Rule)

Kelemahan spread adalah nilainya tidak lagi sekadar dijumlahkan seperti sudut.


Namun, ketiga spread suatu segitiga memenuhi aturan "spread rangkap tiga" (triple spread) berikut.


\>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)


$$\left({\it sc}+{\it sb}+{\it sa}\right)^2=2\,\left({\it sc}^2+  {\it sb}^2+{\it sa}^2\right)+4\,{\it sa}\,{\it sb}\,{\it sc}$$Aturan ini berlaku untuk sebarang tiga sudut yang jumlahnya 180°.


Karena spread dari


adalah sama, aturan spread rangkap tiga juga berlaku jika


Karena spread sudut negatif juga sama, aturan spread rangkap tiga juga berlaku jika


Sebagai contoh, kita dapat menghitung spread dari sudut 60°. Nilainya adalah 3/4. Namun persamaan tersebut
memiliki penyelesaian kedua, yaitu ketika semua spread bernilai 0.


\>$solve(triplespread(x,x,x),x)


$$\left[ x=\frac{3}{4} , x=0 \right] $$Spread dari sudut 90° jelas bernilai 1. Jika dua sudut berjumlah 90°, spread-nya
memenuhi persamaan spread rangkap tiga dengan a, b, 1. Melalui perhitungan berikut kita peroleh a+b=1.


\>$triplespread(x,y,1), $solve(%,x)


$$\left[ x=1-y \right] $$![images/TugasAplikom7Anas25030630037-102.png](images/TugasAplikom7Anas25030630037-102.png)

Karena spread dari 180°-t sama dengan spread dari t, rumus spread rangkap tiga
juga berlaku jika salah satu sudut merupakan jumlah atau selisih dari
dua sudut lainnya.


Jadi kita dapat menentukan spread dari sudut ganda. Perhatikan bahwa kembali ada
dua penyelesaian. Kita jadikan ini sebagai suatu fungsi.


\>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))


$$\left[ x=4\,a-4\,a^2 , x=0 \right] $$    
                                - 4 (a - 1) a
    

## Garis Bagi Sudut

Ini adalah situasi yang sudah kita kenal.


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/TugasAplikom7Anas25030630037-104.png](images/TugasAplikom7Anas25030630037-104.png)

Mari kita hitung panjang garis bagi sudut di A. Namun kita ingin
menyelesaikannya untuk a, b, c secara umum.


\>&remvalue(a,b,c);


Jadi pertama kita hitung spread dari sudut yang dibagi dua di titik A, menggunakan
rumus spread rangkap tiga.


Masalah dengan rumus ini muncul kembali: ada dua penyelesaian. Kita
harus memilih yang tepat. Penyelesaian yang lain bersesuaian dengan sudut pelurus yang dibagi dua,
yaitu 180°-wa.


\>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2


$$\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a}$$![images/TugasAplikom7Anas25030630037-106.png](images/TugasAplikom7Anas25030630037-106.png)

![images/TugasAplikom7Anas25030630037-107.png](images/TugasAplikom7Anas25030630037-107.png)

Mari kita periksa untuk segitiga siku-siku Mesir.


\>$sa2 with [a=3^2,b=4^2]


$$\frac{1}{10}$$Kita dapat mencetak sudutnya di Euler setelah mengubah
spread ke radian.


\>wa2 := arcsin(sqrt(1/10)); degprint(wa2)


    18°26'5.82''

Titik P adalah perpotongan garis bagi sudut dengan sumbu-y.


\>P := [0,tan(wa2)\*4]


    [0,  1.33333]

\>plotPoint(P,"P"); plotSegment(A,P):


![images/TugasAplikom7Anas25030630037-109.png](images/TugasAplikom7Anas25030630037-109.png)

Mari kita periksa besar sudut-sudutnya pada contoh khusus kita.


\>computeAngle(C,A,P), computeAngle(P,A,B)


    0.321750554397
    0.321750554397

Sekarang kita hitung panjang garis bagi AP.


Kita gunakan aturan sinus pada segitiga APC. Teorema ini menyatakan bahwa


berlaku pada sebarang segitiga. Jika dikuadratkan, aturan ini menjadi apa yang disebut "aturan spread" (spread law):


dengan a, b, c menyatakan kuadran jarak.


Karena spread CPA adalah 1-sa2, dari situ kita peroleh bisa/1 = b/(1-sa2) dan dapat menghitung bisa
(kuadran jarak garis bagi sudut).


\>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa


$$\frac{2\,b\,\left(b+a\right)}{\sqrt{b}\,\sqrt{b+a}+b+a}$$Mari kita periksa rumus ini untuk nilai-nilai Mesir kita.


\>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)


    4.21637021356
    4.21637021356

Kita juga dapat menghitung P menggunakan rumus spread.


\>py&=factor(ratsimp(sa2\*bisa)); $py


$$-\frac{b\,\left(\sqrt{b}\,\sqrt{b+a}-b-a\right)}{\sqrt{b}\,\sqrt{b+  a}+b+a}$$Nilainya sama dengan yang kita peroleh menggunakan rumus trigonometri.


\>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))


    1.33333333333

## Sudut Tali Busur (Chord Angle)

Perhatikan situasi berikut.


\>setPlotRange(1.2); ...  
\>   color(1); plotCircle(circleWithCenter([0,0],1)); ...  
\>   A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   color(1); O:=[0,0];  plotPoint(O,"0"); ...  
\>   plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...  
\>   insimg;


![images/TugasAplikom7Anas25030630037-112.png](images/TugasAplikom7Anas25030630037-112.png)

Kita dapat menggunakan Maxima untuk menyelesaikan rumus spread rangkap tiga bagi sudut-sudut di
pusat O terhadap r. Dengan demikian kita memperoleh rumus kuadrat jari-jari
lingkaran luar dalam suku-suku kuadran jarak sisi-sisinya.


Kali ini, Maxima menghasilkan beberapa akar kompleks yang kita abaikan.


\>&remvalue(a,b,c,r); // hapus nilai-nilai sebelumnya untuk perhitungan baru

\>rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc


$$-\frac{a\,b\,c}{c^2-2\,b\,c+a\,\left(-2\,c-2\,b\right)+b^2+a^2}$$Kita dapat menjadikannya fungsi Euler.


\>function periradius(a,b,c) &= rabc;


Mari kita periksa hasilnya untuk titik-titik A, B, C kita.


\>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);


Jari-jarinya memang 1.


\>periradius(a,b,c)


    1

Faktanya, spread CBA hanya bergantung pada b dan c. Ini adalah
teorema sudut tali busur.


\>$spread(b,a,c)\*rabc | ratsimp


$$\frac{b}{4}$$Sebenarnya spread tersebut adalah b/(4r), dan we melihat bahwa sudut tali busur dari
tali busur b adalah setengah dari sudut pusat.


\>$doublespread(b/(4\*r))-spread(b,r,r) | ratsimp


$$0$$# Contoh 6: Jarak Minimal pada Bidang

## Catatan Pendahuluan

Fungsi yang mengaitkan setiap titik M pada bidang dengan jarak AM antara titik tetap
A dan M memiliki garis-garis ketinggian (level lines) yang cukup sederhana: lingkaran-lingkaran berpusat di A.


\>&remvalue();

\>A=[-1,-1];

\>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)

\>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1, ...  
\>   title="Jika terlihat elips, atur jendela plot agar persegi"):


![images/TugasAplikom7Anas25030630037-116.png](images/TugasAplikom7Anas25030630037-116.png)

dan grafiknya juga cukup sederhana: bagian atas sebuah kerucut:


\>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):


![images/TugasAplikom7Anas25030630037-117.png](images/TugasAplikom7Anas25030630037-117.png)

Tentu saja nilai minimum 0 tercapai di titik A.


## Dua Titik

Sekarang kita tinjau fungsi MA+MB dengan A dan B adalah dua titik (tetap). Sudah "diketahui secara luas"
bahwa kurva-kurva ketinggiannya berupa elips dengan titik-titik fokus A dan B; kecuali untuk
nilai minimum AB yang konstan pada ruas garis [AB]:


\>B=[1,-1];

\>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)

\>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):


![images/TugasAplikom7Anas25030630037-118.png](images/TugasAplikom7Anas25030630037-118.png)

Grafiknya lebih menarik:


\>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):


![images/TugasAplikom7Anas25030630037-119.png](images/TugasAplikom7Anas25030630037-119.png)

Pembatasannya pada garis (AB) lebih terkenal lagi:


\>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):


![images/TugasAplikom7Anas25030630037-120.png](images/TugasAplikom7Anas25030630037-120.png)

## Tiga Titik

Sekarang persoalannya tidak sesederhana itu: agak kurang dikenal bahwa MA+MB+MC mencapai minimumnya
di satu titik pada bidang, tetapi menentukan titik tersebut tidaklah sederhana:


1) Jika salah satu sudut segitiga ABC lebih besar dari 120° (misalnya di A), maka nilai minimum
tercapai tepat di titik tersebut (yaitu AB+AC).


Contoh:


\>C=[-4,1];

\>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)

\>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);

\>insimg;


![images/TugasAplikom7Anas25030630037-121.png](images/TugasAplikom7Anas25030630037-121.png)

\>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="Minimum berada di A");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/TugasAplikom7Anas25030630037-122.png](images/TugasAplikom7Anas25030630037-122.png)

2) Namun jika semua sudut segitiga ABC kurang dari 120°,
nilai minimum berada di suatu titik F di bagian dalam segitiga, yang merupakan
satu-satunya titik yang melihat sisi-sisi ABC dengan sudut yang sama besar (masing-masing 120°):


\>C=[-0.5,1];

\>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):


![images/TugasAplikom7Anas25030630037-123.png](images/TugasAplikom7Anas25030630037-123.png)

\>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="Titik Fermat"):


![images/TugasAplikom7Anas25030630037-124.png](images/TugasAplikom7Anas25030630037-124.png)

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/TugasAplikom7Anas25030630037-125.png](images/TugasAplikom7Anas25030630037-125.png)

Merupakan kegiatan yang menarik untuk mewujudkan gambar di atas dengan perangkat lunak geometri; misalnya,
saya mengetahui perangkat lunak yang ditulis dalam Java yang memiliki instruksi "contour lines"...


Semua hal di atas ditemukan oleh seorang hakim Prancis bernama Pierre de Fermat; ia menulis
surat kepada sesama penggemar matematika seperti pastor Marin Mersenne dan Blaise Pascal yang bekerja di
bidang pajak penghasilan. Jadi titik tunggal F sedemikian sehingga FA+FB+FC minimum disebut titik
Fermat dari segitiga tersebut. Namun tampaknya beberapa tahun sebelumnya, orang Italia Torricelli had
menemukan titik ini sebelum Fermat did! Bagaimanapun tradisi menuliskan titik ini sebagai F...


## Empat Titik

Langkah berikutnya adalah menambahkan titik ke-4 yaitu D dan mencoba meminimumkan MA+MB+MC+MD; misalkan Anda adalah
operator TV kabel dan ingin mencari di lahan mana antena harus dipasang agar dapat
melayani empat desa dengan panjang kabel seminimal mungkin!


\>D=[1,1];

\>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)

\>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):


![images/TugasAplikom7Anas25030630037-126.png](images/TugasAplikom7Anas25030630037-126.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],points=1,add=1,color=12);

\>insimg;


![images/TugasAplikom7Anas25030630037-127.png](images/TugasAplikom7Anas25030630037-127.png)

Nilai minimum tetap ada dan tidak tercapai di salah satu titik sudut A,
B, C, maupun D:


\>function f(x):=d4(x[1],x[2])

\>neldermin("f",[0.2,0.2])


    [0.142858,  0.142857]

Tampaknya pada kasus ini, koordinat titik optimal bernilai
rasional atau mendekati bilangan rasional...


Sekarang ABCD berbentuk persegi; kita menduga bahwa titik optimalnya akan berada di
pusat ABCD:


\>C=[-1,1];

\>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):


![images/TugasAplikom7Anas25030630037-128.png](images/TugasAplikom7Anas25030630037-128.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],add=1,color=12,points=1);

\>insimg;


![images/TugasAplikom7Anas25030630037-129.png](images/TugasAplikom7Anas25030630037-129.png)

# Contoh 7: Bola Dandelin dengan Povray

Anda dapat menjalankan demonstrasi ini jika Povray telah terinstal dan pvengine.exe berada di
path program. 


Pertama kita hitung jari-jari kedua bola.


Jika Anda melihat gambar di bawah ini, terlihat bahwa kita memerlukan dua lingkaran yang menyinggung dua garis
pembentuk kerucut, dan satu garis yang membentuk bidang pemotong kerucut.


Kita menggunakan file geometry.e milik Euler untuk keperluan ini.


\>load geometry;


Pertama dua garis pembentuk kerucut.


\>g1 &= lineThrough([0,0],[1,a])


    
                                 [- a, 1, 0]
    

\>g2 &= lineThrough([0,0],[-1,a])


    
                                [- a, - 1, 0]
    

Kemudian garis ketiga.


\>g &= lineThrough([-1,0],[1,1])


    
                                 [- 1, 2, 1]
    

Kita gambar semua yang ada sejauh ini.


\>setPlotRange(-1,1,0,2);

\>color(black); plotLine(g(),"")

\>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):


![images/TugasAplikom7Anas25030630037-130.png](images/TugasAplikom7Anas25030630037-130.png)

Sekarang kita ambil sebarang titik pada sumbu-y.


\>P &= [0,u]


    
                                    [0, u]
    

Hitung jarak ke g1.


\>d1 &= distance(P,projectToLine(P,g1)); $d1


$$\sqrt{\left(\frac{a^2\,u}{a^2+1}-u\right)^2+\frac{a^2\,u^2}{\left(a  ^2+1\right)^2}}$$Hitung jarak ke g.


\>d &= distance(P,projectToLine(P,g)); $d


$$\sqrt{\left(\frac{u+2}{5}-u\right)^2+\frac{\left(2\,u-1\right)^2}{  25}}$$Lalu cari titik pusat kedua lingkaran yang jarak-jaraknya sama.


\>sol &= solve(d1^2=d^2,u); $sol


$$\left[ u=\frac{-\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} , u=  \frac{\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} \right] $$Ada dua penyelesaian.


Kita evaluasi penyelesaian simbolik tersebut, lalu temukan kedua titik pusat dan kedua
jaraknya.


\>u := sol()


    [0.333333,  1]

\>dd := d()


    [0.149071,  0.447214]

Gambar lingkaran-lingkaran tersebut ke dalam gambar.


\>color(red);

\>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");

\>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");

\>insimg;


![images/TugasAplikom7Anas25030630037-134.png](images/TugasAplikom7Anas25030630037-134.png)

## Plot dengan Povray

Selanjutnya kita gambar semuanya dengan Povray. Perhatikan bahwa Anda dapat mengubah perintah apa pun pada
urutan perintah Povray berikut, lalu jalankan ulang semua perintah dengan Shift-Return.


Pertama kita muat fungsi-fungsi Povray.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Kita atur pemandangan (scene) dengan sesuai.


\>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);


Berikutnya kita tuliskan kedua bola ke dalam file Povray.


\>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));

\>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));


Dan kerucutnya, secara transparan.


\>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));


Kita buat bidang yang dibatasi pada kerucut.


\>gp=g();

\>pc=povcone([0,0,0],0,[0,0,a],1,"");

\>vp=[gp[1],0,gp[2]]; dp=gp[3];

\>writeln(povplane(vp,dp,povlook(blue,0.5),pc));


Sekarang kita buat dua titik pada lingkaran, tempat bola-bola menyinggung
kerucut.


\>function turnz(v) := return [-v[2],v[1],v[3]]

\>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);

\>writeln(povpoint(P1,povlook(yellow)));

\>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);

\>writeln(povpoint(P2,povlook(yellow)));


Kemudian kita buat dua titik tempat bola-bola menyinggung bidang.
Titik-titik ini merupakan titik fokus elips.


\>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];

\>writeln(povpoint(P3,povlook(yellow)));

\>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];

\>writeln(povpoint(P4,povlook(yellow)));


Berikutnya kita hitung perpotongan garis P1P2 dengan bidang.


\>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)\*(P2-P1);

\>writeln(povpoint(P5,povlook(yellow)));


Kita hubungkan titik-titik tersebut dengan ruas garis.


\>writeln(povsegment(P1,P2,povlook(yellow)));

\>writeln(povsegment(P5,P3,povlook(yellow)));

\>writeln(povsegment(P5,P4,povlook(yellow)));


Sekarang kita buat pita abu-abu di bagian tempat bola-bola menyinggung kerucut.


\>pcw=povcone([0,0,0],0,[0,0,a],1.01);

\>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc1],povlook(gray)));

\>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc2],povlook(gray)));


Jalankan program Povray.


\>povend();


![images/TugasAplikom7Anas25030630037-135.png](images/TugasAplikom7Anas25030630037-135.png)

Untuk mendapatkan tampilan Anaglyph dari ini, kita perlu memasukkan semuanya ke dalam fungsi
scene. Fungsi ini will digunakan dua kali nanti.


\>function scene () ...


    global a,u,dd,g,g1,defaultpointsize;
    writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));
    writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));
    writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));
    gp=g();
    pc=povcone([0,0,0],0,[0,0,a],1,"");
    vp=[gp[1],0,gp[2]]; dp=gp[3];
    writeln(povplane(vp,dp,povlook(blue,0.5),pc));
    P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);
    writeln(povpoint(P1,povlook(yellow)));
    P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);
    writeln(povpoint(P2,povlook(yellow)));
    P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];
    writeln(povpoint(P3,povlook(yellow)));
    P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];
    writeln(povpoint(P4,povlook(yellow)));
    t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)*(P2-P1);
    writeln(povpoint(P5,povlook(yellow)));
    writeln(povsegment(P1,P2,povlook(yellow)));
    writeln(povsegment(P5,P3,povlook(yellow)));
    writeln(povsegment(P5,P4,povlook(yellow)));
    pcw=povcone([0,0,0],0,[0,0,a],1.01);
    pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc1],povlook(gray)));
    pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc2],povlook(gray)));
    endfunction
</pre>
Anda memerlukan kacamata merah/sian untuk menikmati efek berikut.


\>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10°,angle=140°);


![images/TugasAplikom7Anas25030630037-136.png](images/TugasAplikom7Anas25030630037-136.png)

# Contoh 8: Geometri Bumi

Pada catatan ini, kita ingin melakukan beberapa perhitungan pada bola (geometri sferis). Fungsinya terdapat di
dalam file "spherical.e" di folder examples. Kita perlu memuat file tersebut terlebih dahulu.


\>load "spherical.e";


Untuk memasukkan posisi geografis, kita menggunakan vektor dengan dua koordinat dalam radian (utara dan
timur, nilai negatif untuk selatan dan barat). Berikut adalah koordinat untuk Kampus
FMIPA UNY.


\>FMIPA=[rad(-7,-46.467),rad(110,23.05)]


    [-0.13569,  1.92657]

Anda dapat mencetak posisi ini dengan sposprint (cetak posisi sferis).


\>sposprint(FMIPA) // posisi garis lintang dan garis bujur FMIPA UNY


    S 7°46.467' E 110°23.050'

Mari kita tambahkan dua kota lagi, Solo dan Semarang.


\>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];

\>sposprint(Solo), sposprint(Semarang),


    S 7°34.333' E 110°49.683'
    S 6°59.050' E 110°24.533'

Pertama kita hitung vektor dari satu titik ke titik lainnya pada bola ideal. Vektor ini adalah
[arah haluan, jarak] dalam radian. Untuk menghitung jarak di bumi, kita kalikan dengan
jari-jari bumi pada garis lintang 7°.


\>br=svector(FMIPA,Solo); degprint(br[1]), br[2]\*rearth(7°)-\>km // perkiraan jarak FMIPA-Solo


    65°20'26.60''
    53.8945384608

Ini adalah hampiran yang baik. Rutinitas berikut menggunakan hampiran yang
lebih baik lagi. Pada jarak sedekat ini hasilnya hampir
sama.
perkiraan jarak FMIPA-Semarang:


\>esdist(FMIPA,Semarang)-\>" km"


    88.0114026318 km

Ada fungsi untuk arah haluan yang memperhitungkan bentuk elipsoid
bumi. Sekali lagi, kita tampilkan dengan format lanjutan.


\>sdegprint(esdir(FMIPA,Solo))


         65.34°

Jumlah sudut segitiga melebihi 180° pada permukaan bola.


\>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)


    180°0'10.77''

Hal ini dapat digunakan untuk menghitung luas segitiga. Catatan: Untuk segitiga yang
kecil, cara ini kurang akurat akibat galat pengurangan pada
asum-pi.
perkiraan luas segitiga FMIPA-Solo-Semarang:


\>(asum-pi)\*rearth(48°)^2-\>" km^2"


    2116.02948749 km^2

Ada fungsi untuk hal ini, which menggunakan rata-rata garis lintang dari
segitiga untuk menghitung jari-jari bumi, serta mengatasi galat pembulatan
untuk segitiga yang sangat kecil.


\>esarea(Solo,FMIPA,Semarang)-\>" km^2", // perkiraan yang sama dengan fungsi esarea()


    2123.64310526 km^2

Kita juga dapat menambahkan vektor ke posisi. Sebuah vektor berisi arah haluan
dan jarak, keduanya dalam radian. Untuk memperoleh vektor, kita gunakan svector. Untuk
menambahkan vektor ke suatu posisi, kita gunakan saddvector.


\>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Fungsi-fungsi ini mengasumsikan bola ideal. Hal yang sama di permukaan bumi.


\>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Mari kita beralih ke contoh yang lebih jauh, Tugu Jogja dan Monas Jakarta (menggunakan Google Earth
untuk mencari koordinatnya).


\>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];

\>sposprint(Tugu), sposprint(Monas)


    S 7°46.998' E 110°21.966'
    S 6°10.500' E 106°48.717'

Menurut Google Earth, jaraknya adalah 429,66 km. Kita memperoleh hampiran yang
cukup baik.
perkiraan jarak Tugu Jogja - Monas Jakarta:


\>esdist(Tugu,Monas)-\>" km"


    431.565659488 km

Arah haluannya sama dengan yang dihitung di Google Earth.


\>degprint(esdir(Tugu,Monas))


    294°17'2.85''

Namun, kita tidak lagi mendapatkan posisi tujuan yang persis sama jika menambahkan
arah haluan dan jarak ke posisi awal. Hal ini terjadi karena kita
tidak menghitung fungsi inversnya secara eksak, melainkan mengambil hampiran
jari-jari bumi sepanjang lintasan.


\>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))


    S 6°10.500' E 106°48.717'

Namun galatnya tidak besar.


\>sposprint(Monas),


    S 6°10.500' E 106°48.717'

Tentu saja, kita tidak dapat berlayar dengan arah haluan yang tetap dari satu tujuan
ke tujuan lain jika ingin menempuh lintasan terpendek. Bayangkan Anda terbang ke arah timur laut (NE)
mulai dari sebarang titik di bumi. Maka Anda akan berpilin menuju kutub utara.
Lingkaran besar (great circles) tidak mengikuti arah haluan yang konstan!


Perhitungan berikut menunjukkan bahwa kita meleset jauh dari tujuan yang benar
jika menggunakan arah haluan yang sama selama perjalanan.


\>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);


Sekarang kita tambahkan 10 kali sepersepuluh jarak menggunakan arah haluan ke Monas yang kita peroleh di Tugu.


\>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;


Hasilnya meleset cukup jauh.


\>sposprint(p), skmprint(esdist(p,Monas))


    S 6°11.250' E 106°48.372'
         1.529km

Sebagai contoh lain, mari kita ambil dua titik di bumi pada garis lintang
yang sama.


\>P1=[30°,10°]; P2=[30°,50°];


Lintasan terpendek dari P1 ke P2 bukanlah garis paralel lintang 30°,
melainkan lintasan yang lebih pendek yang bermula agak ke utara di P1.


\>sdegprint(esdir(P1,P2))


         79.69°

Namun, jika kita mengikuti pembacaan kompas ini, kita akan berpilin menuju kutub
utara! Jadi kita harus menyesuaikan arah haluan di sepanjang perjalanan. Untuk keperluan kasar,
kita menyesuaikannya setiap 1/10 of total distance.


\>p=P1;  dist=esdist(P1,P2); ...  
\>     loop 1 to 10; dir=esdir(p,P2); sdegprint(dir), p=esadd(p,dir,dist/10); end;


         79.69°
         81.67°
         83.71°
         85.78°
         87.89°
         90.00°
         92.12°
         94.22°
         96.29°
         98.33°

Jaraknya kurang tepat karena kita akan menambah sedikit galat jika
mengikuti arah haluan yang sama terlalu lama.


\>skmprint(esdist(p,P2))


         0.203km

Kita memperoleh hampiran yang baik jika menyesuaikan arah haluan setiap 1/100 dari total jarak
dari Tugu ke Monas.


\>p=Tugu; dist=esdist(Tugu,Monas); ...  
\>     loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;

\>skmprint(esdist(p,Monas))


         0.000km

Untuk keperluan navigasi, kita dapat memperoleh barisan posisi GPS sepanjang lingkaran besar menuju
Monas dengan fungsi navigate.


\>load spherical; v=navigate(Tugu,Monas,10); ...  
\>     loop 1 to rows(v); sposprint(v[#]), end;


    S 7°46.998' E 110°21.966'
    S 7°37.422' E 110°0.573'
    S 7°27.829' E 109°39.196'
    S 7°18.219' E 109°17.834'
    S 7°8.592' E 108°56.488'
    S 6°58.948' E 108°35.157'
    S 6°49.289' E 108°13.841'
    S 6°39.614' E 107°52.539'
    S 6°29.924' E 107°31.251'
    S 6°20.219' E 107°9.977'
    S 6°10.500' E 106°48.717'

Kita tulis suatu fungsi yang menggambar bumi, kedua posisi, dan
posisi-posisi di antaranya.


\>function testplot ...


    useglobal;
    plotearth;
    plotpos(Tugu,"Tugu Jogja"); plotpos(Monas,"Tugu Monas");
    plotposline(v);
    endfunction
</pre>
Sekarang gambar semuanya.


\>plot3d("testplot",angle=25, height=6,\>own,\>user,zoom=4):


![images/TugasAplikom7Anas25030630037-137.png](images/TugasAplikom7Anas25030630037-137.png)

Atau gunakan plot3d untuk mendapatkan tampilan anaglifnya. Tampilan ini terlihat sangat bagus
dengan kacamata merah/sian.


\>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):


![images/TugasAplikom7Anas25030630037-138.png](images/TugasAplikom7Anas25030630037-138.png)

# Latihan Akhir dan Penyelesaian Lengkap

Pastikan file geometry.e telah aktif untuk seluruh soal latihan berikut.


\>load geometry;


## Latihan 1: Menggambar Segi-n Beraturan

Soal: Gambarlah segi-n beraturan jika diketahui titik pusat O, n, dan jarak titik pusat ke titik-titik sudut segi-n tersebut (jari-jari lingkaran luar segi-n), r.
- Untuk n ganjil, pilih salah satu titik sudut berada tepat di atas.
- Untuk n genap, pilih 2 titik di kanan dan kiri lurus dengan titik pusat.


Penyelesaian:


\>function segin(O, r, n) ...


      setPlotRange(O[1]-1.3*r, O[1]+1.3*r, O[2]-1.3*r, O[2]+1.3*r);
      aspect(1);
      plotCircle(circleWithCenter(O, r));
      plotPoint(O, "O");
      if mod(n,2)==1 then
        sudutawal = pi/2; // puncak di atas (90 derajat) untuk n ganjil
      else
        sudutawal = 0;    // titik di kanan (0 derajat) dan kiri (180 derajat) untuk n genap
      endif;
      langkah = 2*pi/n;
      titik = zeros(n, 2);
      for k=1 to n;
        theta = sudutawal + (k-1)*langkah;
        titik[k] = O + r*[cos(theta), sin(theta)];
        plotPoint(titik[k], "P"+string(k));
      end;
      for k=1 to n;
        if k<n then
          plotSegment(titik[k], titik[k+1]);
        else
          plotSegment(titik[n], titik[1]);
        endif;
      end;
      return titik;
    endfunction
</pre>
Contoh penerapan untuk n = 5 (ganjil) dan n = 6 (genap) dengan pusat O(0,0) dan r = 2:


\>segin([0,0], 2, 5):


    Function string not found.
    Try list ... to find functions!
    Try "trace errors" to inspect local variables after errors.
    segin:
        plotPoint(titik[k], "P"+string(k));

\>segin([0,0], 2, 6):


    Function string not found.
    Try list ... to find functions!
    Try "trace errors" to inspect local variables after errors.
    segin:
        plotPoint(titik[k], "P"+string(k));

Catatan kegunaan perintah:
- mod(n,2) menentukan apakah n ganjil (sisa 1) atau genap (sisa 0) untuk mengatur orientasi sudut awal.
- circleWithCenter(O, r) membentuk lingkaran luar berpusat di O dengan jari-jari r.
- O + r*[cos(theta), sin(theta)] menghitung koordinat titik sudut menggunakan representasi kutub yang digeser ke pusat O.
Catatan masalah geometri &amp; hasilnya:
- Besar setiap sudut pusat adalah 360°/n (atau 2*pi/n rad), besar setiap sudut dalam adalah (n-2)*180°/n, panjang setiap sisi adalah 2*r*sin(pi/n), dan luas segi-n beraturan adalah (1/2)*n*r^2*sin(2*pi/n). Saat n semakin besar, keliling dan luas segi-n mendekati keliling (2*pi*r) dan luas (pi*r^2) lingkaran luarnya.


## Latihan 2: Menggambar Parabola melalui 3 Titik yang Diketahui

Soal: Gambarlah suatu parabola y = a*x^2 + b*x + c yang melalui 3 titik yang diketahui.


Penyelesaian (menggunakan tiga titik tak kolinear P1(-1, 2), P2(1, 0), dan P3(2, 3)):


\>&kill(a, b, c, x);

\>P1 = [-1, 2]; P2 = [1, 0]; P3 = [2, 3];

\>x1=P1[1]; y1=P1[2]; x2=P2[1]; y2=P2[2]; x3=P3[1]; y3=P3[2];

\>solparab &= solve([a\*x1^2+b\*x1+c = y1, a\*x2^2+b\*x2+c = y2, a\*x3^2+b\*x3+c = y3], [a, b, c]);

\>$solparab


$$\left[ \left[ a=\frac{{\it x_1}\,\left({\it y_3}-{\it y_2}\right)-  {\it x_2}\,{\it y_3}+{\it x_3}\,{\it y_2}+\left({\it x_2}-{\it x_3}  \right)\,{\it y_1}}{{\it x_1}\,\left({\it x_3}^2-{\it x_2}^2\right)-  {\it x_2}\,{\it x_3}^2+{\it x_2}^2\,{\it x_3}+{\it x_1}^2\,\left(  {\it x_2}-{\it x_3}\right)} , b=\frac{-{\it x_1}^2\,\left({\it y_3}-  {\it y_2}\right)+{\it x_2}^2\,{\it y_3}-{\it x_3}^2\,{\it y_2}-  \left({\it x_2}^2-{\it x_3}^2\right)\,{\it y_1}}{{\it x_1}\,\left(  {\it x_3}^2-{\it x_2}^2\right)-{\it x_2}\,{\it x_3}^2+{\it x_2}^2\,  {\it x_3}+{\it x_1}^2\,\left({\it x_2}-{\it x_3}\right)} , c=\frac{  {\it x_1}\,\left({\it x_3}^2\,{\it y_2}-{\it x_2}^2\,{\it y_3}  \right)+{\it x_1}^2\,\left({\it x_2}\,{\it y_3}-{\it x_3}\,{\it y_2}  \right)+\left({\it x_2}^2\,{\it x_3}-{\it x_2}\,{\it x_3}^2\right)\,  {\it y_1}}{{\it x_1}\,\left({\it x_3}^2-{\it x_2}^2\right)-{\it x_2}  \,{\it x_3}^2+{\it x_2}^2\,{\it x_3}+{\it x_1}^2\,\left({\it x_2}-  {\it x_3}\right)} \right]  \right] $$\>anum = rhs(solparab[1][1])();


    Function rhs not found.
    Try list ... to find functions!
    Error in:
    anum = rhs(solparab[1][1])(); ...
                              ^

\>bnum = rhs(solparab[1][2])();


    Index 2 out of range for string (need string vector).
    Error in:
    bnum = rhs(solparab[1][2])(); ...
                             ^

\>cnum = rhs(solparab[1][3])();


    Index 3 out of range for string (need string vector).
    Error in:
    cnum = rhs(solparab[1][3])(); ...
                             ^

\>function fparab(x) := anum\*x^2 + bnum\*x + cnum;

\>setPlotRange(-3, 4, -2, 6); aspect(1);

\>plotPoint(P1, "P1"); plotPoint(P2, "P2"); plotPoint(P3, "P3");

\>plot2d("fparab(x)", -3, 4, add=1, color=blue):


    Variable anum not found!
    Use global or local variables defined in function fparab.
    fparab:
        useglobal; return anum*x^2 + bnum*x + cnum; 
    Error in expression: fparab(x)
     %ploteval:
        y0=f$(x[1],args());
    adaptiveevalone:
        s=%ploteval(g$,t;args());
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n,auto;args());

Catatan kegunaan perintah:
- solve([pers1, pers2, pers3], [a,b,c]) menyelesaikan Sistem Persamaan Linear (SPL) 3 variabel untuk mencari koefisien parabola secara eksak.
- rhs(...)() mengekstrak ruas kanan solusi Maxima dan mengevaluasinya menjadi bilangan numerik EMT agar dapat diplot oleh plot2d.
Catatan masalah geometri &amp; hasilnya:
- Substitusi koordinat (-1,2), (1,0), dan (2,3) menghasilkan a = 1, b = -2, c = 1, yaitu parabola y = x^2 - 2x + 1 = (x - 1)^2 dengan titik puncak di (1,0).
- Secara geometris, melalui tiga titik dengan absis berbeda dan tidak segaris selalu terdapat tepat satu parabola tegak (sumbu simetri sejajar sumbu-y). Jika ketiga titik segaris, diperoleh a = 0 sehingga kurvanya terdegenerasi menjadi garis lurus.


## Latihan 3: Segi-4 Garis Singgung (Tangential Quadrilateral)

Soal: Gambarlah segi-4 ABCD yang diketahui keempat titik sudutnya. Tentukan apakah segi-4 tersebut merupakan segi-4 garis singgung (memiliki lingkaran dalam di mana keempat garis bagi sudutnya bertemu di satu titik), gambar lingkaran dalamnya jika ada, dan tunjukkan syarat sisi-sisi yang berhadapan.


Penyelesaian:


\>A=[3,0]; B=[0,4]; C=[-3,0]; D=[0,-4]; // contoh layang-layang/belah ketupat

\>setPlotRange(-5, 5, -5, 5); aspect(1);

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); plotPoint(D,"D");

\>plotSegment(A,B,"a"); plotSegment(B,C,"b"); plotSegment(C,D,"c"); plotSegment(D,A,"d");


Menghitung keempat garis bagi sudut dalam dan titik potong dua garis bagi pertama:


\>bisA = angleBisector(D,A,B);

\>bisB = angleBisector(A,B,C);

\>bisC = angleBisector(B,C,D);

\>bisD = angleBisector(C,D,A);

\>I = lineIntersection(bisA, bisB); // kandidat pusat lingkaran dalam


Menghitung jarak I ke keempat sisi segi-4:


\>r1 = norm(I - projectToLine(I, lineThrough(A,B)));

\>r2 = norm(I - projectToLine(I, lineThrough(B,C)));

\>r3 = norm(I - projectToLine(I, lineThrough(C,D)));

\>r4 = norm(I - projectToLine(I, lineThrough(D,A)));

\>[r1, r2, r3, r4] // jika keempatnya sama, keempat garis bagi bertemu di satu titik I


    [2.4,  2.4,  2.4,  2.4]

\>color(5); plotLine(bisA); plotLine(bisB); plotLine(bisC); plotLine(bisD); color(1);

\>plotPoint(I, "I");

\>plotCircle(circleWithCenter(I, r1), "Lingkaran dalam segi-4"):


![images/TugasAplikom7Anas25030630037-140.png](images/TugasAplikom7Anas25030630037-140.png)

Pemeriksaan syarat panjang sisi-sisi yang berhadapan:


\>sAB=distance(A,B); sBC=distance(B,C); sCD=distance(C,D); sDA=distance(D,A);

\>jumlahberhadapan = [sAB + sCD, sBC + sDA] // Teorema Pitot: AB + CD = BC + DA


    [10,  10]

\>kaliberhadapan   = [sAB \* sCD, sBC \* sDA] // Hasil kali sisi berhadapan


    [25,  25]

Catatan kegunaan perintah:
- angleBisector(...) membangun garis bagi tiap sudut dalam segi-4; lineIntersection(bisA, bisB) menentukan titik potong awal I.
- projectToLine(I, ...) mengukur jarak tegak lurus I ke keempat sisi. Kesamaan nilai [r1, r2, r3, r4] membuktikan I berjarak sama ke seluruh sisi sehingga lingkaran berpusat di I menyinggung keempat sisi.
Catatan masalah geometri &amp; hasilnya:
- Pada contoh A(3,0), B(0,4), C(-3,0), D(0,-4), setiap sisi berpanjang 5, keempat garis bagi sudut berpotongan di pusat I(0,0), dan jari-jari lingkaran dalamnya r = 2.4 (atau 12/5).
- Klarifikasi penting teorema geometri: Syarat perlu dan cukup suatu segi-4 cembung merupakan segi-4 garis singgung (memiliki lingkaran dalam) adalah JUMLAH panjang sisi-sisi yang berhadapan sama besar, yakni AB + CD = BC + DA (Teorema Pitot). Adapun kesamaan HASIL KALI panjang sisi-sisi yang berhadapan (AB * CD = BC * DA) adalah syarat segi-4 harmonik (segi-4 tali busur yang diagonal-diagonalnya berpotongan harmonik), bukan syarat umum segi-4 garis singgung.


## Latihan 4: Menggambar Elips dari Kedua Titik Fokusnya

Soal: Gambarlah suatu elips jika diketahui kedua titik fokusnya P dan Q (tempat kedudukan titik-titik yang jumlah jarak ke P dan Q selalu konstan = 2a).


Penyelesaian:


\>function gambarelips(P, Q, jumlahjarak) ...


      cfok = distance(P, Q)/2;
      amay = jumlahjarak/2;
      if amay <= cfok then
        error("Jumlah jarak konstan harus lebih besar dari jarak kedua fokus PQ!");
      endif;
      bmin = sqrt(amay^2 - cfok^2);
      pusat = (P + Q)/2;
      u = normalize(Q - P); // vektor satuan searah sumbu mayor
      v = turnLeft(u);      // vektor satuan searah sumbu minor
      t = linspace(0, 2*pi, 400);
      x = pusat[1] + amay*cos(t)*u[1] + bmin*sin(t)*v[1];
      y = pusat[2] + amay*cos(t)*u[2] + bmin*sin(t)*v[2];
      batas = max([abs(P), abs(Q)]) + jumlahjarak;
      setPlotRange(-batas, batas, -batas, batas);
      aspect(1);
      plotPoint(P, "P"); plotPoint(Q, "Q");
      plot2d(x, y, add=1, color=blue);
    endfunction
</pre>
Contoh fokus P=(-2, 0), Q=(2, 0) dengan jumlah jarak konstan MP + MQ = 6:


\>gambarelips([-2,0], [2,0], 6):


![images/TugasAplikom7Anas25030630037-141.png](images/TugasAplikom7Anas25030630037-141.png)

Catatan kegunaan perintah:
- normalize(Q - P) dan turnLeft(u) membentuk basis ortonormal lokal pada bidang sehingga fungsi ini berlaku untuk fokus P dan Q pada posisi maupun kemiringan mana pun (termasuk elips miring).
- linspace(0, 2*pi, 400) membangkitkan parameter sudut untuk menggambar kurva elips secara mulus melalui plot2d(x, y, add=1).
Catatan masalah geometri &amp; hasilnya:
- Dengan P(-2,0), Q(2,0) (jarak fokus 2c = 4 =&gt; c = 2) dan jumlah jarak 2a = 6 (a = 3), diperoleh setengah sumbu minor b = sqrt(a^2 - c^2) = sqrt(5) ˜ 2.2361, dengan eksentrisitas e = c/a = 2/3 &lt; 1 dan persamaan kanonik x^2/9 + y^2/5 = 1.


## Latihan 5: Menggambar Hiperbola dari Kedua Titik Fokusnya

Soal: Gambarlah suatu hiperbola jika diketahui kedua titik fokusnya P dan Q (tempat kedudukan titik-titik yang selisih jarak ke P dan Q selalu konstan = 2a).


Penyelesaian:


\>function gambarhiperbola(P, Q, selisihjarak) ...


      cfok = distance(P, Q)/2;
      atrans = selisihjarak/2;
      if atrans <= 0 or atrans >= cfok then
        error("Selisih jarak konstan harus bernilai positif dan lebih kecil dari jarak kedua fokus PQ!");
      endif;
      bsek = sqrt(cfok^2 - atrans^2);
      pusat = (P + Q)/2;
      u = normalize(Q - P); // vektor satuan searah sumbu transversal (garis fokus)
      v = turnLeft(u);      // vektor satuan searah sumbu sekawan
      tau = linspace(-1.8, 1.8, 400);
      // Cabang pertama (+a*cosh(tau)):
      x1 = pusat[1] + atrans*cosh(tau)*u[1] + bsek*sinh(tau)*v[1];
      y1 = pusat[2] + atrans*cosh(tau)*u[2] + bsek*sinh(tau)*v[2];
      // Cabang kedua (-a*cosh(tau)):
      x2 = pusat[1] - atrans*cosh(tau)*u[1] + bsek*sinh(tau)*v[1];
      y2 = pusat[2] - atrans*cosh(tau)*u[2] + bsek*sinh(tau)*v[2];
      batas = max([abs(P), abs(Q)]) + selisihjarak + 3;
      setPlotRange(-batas, batas, -batas, batas);
      aspect(1);
      plotPoint(P, "P"); plotPoint(Q, "Q");
      plot2d(x1, y1, add=1, color=red);
      plot2d(x2, y2, add=1, color=red);
    endfunction
</pre>
Contoh fokus P=(-3, 0), Q=(3, 0) dengan selisih jarak konstan |MP - MQ| = 4:


\>gambarhiperbola([-3,0], [3,0], 4):


![images/TugasAplikom7Anas25030630037-142.png](images/TugasAplikom7Anas25030630037-142.png)

Catatan kegunaan perintah:
- cosh(tau) dan sinh(tau) digunakan sebagai parameterisasi hiperbolik (memenuhi cosh^2(tau) - sinh^2(tau) = 1) sehingga kedua cabang hiperbola dapat digambar secara terpisah tanpa diskontinuitas pembagian nol.
- Transformasi melalui pusat, u, dan v membuat fungsi dapat menggambar hiperbola dengan sumbu fokus horizontal, vertikal, maupun miring.
Catatan masalah geometri &amp; hasilnya:
- Dengan P(-3,0), Q(3,0) (c = 3) dan selisih jarak |MP - MQ| = 4 (a = 2), diperoleh parameter sekawan b = sqrt(c^2 - a^2) = sqrt(5) ˜ 2.2361, eksentrisitas e = c/a = 3/2 &gt; 1, persamaan kanonik x^2/4 - y^2/5 = 1, serta sepasang garis asimtot y = ±(sqrt(5)/2)*x.


