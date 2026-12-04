# EMT4Geometry
## Rajwa Khowaridzmi (25030630089)

# Visualisasi dan Perhitungan Geometri dengan EMT

Euler menyediakan beberapa fungsi untuk melakukan visualisasi dan
perhitungan geometri, baik secara numerik maupun analitik (seperti
biasanya tentunya, menggunakan Maxima). Fungsi-fungsi untuk
visualisasi dan perhitungan geometeri tersebut disimpan di dalam file
program "geometry.e", sehingga file tersebut harus dipanggil sebelum
menggunakan fungsi-fungsi atau perintah-perintah untuk geometri.


\>load geometry


    Numerical and symbolic geometry.

## Fungsi-fungsi Geometri

Fungsi-fungsi untuk Menggambar Objek Geometri:


  defaultd:=textheight()*1.5: nilai asli untuk parameter d  
  setPlotrange(x1,x2,y1,y2): menentukan rentang x dan y pada bidang  

koordinat


  setPlotRange(r): pusat bidang koordinat (0,0) dan batas-batas
sumbu-x dan y adalah -r sd r


  plotPoint (P, "P"): menggambar titik P dan diberi label "P"


  plotSegment (A,B, "AB", d): menggambar ruas garis AB, diberi label
"AB" sejauh d


  plotLine (g, "g", d): menggambar garis g diberi label "g" sejauh d


  plotCircle (c,"c",v,d): Menggambar lingkaran c dan diberi label "c"


  plotLabel (label, P, V, d): menuliskan label pada posisi P


Fungsi-fungsi Geometri Analitik (numerik maupun simbolik):


  turn(v, phi): memutar vektor v sejauh phi  
  turnLeft(v):   memutar vektor v ke kiri  
  turnRight(v):  memutar vektor v ke kanan  
  normalize(v): normal vektor v  
  crossProduct(v, w): hasil kali silang vektorv dan w.  
  lineThrough(A, B): garis melalui A dan B, hasilnya [a,b,c] sdh.  

ax+by=c.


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


  middlePerpendicular(A, B): titik tengah AB


  lineCircleIntersections(g, c): titik potong garis g dan lingkran c


  circleCircleIntersections (c1, c2):  titik potong lingkaran c1 dan
c2


  planeThrough(A, B, C):  bidang melalui titik A, B, C


Fungsi-fungsi Khusus Untuk Geometri Simbolik:


  getLineEquation (g,x,y): persamaan garis g dinyatakan dalam x dan y  
  getHesseForm (g,x,y,A): bentuk Hesse garis g dinyatakan dalam x dan  

y dengan titik A pada


  sisi positif (kanan/atas) garis


  quad(A,B): kuadrat jarak AB


  spread(a,b,c): Spread segitiga dengan panjang sisi-sisi a,b,c, yakni
sin(alpha)^2 dengan


  alpha sudut yang menghadap sisi a.


  crosslaw(a,b,c,sa): persamaan 3 quads dan 1 spread pada segitiga
dengan panjang sisi a, b, c.


  triplespread(sa,sb,sc): persamaan 3 spread sa,sb,sc yang memebntuk
suatu segitiga


  doublespread(sa): Spread sudut rangkap Spread 2*phi, dengan
sa=sin(phi)^2 spread a.


## Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga

Untuk menggambar objek-objek geometri, langkah pertama adalah
menentukan rentang sumbu-sumbu koordinat. Semua objek geometri akan
digambar pada satu bidang koordinat, sampai didefinisikan bidang
koordinat yang baru.


\>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru 


Sekarang tentukan tiga titik dan gambarkan titik-titik tersebut.


\>A=[1,0]; plotPoint(A,"A"); // definisi dan gambar tiga titik

\>B=[0,1]; plotPoint(B,"B");

\>C=[2,2]; plotPoint(C,"C");


Lalu tiga segmen.


\>plotSegment(A,B,"c"); // c=AB

\>plotSegment(B,C,"a"); // a=BC

\>plotSegment(A,C,"b"); // b=AC


Fungsi-fungsi geometri mencakup fungsi untuk membuat garis dan
lingkaran. Format untuk garis adalah [a,b,c], yang merepresentasikan
garis dengan persamaan ax+by=c.


\>lineThrough(B,C) // garis yang melalui B dan C


    [-1,  2,  2]

Hitung garis tegak lurus yang melalui A pada BC.


\>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A


Dan perpotongannya dengan BC.


\>D=lineIntersection(h,lineThrough(B,C)); // D adalah titik potong h dan BC


Gambarkan itu.


\>plotPoint(D,value=1); // koordinat D ditampilkan

\>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot...()


![images/EMT4Geometry-001.png](images/EMT4Geometry-001.png)

Hitung luas ABC:


$$L_{\triangle ABC}= \frac{1}{2}AD.BC.$$\>norm(A-D)\*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)


    1.5

Bandingkan dengan rumus determinan.


\>areaTriangle(A,B,C) // hitung luas segitiga langusng dengan fungsi


    1.5

Cara lain menghitung luas segitigas ABC:


\>distance(A,D)\*distance(B,C)/2


    1.5

Sudut di C.


\>degprint(computeAngle(B,C,A))


    36°52'11.63''

Sekarang, lingkaran luar segitiga tersebut.


\>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC

\>R=getCircleRadius(c); // jari2 lingkaran luar 

\>O=getCircleCenter(c); // titik pusat lingkaran c 

\>plotPoint(O,"O"); // gambar titik "O"

\>plotCircle(c,"Lingkaran luar segitiga ABC"):


![images/EMT4Geometry-003.png](images/EMT4Geometry-003.png)

Tampilkan koordinat titik pusat dan jari-jari lingkaran luar.


\>O, R


    [1.16667,  1.16667]
    1.17851130198

Sekarang akan digambar lingkaran dalam segitiga ABC. Titik pusat
lingkaran dalam adalah titik potong garis-garis bagi sudut.


\>l=angleBisector(A,C,B); // garis bagi <ACB

\>g=angleBisector(C,A,B); // garis bagi <CAB

\>P=lineIntersection(l,g) // titik potong kedua garis bagi sudut


    [0.86038,  0.86038]

Masukkan semuanya ke dalam alur cerita.


\>color(5); plotLine(l); plotLine(g); color(1); // gambar kedua garis bagi sudut

\>plotPoint(P,"P"); // gambar titik potongnya

\>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam


    0.509653732104

\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"): // gambar lingkaran dalam


![images/EMT4Geometry-004.png](images/EMT4Geometry-004.png)

## Latihan

1. Tentukan ketiga titik singgung lingkaran dalam dengan sisi-sisi
segitiga ABC.


2. Gambar segitiga dengan titik-titik sudut ketiga titik singgung
tersebut. Merupakan segitiga apakah itu?


3. Hitung luas segitiga tersebut.


4. Tunjukkan bahwa garis bagi sudut yang ke tiga juga melalui titik
pusat lingkaran dalam.


5. Gambar jari-jari lingkaran dalam.


6. Hitung luas lingkaran luar dan luas lingkaran dalam segitiga ABC.
Adakah hubungan antara luas kedua lingkaran tersebut dengan luas
segitiga ABC?


## Penyelesaian



1. Menentukan ketiga titik singgung lingkaran dalam dengan sisi-sisi
segitiga ABC


mentukan rentang bidang kartesius


\>setPlotRange(-0.5, 2.5, -0.5, 2.5);


Mendefinisikan titik sudut dan gambar segitiga ABC


\>A = [1, 0]; B = [0, 1]; C = [2, 2];

\>plotPoint(A, "A"); plotPoint(B, "B"); plotPoint(C, "C");

\>plotSegment(A, B, "c"); plotSegment(B, C, "a"); plotSegment(A, C, "b");


Menghitung titik pusat lingkaran dalam


\>l1 = angleBisector(A, C, B);

\>l2 = angleBisector(C, A, B); 

\>P = lineIntersection(l1, l2);

\>plotPoint(P, "P");


Menghitung jari-jari dan gambar lingkaran dalam


\>gAB = lineThrough(A, B);

\>gBC = lineThrough(B, C);

\>gAC = lineThrough(A, C);

\>r = distance(P, projectToLine(P, gAB));

\>plotCircle(circleWithCenter(P, r), "Lingkaran Dalam");


Menghitung dan plot ketiga titik singgung


\>TAB = projectToLine(P, gAB); // Titik singgung pada sisi AB

\>TBC = projectToLine(P, gBC); // Titik singgung pada sisi BC

\>TAC = projectToLine(P, gAC); // Titik singgung pada sisi AC

\>plotPoint(TAB, "TAB");

\>plotPoint(TBC, "TBC");

\>plotPoint(TAC, "TAC");

\>insimg;


![images/EMT4Geometry-005.png](images/EMT4Geometry-005.png)

Kesimpulan: Titik singgung lingkaran dalam pada sisi-sisi segitiga
diperoleh melalui proyeksi ortogonal (tegak lurus) dari titik pusat
lingkaran dalam (titik potong garis bagi sudut) ke masing-masing sisi
segitiga.


2. Gambar segitiga dengan titik-titik sudut ketiga titik singgung
tersebut. Merupakan segitiga apakah itu?


jawaban: Segitiga yang terbentuk dari ketiga titik singgung tersebut
adalah Segitiga Sama Kaki


3. Menghitung luas segitiga tersebut


penyelesaian:


\>Lsinggung = areaTriangle(TAB, TBC, TAC)


    0.324341649025

Kesimpulan: Luas segitiga yang dibentuk oleh ketiga titik singgung
(TAB, TBC, dan TAC) adalah sekitar 0.32434 satuan luas (diperoleh
secara langsung menggunakan fungsi areaTriangle(TAB, TBC, TAC)).


4. Tunjukkan bahwa garis bagi sudut yang ke tiga juga melalui titik
pusat lingkaran dalam.


\>l3 = angleBisector(A, B, C)


    [-0.264911,  -1.63246,  -1.63246]

\>P3 = projectToLine(P, l3)


    [0.86038,  0.86038]

\>dP3 = distance(P, P3)


    0

Nilai variabel dP3 = 0 membuktikan secara eksak bahwa garis bagi sudut
ketiga l3 tepat melalui titik pusat lingkaran dalam P.


5. Gambar jari-jari lingkaran dalam


\>setPlotRange(-0.5, 2.5, -0.5, 2.5);


Gambar segitiga ABC


\>plotPoint(A, "A"); plotPoint(B, "B"); plotPoint(C, "C");

\>plotSegment(A, B, "c"); plotSegment(B, C, "a"); plotSegment(A, C, "b");


Gambar titik pusat P dan lingkaran dalam


\>plotPoint(P, "P");

\>plotCircle(circleWithCenter(P, r), "Lingkaran Dalam");


Gambar ketiga titik singgung


\>plotPoint(TAB, "TAB"); plotPoint(TBC, "TBC"); plotPoint(TAC, "TAC");

\>color(2);

\>plotSegment(P, TAB, "r");

\>plotSegment(P, TBC, "r");

\>plotSegment(P, TAC, "r");

\>color(1);

\>insimg;


![images/EMT4Geometry-006.png](images/EMT4Geometry-006.png)

Ketiga segmen jari-jari dari titik pusat $P$ menuju masing-masing
titik singgung (TAB, TBC, dan TAC) memiliki panjang yang identik
dengan 0.50965 dan selalu tegak lurus terhadap sisi-sisi segitiga ABC


6. Hitung luas lingkaran luar dan luas lingkaran dalam segitiga
ABC.Adakah hubungan antara luas kedua lingkaran tersebut dengan luas
segitiga ABC?


Penyelesaian:


Hitung jari-jari dan luas lingkaran luar


\>cLuar = circleThrough(A, B, C);

\>R = getCircleRadius(cLuar);

\>Lluar = pi \* R^2


    4.36332312999

Hitung jari-jari dan luas lingkaran dalam


\>r = distance(P, TAB);

\>Ldalam = pi \* r^2


    0.81601903655

Hitung luas segitiga ABC utama dan cek hubungannya


\>Labc = areaTriangle(A, B, C)


    1.5

Pembuktian:


\>a = distance(B, C);

\>b = distance(A, C);

\>c = distance(A, B);

\>s = (a + b + c) / 2;

\>cekHubungan = (pi \* (a \* b \* c / (4 \* Labc))^2) \* (pi \* (Labc / s)^2)


    3.56055473669

\>hasilKali = Lluar \* Ldalam


    3.56055473669

Berdasarkan hasil komputasi numerik menggunakan Euler Math Toolbox
(EMT) pada segitiga ABC dengan koordinat A=[1,0], B=[0,1], dan
C=[2,2], diperoleh luas lingkaran luar (L_luar) sebesar 4,36332 satuan
luas (dengan jari-jari R ˜ 1,17851), luas lingkaran dalam (L_dalam)
sebesar 0,81602 satuan luas (dengan jari-jari r ˜ 0,50965), serta luas
segitiga ABC (L_ABC) sebesar 1,5 satuan luas.


Kedua luas lingkaran tersebut memiliki hubungan matematis yang erat
dengan luas segitiga ABC melalui jari-jarinya:


$$L_{\text{luar}} = \pi \left(\frac{abc}{4 L_{\triangle ABC}}\right)^2$$$$L_{\text{dalam}} = \pi \left(\frac{L_{\triangle ABC}}{s}\right)^2$$Apabila kedua luas lingkaran tersebut dikalikan, faktor kuadrat luas
segitiga akan saling meniadakan sehingga menghasilkan nilai konstan
yang hanya bergantung pada panjang sisi-sisi segitiga (a, b, c) dan
setengah kelilingnya (s):


$$L_{\text{luar}} \times L_{\text{dalam}} = \pi^2 \left(\frac{a \cdot b \cdot c}{4s}\right)^2 \approx 3.56056$$## Contoh 2: Geometri Smbolik



Kita dapat melakukan perhitungan geometri secara eksak dan simbolis
menggunakan Maxima.


Berkas geometry.e menyediakan fungsi-fungsi yang sama (bahkan lebih
banyak lagi) di dalam Maxima. Selain itu, kini kita dapat memanfaatkan
perhitungan simbolis.


\>A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C


Fungsi-fungsi untuk garis dan lingkaran bekerja persis seperti
fungsi-fungsi Euler, namun menyediakan komputasi simbolis.


\>c &= lineThrough(B,C) // c=BC


    
                                 [- 1, 2, 2]
    

Kita bisa mendapatkan persamaan suatu garis dengan mudah.


\>$getLineEquation(c,x,y), $solve(%,y) | expand // persamaan garis c


$$\left[ y=\frac{x}{2}+1 \right] $$![images/EMT4Geometry-011.png](images/EMT4Geometry-011.png)

\>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y) // persamaan garis melalui(x1, y1) dan (x2, y2)


$$\left[ y=\frac{-\left({\it x_1}-x\right)\,{\it y_2}-\left(x-  {\it x_2}\right)\,{\it y_1}}{{\it x_2}-{\it x_1}} \right] $$![images/EMT4Geometry-013.png](images/EMT4Geometry-013.png)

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


$$1.178511301977579$$![images/EMT4Geometry-019.png](images/EMT4Geometry-019.png)

\>$computeAngle(A,C,B) // nilai <ACB


$$\arccos \left(\frac{4}{5}\right)$$\>$solve(getLineEquation(angleBisector(A,C,B),x,y),y)[1] // persamaan garis bagi <ACB


$$y=x$$\>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P // titik potong 2 garis bagi sudut


$$\left[ \frac{\sqrt{2}\,\sqrt{5}+2}{6} , \frac{\sqrt{2}\,\sqrt{5}+2  }{6} \right] $$\>P() // hasilnya sama dengan perhitungan sebelumnya


    [0.86038,  0.86038]

## Garis dan Lingkaran yang Berpotongan

Tentu saja, kita juga dapat membuat garis berpotongan dengan
lingkaran, serta lingkaran berpotongan dengan lingkaran lainnya.


\>A &:= [1,0]; c=circleWithCenter(A,4);

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);

\>setPlotRange(5); plotCircle(c); plotLine(l);


Perpotongan antara sebuah garis dan sebuah lingkaran menghasilkan dua
titik serta jumlah titik potong tersebut.


\>{P1,P2,f}=lineCircleIntersections(l,c);

\>P1, P2, f


    [4.64575,  -1.64575]
    [-0.645751,  3.64575]
    2

\>plotPoint(P1); plotPoint(P2):


![images/EMT4Geometry-023.png](images/EMT4Geometry-023.png)

Sama halnya di Maxima.


\>c &= circleWithCenter(A,4) // lingkaran dengan pusat A jari-jari 4


    
                                  [1, 0, 4]
    

\>l &= lineThrough(B,C) // garis l melalui B dan C


    
                                  [1, 1, 3]
    

\>$lineCircleIntersections(l,c) | radcan, // titik potong lingkaran c dan garis l


$$\left[ \left[ \sqrt{7}+2 , 1-\sqrt{7} \right]  , \left[ 2-\sqrt{7}   , \sqrt{7}+1 \right]  \right] $$Akan ditunjukkan bahwa sudut-sudut yang menghadap bsuusr yang sama
adalah sama besar.


\>C=A+normalize([-2,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>C=A+normalize([-4,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>insimg;


![images/EMT4Geometry-025.png](images/EMT4Geometry-025.png)

## Garis Sumbu

Berikut adalah langkah-langkah menggambar garis sumbu ruas garis AB:


1. Gambar lingkaran dengan pusat A melalui B.


2. Gambar lingkaran dengan pusat B melalui A.


3. Tarik garis melallui kedua titik potong kedua lingkaran tersebut.
Garis ini merupakan garis sumbu (melalui titik tengah dan tegak lurus)
AB.


\>A=[2,2]; B=[-1,-2];

\>c1=circleWithCenter(A,distance(A,B));

\>c2=circleWithCenter(B,distance(A,B));

\>{P1,P2,f}=circleCircleIntersections(c1,c2);

\>l=lineThrough(P1,P2);

\>setPlotRange(5); plotCircle(c1); plotCircle(c2);

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):


![images/EMT4Geometry-026.png](images/EMT4Geometry-026.png)

Selanjutnya, kita melakukan hal yang sama di Maxima dengan koordinat
umum.


\>A &= [a1,a2]; B &= [b1,b2];

\>c1 &= circleWithCenter(A,distance(A,B));

\>c2 &= circleWithCenter(B,distance(A,B));

\>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];


Persamaan untuk titik-titik potong tersebut cukup rumit. Namun, kita
bisa menyederhanakannya dengan mencari nilai y.


\>g &= getLineEquation(lineThrough(P1,P2),x,y);

\>$solve(g,y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}  ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}   \right] $$Hal ini memang sama dengan garis tegak lurus tengah, yang dihitung
dengan cara yang sepenuhnya berbeda.


\>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}  ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}   \right] $$\>h &=getLineEquation(lineThrough(A,B),x,y);

\>$solve(h,y)


$$\left[ y=\frac{\left({\it b_2}-{\it a_2}\right)\,x-{\it a_1}\,  {\it b_2}+{\it a_2}\,{\it b_1}}{{\it b_1}-{\it a_1}} \right] $$Perhatikan hasil kali gradien garis g dan h adalah:


$$\frac{-(b_1-a_1)}{(b_2-a_2)}\times \frac{(b_2-a_2)}{(b_1-a_1)} = -1.$$Artinya kedua garis tegak lurus.


# Contoh 3: Rumus Heron

Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi-sisi a,
b dan c adalah:


$$L = \sqrt{s(s-a)(s-b)(s-c)}\quad \text{ dengan } s=(a+b+c)/2,$$atau bisa ditulis dalam bentuk lain:


$$L = \frac{1}{4}\sqrt{(a+b+c)(b+c-a)(a+c-b)(a+b-c)}$$Untuk membuktikan hal ini kita misalkan C(0,0), B(a,0) dan A(x,y),
b=AC, c=AB. Luas segitiga ABC adalah


$$L_{\triangle ABC}=\frac{1}{2}a\times y.$$Nilai y didapat dengan menyelesaikan sistem persamaan:


$$x^2+y^2=b^2, \quad (x-a)^2+y^2=c^2.$$\>setPlotRange(-1,10,-1,8); plotPoint([0,0], "C(0,0)"); plotPoint([5.5,0], "B(a,0)");  ...  
\>    plotPoint([7.5,6], "A(x,y)");

\>plotSegment([0,0],[5.5,0], "a",25); plotSegment([5.5,0],[7.5,6],"c",15);  ...  
\>   plotSegment([0,0],[7.5,6],"b",25); 

\>plotSegment([7.5,6],[7.5,0],"t=y",25):


![images/EMT4Geometry-035.png](images/EMT4Geometry-035.png)

\>&remvalue(a,b,c);

\>&assume(a\>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])


    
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
    

Ekstrak solusi y.


\>ysol &= y with sol[2][2]; $'y=sqrt(factor(ysol^2))


$$y=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a  \right)\,\left(c+b+a\right)}}{2\,a}$$Kita memperoleh rumus Heron.


\>function H(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'H(a,b,c)=H(a,b,c)


$$H\left(a , b , c\right)=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+  a\right)\,\left(c+b-a\right)\,\left(c+b+a\right)}}{4}$$\>$'Luas=H(2,5,6) // luas segitiga dengan panjang sisi-sisi 2, 5, 6


$${\it Luas}=\frac{3\,\sqrt{39}}{4}$$Tentu saja, setiap segitiga siku-siku merupakan kasus yang sudah
dikenal dengan baik.


\>H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5


    6

Dan jelas pula bahwa ini adalah segitiga dengan luas maksimal yang
memiliki dua sisi berukuran 3 dan 4.


\>aspect (1.5); plot2d(&H(3,4,x),1,7): // Kurva luas segitiga sengan panjang sisi 3, 4, x (1<= x <=7)


![images/EMT4Geometry-039.png](images/EMT4Geometry-039.png)

Kasus umum pun bisa.


\>$solve(diff(H(a,b,c)^2,c)=0,c)


$$\left[ c=-\sqrt{b^2+a^2} , c=\sqrt{b^2+a^2} , c=0 \right] $$Sekarang, mari kita tentukan himpunan semua titik yang memenuhi
$b+c=d$ untuk suatu konstanta $d$. Sudah diketahui secara umum bahwa
himpunan ini merupakan sebuah elips.


\>s1 &= subst(d-c,b,sol[2]); $s1


$$\left[ x=\frac{\left(d-c\right)^2-c^2+a^2}{2\,a} , y=\frac{\sqrt{-  \left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,\left(d-c  \right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a} \right] $$Dan jadikan ini sebagai fungsi-fungsi.


\>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); $fy(a,c,d)


$$\frac{\sqrt{-\left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,  \left(d-c\right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a}$$![images/EMT4Geometry-043.png](images/EMT4Geometry-043.png)

Sekarang kita dapat menggambar himpunan tersebut. Sisi b bervariasi
dari 1 hingga 4. Sudah diketahui umum bahwa kita akan memperoleh
sebuah elips.


\>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):


![images/EMT4Geometry-044.png](images/EMT4Geometry-044.png)

Kita dapat meninjau persamaan umum untuk elips ini, yaitu:


$$\frac{(x-x_m)^2}{u^2}+\frac{(y-y_m)^2}{v^2}=1,$$dengan (xm, ym) sebagai pusatnya, serta u dan v sebagai setengah
panjang sumbu-sumbunya.


\>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])


$$1$$Kita melihat bahwa tinggi, dan dengan demikian luas segitiga tersebut,
mencapai nilai maksimum saat x=0. Jadi, luas segitiga dengan a+b+c=d
akan maksimal jika segitiga tersebut merupakan segitiga sama sisi.
Kita akan menurunkan hasil ini secara analitis.


\>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns


$$\left[ \frac{d\,\left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{  \left(-d+2\,b+2\,a\right)\,d\,\left(d-2\,b\right)}{8}=0 , \frac{d\,  \left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{\left(-d+2\,b+2\,  a\right)\,d\,\left(d-2\,a\right)}{8}=0 \right] $$Kita memperoleh beberapa nilai minimum yang berkaitan dengan
segitiga-segitiga dengan salah satu sisinya bernilai 0, serta solusi
a=b=c=d/3.


\>$solve(eqns,[a,b])


$$\left[ \left[ a=\frac{d}{3} , b=\frac{d}{3} \right]  , \left[ a=0   , b=\frac{d}{2} \right]  , \left[ a=\frac{d}{2} , b=0 \right]  ,   \left[ a=\frac{d}{2} , b=\frac{d}{2} \right]  \right] $$Terdapat pula metode Lagrange, yaitu memaksimalkan H(a,b,c)^2 dengan
kendala a+b+d=d.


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
    

Kita bisa membuat gambaran mengenai situasi tersebut.


Pertama, tetapkan titik-titik tersebut di Maxima.


\>A &= at([x,y],sol[2]); $A


$$\left[ \frac{-c^2+b^2+a^2}{2\,a} , \frac{\sqrt{-c^4+2\,b^2\,c^2+2\,  a^2\,c^2-b^4+2\,a^2\,b^2-a^4}}{2\,a} \right] $$\>B &= [0,0]; $B, C &= [a,0]; $C


$$\left[ a , 0 \right] $$![images/EMT4Geometry-051.png](images/EMT4Geometry-051.png)

Kemudian tetapkan rentang plot, lalu plot titik-titiknya.


\>setPlotRange(0,5,-2,3); ...  
\>   a=4; b=3; c=2; ...  
\>   plotPoint(mxmeval("B"),"B"); plotPoint(mxmeval("C"),"C"); ...  
\>   plotPoint(mxmeval("A"),"A"):


![images/EMT4Geometry-052.png](images/EMT4Geometry-052.png)

Gambarkan segmen-segmen tersebut.


\>plotSegment(mxmeval("A"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("A")):


![images/EMT4Geometry-053.png](images/EMT4Geometry-053.png)

Hitung garis tegak lurus tengah di Maxima.


\>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);


Dan pusat keliling tersebut.


\>U &= lineIntersection(h,g);


Kita memperoleh rumus untuk jari-jari lingkaran luar.


\>&assume(a\>0,b\>0,c\>0); $distance(U,B) | radcan


$$\frac{i\,a\,b\,c}{\sqrt{c-b-a}\,\sqrt{c-b+a}\,\sqrt{c+b-a}\,\sqrt{c  +b+a}}$$Mari kita tambahkan ini ke dalam alur cerita.


\>plotPoint(U()); ...  
\>   plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):


![images/EMT4Geometry-055.png](images/EMT4Geometry-055.png)

Dengan menggunakan geometri, kita menurunkan rumus sederhana


$$\frac{a}{\sin(\alpha)}=2r$$untuk jari-jari tersebut. Kita dapat memeriksa apakah rumus ini benar
menggunakan Maxima. Maxima hanya akan melakukan faktorisasi pada
persamaan ini jika kita menguadratkannya.


\>$c^2/sin(computeAngle(A,B,C))^2  | factor


$$-\frac{4\,a^2\,b^2\,c^2}{\left(c-b-a\right)\,\left(c-b+a\right)\,  \left(c+b-a\right)\,\left(c+b+a\right)}$$# Contoh 4: Garis Euler dan Parabola

Garis Euler adalah garis yang ditentukan dari segitiga apa pun yang
bukan segitiga sama sisi. Ini adalah garis pusat segitiga, dan
melewati beberapa titik penting yang ditentukan dari segitiga,
termasuk ortosenter, sirkumsenter, sentroid, titik Exeter, dan pusat
lingkaran sembilan titik segitiga.


Sebagai demonstrasi, kita menghitung dan memplot garis Euler pada
sebuah segitiga.


Pertama, kita mendefinisikan sudut-sudut segitiga dalam garis Euler.
Kita menggunakan definisi, yang terlihat dalam ekspresi simbolik.


\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];


Untuk memplot objek geometris, kita menyiapkan area plot dan
menambahkan titik-titik ke dalamnya. Semua plot objek geometris
ditambahkan ke plot yang sedang aktif.


\>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");


Kita juga bisa menjumlahkan sisi-sisi segitiga tersebut.


\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


![images/EMT4Geometry-058.png](images/EMT4Geometry-058.png)

Berikut adalah luas segitiga tersebut, dengan menggunakan rumus
determinan. Tentu saja, kita harus mengambil nilai mutlak dari hasil
ini.


\>$areaTriangle(A,B,C)


$$-\frac{7}{2}$$Kita dapat menghitung koefisien-koefisien untuk sisi c.


\>c &= lineThrough(A,B)


    
                                [- 1, 3, - 2]
    

Dan dapatkan juga rumus untuk garis ini.


\>$getLineEquation(c,x,y)


$$3\,y-x=-2$$Untuk bentuk Hesse, kita perlu menentukan suatu titik sedemikian rupa
sehingga titik tersebut berada di sisi positif dari bentuk Hesse
tersebut. Substitusi titik ini akan menghasilkan jarak positif ke
garis tersebut.


\>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])


$$\frac{7}{\sqrt{10}}$$![images/EMT4Geometry-062.png](images/EMT4Geometry-062.png)

Sekarang kita menghitung lingkaran luar ABC.


\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)


$$\left(y-\frac{5}{14}\right)^2+\left(x-\frac{3}{14}\right)^2=\frac{  325}{98}$$\>O &= getCircleCenter(LL); $O


$$\left[ \frac{3}{14} , \frac{5}{14} \right] $$Gambarkan lingkaran tersebut beserta titik pusatnya. Cu dan U
merupakan simbol. Kami mengevaluasi ekspresi-ekspresi ini untuk Euler.


\>plotCircle(LL()); plotPoint(O(),"O"):


![images/EMT4Geometry-065.png](images/EMT4Geometry-065.png)

Kita dapat menghitung titik potong garis-garis tinggi dalam ABC
(ortosenter) secara numerik dengan perintah berikut.


\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...  
\>     perpendicular(B,lineThrough(A,C))); $H


$$\left[ \frac{11}{7} , \frac{2}{7} \right] $$Sekarang kita dapat menghitung garis Euler dari segitiga tersebut.


\>el &= lineThrough(H,O); $getLineEquation(el,x,y)


$$-\frac{19\,y}{14}-\frac{x}{14}=-\frac{1}{2}$$Tambahkan itu ke plot.


\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):


![images/EMT4Geometry-068.png](images/EMT4Geometry-068.png)

Pusat gravitasi harus berada pada garis ini.


\>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]


$$-\frac{1}{2}=-\frac{1}{2}$$\>plotPoint(M(),"M"): // titik berat


![images/EMT4Geometry-070.png](images/EMT4Geometry-070.png)

Teori tersebut menyatakan bahwa MH=2*MO. Kita perlu melakukan
penyederhanaan menggunakan `radcan` untuk memperoleh hasil ini.


\>$distance(M,H)/distance(M,O)|radcan


$$2$$Fungsi-fungsi tersebut mencakup fungsi untuk sudut juga.


\>$computeAngle(A,C,B), degprint(%())


$$\arccos \left(\frac{4}{\sqrt{5}\,\sqrt{13}}\right)$$    60°15'18.43''

Persamaan untuk titik pusat lingkaran dalam tidaklah begitu bagus.


\>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q


$$\left[ \frac{\left(2^{\frac{3}{2}}+1\right)\,\sqrt{5}\,\sqrt{13}-15  \,\sqrt{2}+3}{14} , \frac{\left(\sqrt{2}-3\right)\,\sqrt{5}\,\sqrt{  13}+5\,2^{\frac{3}{2}}+5}{14} \right] $$Mari kita hitung pula ekspresi untuk jari-jari lingkaran dalam.


\>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r


$$\frac{\sqrt{\left(-41\,\sqrt{2}-31\right)\,\sqrt{5}\,\sqrt{13}+115  \,\sqrt{2}+614}}{7\,\sqrt{2}}$$\>LD &=  circleWithCenter(Q,r); // Lingkaran dalam


Mari kita tambahkan ini ke dalam plot.


\>color(5); plotCircle(LD()):


![images/EMT4Geometry-075.png](images/EMT4Geometry-075.png)

## Parabola

Selanjutnya akan dicari persamaan tempat kedudukan titik-titik yang
berjarak sama ke titik C dan ke garis AB.


\>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0


$$\frac{3\,y-x+2}{\sqrt{10}}-\sqrt{\left(2-y\right)^2+\left(1-x  \right)^2}=0$$Persamaan tersebut dapat digambar menjadi satu dengan gambar
sebelumnya.


\>plot2d(p,level=0,add=1,contourcolor=6):


![images/EMT4Geometry-077.png](images/EMT4Geometry-077.png)

Ini seharusnya merupakan suatu fungsi, namun pemecah (solver) bawaan
Maxima hanya dapat menemukan solusinya jika kita menguadratkan
persamaan tersebut. Akibatnya, kita memperoleh solusi semu.


\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)


    
            [y = - 3 x - sqrt(70) sqrt(9 - 2 x) + 26, 
                                  y = - 3 x + sqrt(70) sqrt(9 - 2 x) + 26]
    

Solusi pertama adalah


$$y=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$Menambahkan solusi pertama ke dalam plot menunjukkan bahwa kurva
tersebut memang merupakan lintasan yang kita cari. Teori menyatakan
bahwa kurva ini adalah parabola yang dirotasi.


\>plot2d(&rhs(akar[1]),add=1):


![images/EMT4Geometry-079.png](images/EMT4Geometry-079.png)

\>function g(x) &= rhs(akar[1]); $'g(x)= g(x)// fungsi yang mendefinisikan kurva di atas


$$g\left(x\right)=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$\>T &=[-1, g(-1)]; // ambil sebarang titik pada kurva tersebut

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak T ke C


$$2.135605779339061$$![images/EMT4Geometry-082.png](images/EMT4Geometry-082.png)

\>U &= projectToLine(T,lineThrough(A,B)); $U // proyeksi T pada garis AB 


$$\left[ \frac{80-3\,\sqrt{11}\,\sqrt{70}}{10} , \frac{20-\sqrt{11}\,  \sqrt{70}}{10} \right] $$\>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jatak T ke AB


$$2.135605779339061$$![images/EMT4Geometry-085.png](images/EMT4Geometry-085.png)

Ternyata jarak T ke C sama dengan jarak T ke AB. Coba Anda pilih titik
T yang lain dan ulangi perhitungan-perhitungan di atas untuk
menunjukkan bahwa hasilnya juga sama.


# Contoh 5: Trigonometri Rasional

Bagian ini terinspirasi oleh sebuah ceramah dari N.J. Wildberger.
Dalam bukunya yang berjudul "Divine Proportions", Wildberger
mengusulkan untuk mengganti konsep klasik mengenai jarak dan sudut
dengan *quadrance* (kuadrans) dan *spread* (sebaran). Dengan
menggunakan konsep-konsep ini, kita dapat menghindari fungsi-fungsi
trigonometri dalam banyak contoh dan tetap berada dalam ranah
"rasional".


Berikut ini, saya akan memperkenalkan konsep-konsep tersebut dan
menyelesaikan beberapa persoalan. Di sini saya menggunakan perangkat
lunak komputasi simbolik Maxima, padahal keunggulan utama trigonometri
rasional justru terletak pada kemampuannya untuk melakukan perhitungan
hanya dengan menggunakan kertas dan pensil. Anda dipersilakan untuk
memeriksa hasil-hasil tersebut tanpa bantuan komputer.


Intinya, perhitungan rasional simbolik sering kali menghasilkan
jawaban yang sederhana. Sebaliknya, trigonometri klasik cenderung
menghasilkan bentuk-bentuk trigonometri yang rumit, yang pada akhirnya
hanya memberikan nilai pendekatan numerik.


\>load geometry;


Sebagai pengenalan awal, kita menggunakan segitiga siku-siku dengan
proporsi Mesir yang terkenal, yaitu 3, 4, dan 5. Perintah-perintah
berikut merupakan perintah Euler untuk menggambar geometri bidang yang
terdapat dalam berkas Euler bernama "geometry.e".


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg(30);


![images/EMT4Geometry-086.png](images/EMT4Geometry-086.png)

Tentu saja,


$$\sin(w_a)=\frac{a}{c},$$dengan $w_a$ adalah sudut di titik A. Cara yang lazim untuk menghitung
sudut ini adalah dengan menggunakan invers dari fungsi sinus. Hasilnya
berupa nilai sudut yang sulit dinyatakan secara eksak, sehingga hanya
dapat ditampilkan sebagai nilai pendekatan.


\>wa := arcsin(3/5); degprint(wa)


    36°52'11.63''

Trigonometri rasional berupaya menghindari hal ini.


Konsep pertama dalam trigonometri rasional adalah *quadrance*, yang
menggantikan konsep jarak. Sebenarnya, ini hanyalah kuadrat dari jarak
tersebut. Selanjutnya, a, b, dan c digunakan untuk menyatakan
*quadrance* dari sisi-sisi yang ada.


Dengan demikian, teorema Pythagoras menjadi sekadar a + b = c.


\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c


    
                                   25 = 25
    

Konsep kedua dalam trigonometri rasional adalah *spread* (sebaran).
*Spread* mengukur bukaan di antara garis-garis. Nilainya adalah 0 jika
garis-garis tersebut sejajar, dan 1 jika garis-garis tersebut saling
tegak lurus. *Spread* merupakan kuadrat dari sinus sudut di antara
kedua garis tersebut.


*Spread* dari garis AB dan AC pada gambar di atas didefinisikan
sebagai


$$s_a = \sin(\alpha)^2 = \frac{a}{c},$$dengan *a* dan *c* masing-masing merupakan *quadrance* (kuadrat jarak)
dari segitiga siku-siku yang salah satu sudutnya berada di titik A.


\>sa &= a/c; $sa


$$\frac{9}{25}$$Tentu saja, nilai ini lebih mudah dihitung daripada sudutnya. Namun,
Anda kehilangan sifat di mana sudut-sudut dapat dijumlahkan dengan
mudah.


Tentu saja, kita dapat mengonversi nilai perkiraan sudut $w_a$ menjadi
*sprad*, lalu menampilkannya dalam bentuk pecahan.


\>fracprint(sin(wa)^2)


    9/25

Hukum kosinus dalam trigonometri klasik dapat diterjemahkan menjadi
"hukum silang" (*cross law*) berikut:


$$(c+b-a)^2 = 4 b c \, (1-s_a)$$Di sini, a, b, dan c adalah kuadrans dari sisi-sisi suatu segitiga,
sedangkan s_a adalah *spread* (ukuran sudut) di titik sudut A. Sisi a,
sebagaimana lazimnya, terletak di hadapan titik sudut A.


Hukum-hukum ini diimplementasikan dalam berkas geometry.e yang telah
kita muat ke dalam Euler.


\>$crosslaw(aa,bb,cc,saa)


$$\left[ \left({\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left(  {\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left({\it bb}-{\it aa}+  \frac{5}{3\,\sqrt{2}}\right)^2 \right] =\left[ \frac{14\,{\it bb}\,  \left(1-{\it saa}\right)}{3} , \frac{14\,{\it bb}\,\left(1-{\it saa}  \right)}{3} , \frac{5\,2^{\frac{3}{2}}\,{\it bb}\,\left(1-{\it saa}  \right)}{3} \right] $$Dalam kasus kami, kita memperoleh


\>$crosslaw(a,b,c,sa)


$$1024=1024$$Mari kita gunakan hukum silang (*crosslaw*) ini untuk menentukan
*spread* di titik A. Untuk melakukannya, kita susun hukum silang bagi
*quadrance* a, b, dan c, lalu menyelesaikannya untuk mencari *spread*
sa yang belum diketahui.


Anda dapat melakukannya secara manual dengan mudah, namun saya
menggunakan Maxima. Tentu saja, kita memperoleh hasil yang sama dengan
yang telah kita dapatkan sebelumnya.


\>$crosslaw(a,b,c,x), $solve(%,x)


$$\left[ x=\frac{9}{25} \right] $$![images/EMT4Geometry-094.png](images/EMT4Geometry-094.png)

Kita sudah mengetahui hal ini. Definisi *spread* merupakan kasus
khusus dari *crosslaw*.


Kita juga dapat menyelesaikannya untuk nilai $a, b, c$ secara umum.
Hasilnya adalah sebuah rumus yang menghitung *spread* dari suatu sudut
dalam segitiga, berdasarkan *quadrance* dari ketiga sisinya.


\>$solve(crosslaw(aa,bb,cc,x),x)


$$\left[ \left[ \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,  {\it aa}-84\right)\,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} ,   \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,{\it aa}-84\right)  \,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} , \frac{15\,2^{\frac{  5}{2}}\,{\it bb}\,x+18\,{\it bb}^2+\left(-36\,{\it aa}-15\,2^{\frac{  3}{2}}\right)\,{\it bb}+18\,{\it aa}^2-15\,2^{\frac{3}{2}}\,{\it aa}  +25}{18} \right] =0 \right] $$Kita bisa membuat fungsi dari hasil tersebut. Fungsi semacam itu sudah
didefinisikan di dalam berkas geometry.e milik Euler.


\>$spread(a,b,c)


$$\frac{9}{25}$$Sebagai contoh, kita dapat menggunakannya untuk menghitung sudut suatu
segitiga dengan sisi-sisi


$$a, \quad a, \quad \frac{4a}{7}$$Hasilnya berupa bilangan rasional, sesuatu yang tidak mudah diperoleh
jika kita menggunakan trigonometri klasik.


\>$spread(a,a,4\*a/7)


$$\frac{6}{7}$$Ini adalah sudut dalam derajat.


\>degprint(arcsin(sqrt(6/7)))


    67°47'32.44''

## Contoh Lainnya

Sekarang, mari kita coba contoh yang lebih lanjut.


Kita tentukan tiga sudut segitiga sebagai berikut.


\>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...  
\>   setPlotRange(-1,5,1,7); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/EMT4Geometry-099.png](images/EMT4Geometry-099.png)

Dengan menggunakan teorema Pythagoras, jarak antara dua titik dapat
dihitung dengan mudah. ??Saya menggunakan fungsi `distance` dari
berkas `Euler` yang ditujukan untuk geometri. Fungsi `distance`
tersebut menerapkan prinsip geometri klasik.


\>$distance(A,B)


$$\sqrt{10}$$Euler juga memuat fungsi-fungsi untuk menghitung *quadrance* (kuadrat
jarak) antara dua titik.


Pada contoh berikut, karena c+b tidak sama dengan a, maka segitiga
tersebut bukan segitiga siku-siku.


\>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,


$$17$$![images/EMT4Geometry-102.png](images/EMT4Geometry-102.png)

![images/EMT4Geometry-103.png](images/EMT4Geometry-103.png)

Pertama, mari kita hitung sudut secara konvensional. Fungsi
`computeAngle` menggunakan metode umum yang didasarkan pada perkalian
titik (dot product) dari dua vektor. Hasilnya berupa nilai hampiran
dalam bentuk bilangan titik mengambang (floating point).


$$A=<1,2>\quad B=<4,3>,\quad C=<0,4>$$$$\mathbf{a}=C-B=<-4,1>,\quad \mathbf{c}=A-B=<-3,-1>,\quad \beta=\angle ABC$$$$\mathbf{a}.\mathbf{c}=|\mathbf{a}|.|\mathbf{c}|\cos \beta$$$$\cos \angle ABC =\cos\beta=\frac{\mathbf{a}.\mathbf{c}}{|\mathbf{a}|.|\mathbf{c}|}=\frac{12-1}{\sqrt{17}\sqrt{10}}=\frac{11}{\sqrt{17}\sqrt{10}}$$\>wb &= computeAngle(A,B,C); $wb, $(wb/pi\*180)()


$$\arccos \left(\frac{11}{\sqrt{10}\,\sqrt{17}}\right)$$    32.4711922908

Dengan menggunakan pensil dan kertas, kita dapat melakukan hal yang
sama menggunakan hukum silang (cross law). Kita masukkan nilai
kuadrans a, b, dan c ke dalam hukum silang tersebut, lalu mencari
nilai x.


\>$crosslaw(a,b,c,x), $solve(%,x), //(b+c-a)^=4b.c(1-x)


$$\left[ x=\frac{49}{50} \right] $$![images/EMT4Geometry-110.png](images/EMT4Geometry-110.png)

Itulah yang dilakukan oleh fungsi `spread` yang didefinisikan dalam
"geometry.e".


\>sb &= spread(b,a,c); $sb


$$\frac{49}{170}$$Maxima menghasilkan jawaban yang sama menggunakan trigonometri biasa,
jika kita memaksanya. Perangkat lunak ini mampu menguraikan suku
sin(arccos(...)) menjadi hasil berupa pecahan. Kebanyakan siswa tidak
akan mampu melakukan hal ini.


\>$sin(computeAngle(A,B,C))^2


$$\frac{49}{170}$$Setelah kita memperoleh nilai *spread* di titik B, kita dapat
menghitung tinggi $h_a$ pada sisi $a$. Ingatlah bahwa


$$s_b=\frac{h_a}{c}$$berdasarkan definisinya.


\>ha &= c\*sb; $ha


$$\frac{49}{17}$$Gambar berikut dibuat menggunakan program geometri C.a.R., yang mampu
melukis *quadrance* dan *spread*.


gambar: (20) Rational_Geometry_CaR.png


Berdasarkan definisinya, panjang $h_a$ adalah akar kuadrat dari
*quadrance*-nya.


\>$sqrt(ha)


$$\frac{7}{\sqrt{17}}$$Sekarang kita dapat menghitung luas segitiga tersebut. Jangan lupa
bahwa kita sedang berurusan dengan kuadrans!


\>$sqrt(ha)\*sqrt(a)/2


$$\frac{7}{2}$$Rumus determinan yang lazim digunakan menghasilkan hasil yang sama.


\>$areaTriangle(B,A,C)


$$\frac{7}{2}$$## Rumus Heron

Sekarang, mari kita selesaikan masalah ini secara umum!


\>&remvalue(a,b,c,sb,ha);


Pertama, kita hitung *spread* di titik B untuk sebuah segitiga dengan
sisi-sisi a, b, dan c. Kemudian, kita hitung kuadrat luasnya (mungkin
bisa disebut "kuadrea"?), memfaktorkannya menggunakan Maxima, dan kita
pun memperoleh rumus Heron yang terkenal itu.


Harus diakui, hal ini cukup sulit dilakukan hanya dengan pensil dan
kertas.


\>$spread(b^2,c^2,a^2), $factor(%\*c^2\*a^2/4)


$$\frac{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a\right)\,  \left(c+b+a\right)}{16}$$![images/EMT4Geometry-119.png](images/EMT4Geometry-119.png)

## Aturan *Triple Spread*

Kekurangan dari *spread* (ukuran sudut dalam trigonometri rasional)
adalah nilai-nilainya tidak sekadar dijumlahkan seperti halnya sudut
biasa.


Akan tetapi, ketiga *spread* pada sebuah segitiga memenuhi aturan
"*triple spread*" berikut ini.


\>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)


$$\left({\it sc}+{\it sb}+{\it sa}\right)^2=2\,\left({\it sc}^2+  {\it sb}^2+{\it sa}^2\right)+4\,{\it sa}\,{\it sb}\,{\it sc}$$Aturan ini berlaku untuk setiap tiga sudut yang jumlahnya 180°.


$$\alpha+\beta+\gamma=\pi$$Karena nilai *spread* dari


$$\alpha, \pi-\alpha$$adalah sama, maka aturan *triple spread* juga berlaku jika


$$\alpha+\beta=\gamma$$Karena *spread* dari sudut negatif adalah sama, aturan *triple spread*
pun tetap berlaku jika


$$\alpha+\beta+\gamma=0$$Sebagai contoh, kita dapat menghitung *spread* dari sudut 60°.
Nilainya adalah 3/4. Akan tetapi, persamaan-persamaan tersebut
memiliki solusi kedua, di mana semua *spread* bernilai 0.


\>$solve(triplespread(x,x,x),x)


$$\left[ x=\frac{3}{4} , x=0 \right] $$Spread untuk 90° jelas bernilai 1. Jika dua sudut berjumlah 90°, maka
spread keduanya memenuhi persamaan spread rangkap tiga dengan nilai a,
b, dan 1. Melalui perhitungan berikut, kita memperoleh a+b=1.


\>$triplespread(x,y,1), $solve(%,x)


$$\left[ x=1-y \right] $$![images/EMT4Geometry-127.png](images/EMT4Geometry-127.png)

Karena sebaran (spread) dari 180°-t sama dengan sebaran dari t, maka
rumus sebaran rangkap tiga (triple spread formula) juga berlaku jika
salah satu sudut merupakan jumlah atau selisih dari dua sudut lainnya.


Dengan demikian, kita dapat menentukan sebaran dari sudut ganda. Perlu
dicatat bahwa sekali lagi terdapat dua solusi. Kita jadikan ini
sebagai sebuah fungsi.


\>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))


$$\left[ x=4\,a-4\,a^2 , x=0 \right] $$    
                                - 4 (a - 1) a
    

## Garis Bagi Sudut

Beginilah situasinya, seperti yang sudah kita ketahui.


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/EMT4Geometry-129.png](images/EMT4Geometry-129.png)

Mari kita hitung panjang garis bagi sudut di titik A. Namun, kita
ingin menyelesaikannya untuk nilai a, b, dan c secara umum.


\>&remvalue(a,b,c);


Jadi, pertama-tama kita menghitung *spread* dari sudut yang dibelah
dua di titik A, dengan menggunakan rumus *triple spread*.


Masalah yang berkaitan dengan rumus ini muncul kembali. Rumus tersebut
menghasilkan dua solusi. Kita harus memilih solusi yang tepat. Solusi
lainnya merujuk pada sudut yang dibelah dua sebesar 180° - wa.


\>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2


$$\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a}$$![images/EMT4Geometry-131.png](images/EMT4Geometry-131.png)

![images/EMT4Geometry-132.png](images/EMT4Geometry-132.png)

Mari kita periksa persegi panjang Mesir tersebut.


\>$sa2 with [a=3^2,b=4^2]


$$\frac{1}{10}$$Kita dapat mencetak sudut tersebut dalam format Euler, setelah
mengonversi sebaran (spread) ke dalam satuan radian.


\>wa2 := arcsin(sqrt(1/10)); degprint(wa2)


    18°26'5.82''

Titik P merupakan perpotongan antara garis bagi sudut dengan sumbu y.


\>P := [0,tan(wa2)\*4]


    [0,  1.33333]

\>plotPoint(P,"P"); plotSegment(A,P):


![images/EMT4Geometry-134.png](images/EMT4Geometry-134.png)

Mari kita periksa sudut-sudut dalam contoh khusus kita.


\>computeAngle(C,A,P), computeAngle(P,A,B)


    0.321750554397
    0.321750554397

Sekarang kita menghitung panjang garis bagi AP.


Kita menggunakan aturan sinus pada segitiga APC. Aturan ini menyatakan
bahwa


$$\frac{BC}{\sin(w_a)} = \frac{AC}{\sin(w_b)} = \frac{AB}{\sin(w_c)}$$berlaku untuk setiap segitiga. Jika dikuadratkan, persamaan ini
berubah menjadi apa yang disebut sebagai "hukum sebaran" (spread law)


$$\frac{a}{s_a} = \frac{b}{s_b} = \frac{c}{s_b}$$dengan a, b, dan c melambangkan kuadrans (quadrance).


Karena sebaran (spread) dari sudut CPA adalah 1-s_a^2, maka kita
memperoleh hubungan s_a/1 = b/(1-s_a^2), yang memungkinkan kita untuk
menghitung s_a (kuadrans dari garis bagi sudut tersebut).


\>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa


$$\frac{2\,b\,\left(b+a\right)}{\sqrt{b}\,\sqrt{b+a}+b+a}$$Mari kita periksa rumus ini untuk nilai-nilai Mesir kita.


\>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)


    4.21637021356
    4.21637021356

Kita juga dapat menghitung P menggunakan rumus selisih (spread).


\>py&=factor(ratsimp(sa2\*bisa)); $py


$$-\frac{b\,\left(\sqrt{b}\,\sqrt{b+a}-b-a\right)}{\sqrt{b}\,\sqrt{b+  a}+b+a}$$Nilainya sama dengan yang kita peroleh menggunakan rumus-rumus
trigonometri.


\>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))


    1.33333333333

## Sudut Tali Busur

Perhatikan situasi berikut ini.


\>setPlotRange(1.2); ...  
\>   color(1); plotCircle(circleWithCenter([0,0],1)); ...  
\>   A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   color(1); O:=[0,0];  plotPoint(O,"0"); ...  
\>   plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...  
\>   insimg;


![images/EMT4Geometry-139.png](images/EMT4Geometry-139.png)

Kita dapat menggunakan Maxima untuk menyelesaikan rumus *triple
spread* guna mencari nilai $r$ yang berkaitan dengan sudut-sudut di
pusat $O$. Dengan demikian, kita memperoleh rumus untuk kuadrat
jari-jari lingkaran luar (*pericircle*) yang dinyatakan dalam kuadrans
sisi-sisinya.


Kali ini, Maxima menghasilkan beberapa akar kompleks, yang kemudian
kita abaikan.


\>&remvalue(a,b,c,r); // hapus nilai-nilai sebelumnya untuk perhitungan baru

\>rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc


$$-\frac{a\,b\,c}{c^2-2\,b\,c+a\,\left(-2\,c-2\,b\right)+b^2+a^2}$$Kita bisa menjadikannya fungsi Euler.


\>function periradius(a,b,c) &= rabc;


Mari kita periksa hasil untuk titik-titik A, B, dan C kita.


\>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);


Jari-jarinya memang 1.


\>periradius(a,b,c)


    1

Faktanya, besar sudut CBA hanya bergantung pada b dan c. Inilah yang
disebut sebagai teorema sudut tali busur.


\>$spread(b,a,c)\*rabc | ratsimp


$$\frac{b}{4}$$Faktanya, rentang tersebut adalah b/(4r), dan kita dapat melihat bahwa
sudut tali busur untuk tali busur b adalah setengah dari sudut
pusatnya.


\>$doublespread(b/(4\*r))-spread(b,r,r) | ratsimp


$$0$$# Contoh 6: Jarak Minimal pada Bidang

## Catatan Pendahuluan

Fungsi yang, pada suatu titik M di bidang, menetapkan jarak AM antara
titik tetap A dan M, memiliki garis level yang cukup sederhana:
lingkaran yang berpusat di A.


\>&remvalue();

\>A=[-1,-1];

\>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)

\>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1, ...  
\>   title="If you see ellipses, please set your window square"):


![images/EMT4Geometry-143.png](images/EMT4Geometry-143.png)

dan grafiknya pun cukup sederhana: bagian atas dari sebuah kerucut:


\>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):


![images/EMT4Geometry-144.png](images/EMT4Geometry-144.png)

Tentu saja, nilai minimum 0 tercapai di titik A.


## Dua titik

Sekarang kita perhatikan fungsi MA+MB, dengan A dan B sebagai dua
titik (yang tetap). Merupakan "fakta yang sudah umum diketahui" bahwa
kurva ketinggiannya (level curves) berbentuk elips, dengan A dan B
sebagai titik-titik fokusnya; kecuali untuk nilai minimum AB, yang
bernilai konstan di sepanjang segmen [AB]:


\>B=[1,-1];

\>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)

\>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):


![images/EMT4Geometry-145.png](images/EMT4Geometry-145.png)

Grafik tersebut lebih menarik:


\>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):


![images/EMT4Geometry-146.png](images/EMT4Geometry-146.png)

The restriction to line (AB) is more famous:


\>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):


![images/EMT4Geometry-147.png](images/EMT4Geometry-147.png)

## Tiga poin

Kini situasinya menjadi sedikit lebih rumit: Tidak banyak yang
mengetahui bahwa nilai MA+MB+MC mencapai titik minimumnya di suatu
titik pada bidang tersebut, namun menentukan titik ini tidaklah
sederhana:


1) Jika salah satu sudut segitiga ABC lebih besar dari 120° (misalnya
sudut A), maka nilai minimum tersebut tercapai tepat di titik sudut
itu (dalam hal ini, nilai minimumnya adalah AB+AC).


Contoh:


\>C=[-4,1];

\>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)

\>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);

\>insimg;


![images/EMT4Geometry-148.png](images/EMT4Geometry-148.png)

\>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="The minimum is on A");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/EMT4Geometry-149.png](images/EMT4Geometry-149.png)

2) Namun, jika semua sudut segitiga ABC kurang dari 120°, nilai
minimumnya terletak pada titik F di bagian dalam segitiga tersebut;
titik ini merupakan satu-satunya titik yang melihat sisi-sisi segitiga
ABC dengan sudut yang sama besar (yaitu masing-masing 120°):


\>C=[-0.5,1];

\>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):


![images/EMT4Geometry-150.png](images/EMT4Geometry-150.png)

\>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="The Fermat point");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/EMT4Geometry-151.png](images/EMT4Geometry-151.png)

Merupakan kegiatan yang menarik untuk merepresentasikan gambar di atas
menggunakan perangkat lunak geometri; sebagai contoh, saya mengetahui
sebuah perangkat lunak yang ditulis dalam bahasa Java yang memiliki
fitur "garis kontur"...


Semua hal di atas ditemukan oleh seorang hakim asal Prancis bernama
Pierre de Fermat; ia sering berkirim surat dengan rekan-rekan peminat
ilmu pengetahuan lainnya, seperti seorang imam bernama Marin Mersenne
dan Blaise Pascal, yang kala itu bekerja di bidang perpajakan. Titik
unik F yang membuat jumlah jarak FA+FB+FC mencapai nilai minimum
disebut sebagai titik Fermat dari segitiga tersebut. Namun, tampaknya
beberapa tahun sebelumnya, seorang ilmuwan Italia bernama Torricelli
telah menemukan titik ini lebih dulu daripada Fermat! Bagaimanapun,
dalam tradisi matematika, titik ini lazim dilambangkan dengan huruf
F...


## Empat titik

Langkah selanjutnya adalah menambahkan titik keempat, D, dan mencoba
meminimalkan jumlah jarak MA+MB+MC+MD. Bayangkan Anda adalah seorang
operator TV kabel yang perlu menentukan lokasi pemasangan antena untuk
melayani empat desa, dengan tujuan agar panjang kabel yang digunakan
seminimal mungkin!


\>D=[1,1];

\>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)

\>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):


![images/EMT4Geometry-152.png](images/EMT4Geometry-152.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],points=1,add=1,color=12);

\>insimg;


![images/EMT4Geometry-153.png](images/EMT4Geometry-153.png)

Masih terdapat nilai minimum, dan nilai tersebut tidak dicapai pada
titik sudut A, B, C, maupun D:


\>function f(x):=d4(x[1],x[2])

\>neldermin("f",[0.2,0.2])


    [0.142858,  0.142857]

Tampaknya dalam kasus ini, koordinat titik optimal tersebut bersifat
rasional atau mendekati rasional...


Karena ABCD merupakan sebuah persegi, kita dapat memperkirakan bahwa
titik optimalnya adalah pusat dari ABCD:


\>C=[-1,1];

\>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):


![images/EMT4Geometry-154.png](images/EMT4Geometry-154.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],add=1,color=12,points=1);

\>insimg;


![images/EMT4Geometry-155.png](images/EMT4Geometry-155.png)

# Contoh 7: Bola Dandelin dengan Povray

Anda dapat menjalankan demonstrasi ini jika telah menginstal Povray
dan file pvengine.exe tersedia di dalam jalur program (program path)
Anda.


Pertama, kita hitung jari-jari bola-bola tersebut.


Jika Anda memperhatikan gambar di bawah, Anda akan melihat bahwa kita
memerlukan dua lingkaran yang bersinggungan dengan dua garis pembentuk
kerucut, serta satu garis yang membentuk bidang pemotong kerucut
tersebut.


Untuk keperluan ini, kita menggunakan file geometry.e dari Euler.


\>load geometry;


Pertama, dua garis yang membentuk kerucut tersebut.


\>g1 &= lineThrough([0,0],[1,a])


    
                                 [- a, 1, 0]
    

\>g2 &= lineThrough([0,0],[-1,a])


    
                                [- a, - 1, 0]
    

Lalu baris ketiga.


\>g &= lineThrough([-1,0],[1,1])


    
                                 [- 1, 2, 1]
    

Kita memetakan semuanya sejauh ini.


\>setPlotRange(-1,1,0,2);

\>color(black); plotLine(g(),"")

\>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):


![images/EMT4Geometry-156.png](images/EMT4Geometry-156.png)

Sekarang kita ambil suatu titik sembarang pada sumbu y.


\>P &= [0,u]


    
                                    [0, u]
    

Hitung jarak ke g1.


\>d1 &= distance(P,projectToLine(P,g1)); $d1


$$\sqrt{\left(\frac{a^2\,u}{a^2+1}-u\right)^2+\frac{a^2\,u^2}{\left(a  ^2+1\right)^2}}$$Hitung jarak ke g.


\>d &= distance(P,projectToLine(P,g)); $d


$$\sqrt{\left(\frac{u+2}{5}-u\right)^2+\frac{\left(2\,u-1\right)^2}{  25}}$$Dan temukan titik-titik pusat dari kedua lingkaran tersebut, di mana
jarak-jaraknya sama.


\>sol &= solve(d1^2=d^2,u); $sol


$$\left[ u=\frac{-\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} , u=  \frac{\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} \right] $$Terdapat dua solusi.


Kami mengevaluasi solusi-solusi simbolis tersebut, lalu menemukan
kedua titik pusat serta kedua jaraknya.


\>u := sol()


    [0.333333,  1]

\>dd := d()


    [0.149071,  0.447214]

Gambarkan lingkaran-lingkaran tersebut ke dalam gambar.


\>color(red);

\>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");

\>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");

\>insimg;


![images/EMT4Geometry-160.png](images/EMT4Geometry-160.png)

## Membuat Plot dengan Povray

Selanjutnya, kita membuat plot untuk semuanya menggunakan Povray.
Perlu dicatat bahwa Anda dapat mengubah perintah apa pun dalam
rangkaian perintah Povray berikut, lalu menjalankan ulang seluruh
perintah tersebut dengan menekan Shift-Return.


Pertama, kita memuat fungsi-fungsi Povray.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine64.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine64.exe

Kami menyiapkan latar tersebut dengan tepat.


\>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);


Selanjutnya, kita menuliskan kedua bola tersebut ke dalam berkas
Povray.


\>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));

\>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));


Dan kerucut itu, transparan.


\>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));


Kami membuat bidang yang dibatasi pada kerucut tersebut.


\>gp=g();

\>pc=povcone([0,0,0],0,[0,0,a],1,"");

\>vp=[gp[1],0,gp[2]]; dp=gp[3];

\>writeln(povplane(vp,dp,povlook(blue,0.5),pc));


Sekarang kita menentukan dua titik pada lingkaran-lingkaran tersebut,
yakni tempat bola-bola bersinggungan dengan kerucut.


\>function turnz(v) := return [-v[2],v[1],v[3]]

\>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);

\>writeln(povpoint(P1,povlook(yellow)));

\>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);

\>writeln(povpoint(P2,povlook(yellow)));


Kemudian, kita tentukan dua titik tempat bola-bola tersebut
bersentuhan dengan bidang. Titik-titik ini merupakan fokus dari elips
tersebut.


\>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];

\>writeln(povpoint(P3,povlook(yellow)));

\>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];

\>writeln(povpoint(P4,povlook(yellow)));


Selanjutnya, kita hitung perpotongan antara P1P2 dengan bidang
tersebut.


\>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)\*(P2-P1);

\>writeln(povpoint(P5,povlook(yellow)));


Kita menghubungkan titik-titik tersebut dengan segmen garis.


\>writeln(povsegment(P1,P2,povlook(yellow)));

\>writeln(povsegment(P5,P3,povlook(yellow)));

\>writeln(povsegment(P5,P4,povlook(yellow)));


Kini kita membuat pita berwarna abu-abu, di bagian tempat bola-bola
tersebut bersentuhan dengan kerucut.


\>pcw=povcone([0,0,0],0,[0,0,a],1.01);

\>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc1],povlook(gray)));

\>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc2],povlook(gray)));


Jalankan program Povray.


\>povend();


![images/EMT4Geometry-161.png](images/EMT4Geometry-161.png)

To get an Anaglyph of this we need to put everything into a scene
function. This function will be used twice later.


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


![images/EMT4Geometry-162.png](images/EMT4Geometry-162.png)

# Contoh 8: Geometri Bumi

Dalam buku catatan (notebook) ini, kita akan melakukan beberapa
perhitungan bola (sferis). Fungsi-fungsi yang diperlukan terdapat
dalam berkas "spherical.e" di dalam folder contoh. Kita perlu memuat
berkas tersebut terlebih dahulu.


\>load "spherical.e";


Untuk memasukkan posisi geografis, kita menggunakan vektor dengan dua
koordinat dalam satuan radian (utara dan timur; nilai negatif
digunakan untuk selatan dan barat). Berikut adalah koordinat untuk
Kampus FMIPA UNY.


\>FMIPA=[rad(-7,-46.467),rad(110,23.05)]


    [-0.13569,  1.92657]

Anda dapat mencetak posisi ini dengan sposprint (pencetakan posisi
bola).


\>sposprint(FMIPA) // posisi garis lintang dan garis bujur FMIPA UNY


    S 7°46.467' E 110°23.050'

Mari kita tambahkan dua kota lagi, Solo dan Semarang.


\>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];

\>sposprint(Solo), sposprint(Semarang),


    S 7°34.333' E 110°49.683'
    S 6°59.050' E 110°24.533'

Pertama, kita menghitung vektor dari satu titik ke titik lainnya pada
bola ideal. Vektor ini dinyatakan sebagai [arah, jarak] dalam satuan
radian. Untuk menghitung jarak di permukaan bumi, kita mengalikannya
dengan jari-jari bumi pada garis lintang 7°.


\>br=svector(FMIPA,Solo); degprint(br[1]), br[2]\*rearth(7°)-\>km // perkiraan jarak FMIPA-Solo


    65°20'26.60''
    53.8945384608

Ini adalah pendekatan yang cukup baik. Rutinitas-rutinitas berikut
menggunakan pendekatan yang bahkan lebih baik. Untuk jarak sedekat
itu, hasilnya hampir sama.


\>esdist(FMIPA,Semarang)-\>" km" // perkiraan jarak FMIPA-Semarang


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan jarak FMIPA-Semarang (character 32)
    You can disable this in the Options menu.
    Error in:
    esdist(FMIPA,Semarang)-&gt;" km" // perkiraan jarak FMIPA-Semaran ...
                                 ^

Terdapat fungsi untuk penentuan arah (heading) yang memperhitungkan
bentuk elips bumi. Sekali lagi, kami melakukan pencetakan dengan
metode yang canggih.


\>sdegprint(esdir(FMIPA,Solo))


         65.34°

Sudut suatu segitiga pada bola melebihi 180°.


\>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)


    180°0'10.77''

Ini dapat digunakan untuk menghitung luas segitiga. Catatan: Untuk
segitiga berukuran kecil, metode ini tidak akurat karena adanya galat
pengurangan dalam `asum-pi`.


\>(asum-pi)\*rearth(48°)^2-\>" km^2" // perkiraan luas segitiga FMIPA-Solo-Semarang


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan luas segitiga FMIPA-Solo-Semarang (character 32)
    You can disable this in the Options menu.
    Error in:
    (asum-pi)*rearth(48°)^2-&gt;" km^2" // perkiraan luas segitiga FM ...
                                    ^

Terdapat fungsi untuk keperluan ini, yang menggunakan garis lintang
rata-rata dari segitiga tersebut untuk menghitung jari-jari bumi,
serta menangani galat pembulatan untuk segitiga yang berukuran sangat
kecil.


\>esarea(Solo,FMIPA,Semarang)-\>" km^2", //perkiraan yang sama dengan fungsi esarea()


    2123.64310526 km^2

Kita juga dapat menambahkan vektor ke posisi. Sebuah vektor memuat
arah dan jarak, keduanya dalam satuan radian. Untuk mendapatkan
vektor, kita menggunakan `svector`. Untuk menambahkan vektor ke suatu
posisi, kita menggunakan `saddvector`.


\>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Fungsi-fungsi ini mengasumsikan bola yang ideal. Begitu pula di Bumi.


\>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Mari kita lihat contoh yang lebih besar, Tugu Jogja dan Monas Jakarta
(menggunakan Google Earth untuk mencari koordinatnya).


\>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];

\>sposprint(Tugu), sposprint(Monas)


    S 7°46.998' E 110°21.966'
    S 6°10.500' E 106°48.717'

Menurut Google Earth, jaraknya adalah 429,66 km. Kita mendapatkan
perkiraan yang cukup akurat.


\>esdist(Tugu,Monas)-\>" km" // perkiraan jarak Tugu Jogja - Monas Jakarta


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan jarak Tugu Jogja - Monas Jakarta (character 32)
    You can disable this in the Options menu.
    Error in:
    esdist(Tugu,Monas)-&gt;" km" // perkiraan jarak Tugu Jogja - Mona ...
                             ^

Arah (heading) tersebut sama dengan yang dihitung di Google Earth.


\>degprint(esdir(Tugu,Monas))


    294°17'2.85''

Akan tetapi, kita tidak lagi memperoleh posisi target yang tepat jika
kita menambahkan arah (heading) dan jarak ke posisi awal. Hal ini
dikarenakan kita tidak menghitung fungsi kebalikannya secara eksak,
melainkan menggunakan pendekatan untuk jari-jari bumi di sepanjang
lintasan tersebut.


\>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))


    S 6°10.500' E 106°48.717'

Namun, kesalahannya tidak besar.


\>sposprint(Monas),


    S 6°10.500' E 106°48.717'

Tentu saja, kita tidak bisa berlayar dengan arah yang sama dari satu
tujuan ke tujuan lain jika kita ingin menempuh jalur terpendek.
Bayangkan Anda terbang ke arah timur laut (NE) dari titik mana pun di
bumi; Anda justru akan bergerak melingkar menuju kutub utara. Jalur
lingkaran besar (great circle) tidak mengikuti arah yang konstan!


Perhitungan berikut menunjukkan bahwa kita akan melenceng jauh dari
tujuan yang seharusnya jika kita mempertahankan arah yang sama selama
perjalanan.


\>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);


Sekarang kita tambahkan 10 kali sepersepuluh dari jarak tersebut,
dengan menggunakan arah menuju Monas yang kita peroleh di Tugu.


\>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;


Hasilnya masih jauh.


\>sposprint(p), skmprint(esdist(p,Monas))


    S 6°11.250' E 106°48.372'
         1.529km

Sebagai contoh lain, mari kita ambil dua titik di bumi yang berada
pada garis lintang yang sama.


\>P1=[30°,10°]; P2=[30°,50°];


Jalur terpendek dari P1 ke P2 bukanlah lingkaran garis lintang 30°,
melainkan jalur yang lebih pendek yang dimulai 10° lebih jauh ke utara
di titik P1.


\>sdegprint(esdir(P1,P2))


         79.69°

Namun, jika kita mengikuti pembacaan kompas ini, kita akan bergerak
melingkar menuju kutub utara! Jadi, kita harus menyesuaikan arah
perjalanan kita di tengah jalan. Sebagai perkiraan kasar, kita
melakukan penyesuaian tersebut pada jarak 1/10 dari total jarak
tempuh.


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

Jarak-jaraknya tidak tepat, karena akan muncul sedikit kesalahan jika
kita mengikuti arah yang sama terlalu lama.


\>skmprint(esdist(p,P2))


         0.203km

Kita memperoleh perkiraan yang cukup akurat jika kita menyesuaikan
arah perjalanan setelah menempuh setiap 1/100 dari total jarak antara
Tugu dan Monas.


\>p=Tugu; dist=esdist(Tugu,Monas); ...  
\>     loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;

\>skmprint(esdist(p,Monas))


         0.000km

Untuk keperluan navigasi, kita bisa mendapatkan rangkaian posisi GPS
di sepanjang lingkaran besar (great circle) menuju Monas dengan
menggunakan fungsi navigate.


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

Kami menulis sebuah fungsi yang memplot bumi, kedua posisi tersebut,
serta posisi-posisi di antaranya.


\>function testplot ...


    useglobal;
    plotearth;
    plotpos(Tugu,"Tugu Jogja"); plotpos(Monas,"Tugu Monas");
    plotposline(v);
    endfunction
</pre>
Sekarang, petakan semuanya.


\>plot3d("testplot",angle=25, height=6,\>own,\>user,zoom=4):


![images/EMT4Geometry-163.png](images/EMT4Geometry-163.png)

Or use plot3d to get an anaglyph view of it. This looks really great
with red/cyan glasses.


\>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):


![images/EMT4Geometry-164.png](images/EMT4Geometry-164.png)

# Latihan

1. Gambarlah segi-n beraturan jika diketahui titik pusat O, n, dan
jarak titik pusat ke titik-titik sudut segi-n tersebut (jari-jari
lingkaran luar segi-n), r.


Petunjuk:


* 
Besar sudut pusat yang menghadap masing-masing sisi segi-n adalah
* (360/n).

* 
Titik-titik sudut segi-n merupakan perpotongan lingkaran luar segi-n
* dan garis-garis yang melalui pusat dan saling membentuk sudut sebesar
* kelipatan (360/n).

* 
Untuk n ganjil, pilih salah satu titik sudut adalah di atas.

* 
Untuk n genap, pilih 2 titik di kanan dan kiri lurus dengan titik
* pusat.

* 
Anda dapat menggambar segi-3, 4, 5, 6, 7, dst beraturan.


2. Gambarlah suatu parabola yang melalui 3 titik yang diketahui.


Petunjuk:


- Misalkan persamaan parabolanya y= ax^2+bx+c.


- Substitusikan koordinat titik-titik yang diketahui ke persamaan
tersebut.


- Selesaikan SPL yang terbentuk untuk mendapatkan nilai-nilai a, b, c.


3. Gambarlah suatu segi-4 yang diketahui keempat titik sudutnya,
misalnya A, B, C, D.


   - Tentukan apakah segi-4 tersebut merupakan segi-4 garis singgung
(sisinya-sisintya merupakan garis singgung lingkaran yang sama yakni
lingkaran dalam segi-4 tersebut).


   - Suatu segi-4 merupakan segi-4 garis singgung apabila keempat
garis bagi sudutnya bertemu di satu titik.


   - Jika segi-4 tersebut merupakan segi-4 garis singgung, gambar
lingkaran dalamnya.


   - Tunjukkan bahwa syarat suatu segi-4 merupakan segi-4 garis
singgung apabila hasil kali panjang sisi-sisi yang berhadapan sama.


4. Gambarlah suatu ellips jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat ellips dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang jumlah jarak ke P dan ke Q selalu sama
(konstan).


5. Gambarlah suatu hiperbola jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat ellips dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang selisih jarak ke P dan ke Q selalu sama
(konstan).


## Penyelesaian



1.Gambar segi-n


\>n = 5;

\>r = 3;

\>O = [0, 0];


menghitung sudut pusat


\>phi = 2 \* pi / n;


daftar titik-titik sudut segi-n menggunakan perulangan


\>theta = (0:n-1)' \* phi;

\>points = O + r \* [cos(theta), sin(theta)];


menampilkan plot: gambar lingkaran luar, titik pusat, dan segmen sisi
segi-n


\>figure(1);

\>clg;

\>aspect(1);

\>setPlotRange(-4, 4, -4, 4);


menggambar lingkaran luar dan titik pusat


\>plotCircle(circleWithCenter(O, r), "Lingkaran Luar");

\>plotPoint(O, "O");


Menghubungkan titik-titik sudut membentuk segi-n beraturan


\>for i=1 to n; p1=points[i]; p2=points[mod(i,n)+1]; plotSegment(p1,p2,""); plotPoint(p1,"P"+i); end;

\>insimg;


![images/EMT4Geometry-165.png](images/EMT4Geometry-165.png)

2. Gambar Parabola


menentukan 3 titik yang dilalui parabola


\>A = [-2, 3];

\>B = [1, 0];

\>C = [3, 8];


matriks koefisien untuk SPL:


$$ax^2 + bx + c = y$$\>M = [A[1]^2, A[1], 1; B[1]^2, B[1], 1; C[1]^2, C[1], 1];


Vektor hasil di ruas kanan (nilai y)


\>Y = [A[2]; B[2]; C[2]];


Selesaikan SPL untuk mendapatkan koefisien [a; b; c]


\>abc = M \\ Y;

\>a = abc[1]; b = abc[2]; c = abc[3];


Gambar grafik parabola dan tandai ketiga titik yang diketahui


\>x = -4:0.1:4;

\>y = a\*x^2 + b\*x + c;

\>figure(1); clg; aspect(1); setPlotRange(-5, 5, -5, 10);

\>plot(x, y);

\>plotPoint(A, "A"); plotPoint(B, "B"); plotPoint(C, "C");

\>insimg;


![images/EMT4Geometry-167.png](images/EMT4Geometry-167.png)

 3. Gambar segi-4 dan garis singgung  

menentukan pusat lingkaran dan jari-jari:


\>O = [0, 0];

\>r = 2;

\>c = circleWithCenter(O, r);


menentukan titik-titik singgung pada keliling lingkaran


\>P1 = O + r \* [cos(0.4), sin(0.4)];

\>P2 = O + r \* [cos(1.9), sin(1.9)];

\>P3 = O + r \* [cos(3.5), sin(3.5)];

\>P4 = O + r \* [cos(5.1), sin(5.1)];


membuat garis singgung di masing-masing titik singgung


\>g1 = perpendicular(P1, lineThrough(O, P1));

\>g2 = perpendicular(P2, lineThrough(O, P2));

\>g3 = perpendicular(P3, lineThrough(O, P3));

\>g4 = perpendicular(P4, lineThrough(O, P4));


mencari titik potong antar garis singgung sebagai titik sudut segi-4


\>A = lineIntersection(g1, g2);

\>B = lineIntersection(g2, g3);

\>C = lineIntersection(g3, g4);

\>D = lineIntersection(g4, g1);


Gambar lingkaran dalam, segmen sisi segi-4, dan tandai titik sudut


\>figure(1); clg; aspect(1); setPlotRange(-5, 5, -5, 5);

\>plotCircle(c);

\>plotPoint(O, "O");

\>plotSegment(A, B);

\>plotSegment(B, C);

\>plotSegment(C, D);

\>plotSegment(D, A);

\>plotPoint(A, "A"); plotPoint(B, "B"); plotPoint(C, "C");

\>plotPoint(D, "D");

\>insimg;


![images/EMT4Geometry-168.png](images/EMT4Geometry-168.png)

4. gambar elips


menentukan kedua titik fokus ellips


\>P = [-2, 0];

\>Q = [2, 0];


menentukan jarak konstan (jumlah jarak / sumbu mayor)


\>konstan = 6;


membuat kurva ellips menggunakan fungsi plot parametrik


\>t = 0:0.01:2\*pi;

\>cdist = norm(P-Q);

\>a = konstan / 2;

\>b = sqrt(a^2 - (cdist/2)^2);


parameter titik tengah fokus


\>M = (P + Q) / 2;


menghitung koordinat titik-titik keliling ellips (rotasi di pusat M)


\>x = M[1] + a \* cos(t);

\>y = M[2] + b \* sin(t);


Gambar kurva ellips dan titik fokus


\>figure(1); clg; aspect(1); setPlotRange(-5, 5, -5, 5);

\>plot(x, y);

\>plotPoint(P, "P");

\>plotPoint(Q, "Q");

\>insimg;


![images/EMT4Geometry-169.png](images/EMT4Geometry-169.png)

5. Hiperbola


menentukan kedua titik fokus hiperbola


\>P = [-3, 0];

\>Q = [3, 0];


menentukan selisih jarak konstan (2a) dan parameter hiperbola


\>selisih = 4;

\>a = selisih / 2;

\>cdist = norm(P - Q) / 2;

\>b = sqrt(cdist^2 - a^2);


titik tengah antara fokus P dan Q


\>M = (P + Q) / 2;


membuat parameter sudut t untuk menggambar kurva hiperbola (cabang
kiri dan kanan)


\>t = -1.5:0.01:1.5;

\>xkanan = M[1] + a \* cosh(t);

\>ykanan = M[2] + b \* sinh(t);

\>xkiri = M[1] - a \* cosh(t);

\>ykiri = M[2] + b \* sinh(t);


Gambar kurva hiperbola (kedua cabang) dan titik fokus


\>figure(1); clg; aspect(1); setPlotRange(-6, 6, -6, 6);

\>plot(xkanan, ykanan);

\>plot(xkanan, -(ykanan));

\>plot(xkiri, ykiri);

\>plot(xkiri, -(ykiri));

\>plotPoint(P, "P");

\>plotPoint(Q, "Q");

\>plotPoint(Q, "Q");

\>insimg;


![images/EMT4Geometry-170.png](images/EMT4Geometry-170.png)

