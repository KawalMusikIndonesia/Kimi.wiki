#KIMI Platform

KimiPlatform adalah sebuah inisiatif untuk membuat arsitektur bagi pelaporan penggunaan musik di Indonesia. Pemerintah, dibawah koordinasi dari Badan Ekonomi Kreatif (BEKRAF) membuat badan pengawasan LMKN yang akan mengawasi LMK di seluruh Indonesia untuk memberi konsep laporan yang lebih transparan bagi para artis.

Laporan ini merupakan bagian dari hak artis yang dikenal sebagai performing rights. Saat sebuah restoran memutar lagu, maka restoran tersebut harus membayar performing rights kepada si artis. Biasanya performing rights tersebut dibayarkan kepada KCI, namun sekarang akan dibayarkan melalui LMK yg tersebar di seluruh Indonesia. Restoran biasanya membayar berdasarkan per m2, jumlahnya per tahun. Misalnya pertahun sebuah restoran membayar 1 juta (hanya contoh, tidak tahu bayarnya berapa) -- maka secara teori jumlah itu harus dibagi secara pro-rata kepada semua artis yang lagunya diputar di restoran tersebut.

Tidak mudah untuk melakukan pengecekan secara praktis, lagu apa saja yang sedang diputar. Project ini mencoba untuk membuat sesuatu yang praktis yang bisa dipakai oleh para LMK dan LMKN untuk melakukan pengawasan terhadap lagu yg di putar. Project ini **bukan** project resmi dari BEKRAF, LMKN atau bahkan LMK. Project ini adalah inisiatif dari beberapa orang yg peduli terhadap artis dan musik Indonesia, yg diharapkan bisa membantu membuat musik Indonesia menjadi lebih baik.

##Target

Target dari project ini adalah sebuah tempat website yang bisa diconnect oleh semua orang dan bisa terlihat secara realtime (mudah2an), lagu apa saja yg sedang dimainkan di sebuah tempat. Versi sempurna dari project ini adalah, sang musisi dan composer bisa melihat setiap bulan, berapa banyak uang yg akan didapatkan di bulan itu.

Kemungkinan besar kita tidak akan pernah mencapai versi sempurna, karena kompleksitas dari perhitungan performing rights. Tetapi paling tidak para artis dan composer bisa memiiki acuan website untuk populer atau tidaknya lagu mereka pada suatu saat.

## Arsitektur

Arsitektur dari KIMI platform dibagi menjadi 2 bagian besar:

1. KimiBox
2. KimiServer

KimiBox merupakan box linux kecil (raspberry pi or smaller), yang dipasang di setiap tempat seperti restoran, mall, dll -- yang tugasnya adalah mendengarkan musik yang sedang dimainkan. Posisi yang paling baik dari box ini adalah di dekat speaker. 

Dengan teknik [Acousting Fingerprint](https://en.wikipedia.org/wiki/Acoustic_fingerprint), semua lagu yang didengarkan akan dikenali dan disimpan di dalam database.

Tugas dari KimiBox adalah mengirimkan potongan 6 s/d 10 detik lagu yang didengarkan, dan mengirimkannya ke server. Nanti di server akan langsung dikenali dan disimpan ke dalam database. Hampir semua teknologi yg dibutuhkan sudah tersedia.

##KimiBox

KimiBox akan diimplement dalam raspberry pi, dan dipasang dibanyak tempat. Isinya berupa WheezyOS, dan 2 buah files:

1. ambil_musik.sh
Untuk mendengarkan musik selama 24 jam dan setiap 1 menit mengambil 10 detik lagu yang sedang di putar. Lagu ini kemudian disimpan dalam bentuk mp3, dengan penamaan timestamp_boxnumber.mp3
2. unggah_musik.sh
Untuk melakukan upload file mp3 yg sudah di generate dan diunggah ke server supaya bisa diidentifikasi lagunya.

###ambil_musik.sh

Algoritmanya kira2 seperti ini:

```shell
While true:
 Wait for 1 minutes 
 if not quiet: #mungkin tidak ada suara, atau kita buat threshold 
  Record from mic for 10 sec > write to file 20160305090045_kimi225321.mp3
```

Kenapa harus tunggu 1 menit? Karena lagu itu kira2 3 menit, jadi kalau 1 menit harusnya bisa dapat semua lagu.

Untuk melakukan recording dengan raspberry, bisa di lihat di sini: [Recording dengan Raspberry Pi](http://www.g7smy.co.uk/?p=283)

###unggah_musik.sh

Algoritmanya kira2 seperti ini:

```shell
While true:
 While still have finished files in directory: 
       Upload file to MikiServer
       If Success -> Delete File
```

Untuk MikiBox ini rencananya semua program akan ditulis dengan bash shell, supaya stabil. Sempat tergoda juga untuk pakai Phyton, tapi rasanya bash shell saja.

##KimiServer

KimiServer hanya perlu melakukan 1 hal penting (sisanya program yg lain)

1. proses_mp3.sh
Memproses semua mp3 yg masuk, kemudian melakukan pengecekan kepada server dan mengarsip mp3 tersebut (mungkin untuk kebutuhan audit nantinya)

Dan sisanya yg perlu diinstall adalah:

1. Apache+PHP5
2. KimiDB PostgreSQL (Ngga pernah pakai PostgreSQL, tapi ternyata database acoustID menggunakan Postgre) 
3. Web app untuk melihat data
4. API server untuk data di connect ke tempat lain

###proses_mp3.sh

Algoritmanya kira2 seperti ini: (again, pakai bash shell)

```shell
While true:
 While still mp3 files in the directory
  cek mp3 file dengan acoustID #gunakan program dejavu
  if song_found:
    if different song:
     write all info to KimiDB + timestamp
     put all info to mp3 IDTag file #untuk kebutuhan audit
     archive mp3 file
     delete mp3 file
  else:
    archive mp3 file
    delete mp3 file
```

~~Untuk pengecekan id mp3 file bisa pakai program [Beets](http://www.beets.io)~~

~~Juga, kita perlu mendaftar di website [AcoustID](https://acoustid.org/)~~

UPDATE: ternyata acoustid tidak bisa untuk check partial fingerprint. Jadi kita pindah ke Dejavu. Bisa dilihat di [halaman ini.](https://github.com/KawalMusikIndonesia/Kimi/wiki/Testing-partial-music-recognition-with-Dejavu)