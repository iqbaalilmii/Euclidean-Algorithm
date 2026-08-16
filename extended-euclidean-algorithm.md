# Algoritma Euclidean yang Diperluas (Extended Euclidean Algorithm)

## 1. Pembagian Bersisa (Division Algorithm)

Seperti yang kita pelajari sejak SD, kalau kita bagi satu bilangan bulat dengan bilangan bulat lain (yang tidak nol), kita dapat **hasil bagi** (quotient) plus **sisa** (remainder). Contoh:

$$13/5 = 2 \text{ (hasil bagi)} + 3/5 \text{ (sisa)}$$

Kita bisa tulis ulang pembagian ini murni pakai bilangan bulat, tanpa operasi pembagian:

$$13 = 2(5) + 3$$

Perhatikan, bentuk ini didapat dari bentuk di atasnya dengan mengalikan semuanya dengan pembagi (5).

Cara penulisan pembagian seperti ini disebut **Division Algorithm for Integers**. Lebih formalnya:

> Jika $a$ dan $b$ adalah bilangan bulat positif, maka ada bilangan bulat unik $q$ dan $r$ (keduanya non-negatif) sehingga:
> $$a = qb + r, \quad 0 \le r < b$$
> $q$ disebut hasil bagi, $r$ disebut sisa.

Intinya: setiap pembagian dua bilangan bulat pasti bisa ditulis sebagai *(pembagi × hasil bagi) + sisa*, dan sisa itu selalu lebih kecil dari pembagi.

## 2. FPB (Faktor Persekutuan Terbesar / gcd)

**FPB** dari dua bilangan bulat $a$ dan $b$, ditulis $\gcd(a,b)$, adalah bilangan terbesar yang bisa membagi habis (tanpa sisa) baik $a$ maupun $b$. Contoh:

$$\gcd(15, 5) = 5, \quad \gcd(7, 9) = 1, \quad \gcd(12, 9) = 3, \quad \gcd(81, 57) = 3$$

## 3. Algoritma Euclidean (mencari gcd)

FPB dari dua bilangan bisa dicari dengan menerapkan Division Algorithm berulang kali — inilah yang disebut **Algoritma Euclidean**.

**Caranya:** bagi terus pembagi dengan sisanya, sampai sisanya jadi 0. FPB-nya adalah sisa tak-nol terakhir dalam proses ini.

**Contoh: Mencari gcd(81, 57)**

$$
\begin{aligned}
81 &= 1(57) + 24 \\
57 &= 2(24) + 9 \\
24 &= 2(9) + 6 \\
9 &= 1(6) + 3 \\
6 &= 2(3) + 0
\end{aligned}
$$

Sisa tak-nol terakhir adalah **3**, jadi $\gcd(81,57) = 3$.

**Logikanya kenapa ini bisa bekerja:** setiap baris, kita "menurunkan" masalah ke pasangan bilangan yang lebih kecil, tapi gcd-nya tetap sama. Ini karena kalau $a = qb + r$, maka $\gcd(a,b) = \gcd(b,r)$ — sebab setiap bilangan yang membagi $b$ dan $r$ pasti juga membagi $a$ (karena $a$ adalah kombinasi dari $b$ dan $r$), dan sebaliknya. Jadi kita bisa terus "mengecilkan" soal sampai sisanya 0, dan sisa tak-nol terakhir itulah gcd-nya.

## 4. Identitas Bézout: menulis gcd sebagai kombinasi linear

Fakta penting: kalau $\gcd(a,b) = r$, maka **selalu ada** bilangan bulat $p$ dan $s$ sehingga:

$$p(a) + s(b) = r$$

Ini disebut **Identitas Bézout**. Cara mencari $p$ dan $s$ adalah dengan **membalik langkah-langkah** Algoritma Euclidean tadi (substitusi mundur / back-substitution).

**Contoh (melanjutkan gcd(81,57) = 3):**

Mulai dari baris kedua-dari-akhir:
$$3 = 9 - 1(6)$$

Dari baris sebelumnya, $6 = 24 - 2(9)$, substitusikan:
$$3 = 9 - 1\big(24 - 2(9)\big) = 3(9) - 1(24)$$

Dari baris sebelumnya lagi, $9 = 57 - 2(24)$, substitusikan:
$$3 = 3\big(57 - 2(24)\big) - 1(24) = 3(57) - 7(24)$$

Dari baris paling awal, $24 = 81 - 1(57)$, substitusikan:
$$3 = 3(57) - 7\big(81 - 1(57)\big) = 10(57) - 7(81)$$

Jadi ditemukan $p = -7$ dan $s = 10$, artinya:
$$-7(81) + 10(57) = 3$$

**Masalahnya:** cara substitusi mundur ini agak berantakan/ribet karena kita harus mundur balik satu-satu ke atas. Nah, ada cara yang lebih efisien: **Extended Euclidean Algorithm**. Di sini kita hitung $p$ dan $s$ **sambil maju** (forward), tanpa perlu substitusi mundur sama sekali.

## 5. Kasus Khusus: Mencari Invers Modulo (aplikasi paling umum)

Sebelum masuk ke algoritma umumnya, mari kita lihat dulu satu kasus khusus yang paling sering dipakai — yaitu **mencari invers suatu bilangan modulo n**.

### Latar belakang: kenapa kita butuh invers modular?

Ingat pada sistem kriptografi Hill Cipher, kita harus melakukan aritmetika modulo 26, dan kadang perlu mencari **invers** suatu bilangan mod 26. Ini ternyata sulit (dan tidak selalu ada inversnya).

Kita amati: sebuah bilangan $x$ punya invers mod 26 (yaitu ada bilangan $y$ sehingga $xy \equiv 1 \pmod{26}$) **jika dan hanya jika** $\gcd(x, 26) = 1$.

Tidak ada yang spesial soal angka 26 di sini — ini berlaku umum untuk mod $n$ berapa pun. Jadi:

> $x$ punya invers mod $n$ $\iff$ $\gcd(x, n) = 1$

### Menghubungkan dengan Identitas Bézout

Kita tahu, kalau $\gcd(x, n) = 1$, maka ada bilangan bulat $p$ dan $s$ sehingga:

$$px + sn = 1$$

Ini bisa ditulis ulang menjadi:

$$px = 1 - sn = 1 + (-s)n$$

Yang artinya (dalam notasi modulo):

$$px \equiv 1 \pmod{n}$$

**Inilah kuncinya!** Bentuk $px \equiv 1 \pmod n$ persis definisi "invers". Jadi $p$ (setelah di-mod $n$ kalau perlu, supaya positif) **adalah invers dari $x$ mod $n$**.

Extended Euclidean Algorithm memberi kita cara **efisien** menghitung $p$ ini langsung — tanpa perlu tahu $s$ (nilai $s$ diabaikan saja karena tidak kita perlukan).

## 6. Algoritma Euclidean yang Diperluas — versi khusus cari invers mod n

**Notasi:**
- Langkah-langkah diberi nomor mulai dari step 0.
- Hasil bagi di step $i$ disebut $q_i$.
- Selain menghitung pembagian seperti biasa, di tiap langkah kita juga hitung bilangan bantu $p_i$.

**Aturan hitung $p_i$:**

$$p_0 = 0, \qquad p_1 = 1$$

Untuk langkah selanjutnya, dihitung secara rekursif:

$$p_i = \big(p_{i-2} - p_{i-1} \cdot q_{i-2}\big) \bmod n$$

Proses ini dilanjutkan **satu langkah lebih jauh** dari langkah terakhir Algoritma Euclidean biasa.

**Cara mulai:** algoritma dimulai dengan "membagi" $n$ dengan $x$ (kebalikan dari biasanya — di sini $n$ dulu yang jadi "yang dibagi").

**Cara baca hasil:** Jika sisa tak-nol terakhir terjadi di step $k$, dan sisa itu adalah **1** (artinya $\gcd(x,n)=1$), maka invers dari $x$ adalah $p_{k+2}$. Kalau sisa terakhirnya bukan 1, berarti $x$ **tidak punya invers** mod $n$.

### Contoh: Mencari invers dari 15 mod 26

| Step | Pembagian | Hasil bagi $q_i$ | Perhitungan $p_i$ |
|---|---|---|---|
| 0 | $26 = 1(15) + 11$ | $q_0=1$ | $p_0 = 0$ |
| 1 | $15 = 1(11) + 4$ | $q_1=1$ | $p_1 = 1$ |
| 2 | $11 = 2(4) + 3$ | $q_2=2$ | $p_2 = 0 - 1(1) \bmod 26 = 25$ |
| 3 | $4 = 1(3) + 1$ | $q_3=1$ | $p_3 = 1 - 25(1) \bmod 26 = -24 \bmod 26 = 2$ |
| 4 | $3 = 3(1) + 0$ | $q_4=3$ | $p_4 = 25 - 2(2) \bmod 26 = 21$ |
| 5 | — | — | $p_5 = 2 - 21(1) \bmod 26 = -19 \bmod 26 = 7$ |

Sisa tak-nol terakhir (di step 3) adalah **1** → berarti 15 punya invers mod 26, dan nilainya $p_{3+2} = p_5 = 7$.

**Verifikasi:**
$$15 \times 7 = 105 = 1 + 4(26) \equiv 1 \pmod{26} \checkmark$$

Terbukti benar! Invers dari 15 mod 26 adalah **7**.

## 7. Ringkasan Logika Keseluruhan

1. **Division Algorithm**: dasar dari semua ini — setiap pembagian bisa ditulis $a = qb + r$.
2. **Algoritma Euclidean**: memanfaatkan fakta $\gcd(a,b) = \gcd(b, r)$ untuk mengecilkan masalah terus-menerus sampai sisa = 0. Sisa tak-nol terakhir = gcd.
3. **Identitas Bézout**: gcd selalu bisa ditulis sebagai kombinasi linear $pa + sb = \gcd(a,b)$. Bisa dicari lewat substitusi mundur, tapi caranya ribet.
4. **Extended Euclidean Algorithm**: menghitung $p$ (dan $s$, kalau perlu) **sambil maju**, jadi lebih efisien — tanpa perlu substitusi mundur.
5. **Aplikasi ke invers modular**: kalau $\gcd(x,n)=1$, maka $px \equiv 1 \pmod n$, artinya $p$ adalah invers $x$ mod $n$. Extended Euclidean Algorithm memberi cara cepat menghitung $p$ ini.

**Relevansi buat kripto/CTF:** ini persis fondasi yang dipakai di banyak serangan RSA (misalnya modular inverse untuk menghitung $d$ dari $e$ dan $\phi(n)$), jadi worth dipahami logikanya sampai ke akar-akarnya, bukan cuma dihafal rumusnya.
