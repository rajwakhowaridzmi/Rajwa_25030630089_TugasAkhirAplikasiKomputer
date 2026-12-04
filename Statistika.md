# Statistika
## Rajwa Khowaridzmi - 25030630089

# EMT untuk Statistika

Dalam notebook ini, kita akan mendemonstrasikan plot, uji, dan
distribusi statistik utama dalam metode Euler.


Mari kita mulai dengan beberapa statistik deskriptif. Ini bukan
pengantar statistik. Jadi Anda mungkin memerlukan beberapa latar
belakang untuk memahami detailnya.


Asumsikan pengukuran berikut. Kita ingin menghitung nilai rata-rata
dan simpangan baku yang diukur.


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...  
\>   median(M), mean(M), dev(M),


    999
    999.9
    2.72641400622

Kita dapat membuat diagram kotak-garis (box-and-whiskers plot) untuk
data tersebut. Dalam kasus ini, tidak terdapat pencilan (outlier).


\>aspect(1.75); boxplot(M):


![images/Statistika-001.png](images/Statistika-001.png)

Kami menghitung probabilitas bahwa suatu nilai lebih besar dari 1005,
dengan asumsi nilai-nilai yang terukur berasal dari distribusi normal.


Semua fungsi untuk distribusi di Euler diakhiri dengan ...dis dan
menghitung fungsi distribusi kumulatif (CDF).


$$\text{normaldis(x,m,d)}=\int_{-\infty}^x \frac{1}{d\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{t-m}{d})^2}\ dt.$$Kami mencetak hasilnya dalam persentase (%) dengan tingkat akurasi 2
digit menggunakan fungsi print.


\>print((1-normaldis(1005,mean(M),dev(M)))\*100,2,unit=" %")


          3.07 %

Untuk contoh berikutnya, kita mengasumsikan jumlah pria dalam rentang
ukuran tertentu sebagai berikut.


\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];


Berikut adalah plot distribusinya.


\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):


![images/Statistika-003.png](images/Statistika-003.png)

Kita dapat memasukkan data mentah tersebut ke dalam sebuah tabel.


Tabel merupakan metode untuk menyimpan data statistik. Tabel kita
harus memuat tiga kolom: awal rentang, akhir rentang, dan jumlah pria
dalam rentang tersebut.


Tabel dapat dicetak dengan menyertakan judul kolom (header). Kita
menggunakan vektor berisi string untuk menetapkan judul-judul kolom
tersebut.


\>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])


            BB        BA      Frek
         155.5     159.5        22
         159.5     163.5        71
         163.5     167.5       136
         167.5     171.5       169
         171.5     175.5       139
         175.5     179.5        71
         179.5     183.5        32
         183.5     187.5         8

Jika kita memerlukan nilai rata-rata dan statistik lainnya dari
ukuran-ukuran tersebut, kita perlu menghitung titik tengah dari
rentang-rentang yang ada. Kita dapat menggunakan dua kolom pertama
dalam tabel kita untuk keperluan ini.


Simbol "|" digunakan untuk memisahkan kolom, sedangkan fungsi
"writetable" digunakan untuk menulis tabel tersebut, dengan opsi
"labc" untuk menentukan judul kolom.


\>(T[,1]+T[,2])/2 // the midpoint of each interval


            157.5 
            161.5 
            165.5 
            169.5 
            173.5 
            177.5 
            181.5 
            185.5 

Namun, lebih mudah untuk melipat rentang-rentang tersebut dengan
vektor [1/2, 1/2].


\>M=fold(r,[0.5,0.5])


    [157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]

Sekarang kita dapat menghitung rerata dan simpangan sampel dengan
frekuensi yang telah diberikan.


\>{m,d}=meandev(M,v); m, d,


    169.901234568
    5.98912964449

Mari kita tambahkan distribusi normal dari nilai-nilai tersebut ke
dalam diagram batang di atas. Rumus untuk distribusi normal dengan
nilai rata-rata $m$ dan simpangan baku $d$ adalah:


$$y=\frac{1}{d\sqrt{2\pi}}e^{\frac{-(x-m)^2}{2d^2}}.$$Karena nilai-nilainya berada di antara 0 dan 1, maka untuk memplotnya
pada diagram batang, nilai tersebut harus dikalikan dengan 4 kali
jumlah total data.


\>plot2d("qnormal(x,m,d)\*sum(v)\*4", ...  
\>     xmin=min(r),xmax=max(r),thickness=3,add=1):


![images/Statistika-005.png](images/Statistika-005.png)

# Tabel

Di dalam direktori buku catatan (notebook) ini, Anda akan menemukan
sebuah berkas yang berisi tabel. Data tersebut merupakan hasil dari
suatu survei. Berikut adalah empat baris pertama dari berkas tersebut.
Data ini berasal dari buku daring berbahasa Jerman berjudul
"Einführung in die Statistik mit R" karya A. Handl.


\>printfile("table.dat",4);


    Person Sex Age Titanic Evaluation Tip Problem
    1 m 30 n . 1.80 n
    2 f 23 y g 1.80 n
    3 f 26 y g 1.80 y

Tabel tersebut berisi 7 kolom yang terdiri dari angka atau token
(untaian karakter). Kita ingin membaca tabel tersebut dari sebuah
berkas. Pertama, kita menggunakan terjemahan kita sendiri untuk
token-token tersebut.


Untuk itu, kita mendefinisikan sekumpulan token. Fungsi strtokens()
mengambil vektor untaian karakter yang berisi token-token dari suatu
untaian karakter yang diberikan.


\>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");


Sekarang kita membaca tabel tersebut dengan menyertakan
terjemahan-terjemahan ini.


Argumen-argumen seperti tok2, tok4, dan seterusnya merupakan
terjemahan untuk kolom-kolom dalam tabel tersebut. Argumen-argumen ini
tidak tercantum dalam daftar parameter fungsi readtable(), sehingga
Anda perlu menyertakannya dengan menggunakan ":=".


\>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);

\>load over statistics;


Untuk pencetakan, kita perlu menentukan rangkaian token yang sama.
Kita hanya mencetak empat baris pertama.


\>writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


     Person  Sex  Age Titanic Evaluation  Tip Problem
          1    m   30       n          .  1.8       n
          2    f   23       y          g  1.8       n
          3    f   26       y          g  1.8       y
          4    m   33       n          .  2.8       n
          5    m   37       n          .  1.8       n
          6    m   28       y          g  2.8       y
          7    f   31       y         vg  2.8       n
          8    m   23       n          .  0.8       n
          9    f   24       y         vg  1.8       y
         10    m   26       n          .  1.8       n

Titik-titik "." mewakili nilai yang tidak tersedia.


Jika kita tidak ingin menentukan token untuk penerjemahan terlebih
dahulu, kita hanya perlu menetapkan kolom mana yang berisi token,
bukan angka.


\>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);


Fungsi readtable() kini mengembalikan sekumpulan token.


\>tok


    m
    n
    f
    y
    g
    vg

The table contains the entries from the file with tokens translated to numbers.


The special string NA="." is interpreted as "Not Available", and gets NAN (not a number) in
the table. This translation can be changed with the parameters NA, and NAval.


\>MT[1]


    [1,  1,  30,  2,  NAN,  1.8,  2]

Berikut adalah isi tabel dengan angka-angka yang tidak diterjemahkan.


\>writetable(MT,wc=5)


        1    1   30    2    .  1.8    2
        2    3   23    4    5  1.8    2
        3    3   26    4    5  1.8    4
        4    1   33    2    .  2.8    2
        5    1   37    2    .  1.8    2
        6    1   28    4    5  2.8    4
        7    3   31    4    6  2.8    2
        8    1   23    2    .  0.8    2
        9    3   24    4    6  1.8    4
       10    1   26    2    .  1.8    2
       11    3   23    4    6  1.8    4
       12    1   32    4    5  1.8    2
       13    1   29    4    6  1.8    4
       14    3   25    4    5  1.8    4
       15    3   31    4    5  0.8    2
       16    1   26    4    5  2.8    2
       17    1   37    2    .  3.8    2
       18    1   38    4    5    .    2
       19    3   29    2    .  3.8    2
       20    3   28    4    6  1.8    2
       21    3   28    4    1  2.8    4
       22    3   28    4    6  1.8    4
       23    3   38    4    5  2.8    2
       24    3   27    4    1  1.8    4
       25    1   27    2    .  2.8    4

Agar lebih praktis, Anda dapat memasukkan hasil dari readtable() ke
dalam sebuah list.


\>Table={{readtable("table.dat",ctok=ctok)}};


Dengan menggunakan kolom token yang sama serta token-token yang dibaca
dari berkas, kita dapat mencetak tabel tersebut. Kita bisa menentukan
`ctok`, `tok`, dan seterusnya, atau menggunakan daftar `Table`.


\>writetable(Table,ctok=ctok,wc=5);


     Person  Sex  Age Titanic Evaluation  Tip Problem
          1    m   30       n          .  1.8       n
          2    f   23       y          g  1.8       n
          3    f   26       y          g  1.8       y
          4    m   33       n          .  2.8       n
          5    m   37       n          .  1.8       n
          6    m   28       y          g  2.8       y
          7    f   31       y         vg  2.8       n
          8    m   23       n          .  0.8       n
          9    f   24       y         vg  1.8       y
         10    m   26       n          .  1.8       n
         11    f   23       y         vg  1.8       y
         12    m   32       y          g  1.8       n
         13    m   29       y         vg  1.8       y
         14    f   25       y          g  1.8       y
         15    f   31       y          g  0.8       n
         16    m   26       y          g  2.8       n
         17    m   37       n          .  3.8       n
         18    m   38       y          g    .       n
         19    f   29       n          .  3.8       n
         20    f   28       y         vg  1.8       n
         21    f   28       y          m  2.8       y
         22    f   28       y         vg  1.8       y
         23    f   38       y          g  2.8       n
         24    f   27       y          m  1.8       y
         25    m   27       n          .  2.8       y

Fungsi tablecol() mengembalikan nilai-nilai kolom dari tabel—dengan
mengabaikan baris yang memuat nilai NAN (ditandai dengan "." dalam
berkas)—serta indeks kolom yang memuat nilai-nilai tersebut.


\>{c,i}=tablecol(MT,[5,6]);


Kita dapat menggunakan ini untuk mengambil kolom-kolom dari tabel
tersebut guna membuat tabel baru.


\>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)


        Person Evaluation       Tip
             2          g       1.8
             3          g       1.8
             6          g       2.8
             7         vg       2.8
             9         vg       1.8
            11         vg       1.8
            12          g       1.8
            13         vg       1.8
            14          g       1.8
            15          g       0.8
            16          g       2.8
            20         vg       1.8
            21          m       2.8
            22         vg       1.8
            23          g       2.8
            24          m       1.8

Tentu saja, dalam kasus ini kita perlu mengambil tabel itu sendiri
dari daftar Table.


\>MT=Table[1];


Tentu saja, kita juga bisa menggunakannya untuk menentukan nilai
rata-rata suatu kolom atau nilai statistik lainnya.


\>mean(tablecol(MT,6))


    2.175

Fungsi getstatistics() mengembalikan elemen-elemen dalam suatu vektor
beserta jumlah kemunculannya. Kami menerapkannya pada nilai "m" dan
"f" yang terdapat di kolom kedua tabel kami.


\>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,


    [1,  3]
    [12,  13]

Kita dapat mencetak hasilnya dalam tabel baru.


\>writetable(count',labr=tok[xu])


             m        12
             f        13

Fungsi selecttable() mengembalikan tabel baru yang berisi nilai-nilai
dalam satu kolom, yang dipilih berdasarkan vektor indeks. Pertama,
kita mencari indeks dari dua nilai kita di dalam tabel token.


\>v:=indexof(tok,["g","vg"])


    [5,  6]

Sekarang kita dapat memilih baris-baris dalam tabel yang memiliki
salah satu nilai dari v pada kolom ke-5.


\>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);


Sekarang kita dapat mencetak tabel tersebut, dengan nilai-nilai yang
telah diekstraksi dan diurutkan pada kolom ke-5.


\>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7);


     Person    Sex    Age Titanic Evaluation    Tip Problem
          2      f     23       y          g    1.8       n
          3      f     26       y          g    1.8       y
          6      m     28       y          g    2.8       y
         18      m     38       y          g      .       n
         16      m     26       y          g    2.8       n
         15      f     31       y          g    0.8       n
         12      m     32       y          g    1.8       n
         23      f     38       y          g    2.8       n
         14      f     25       y          g    1.8       y
          9      f     24       y         vg    1.8       y
          7      f     31       y         vg    2.8       n
         20      f     28       y         vg    1.8       n
         22      f     28       y         vg    1.8       y
         13      m     29       y         vg    1.8       y
         11      f     23       y         vg    1.8       y

Untuk statistik berikutnya, kita ingin menghubungkan dua kolom dalam
tabel tersebut. Oleh karena itu, kita mengambil kolom 2 dan 4, lalu
mengurutkan tabelnya.


\>i=sortedrows(MT,[2,4]);  ...  
\>     writetable(tablecol(MT[i],[2,4])',ctok=[1,2],tok=tok)


             m         n
             m         n
             m         n
             m         n
             m         n
             m         n
             m         n
             m         y
             m         y
             m         y
             m         y
             m         y
             f         n
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y

Dengan getstatistics(), kita juga dapat menghubungkan jumlah dalam dua
kolom tabel satu sama lain.


\>MT24=tablecol(MT,[2,4]); ...  
\>   {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2])


                       n         y
             m         7         5
             f         1        12

Sebuah tabel dapat ditulis ke dalam sebuah berkas.


\>filename="test.dat"; ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);


Kemudian kita dapat membaca tabel dari berkas tersebut.


\>{MT2,hd,tok2,hdr}=readtable(filename,\>clabs,\>rlabs); ...  
\>   writetable(MT2,labr=hdr,labc=hd)


                       n         y
             m         7         5
             f         1        12

Dan hapus berkas tersebut.


\>fileremove(filename);


# Distribusi

Dengan plot2d, tersedia metode yang sangat mudah untuk memplot
distribusi data eksperimental.


\>p=normal(1,1000); //1000 random normal-distributed sample p

\>plot2d(p,distribution=20,style="\\/"); // plot the random sample p

\>plot2d("qnormal(x,0,1)",add=1): // add the standard normal distribution plot


![images/Statistika-006.png](images/Statistika-006.png)

Perhatikan perbedaan antara diagram batang (sampel) dan kurva normal
(distribusi yang sebenarnya). Masukkan kembali ketiga perintah
tersebut untuk melihat hasil pengambilan sampel yang lain.


Berikut adalah perbandingan 10 simulasi yang masing-masing terdiri
dari 1000 nilai berdistribusi normal, disajikan menggunakan apa yang
disebut sebagai diagram kotak (box plot). Diagram ini menampilkan
median, kuartil 25% dan 75%, nilai minimum dan maksimum, serta
pencilan (outlier).


\>p=normal(10,1000); boxplot(p):


![images/Statistika-007.png](images/Statistika-007.png)

Untuk menghasilkan bilangan bulat acak, Euler menyediakan fungsi
`intrandom`. Mari kita simulasikan pelemparan dadu dan buat plot
distribusinya.


Kita menggunakan fungsi `getmultiplicities(v,x)`, yang menghitung
seberapa sering elemen-elemen dari `v` muncul di dalam `x`. Kemudian,
kita menampilkan hasilnya menggunakan `columnsplot()`.


\>k=intrandom(1,6000,6);  ...  
\>   columnsplot(getmultiplicities(1:6,k));  ...  
\>   ygrid(1000,color=red):


![images/Statistika-008.png](images/Statistika-008.png)

Meskipun intrandom(n,m,k) menghasilkan bilangan bulat yang
terdistribusi secara seragam dari 1 hingga k, kita dapat menggunakan
distribusi bilangan bulat lain yang ditentukan dengan menggunakan
randpint().


Pada contoh berikut, probabilitas untuk angka 1, 2, dan 3
masing-masing adalah 0,4, 0,1, dan 0,5.


\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


    [378,  102,  520]

Euler dapat menghasilkan nilai acak dari berbagai distribusi. Silakan
lihat referensinya.


Sebagai contoh, mari kita coba distribusi eksponensial. Suatu variabel
acak kontinu X dikatakan memiliki distribusi eksponensial jika fungsi
kepadatan peluangnya (PDF) dinyatakan sebagai


$$f_X(x)=\lambda e^{-\lambda x},\quad x>0,\quad \lambda>0,$$

dengan parameter


$$\lambda=\frac{1}{\mu},\quad \mu \text{ adalah nilai rata-rata, dan dinotasikan sebagai } X \sim \text{Exponential}(\lambda).$$\>plot2d(randexponential(1,1000,2),\>distribution):


![images/Statistika-011.png](images/Statistika-011.png)

Untuk banyak distribusi, Euler dapat menghitung fungsi distribusi
beserta kebalikannya.


\>plot2d("normaldis",-4,4): 


![images/Statistika-012.png](images/Statistika-012.png)

Berikut adalah salah satu cara untuk memplot kuantil.


\>plot2d("qnormal(x,1,1.5)",-4,6);  ...  
\>   plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):


![images/Statistika-013.png](images/Statistika-013.png)

$$\text{normaldis(x,m,d)}=\int_{-\infty}^x \frac{1}{d\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{t-m}{d})^2}\ dt.$$

Probabilitas untuk berada di area berwarna hijau adalah sebagai
berikut.


\>normaldis(5,1,1.5)-normaldis(2,1,1.5)


    0.248662156979

Hal ini dapat dihitung secara numerik dengan integral berikut.


$$\int_2^5 \frac{1}{1.5\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{x-1}{1.5})^2}\ dx.$$\>gauss("qnormal(x,1,1.5)",2,5)


    0.248662156979

Mari kita bandingkan distribusi binomial dengan distribusi normal yang
memiliki nilai rata-rata dan simpangan yang sama. Fungsi invbindis()
melakukan interpolasi linear di antara nilai-nilai bilangan bulat.


\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))


    525.516721219
    526.007419394

Fungsi qdis() merupakan kepadatan dari distribusi chi-square. Seperti
biasa, Euler memetakan vektor ke fungsi ini. Dengan demikian, kita
dapat dengan mudah membuat plot seluruh distribusi chi-square dengan
derajat 5 hingga 30 melalui cara berikut.


\>plot2d("qchidis(x,(5:5:50)')",0,50):


![images/Statistika-016.png](images/Statistika-016.png)

Euler memiliki fungsi-fungsi yang akurat untuk mengevaluasi
distribusi. Mari kita periksa `chidis()` dengan menggunakan integral.


Penamaan fungsi-fungsi tersebut dibuat agar konsisten. Contohnya:


* 
distribusi chi-kuadrat adalah `chidis()`,

* 
fungsi inversnya adalah `invchidis()`,

* 
fungsi densitasnya adalah `qchidis()`.


Komplemen dari distribusi tersebut (ekor atas) adalah `chicdis()`.


\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)


    0.527633447259
    0.527633447259

# Distribusi Diskrit

Untuk mendefinisikan distribusi diskrit Anda sendiri, Anda dapat
menggunakan metode berikut.


Pertama, kita tetapkan fungsi distribusinya.


\>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6


    [0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]

Artinya, dengan probabilitas sebesar wd[i+1]-wd[i], kita menghasilkan
nilai acak i.


Ini hampir merupakan distribusi seragam. Mari kita definisikan
pembangkit bilangan acak untuk keperluan ini. Fungsi find(v,x) mencari
nilai x di dalam vektor v. Fungsi ini juga dapat digunakan untuk
vektor x.


\>function wrongdice (n,m) := find(wd,random(n,m))


Kesalahan tersebut begitu halus sehingga kita baru bisa melihatnya
setelah melalui sangat banyak iterasi.


\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


![images/Statistika-017.png](images/Statistika-017.png)

Berikut adalah fungsi sederhana untuk memeriksa apakah nilai-nilai
1...K dalam v terdistribusi secara seragam. Kita menerima hasilnya
jika untuk semua frekuensi berlaku


$$\left|f_i-\frac{1}{K}\right| < \frac{\delta}{\sqrt{n}}.$$\>function checkrandom (v, delta=1) ...


      K=max(v); n=cols(v);
      fr=getfrequencies(v,1:K);
      return max(fr/n-1/K)<delta/sqrt(n);
      endfunction
</pre>
Memang, fungsi tersebut menolak distribusi seragam.


\>checkrandom(wrongdice(1,1000000))


    0

Dan ini menerima generator acak bawaan.


\>checkrandom(intrandom(1,1000000,6))


    1

Kita dapat menghitung distribusi binomial. Pertama, terdapat
binomialsum(), yang mengembalikan probabilitas diperolehnya i
keberhasilan atau kurang dari itu dalam n percobaan.


\>bindis(410,1000,0.4)


    0.751401349654

Fungsi Beta invers digunakan untuk menghitung selang kepercayaan
Clopper-Pearson bagi parameter p. Tingkat yang digunakan secara baku
adalah alfa.


Makna dari selang ini adalah jika p berada di luar selang tersebut,
maka hasil pengamatan berupa 410 dari 1000 kejadian merupakan
peristiwa yang jarang terjadi.


\>clopperpearson(410,1000)


    [0.37932,  0.441212]

Perintah-perintah berikut merupakan cara langsung untuk memperoleh
hasil di atas. Namun, untuk nilai n yang besar, penjumlahan langsung
menjadi tidak akurat dan lambat.


\>p=0.4; i=0:410; n=1000; sum(bin(n,i)\*p^i\*(1-p)^(n-i))


    0.751401349655

Omong-omong, invbinsum() menghitung kebalikan dari binomialsum().


\>invbindis(0.75,1000,0.4)


    409.932733047

Dalam permainan Bridge, kita mengasumsikan terdapat 5 kartu yang belum
diketahui (dari total 52 kartu) yang tersebar di dua tangan
(masing-masing 26 kartu). Mari kita hitung probabilitas munculnya
distribusi yang lebih buruk daripada 3:2 (seperti 0:5, 1:4, 4:1, atau
5:0).


\>2\*hypergeomsum(1,5,13,26)


    0.321739130435

Terdapat pula simulasi distribusi multinomial.


\>randmultinomial(10,1000,[0.4,0.1,0.5])


              381           100           519 
              376            91           533 
              417            80           503 
              440            94           466 
              406           112           482 
              408            94           498 
              395           107           498 
              399            96           505 
              428            87           485 
              400            99           501 

# Memplot Data

Untuk memplot data, kita menggunakan hasil pemilihan umum Jerman sejak
tahun 1990, yang diukur berdasarkan jumlah kursi.


\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];


Untuk pihak-pihak tersebut, kami menggunakan rangkaian nama.


\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];


Mari kita tampilkan persentase tersebut dengan rapi.


Pertama, kita ambil kolom-kolom yang diperlukan. Kolom 3 sampai 7
berisi jumlah kursi untuk setiap partai, sedangkan kolom 2 berisi
total jumlah kursi. Kolom lainnya menunjukkan tahun pemilihan.


\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';


Kemudian, kami mencetak statistik tersebut dalam bentuk tabel. Kami
menggunakan nama-nama sebagai judul kolom dan tahun-tahun sebagai
judul baris. Lebar kolom standar adalah wc=10, namun kami lebih
memilih tampilan yang lebih padat. Jika diperlukan, lebar kolom akan
diperluas untuk menyesuaikan dengan label kolom tersebut.


\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)


           CDU/CSU   SPD   FDP    Gr    Li
      1990      48    36    12     1     3
      1994      44    38     7     7     4
      1998      37    45     6     7     5
      2002      41    42     8     9     0
      2005      37    36    10     8     9
      2009      38    23    15    11    12
      2013      49    31     0    10    10

Perkalian matriks berikut menghasilkan jumlah persentase dari dua
partai besar, yang menunjukkan bahwa partai-partai kecil telah
memperoleh pijakan di parlemen hingga tahun 2009.


\>BT1:=(BT.[1;1;0;0;0])'\*100


    [84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]

Terdapat pula plot statistik sederhana. Kita menggunakannya untuk
menampilkan garis dan titik secara bersamaan. Alternatif lainnya
adalah dengan memanggil `plot2d` dua kali menggunakan opsi `&gt;add`.


\>statplot(YT,BT1,"b"):


![images/Statistika-019.png](images/Statistika-019.png)

Tentukan beberapa warna untuk setiap pihak.


\>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];


Kini kita dapat memetakan hasil pemilihan umum tahun 2009 beserta
perubahan-perubahannya ke dalam satu grafik. Kita dapat menambahkan
vektor kolom ke masing-masing grafik tersebut.


\>figure(2,1);  ...  
\>   figure(1); columnsplot(BW[6,3:7],P,color=CP); ...  
\>   figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP);  ...  
\>   figure(0):


![images/Statistika-020.png](images/Statistika-020.png)

Plot data menggabungkan baris-baris data statistik ke dalam satu plot.


\>J:=BW[,1]'; DP:=BW[,3:7]'; ...  
\>   dataplot(YT,BT',color=CP);  ...  
\>   labelbox(P,colors=CP,styles="[]",\>points,w=0.2,x=0.3,y=0.4):


![images/Statistika-021.png](images/Statistika-021.png)

Plot kolom 3D menampilkan baris-baris data statistik dalam bentuk
kolom. Kami menyediakan label untuk baris maupun kolom tersebut.
*Angle* (sudut) merupakan sudut pandang tampilan.


\>columnsplot3d(BT,scols=P,srows=YT, ...  
\>     angle=30°,ccols=CP):


![images/Statistika-022.png](images/Statistika-022.png)

Representasi lainnya adalah plot mosaik. Perlu dicatat bahwa
kolom-kolom pada plot ini merepresentasikan kolom-kolom dari matriks
tersebut. Mengingat panjang label CDU/CSU, kita menggunakan jendela
yang lebih kecil daripada biasanya.


\>shrinkwindow(\>smaller);  ...  
\>   mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...  
\>   shrinkwindow():


Kita juga bisa membuat diagram lingkaran. Karena warna hitam dan
kuning membentuk koalisi, kita menyusun ulang elemen-elemen tersebut.


\>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):


Berikut adalah jenis alur lainnya.


\>starplot(normal(1,10)+4,lab=1:10,\>rays):


Beberapa jenis plot dalam plot2d cocok untuk keperluan statistik.
Berikut adalah plot impuls dari data acak yang terdistribusi secara
seragam dalam rentang [0,1].


\>plot2d(makeimpulse(1:10,random(1,10)),\>bar):


Namun, untuk data yang terdistribusi secara eksponensial, kita mungkin
memerlukan plot logaritmik.


\>logimpulseplot(1:10,-log(random(1,10))\*10):


Fungsi columnsplot() lebih mudah digunakan karena hanya memerlukan
vektor nilai. Selain itu, labelnya dapat diatur sesuka hati; hal ini
telah kita tunjukkan sebelumnya dalam tutorial ini.


Berikut adalah contoh penerapan lainnya, di mana kita menghitung
karakter dalam suatu kalimat lalu menampilkan statistiknya dalam
bentuk grafik.


\>v=strtochar("the quick brown fox jumps over the lazy dog"); ...  
\>   w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...  
\>   cw=[]; for k=w; cw=cw|char(k); end; ...  
\>   columnsplot(x,lab=cw,width=0.05):


Sumbu juga dapat diatur secara manual.


\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>   columnsplot(x,lab=i,width=0.05,<frame,<grid); ...  
\>   yaxis(0,0:0.1:1,style="-\>",\>left); xaxis(0,style="."); ...  
\>   label("p",0,0.25), label("i",11,0); ...  
\>   textbox(["Binomial distribution","with p=0.4"]):


Berikut adalah cara untuk memplot frekuensi angka-angka dalam suatu
vektor.


Kita membuat sebuah vektor yang berisi angka-angka bulat acak dari 1
hingga 6.


\>v:=intrandom(1,10,10)


    [8,  5,  8,  8,  6,  8,  8,  3,  5,  5]

Kemudian ekstrak angka-angka unik dalam v.


\>vu:=unique(v)


    [3,  5,  6,  8]

Dan plot frekuensi-frekuensi tersebut dalam bentuk diagram kolom.


\>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):


Kami ingin mendemonstrasikan fungsi-fungsi untuk distribusi empiris
dari nilai-nilai tersebut.


\>x=normal(1,20);


Fungsi empdist(x,vs) memerlukan array nilai yang sudah terurut. Oleh
karena itu, kita harus mengurutkan x terlebih dahulu sebelum dapat
menggunakannya.


\>xs=sort(x);


Kemudian, kami memplot distribusi empiris beserta beberapa batang
densitas ke dalam satu grafik. Kali ini, alih-alih menggunakan diagram
batang untuk distribusinya, kami menggunakan plot berbentuk gigi
gergaji (sawtooth plot).


\>figure(2,1); ...  
\>   figure(1); plot2d("empdist",-4,4;xs); ...  
\>   figure(2); plot2d(histo(x,v=-4:0.2:4,<bar));  ...  
\>   figure(0):


Diagram pencar (scatter plot) dapat dibuat dengan mudah di Euler
menggunakan metode plot titik yang lazim. Grafik berikut menunjukkan
bahwa X dan X+Y memiliki korelasi positif yang jelas.


\>x=normal(1,100); plot2d(x,x+rotright(x),\>points,style=".."):


Sering kali, kita ingin membandingkan dua sampel yang berasal dari
distribusi yang berbeda. Hal ini dapat dilakukan dengan menggunakan
plot kuantil-kuantil (quantile-quantile plot).


Sebagai pengujian, kita mencoba menggunakan distribusi t-Student dan
distribusi eksponensial.


\>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...  
\>   plot2d("x",r=6,style="--",yl="normal",xl="student-t",\>vertical); ...  
\>   plot2d(sort(x),sort(y),\>points,color=red,style="x",\>add):


Grafik tersebut menunjukkan dengan jelas bahwa nilai-nilai dalam
distribusi normal cenderung lebih kecil pada bagian ujung-ujung
ekstrem.


Jika kita memiliki dua distribusi dengan ukuran yang berbeda, kita
dapat memperbesar distribusi yang lebih kecil atau memperkecil
distribusi yang lebih besar. Fungsi berikut dapat digunakan untuk
kedua keperluan tersebut. Fungsi ini mengambil nilai median dengan
persentase antara 0 dan 1.


\>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));


Mari kita bandingkan dua distribusi yang setara.


\>x=random(1000); y=random(400); ...  
\>   plot2d("x",0,1,style="--"); ...  
\>   plot2d(sort(medianexpand(x,400)),sort(y),\>points,color=red,style="x",\>add):


# Regresi dan Korelasi

Regresi linear dapat dilakukan dengan menggunakan fungsi polyfit()
atau berbagai fungsi pencocokan (fit) lainnya.


Sebagai permulaan, kita menentukan garis regresi untuk data univariat
dengan menggunakan polyfit(x,y,1).


\>x=1:10; y=[2,3,1,5,6,3,7,8,9,8]; writetable(x'|y',labc=["x","y"])


             x         y
             1         2
             2         3
             3         1
             4         5
             5         6
             6         3
             7         7
             8         8
             9         9
            10         8

Kita ingin membandingkan hasil penyesuaian (fit) tanpa bobot dan
dengan bobot. Pertama, koefisien dari penyesuaian linear tersebut.


\>p=polyfit(x,y,1)


    [0.733333,  0.812121]

Kini koefisien-koefisien tersebut memiliki bobot yang memberikan
penekanan pada nilai-nilai terakhir.


\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


    [4.71566,  0.38319]

Kami menyatukan semuanya ke dalam satu grafik untuk titik-titik data,
garis regresi, serta bobot yang digunakan.


\>figure(2,1);  ...  
\>   figure(1); statplot(x,y,"b",xl="Regression"); ...  
\>     plot2d("evalpoly(x,p)",\>add,color=blue,style="--"); ...  
\>     plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--"); ...  
\>   figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl=w); ...  
\>   figure(0):


Sebagai contoh lain, kita membaca survei mengenai para siswa—termasuk
usia mereka, usia orang tua mereka, dan jumlah saudara kandung—dari
sebuah berkas.


Tabel ini memuat kode "m" dan "f" pada kolom kedua. Kita menggunakan
variabel `tok2` untuk menetapkan terjemahan yang tepat, alih-alih
membiarkan `readtable()` menentukan terjemahan tersebut secara
otomatis.


\>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]);  ...  
\>   writetable(MS,labc=hd,tok2:=["m","f"]);


        Person       Sex       Age    Mother    Father  Siblings
             1         m        29        58        61         1
             2         f        26        53        54         2
             3         m        24        49        55         1
             4         f        25        56        63         3
             5         f        25        49        53         0
             6         f        23        55        55         2
             7         m        23        48        54         2
             8         m        27        56        58         1
             9         m        25        57        59         1
            10         m        24        50        54         1
            11         f        26        61        65         1
            12         m        24        50        52         1
            13         m        29        54        56         1
            14         m        28        48        51         2
            15         f        23        52        52         1
            16         m        24        45        57         1
            17         f        24        59        63         0
            18         f        23        52        55         1
            19         m        24        54        61         2
            20         f        23        54        55         1

Bagaimana usia-usia tersebut saling bergantung satu sama lain?
Gambaran awal dapat diperoleh melalui diagram sebar berpasangan
(pairwise scatterplot).


\>scatterplots(tablecol(MS,3:5),hd[3:5]):


Jelas bahwa usia ayah dan ibu saling bergantung satu sama lain. Mari
kita tentukan dan buat plot garis regresinya.


\>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)


    [17.3789,  0.740964]

Ini jelas merupakan model yang keliru. Garis regresinya adalah
s=17+0,74t, dengan t sebagai usia ibu dan s sebagai usia ayah. Selisih
usia mungkin sedikit bergantung pada usia, tetapi tidak terlalu
signifikan.


Sebaliknya, kami menduga model yang lebih tepat berbentuk fungsi
seperti s=a+t. Dalam hal ini, a merupakan nilai rata-rata dari s-t,
yaitu selisih usia rata-rata antara ayah dan ibu.


\>da:=mean(cs[2]-cs[1])


    3.65

Mari kita petakan ini ke dalam satu diagram sebar.


\>plot2d(cs[1],cs[2],\>points);  ...  
\>   plot2d("evalpoly(x,ps)",color=red,style=".",\>add);  ...  
\>   plot2d("x+da",color=blue,\>add):


Berikut adalah diagram kotak (box plot) dari kedua usia tersebut.
Diagram ini hanya menunjukkan bahwa usia-usia tersebut berbeda.


\>boxplot(cs,["mothers","fathers"]):


Menarik bahwa perbedaan nilai median tidak sebesar perbedaan nilai
rata-rata.


\>median(cs[2])-median(cs[1])


    1.5

Koefisien korelasi menunjukkan adanya korelasi positif.


\>correl(cs[1],cs[2])


    0.7588307236

Korelasi peringkat merupakan ukuran untuk kesamaan urutan dalam kedua
vektor. Korelasi ini juga bernilai cukup positif.


\>rankcorrel(cs[1],cs[2])


    0.758925292358

# Membuat Fungsi Baru

Tentu saja, bahasa EMT dapat digunakan untuk memprogram fungsi-fungsi
baru. Sebagai contoh, kita mendefinisikan fungsi kemiringan
(*skewness*):


dengan m adalah nilai rata-rata dari x.


\>function skew (x:vector) ...


    m=mean(x);
    return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
    endfunction
</pre>
Seperti yang Anda lihat, kita dapat dengan mudah menggunakan bahasa
matriks untuk mendapatkan implementasi yang sangat ringkas dan
efisien. Mari kita coba fungsi ini.


\>data=normal(20); skew(normal(10))


    -0.198710316203

Berikut adalah fungsi lainnya, yang disebut koefisien kemiringan
Pearson.


\>function skew1 (x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(data)


    -0.0801873249135

# Simulasi Monte Carlo

Euler dapat digunakan untuk menyimulasikan peristiwa acak. Kita telah
melihat contoh-contoh sederhana di atas. Berikut adalah contoh
lainnya, yang menyimulasikan pelemparan 3 dadu sebanyak 1000 kali,
lalu menampilkan distribusi dari jumlah angka yang muncul.


\>ds:=sum(intrandom(1000,3,6))';  fs=getmultiplicities(3:18,ds)


    [5,  17,  35,  44,  75,  97,  114,  116,  143,  116,  104,  53,  40,
    22,  13,  6]

Kita bisa memplot ini sekarang.


\>columnsplot(fs,lab=3:18):


![images/Statistika-023.png](images/Statistika-023.png)

Menentukan distribusi yang diharapkan bukanlah hal yang mudah. ??Untuk
itu, kita menggunakan rekursi tingkat lanjut.


Fungsi berikut menghitung banyaknya cara agar suatu bilangan k dapat
dinyatakan sebagai jumlah dari n buah bilangan dalam rentang 1 hingga
m. Fungsi ini bekerja secara rekursif dengan cara yang cukup intuitif.


\>function map countways (k; n, m) ...


      if n==1 then return k>=1 && k<=m
      else
        sum=0; 
        loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
        return sum;
      end;
    endfunction
</pre>
Berikut adalah hasil dari tiga kali lemparan dadu.


\>countways(5:25,5,5)


    [1,  5,  15,  35,  70,  121,  185,  255,  320,  365,  381,  365,  320,
    255,  185,  121,  70,  35,  15,  5,  1]

\>cw=countways(3:18,3,6)


    [1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,
    1]

Kami menambahkan nilai-nilai ekspektasi ke dalam plot tersebut.


\>plot2d(cw/6^3\*1000,\>add); plot2d(cw/6^3\*1000,\>points,\>add):


![images/Statistika-024.png](images/Statistika-024.png)

Untuk simulasi lainnya, simpangan dari nilai rata-rata n variabel acak
yang berdistribusi normal 0-1 adalah 1/sqrt(n).


\>longformat; 1/sqrt(10)


    0.316227766017

Mari kita periksa hal ini dengan simulasi. Kita buat 10.000 kali 10
vektor acak.


\>M=normal(10000,10); dev(mean(M)')


    0.319493614817

\>plot2d(mean(M)',\>distribution):


![images/Statistika-025.png](images/Statistika-025.png)

Median dari 10 bilangan acak yang berdistribusi normal standar (dengan
rata-rata 0 dan simpangan baku 1) memiliki deviasi yang lebih besar.


\>dev(median(M)')


    0.374460271535

Karena kita dapat dengan mudah menghasilkan *random walk* (langkah
acak), kita bisa menyimulasikan proses Wiener. Kita melakukan 1000
langkah untuk 1000 proses. Selanjutnya, kita memplot standar deviasi
dan nilai rata-rata dari langkah ke-n untuk proses-proses tersebut,
disertai dengan nilai-nilai ekspektasinya yang ditampilkan dalam warna
merah.


\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...  
\>   t=(1:n)/n; figure(2,1); ...  
\>   figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add); ...  
\>   figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add); ...  
\>   figure(0):


![images/Statistika-026.png](images/Statistika-026.png)

# Uji Statistik

Uji statistik merupakan perangkat penting dalam statistika. Di dalam
Euler, terdapat banyak uji yang telah diimplementasikan. Semua uji ini
menghasilkan nilai kesalahan yang kita terima jika kita menolak
hipotesis nol.


Sebagai contoh, kita menguji hasil lemparan dadu untuk melihat apakah
mengikuti distribusi seragam. Dari 600 kali lemparan, diperoleh
nilai-nilai berikut, yang kemudian kita masukkan ke dalam uji
chi-kuadrat.


\>chitest([90,103,114,101,103,89],dup(100,6)')


    0.498830517952

Uji chi-square juga memiliki mode yang menggunakan simulasi Monte
Carlo untuk menguji statistik tersebut. Hasilnya seharusnya hampir
sama. Parameter &gt;p menafsirkan vektor-y sebagai vektor probabilitas.


\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo)


    0.526

Galat ini terlalu besar. Dengan demikian, kita tidak dapat menolak
distribusi seragam. Hal ini tidak membuktikan bahwa dadu kita adil,
namun kita tidak dapat menolak hipotesis kita.


Selanjutnya, kita menghasilkan 1000 lemparan dadu menggunakan
pembangkit bilangan acak, lalu melakukan pengujian yang sama.


\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


    0.528028118442

Mari kita uji nilai rata-rata 100 dengan uji-t.


\>s=200+normal([1,100])\*10; ...  
\>   ttest(mean(s),dev(s),100,200)


    0.0218365848476

Fungsi ttest() memerlukan nilai rata-rata, simpangan, jumlah data, dan
nilai rata-rata yang akan diuji.


Sekarang, mari kita periksa dua pengukuran untuk melihat apakah
keduanya memiliki rata-rata yang sama. Kita menolak hipotesis bahwa
keduanya memiliki rata-rata yang sama jika hasilnya &lt;0,05.


\>tcomparedata(normal(1,10),normal(1,10))


    0.38722000942

Jika kita menambahkan bias pada salah satu distribusi, kita akan
mendapatkan lebih banyak penolakan. Ulangi simulasi ini beberapa kali
untuk melihat dampaknya.


\>tcomparedata(normal(1,10),normal(1,10)+2)


    5.60009101758e-07

Pada contoh berikutnya, kita melakukan 20 lemparan dadu acak sebanyak
100 kali, lalu menghitung berapa kali angka satu muncul. Secara
rata-rata, seharusnya terdapat 20/6 = 3,3 kemunculan angka satu.


\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)


    3.28

Kini kita membandingkan jumlah angka satu dengan distribusi binomial.
Pertama, kita memplot distribusi angka satu tersebut.


\>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):


![images/Statistika-027.png](images/Statistika-027.png)

\>t=count(R,21);


Kemudian kita menghitung nilai-nilai harapan.


\>n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;


Kita perlu mengumpulkan sejumlah angka untuk mendapatkan
kategori-kategori yang cukup besar.


\>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); ...  
\>   b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);


Uji chi-square menolak hipotesis bahwa distribusi kita merupakan
distribusi binomial, jika hasilnya &lt;0,05.


\>chitest(t1,b1)


    0.53921579764

Contoh berikut memuat hasil dari dua kelompok orang (misalnya
laki-laki dan perempuan) yang memberikan suara untuk salah satu dari
enam partai.


\>A=[23,37,43,52,64,74;27,39,41,49,63,76];  ...  
\>     writetable(A,wc=6,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m    23    37    43    52    64    74
         f    27    39    41    49    63    76

Kami ingin menguji apakah terdapat independensi antara pilihan suara
dengan jenis kelamin. Uji tabel chi-kuadrat (chi^2) digunakan untuk
keperluan ini. Hasil yang diperoleh terlalu besar untuk dapat menolak
hipotesis independensi. Dengan demikian, berdasarkan data ini, kita
tidak dapat menyimpulkan apakah pilihan suara bergantung pada jenis
kelamin.


\>tabletest(A)


    0.990701632326

Berikut ini adalah tabel yang diharapkan, jika kita mengasumsikan
frekuensi pemungutan suara yang teramati.


\>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m  24.9  37.9  41.9  50.3  63.3  74.7
         f  25.1  38.1  42.1  50.7  63.7  75.3

Kita dapat menghitung koefisien kontingensi yang telah dikoreksi.
Karena nilainya sangat mendekati 0, kita menyimpulkan bahwa pemilihan
suara tidak bergantung pada jenis kelamin.


\>contingency(A)


    0.0427225484717

# Beberapa Pengujian Lainnya

Selanjutnya, kita menggunakan analisis varians (uji-F) untuk menguji
apakah tiga sampel data yang berdistribusi normal memiliki nilai
rata-rata yang sama. Metode ini disebut ANOVA (analisis varians). Di
dalam Euler, fungsi yang digunakan adalah varanalysis().


\>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),


    106.545454545

\>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),


    119.111111111

\>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)


    116.3

\>varanalysis(x1,x2,x3)


    0.0138048221371

Ini berarti kita menolak hipotesis bahwa nilai rata-ratanya sama. Kita
melakukan ini dengan probabilitas kesalahan sebesar 1,3%.


Terdapat pula uji median, yang menolak sampel data dengan distribusi
rata-rata yang berbeda dengan cara menguji median dari sampel
gabungan.


\>a=[56,66,68,49,61,53,45,58,54];

\>b=[72,81,51,73,69,78,59,67,65,71,68,71];

\>mediantest(a,b)


    0.0241724220052

Uji lain mengenai kesetaraan adalah uji peringkat. Uji ini jauh lebih
tajam daripada uji median.


\>ranktest(a,b)


    0.00199969612469

Pada contoh berikut, kedua distribusi memiliki nilai rata-rata yang
sama.


\>ranktest(random(1,100),random(1,50)\*3-1)


    0.129608141484

Sekarang, mari kita coba menyimulasikan dua perlakuan, a dan b, yang
diterapkan pada orang-orang yang berbeda.


\>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];

\>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];


Uji signum menentukan apakah a lebih baik daripada b.


\>signtest(a,b)


    0.0546875

Ini adalah kesalahan yang terlalu besar. Kita tidak bisa menolak
anggapan bahwa a sama baiknya dengan b.


Uji Wilcoxon lebih tajam daripada uji ini, namun bergantung pada nilai
kuantitatif dari selisih-selisih yang ada.


\>wilcoxon(a,b)


    0.0296680599405

Mari kita coba dua pengujian lagi menggunakan deret yang dihasilkan.


\>wilcoxon(normal(1,20),normal(1,20)-1)


    0.0068706451766

\>wilcoxon(normal(1,20),normal(1,20))


    0.275145971064

# Bilangan Acak

Berikut ini adalah pengujian untuk pembangkit bilangan acak. Euler
menggunakan pembangkit yang sangat baik, sehingga kita tidak perlu
mengantisipasi adanya masalah.


Pertama, kita menghasilkan sepuluh juta bilangan acak dalam rentang
[0,1].


\>n:=10000000; r:=random(1,n);


Selanjutnya, kita menghitung jarak antara dua angka yang kurang dari
0,05.


\>a:=0.05; d:=differences(nonzeros(r<a));


Terakhir, kita memplot jumlah kemunculan setiap jarak dan
membandingkannya dengan nilai yang diharapkan.


\>m=getmultiplicities(1:100,d); plot2d(m); ...  
\>     plot2d("n\*(1-a)^(x-1)\*a^2",color=red,\>add):


![images/Statistika-028.png](images/Statistika-028.png)

Hapus data.


\>remvalue n;


# Pengantar bagi Pengguna R Project

Jelas bahwa EMT tidak bersaing dengan R sebagai perangkat lunak
statistik. Namun, EMT juga menyediakan berbagai prosedur dan fungsi
statistik, sehingga dapat memenuhi kebutuhan dasar. Terlebih lagi, EMT
dilengkapi dengan paket komputasi numerik serta sistem aljabar
komputer.


Catatan ini ditujukan bagi Anda yang sudah familier dengan R, namun
perlu memahami perbedaan sintaks antara EMT dan R. Kami berupaya
memberikan gambaran mengenai berbagai aspek—baik yang tampak jelas
maupun yang tidak—yang perlu Anda ketahui.


Selain itu, kami juga akan membahas cara untuk melakukan pertukaran
data di antara kedua sistem tersebut.


Perlu dicatat bahwa ini merupakan pekerjaan yang masih dalam proses.


# Sintaks Dasar

Hal pertama yang dipelajari dalam R adalah cara membuat vektor. Dalam
EMT, perbedaan utamanya adalah operator `:` dapat menerima nilai
langkah (*step size*). Selain itu, operator ini memiliki tingkat
prioritas (*binding power*) yang rendah.


\>n=10; 0:n/20:n-1


    [0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,
    7,  7.5,  8,  8.5,  9]

Fungsi c() tidak ada. Anda dapat menggunakan vektor untuk
menggabungkan berbagai elemen.


Contoh berikut—seperti banyak contoh lainnya—diambil dari dokumen
"Introduction to R" yang disertakan dalam proyek R. Jika Anda membaca
dokumen PDF tersebut, Anda akan mendapati bahwa tutorial ini mengikuti
alur yang sama dengan dokumen tersebut.


\>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]


    [10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]

Operator titik dua dengan ukuran langkah di EMT digantikan oleh fungsi
seq() di R. Kita dapat menuliskan fungsi ini di EMT.


\>function seq(a,b,c) := a:b:c; ...  
\>   seq(0,-0.1,-1)


    [0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]

Fungsi `rep()` dalam R tidak tersedia di EMT. Untuk input berupa
vektor, fungsi tersebut dapat ditulis sebagai berikut.


\>function rep(x:vector,n:index) := flatten(dup(x,n)); ...  
\>   rep(x,2)


    [10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]

Perhatikan bahwa "=" atau ":=" digunakan untuk penugasan. Operator
"-&gt;" digunakan untuk satuan dalam EMT.


\>125km -\> " miles"


    77.6713990297 miles

The "&lt;-" operator for assignment is misleading anyway, and not a good idea of R. The following
will compare a and -4 in EMT.


\>a=2; a<-4


    0

Dalam R, "a&lt;-4&lt;3" dapat dijalankan, tetapi "a&lt;-4&lt;-3" tidak. Saya juga
menjumpai ambiguitas serupa di EMT, namun perlahan-lahan saya berupaya
menghilangkannya.


EMT maupun R memiliki vektor bertipe boolean. Akan tetapi, dalam EMT,
angka 0 dan 1 digunakan untuk merepresentasikan nilai *false* (salah)
dan *true* (benar). Meski demikian, dalam R, nilai *true* dan *false*
tetap dapat digunakan dalam operasi aritmetika biasa, sama seperti di
EMT.


\>x<5, %\*x


    [0,  0,  1,  0,  0]
    [0,  0,  3.1,  0,  0]

EMT memunculkan galat atau menghasilkan NAN, bergantung pada flag
"errors".


\>errors off; 0/0, isNAN(sqrt(-1)), errors on;


    NAN
    1

String dalam R dan EMT bersifat serupa. Keduanya menggunakan
penyandian lokal (locale), bukan Unicode.


Dalam R, tersedia paket-paket untuk menangani Unicode. Di EMT, sebuah
string dapat berupa string Unicode. String Unicode dapat dikonversi ke
penyandian lokal, dan sebaliknya. Selain itu, format u"..." dapat
memuat entitas HTML.


\>u"&#169; Ren&eacut; Grothmann"


    Â© RenÃ© Grothmann

Tampilan berikut mungkin tidak muncul dengan benar di sistem Anda
sebagai huruf A dengan titik dan garis di atasnya. Hal ini bergantung
pada jenis huruf (font) yang Anda gunakan.


\>chartoutf([480])


    Ç 

Penggabungan string dilakukan dengan menggunakan "+" atau "|".
Penggabungan ini dapat menyertakan angka, yang akan ditampilkan sesuai
format saat ini.


\>"pi = "+pi


    pi = 3.14159265359

# Pengindeksan

Dalam banyak kasus, cara kerjanya akan sama seperti di R.


Namun, EMT akan menafsirkan indeks negatif sebagai posisi yang
dihitung dari bagian belakang vektor, sedangkan di R, `x[n]`
ditafsirkan sebagai `x` tanpa elemen ke-n.


\>x, x[1:3], x[-2]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [10.4,  5.6,  3.1]
    6.4

Perilaku seperti di R dapat dicapai dalam EMT dengan menggunakan
drop().


\>drop(x,2)


    [10.4,  3.1,  6.4,  21.7]

Dalam EMT, vektor logika tidak diperlakukan secara berbeda saat
digunakan sebagai indeks, berbeda dengan di R. Di EMT, Anda perlu
mengekstrak elemen-elemen yang bukan nol terlebih dahulu.


\>x, x\>5, x[nonzeros(x\>5)]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [1,  1,  0,  1,  1]
    [10.4,  5.6,  6.4,  21.7]

Sama seperti di R, vektor indeks dapat memuat pengulangan.


\>x[[1,2,2,1]]


    [10.4,  5.6,  5.6,  10.4]

Namun, pemberian nama untuk indeks tidak dimungkinkan dalam EMT. Bagi
sebuah paket statistik, hal ini sering kali diperlukan untuk
mempermudah akses ke elemen-elemen vektor.


Untuk meniru perilaku tersebut, kita dapat mendefinisikan suatu fungsi
seperti berikut ini.


\>function sel (v,i,s) := v[indexof(s,i)]; ...  
\>   s=["first","second","third","fourth"]; sel(x,["first","third"],s)


    
    Trying to overwrite protected function sel!
    Error in:
    function sel (v,i,s) := v[indexof(s,i)]; ... ...
                 ^
    [10.4,  3.1]

# Tipe Data

EMT memiliki lebih banyak tipe data tetap dibandingkan R. Di R,
terdapat vektor yang dapat bertambah ukurannya (dinamis). Anda bisa
membuat vektor numerik kosong `v` lalu memberikan nilai pada elemen
`v[17]`. Hal ini tidak dimungkinkan dalam EMT.


Cara berikut ini agak kurang efisien.


\>v=[]; for i=1 to 10000; v=v|i; end;


EMT kini akan menyusun sebuah vektor dengan menambahkan v dan i ke
dalam stack, lalu menyalin vektor tersebut kembali ke variabel global
v.


Cara yang lebih efisien adalah dengan mendefinisikan vektor tersebut
terlebih dahulu.


\>v=zeros(10000); for i=1 to 10000; v[i]=i; end;


Untuk mengubah tipe data di EMT, Anda dapat menggunakan fungsi seperti
complex().


\>complex(1:4)


    [ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]

Konversi ke string hanya dimungkinkan untuk tipe data dasar. Format
yang ada saat ini digunakan untuk penggabungan string sederhana.
Namun, tersedia fungsi-fungsi seperti print() atau frac().


Untuk vektor, Anda dapat dengan mudah menulis fungsi sendiri.


\>function tostr (v) ...


    s="[";
    loop 1 to length(v);
       s=s+print(v[#],2,0);
       if #<length(v) then s=s+","; endif;
    end;
    return s+"]";
    endfunction
</pre>
\>tostr(linspace(0,1,10))


    [0.00,0.10,0.20,0.30,0.40,0.50,0.60,0.70,0.80,0.90,1.00]

Untuk berkomunikasi dengan Maxima, tersedia fungsi convertmxm() yang
juga dapat digunakan untuk memformat vektor agar dapat ditampilkan.


\>convertmxm(1:10)


    [1,2,3,4,5,6,7,8,9,10]

Untuk LaTeX, perintah `tex` dapat digunakan guna memperoleh perintah
LaTeX tersebut.


\>tex(&[1,2,3])


    \left[ 1 , 2 , 3 \right] 

# Faktor dan Tabel

Dalam pengantar R, terdapat contoh yang menggunakan apa yang disebut
sebagai faktor.


Berikut ini adalah daftar wilayah dari 30 negara bagian.


\>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...  
\>   "qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...  
\>   "sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...  
\>   "sa", "act", "nsw", "vic", "vic", "act"];


Asumsikan kita memiliki pendapatan yang bersesuaian di setiap negara
bagian.


\>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...  
\>   61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...  
\>   59, 46, 58, 43];


Selanjutnya, kita ingin menghitung rata-rata pendapatan di berbagai
wilayah. Sebagai program statistik, R menyediakan fungsi `factor()`
dan `tapply()` untuk keperluan ini.


EMT dapat melakukan hal tersebut dengan cara mencari indeks wilayah
dalam daftar wilayah yang unik.


\>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Pada titik tersebut, kita dapat menulis fungsi perulangan sendiri
untuk melakukan berbagai hal bagi satu faktor saja.


Atau, kita bisa meniru fungsi tapply() dengan cara berikut.


\>function map tappl (i; f$:call, cat, x) ...


    u=sort(unique(cat));
    f=indexof(u,cat);
    return f$(x[nonzeros(f==indexof(u,i))]);
    endfunction
</pre>
Cara ini agak tidak efisien karena menghitung wilayah unik untuk
setiap i, tetapi metode ini berhasil.


\>tappl(auterr,"mean",austates,incomes)


    [44.5,  57.3333333333,  55.5,  53.6,  55,  60.5,  56,  52.25]

Perhatikan bahwa hal ini berlaku untuk setiap vektor wilayah.


\>tappl(["act","nsw"],"mean",austates,incomes)


    [44.5,  57.3333333333]

Dalam paket statistik EMT, tabel didefinisikan dengan cara yang sama
seperti di R. Fungsi readtable() dan writetable() dapat digunakan
untuk keperluan input dan output.


Dengan demikian, kita dapat menampilkan rata-rata pendapatan negara
bagian di wilayah-wilayah tersebut dengan format yang mudah dipahami.


\>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

Kita juga bisa mencoba meniru perilaku R sepenuhnya.


Faktor-faktor tersebut sebaiknya disimpan dalam suatu koleksi bersama
dengan tipe dan kategorinya (dalam contoh kita, yaitu negara bagian
dan wilayah). Untuk EMT, kita menambahkan indeks yang telah dihitung
sebelumnya.


\>function makef (t) ...


    ## Factor data
    ## Returns a collection with data t, unique data, indices.
    ## See: tapply
    u=sort(unique(t));
    return {{t,u,indexofsorted(u,t)}};
    endfunction
</pre>
\>statef=makef(austates);


Kini, elemen ketiga dari koleksi tersebut akan berisi indeks-indeks.


\>statef[3]


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Kini kita dapat meniru `tapply()` dengan cara berikut. Fungsi ini akan
mengembalikan tabel berupa kumpulan data tabel dan judul kolom.


\>function tapply (t:vector,tf,f$:call) ...


    ## Makes a table of data and factors
    ## tf : output of makef()
    ## See: makef
    uf=tf[2]; f=tf[3]; x=zeros(length(uf));
    for i=1 to length(uf);
       ind=nonzeros(f==i);
       if length(ind)==0 then x[i]=NAN;
       else x[i]=f$(t[ind]);
       endif;
    end;
    return {{x,uf}};
    endfunction
</pre>
Kami tidak banyak menambahkan pemeriksaan tipe di sini. Satu-satunya
tindakan pencegahan berkaitan dengan kategori (faktor) yang tidak
memiliki data. Namun, sebaiknya periksa apakah panjang `t` sudah tepat
dan apakah koleksi `tf` sudah benar.


Tabel ini dapat dicetak sebagai tabel menggunakan `writetable()`.


\>writetable(tapply(incomes,statef,"mean"),wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

# Array

EMT hanya memiliki array dua dimensi. Tipe data ini disebut sebagai
matriks. Meskipun demikian, fungsi untuk dimensi yang lebih
tinggi—atau pustaka C untuk keperluan tersebut—dapat dibuat dengan
mudah.


R mendukung lebih dari dua dimensi. Dalam R, array merupakan vektor
yang dilengkapi dengan kolom dimensi.


Di EMT, vektor adalah matriks yang terdiri dari satu baris. Vektor
tersebut dapat diubah menjadi matriks menggunakan fungsi `redim()`.


\>shortformat; X=redim(1:20,4,5)


            1         2         3         4         5 
            6         7         8         9        10 
           11        12        13        14        15 
           16        17        18        19        20 

Ekstraksi baris dan kolom, atau submatriks, sangat mirip dengan yang
ada di R.


\>X[,2:3]


            2         3 
            7         8 
           12        13 
           17        18 

Akan tetapi, di R, kita dapat menetapkan suatu nilai pada daftar
indeks tertentu dari sebuah vektor. Hal yang sama di EMT hanya dapat
dilakukan dengan menggunakan perulangan (loop).


\>function setmatrixvalue (M, i, j, v) ...


    loop 1 to max(length(i),length(j),length(v))
       M[i{#},j{#}] = v{#};
    end;
    endfunction
</pre>
Kami menunjukkan hal ini untuk memperlihatkan bahwa matriks diteruskan
melalui referensi (passed by reference) di dalam EMT. Jika Anda tidak
ingin mengubah matriks asli M, Anda perlu menyalinnya di dalam fungsi
tersebut.


\>setmatrixvalue(X,1:3,3:-1:1,0); X,


            1         2         0         4         5 
            6         0         8         9        10 
            0        12        13        14        15 
           16        17        18        19        20 

Dalam EMT, perkalian luar (outer product) hanya dapat dilakukan
antarvektor. Hal ini terjadi secara otomatis karena penggunaan bahasa
matriks. Salah satu vektor harus berupa vektor kolom, sedangkan vektor
lainnya harus berupa vektor baris.


\>(1:5)\*(1:5)'


            1         2         3         4         5 
            2         4         6         8        10 
            3         6         9        12        15 
            4         8        12        16        20 
            5        10        15        20        25 

Dalam dokumen PDF pengantar untuk R, terdapat sebuah contoh yang
menghitung distribusi dari $ab-cd$, dengan $a, b, c,$ dan $d$ dipilih
secara acak dari rentang 0 hingga $n$. Solusi dalam R adalah dengan
membentuk matriks berdimensi 4, lalu menjalankan fungsi `table()` pada
matriks tersebut.


Tentu saja, hal ini bisa dicapai dengan menggunakan perulangan
(*loop*). Namun, perulangan tidak efisien, baik dalam EMT maupun R.
Dalam EMT, kita bisa menulis perulangan tersebut dalam bahasa C, yang
akan menjadi solusi tercepat.


Akan tetapi, kita ingin meniru cara kerja R. Untuk itu, kita perlu
meratakan (*flatten*) hasil perkalian $ab$ dan menyusunnya ke dalam
sebuah matriks yang merepresentasikan $ab-cd$.


\>a=0:6; b=a'; p=flatten(a\*b); q=flatten(p-p'); ...  
\>   u=sort(unique(q)); f=getmultiplicities(u,q); ...  
\>   statplot(u,f,"h"):


![images/Statistika-029.png](images/Statistika-029.png)

Selain multiplisitas eksak, EMT dapat menghitung frekuensi dalam
vektor.


\>getfrequencies(q,-50:10:50)


    [0,  23,  132,  316,  602,  801,  333,  141,  53,  0]

Cara termudah untuk memplot ini sebagai suatu distribusi adalah
sebagai berikut.


\>plot2d(q,distribution=11):


![images/Statistika-030.png](images/Statistika-030.png)

Namun, kita juga bisa menghitung jumlahnya terlebih dahulu untuk
interval-interval tertentu. Tentu saja, proses ini secara internal
menggunakan fungsi `getfrequencies()`.


Karena fungsi `histo()` menghasilkan frekuensi, kita perlu melakukan
penskalaan agar integral di bawah grafik batang tersebut bernilai 1.


\>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...  
\>   plot2d(x,y,\>bar,style="/"):


![images/Statistika-031.png](images/Statistika-031.png)

# Daftar

EMT memiliki dua jenis daftar. Salah satunya adalah daftar global yang
bersifat dapat diubah (mutable), sedangkan jenis lainnya adalah tipe
daftar yang bersifat tidak dapat diubah (immutable). Dalam konteks
ini, kita tidak akan membahas daftar global.


Tipe daftar yang tidak dapat diubah ini disebut sebagai *collection*
(koleksi) dalam EMT. Koleksi ini berperan layaknya sebuah struktur
(*structure*) dalam bahasa C, namun elemen-elemen di dalamnya hanya
diberi nomor, bukan nama.


\>L={{"Fred","Flintstone",40,[1990,1992]}}


    Fred
    Flintstone
    40
    [1990,  1992]

Saat ini elemen-elemen tersebut tidak memiliki nama, meskipun nama
dapat ditetapkan untuk tujuan khusus. Elemen-elemen ini diakses
menggunakan angka.


\>(L[4])[2]


    1992

# Input dan Output Berkas (Membaca dan Menulis Data)

Sering kali Anda perlu mengimpor matriks data dari sumber lain ke
dalam EMT. Tutorial ini menjelaskan berbagai cara untuk melakukannya.
Fungsi sederhana yang dapat digunakan adalah `writematrix()` dan
`readmatrix()`.


Mari kita peragakan cara membaca dan menulis vektor bilangan riil ke
dalam sebuah berkas.


\>a=random(1,100); mean(a), dev(a),


    0.49815
    0.28037

Untuk menulis data ke dalam sebuah berkas, kita menggunakan fungsi
writematrix().


Karena materi pengantar ini kemungkinan besar berada di direktori yang
tidak memberikan hak akses tulis kepada pengguna, kita akan menulis
data tersebut ke direktori utama (home directory) pengguna. Untuk buku
catatan (notebook) milik Anda sendiri, langkah ini tidak diperlukan
karena berkas data akan ditulis ke dalam direktori yang sama.


\>filename="test.dat";


Sekarang kita menulis vektor kolom a' ke dalam berkas tersebut. Hal
ini menghasilkan satu angka pada setiap baris di dalam berkas
tersebut.


\>writematrix(a',filename);


Untuk membaca data, kita menggunakan readmatrix().


\>a=readmatrix(filename)';


Dan hapus berkas tersebut.


\>fileremove(filename);

\>mean(a), dev(a),


    0.49815
    0.28037

Fungsi writematrix() atau writetable() dapat dikonfigurasi untuk
bahasa lain.


Sebagai contoh, jika Anda menggunakan sistem bahasa Indonesia (di mana
tanda desimal berupa koma), maka file CSV yang diperlukan oleh Excel
Anda harus menggunakan koma sebagai pemisah desimal dan titik koma
(semicolon) sebagai pemisah antar-nilai (sebagai catatan, format
standar CSV biasanya menggunakan koma sebagai pemisah antar-nilai).
File bernama "test.csv" akan muncul di folder Anda saat ini.


\>filename="test.csv"; ...  
\>   writematrix(random(5,3),file=filename,separator=",");


Sekarang Anda dapat membuka file ini secara langsung menggunakan Excel
versi bahasa Indonesia.


\>fileremove(filename);


Terkadang kita memiliki string yang berisi token seperti berikut ini.


\>s1:="f m m f m m m f f f m m f";  ...  
\>   s2:="f f f m m f f";


Untuk melakukan tokenisasi ini, kita mendefinisikan sebuah vektor
token.


\>tok:=["f","m"]


    f
    m

Kemudian, kita dapat menghitung berapa kali setiap token muncul dalam
string tersebut, lalu memasukkan hasilnya ke dalam sebuah tabel.


\>M:=getmultiplicities(tok,strtokens(s1))\_ ...  
\>     getmultiplicities(tok,strtokens(s2));


Buatlah tabel dengan tajuk-tajuk token.


\>writetable(M,labc=tok,labr=1:2,wc=8)


                   f       m
           1       6       7
           2       5       2

Untuk data statis, EMT dapat membaca dan menulis tabel.


\>file="test.dat"; open(file,"w"); ...  
\>   writeln("A,B,C"); writematrix(random(3,3)); ...  
\>   close();


Berkas tersebut tampak seperti ini.


\>printfile(file)


    A,B,C
    0.7003664386138074,0.1875530821001213,0.3262339279660414
    0.5926249243193858,0.1522927283984059,0.368140583062521
    0.8065535209872989,0.7265910840408142,0.7332619844597152
    

Dalam bentuknya yang paling sederhana, fungsi readtable() dapat
membaca data ini dan mengembalikan kumpulan nilai serta baris-baris
judul.


\>L=readtable(file,\>list);


Koleksi ini dapat dicetak ke dalam buku catatan atau ke sebuah berkas
menggunakan writetable().


\>writetable(L,wc=10,dc=5)


             A         B         C
       0.70037   0.18755   0.32623
       0.59262   0.15229   0.36814
       0.80655   0.72659   0.73326

Matriks nilai merupakan elemen pertama dari L. Perlu dicatat bahwa
mean() dalam EMT menghitung nilai rata-rata dari baris-baris suatu
matriks.


\>mean(L[1])


      0.40472 
      0.37102 
      0.75547 

# Berkas CSV

Pertama, mari kita tulis sebuah matriks ke dalam suatu berkas. Untuk
keluarannya, kita membuat sebuah berkas di direktori kerja saat ini.


\>file="test.csv";  ...  
\>   M=random(3,3); writematrix(M,file);


Berikut adalah isi dari berkas ini.


\>printfile(file)


    0.8221197733097619,0.821531098722547,0.7771240608094004
    0.8482947121863489,0.3237767724883862,0.6501422353377985
    0.1482301827518109,0.3297459716109594,0.6261901074210923
    

File CSV ini dapat dibuka di Excel pada sistem berbahasa Inggris
dengan cara mengeklik ganda. Jika Anda menerima file semacam ini pada
sistem berbahasa Jerman, Anda perlu mengimpor datanya ke dalam Excel
dengan memperhatikan penggunaan titik sebagai pemisah desimal.


Namun, titik desimal juga merupakan format standar untuk EMT. Anda
dapat membaca matriks dari sebuah file menggunakan fungsi
`readmatrix()`.


\>readmatrix(file)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Dimungkinkan untuk menulis beberapa matriks ke dalam satu berkas.
Perintah open() dapat membuka berkas untuk keperluan penulisan dengan
menggunakan parameter "w". Secara bawaan, parameter yang digunakan
adalah "r" untuk keperluan pembacaan.


\>open(file,"w"); writematrix(M); writematrix(M'); close();


Matriks-matriks tersebut dipisahkan oleh satu baris kosong. Untuk
membaca matriks-matriks tersebut, buka berkasnya lalu panggil
`readmatrix()` beberapa kali.


\>open(file); A=readmatrix(); B=readmatrix(); A==B, close();


            1         0         0 
            0         1         0 
            0         0         1 

Di Excel atau perangkat lunak lembar kerja serupa, Anda dapat
mengekspor matriks sebagai CSV (nilai yang dipisahkan koma). Pada
Excel 2007, gunakan opsi "save as" (simpan sebagai) lalu pilih "other
formats" (format lain), kemudian pilih "CSV". Pastikan tabel yang ada
saat ini hanya berisi data yang ingin Anda ekspor.


Berikut adalah contohnya.


\>printfile("excel-data.csv")


    0;1000;1000
    1;1051,271096;1072,508181
    2;1105,170918;1150,273799
    3;1161,834243;1233,67806
    4;1221,402758;1323,129812
    5;1284,025417;1419,067549
    6;1349,858808;1521,961556
    7;1419,067549;1632,31622
    8;1491,824698;1750,6725
    9;1568,312185;1877,610579
    10;1648,721271;2013,752707

Seperti yang Anda lihat, sistem Jerman saya menggunakan titik koma
sebagai pemisah dan koma sebagai penanda desimal. Anda dapat mengubah
pengaturan ini melalui sistem atau di dalam Excel, namun hal tersebut
tidak diperlukan untuk memuat matriks ke dalam EMT.


Cara termudah untuk memuat data ini ke dalam Euler adalah dengan
menggunakan `readmatrix()`. Dengan menambahkan parameter `&gt;comma`,
semua koma akan digantikan oleh titik. Untuk format CSV bahasa
Inggris, Anda cukup mengabaikan parameter tersebut.


\>M=readmatrix("excel-data.csv",\>comma)


            0      1000      1000 
            1    1051.3    1072.5 
            2    1105.2    1150.3 
            3    1161.8    1233.7 
            4    1221.4    1323.1 
            5      1284    1419.1 
            6    1349.9      1522 
            7    1419.1    1632.3 
            8    1491.8    1750.7 
            9    1568.3    1877.6 
           10    1648.7    2013.8 

Mari kita petakan ini.


\>plot2d(M'[1],M'[2:3],\>points,color=[red,green]'):


![images/Statistika-032.png](images/Statistika-032.png)

Terdapat cara yang lebih mendasar untuk membaca data dari sebuah
berkas. Anda dapat membuka berkas tersebut dan membaca angka-angka di
dalamnya baris demi baris. Fungsi `getvectorline()` akan membaca
angka-angka dari suatu baris data. Secara bawaan, fungsi ini
mengharapkan penggunaan titik sebagai pemisah desimal. Namun, Anda
juga dapat menggunakan koma sebagai pemisah desimal dengan memanggil
`setdecimaldot(",")` sebelum menggunakan fungsi tersebut.


Fungsi berikut ini merupakan contoh untuk hal tersebut. Fungsi ini
akan berhenti saat mencapai akhir berkas atau saat menemukan baris
kosong.


\>function myload (file) ...


    open(file);
    M=[];
    repeat
       until eof();
       v=getvectorline(3);
       if length(v)>0 then M=M_v; else break; endif;
    end;
    return M;
    close(file);
    endfunction
</pre>
\>myload(file)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Dimungkinkan juga untuk membaca semua angka dalam berkas tersebut
menggunakan getvector().


\>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Dengan demikian, sangat mudah untuk menyimpan vektor nilai—dengan satu
nilai pada setiap baris—serta membaca kembali vektor tersebut.


\>v=random(1000); mean(v)


    0.50303

\>writematrix(v',file); mean(readmatrix(file)')


    0.50303

# Menggunakan Tabel

Tabel dapat digunakan untuk membaca atau menulis data numerik. Sebagai
contoh, kita menulis tabel yang dilengkapi dengan judul baris dan
kolom ke dalam sebuah berkas.


\>file="test.tab"; M=random(3,3);  ...  
\>   open(file,"w");  ...  
\>   writetable(M,separator=",",labc=["one","two","three"]);  ...  
\>   close(); ...  
\>   printfile(file)


    one,two,three
          0.09,      0.39,      0.86
          0.39,      0.86,      0.71
           0.2,      0.02,      0.83

Ini dapat diimpor ke dalam Excel.


Untuk membaca file tersebut di EMT, kita menggunakan readtable().


\>{M,headings}=readtable(file,\>clabs); ...  
\>   writetable(M,labc=headings)


           one       two     three
          0.09      0.39      0.86
          0.39      0.86      0.71
           0.2      0.02      0.83

# Menganalisis Baris

Anda bahkan bisa mengevaluasi setiap baris secara manual. Misalkan
kita memiliki baris dengan format seperti berikut.


\>line="2020-11-03,Tue,1'114.05"


    2020-11-03,Tue,1'114.05

Pertama, kita bisa melakukan tokenisasi pada baris tersebut.


\>vt=strtokens(line)


    2020-11-03
    Tue
    1'114.05

Kemudian, kita dapat mengevaluasi setiap elemen dari lini tersebut
menggunakan evaluasi yang tepat.


\>day(vt[1]),  ...  
\>   indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])),  ...  
\>   strrepl(vt[3],"'","")()


    7.3816e+05
    2
    1114

Dengan menggunakan ekspresi reguler (regular expression), kita dapat
mengekstrak hampir semua informasi dari suatu baris data.


Misalkan kita memiliki baris berikut dari sebuah dokumen HTML.


\>line="<tr\><td\>1145.45</td\><td\>5.6</td\><td\>-4.5</td\><tr\>"


    &lt;tr&gt;&lt;td&gt;1145.45&lt;/td&gt;&lt;td&gt;5.6&lt;/td&gt;&lt;td&gt;-4.5&lt;/td&gt;&lt;tr&gt;

Untuk mengekstrak ini, kita menggunakan ekspresi reguler (regular
expression) yang mencari:


 - kurung penutup &gt;,  
 - rangkaian karakter apa pun yang tidak memuat kurung, dengan  

sub-pencocokan "(...)",


 - kurung pembuka dan kurung penutup menggunakan solusi terpendek,


 - sekali lagi, rangkaian karakter apa pun yang tidak memuat kurung,


 - serta kurung pembuka &lt;.


Ekspresi reguler memang agak sulit dipelajari, tetapi sangat ampuh.


\>{pos,s,vt}=strxfind(line,"\>([^<\>]+)<.+?\>([^<\>]+)<");


Hasilnya adalah posisi kecocokan, untaian teks yang cocok, serta
vektor untaian teks untuk kecocokan bagian (sub-match).


\>for k=1:length(vt); vt[k](), end;


    1145.5
    5.6

Berikut adalah sebuah fungsi yang membaca semua item numerik di antara
&lt;td&gt; dan &lt;/td&gt;.


\>function readtd (line) ...


    v=[]; cp=0;
    repeat
       {pos,s,vt}=strxfind(line,"<td.*?>(.+?)</td>",cp);
       until pos==0;
       if length(vt)>0 then v=v|vt[1]; endif;
       cp=pos+strlen(s);
    end;
    return v;
    endfunction
</pre>
\>readtd(line+"<td\>non-numerical</td\>")


    1145.45
    5.6
    -4.5
    non-numerical

# Membaca dari Web

Situs web atau berkas dengan URL tertentu dapat dibuka di EMT dan
dibaca baris demi baris.


Dalam contoh ini, kita membaca versi terkini dari situs EMT. Kita
menggunakan ekspresi reguler (regular expression) untuk mencari teks
"Version ..." di dalam sebuah judul.


\>function readversion () ...


    urlopen("http://www.euler-math-toolbox.de/Programs/Changes.html");
    repeat
      until urleof();
      s=urlgetline();
      k=strfind(s,"Version ",1);
      if k>0 then substring(s,k,strfind(s,"<",k)-1), break; endif;
    end;
    urlclose();
    endfunction
</pre>
\>readversion


    Version 2024-01-12

# Input dan Output Variabel

Anda dapat menulis variabel dalam bentuk definisi Euler ke dalam
sebuah berkas atau ke baris perintah.


\>writevar(pi,"mypi");


    mypi = 3.141592653589793;

Untuk keperluan pengujian, kami membuat berkas Euler di direktori
kerja EMT.


\>file="test.e"; ...  
\>   writevar(random(2,2),"M",file); ...  
\>   printfile(file,3)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];

Sekarang kita dapat memuat berkas tersebut. Berkas ini akan
mendefinisikan matriks M.


\>load(file); show M,


    M = 
      0.59918   0.79603 
      0.51672   0.29967 

Omong-omong, jika writevar() digunakan pada suatu variabel, fungsi
tersebut akan mencetak definisi variabel beserta nama variabel
tersebut.


\>writevar(M); writevar(inch$)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];
    inch$ = 0.0254;

Kita juga dapat membuka berkas baru atau menambahkan data ke berkas
yang sudah ada. Dalam contoh ini, kita menambahkan data ke berkas yang
telah dibuat sebelumnya.


\>open(file,"a"); ...  
\>   writevar(random(2,2),"M1"); ...  
\>   writevar(random(3,1),"M2"); ...  
\>   close();

\>load(file); show M1; show M2;


    M1 = 
      0.30287   0.15372 
       0.7504   0.75401 
    M2 = 
      0.27213 
     0.053211 
      0.70249 

Untuk menghapus berkas apa pun, gunakan fileremove().


\>fileremove(file);


Vektor baris di dalam sebuah berkas tidak memerlukan koma jika setiap
angka diletakkan pada baris baru. Mari kita buat berkas semacam itu
dengan menuliskan setiap baris satu per satu menggunakan writeln().


\>open(file,"w"); writeln("M = ["); ...  
\>   for i=1 to 5; writeln(""+random()); end; ...  
\>   writeln("];"); close(); ...  
\>   printfile(file)


    M = [
    0.344851384551
    0.0807510017715
    0.876519562911
    0.754157709472
    0.688392638934
    ];

\>load(file); M


    [0.34485,  0.080751,  0.87652,  0.75416,  0.68839]

# Contoh soal

## Soal 1: Statistika Deskriptif Data Berkelompok & Distribusi Normal

Sebuah survei dilakukan terhadap 200 mahasiswa untuk mengetahui lama
waktu belajar mandiri mereka (dalam jam) selama satu minggu. Diperoleh
data distribusi frekuensi berkelompok dengan batas-batas kelas r =
10.5 : 3 : 28.5 dan frekuensi masing-masing kelas secara berurutan
adalah v = [12, 28, 45, 56, 37, 22].


1. Susunlah data tersebut ke dalam bentuk tabel yang memuat kolom
Batas Bawah (BB), Batas Atas (BA), dan Frekuensi (Frek) menggunakan
perintah writetable.


2. Tentukan nilai titik tengah setiap kelas interval menggunakan
fungsi fold, lalu hitung rata-rata ($m$) dan simpangan baku ($d$)
sampel tersebut menggunakan meandev.


3. Gambarkan histogram data berkelompok tersebut beserta kurva
distribusi normal teoretisnya dalam satu grafik (add=1).


4. Jika waktu belajar mahasiswa diasumsikan berdistribusi normal
dengan rata-rata dan simpangan baku dari hasil perhitungan di atas,
hitunglah peluang seorang mahasiswa yang dipilih secara acak memiliki
waktu belajar lebih dari 24 jam dalam seminggu!


Penyelesaian:


\>r = 10.5:3:28.5;

\>v = [12, 28, 45, 56, 37, 22];


1. Membuat dan menampilkan tabel


\>T := r[1:6]' | r[2:7]' | v';

\>writetable(T, labc=["BB", "BA", "Frek"])


            BB        BA      Frek
          10.5      13.5        12
          13.5      16.5        28
          16.5      19.5        45
          19.5      22.5        56
          22.5      25.5        37
          25.5      28.5        22

2. Titik tengah, rata-rata, dan simpangan baku


\>M = fold(r, [0.5, 0.5]);

\>{m, d} = meandev(M, v); m, d,


    20.16
    4.1144920982

3. Plot histogram dan kurva normal (lebar kelas = 3)


\>plot2d(r, v, a=8, b=32, c=0, d=65, bar=1, style="\\/");

\>plot2d("qnormal(x,m,d)\*sum(v)\*3", xmin=min(r), xmax=max(r), thickness=3, add=1):


![images/Statistika-033.png](images/Statistika-033.png)

4. Peluang X &gt; 24


\>1 - normaldis(24, m, d)


    0.175336027346

Kesimpulan: 


Berdasarkan hasil pengolahan data berkelompok dari 200 mahasiswa
menggunakan Euler Math Toolbox, diperoleh rata-rata lama waktu belajar
mandiri mahasiswa adalah 20,16 jam per minggu dengan simpangan baku
sebesar 4,11 jam (tepatnya 4,1145). Visualisasi histogram yang
dipadukan dengan kurva distribusi normal teoretis menunjukkan bahwa
sebaran data waktu belajar mahasiswa memusat di sekitar kelas interval
19,5–22,5 dan mengikuti pola sebaran yang mendekati distribusi normal.
Selanjutnya, dengan menggunakan fungsi distribusi kumulatif normal
(normaldis), diperoleh peluang seorang mahasiswa yang dipilih secara
acak memiliki waktu belajar lebih dari 24 jam dalam seminggu adalah
sebesar 0,1753 (tepatnya 0,175336) atau sekitar 17,53%, yang
menunjukkan bahwa hanya sebagian kecil mahasiswa yang belajar mandiri
melebihi 24 jam per minggu.


## Soal 2: Regresi Linear, Korelasi, dan Uji Hipotesis (ANOVA)

Permasalahan:


Seorang peneliti ingin melihat hubungan antara biaya promosi (dalam
juta rupiah) terhadap hasil penjualan (dalam unit) pada 10 cabang toko
yang berbeda. Data yang diperoleh adalah sebagai berikut:


Biaya Promosi (x): [2, 3, 5, 4, 6, 8, 7, 9, 10, 11]


Hasil Penjualan (y): [25, 31, 45, 38, 52, 68, 60, 74, 80, 88]


1. Tentukan persamaan garis regresi linear


$$\hat{y} = a + bx$$

menggunakan fungsi polyfit.


2. Buatlah scatter plot dari pasangan data (x, y) yang dilengkapi
dengan garis regresi linearnya dalam satu bidang gambar.


3. Hitunglah koefisien korelasi Pearson (correl) dan korelasi
peringkat Spearman (rankcorrel) untuk mengukur seberapa kuat hubungan
antara biaya promosi dan hasil penjualan.


4. Selain itu, peneliti juga membandingkan rata-rata penjualan harian
di 3 cabang utama:


Cabang A: [78, 82, 85, 79, 80, 84]


Cabang B: [70, 74, 72, 68, 75, 71]


Cabang C: [88, 91, 86, 89, 92, 90]


Lakukan uji ANOVA satu arah menggunakan fungsi varanalysis untuk
menentukan apakah terdapat perbedaan rata-rata penjualan yang
signifikan di antara ketiga cabang tersebut pada taraf signifikansi a
= 0.05.


\>x = [2, 3, 5, 4, 6, 8, 7, 9, 10, 11];

\>y = [25, 31, 45, 38, 52, 68, 60, 74, 80, 88];


1. Koefisien regresi linear [a, b] untuk a + b*x


\>p = polyfit(x, y, 1)


    [10.1273,  7.07273]

2. Scatter plot dan garis regresi


\>plot2d(x, y, \>points, xl="Biaya Promosi", yl="Hasil Penjualan");

\>plot2d("evalpoly(x,p)", color=red, thickness=2, \>add):


![images/Statistika-035.png](images/Statistika-035.png)

3. Korelasi Pearson &amp; Rank Spearman


\>correl(x, y), rankcorrel(x, y),


    0.999520130286
    1

4. Uji ANOVA (varanalysis)


\>cabA = [78, 82, 85, 79, 80, 84];

\>cabB = [70, 74, 72, 68, 75, 71];

\>cabC = [88, 91, 86, 89, 92, 90];

\>varanalysis(cabA, cabB, cabC)


    1.79734715999e-08

Kesimpulan:


Berdasarkan hasil analisis regresi linear, korelasi, dan uji ANOVA
satu arah menggunakan Euler Math Toolbox, diperoleh persamaan garis
regresi


$$\hat{y} = 10,1273 + 7,0727x,$$

yang berarti setiap kenaikan biaya promosi sebesar 1 juta rupiah
diprediksi meningkatkan hasil penjualan rata-rata sekitar 7,07 unit.
Hubungan antara biaya promosi dan hasil penjualan terbukti sangat kuat
dan positif, ditunjukkan oleh koefisien korelasi Pearson sebesar
0,9995 (tepatnya 0,999520130286) dan korelasi peringkat Spearman
sebesar 1, serta titik-titik data pada scatter plot yang tampak
mengikuti garis regresi secara linear. Sementara itu, hasil uji ANOVA
satu arah (varanalysis) terhadap data penjualan di tiga cabang
menghasilkan nilai p-value sebesar


$$1,7973 \times 10^{-8}$$

(lebih kecil dari a = 0,05), sehingga hipotesis nol ditolak dan
disimpulkan terdapat perbedaan rata-rata penjualan yang signifikan di
antara Cabang A, Cabang B, dan Cabang C.


