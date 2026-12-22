# snow

### 📋 Challenge Description

- **Category: Steganography**
- **Difficulty: Easy**

Foto musim dingin menyimpan rahasia. Coba juga periksa catatan kecil yang menyertainya.

---

Oke kita diberikan file `note.txt` dan `snow.jpg` , berikut isi dari file `note.txt` :

```
Salju menutupi banyak hal, tapi bukan semuanya hilang.
Perhatikan foto musim dingin — mungkin ada sesuatu yang tersembunyi di balik lapisan putih.
pass: snowflake

```

Isi dari file `snow.jpg` 

![snow.jpg](Image/snow.jpg)

Terdapat hal yang aneh pada file `note.txt` di mana ada ada banyak sekali space kosong, karena chall ini kategorinya steganography bisa saja space kosong tersebut mengarah pada **steganography white space** yang menyembunyikan pesan di dalam file txt dengan menambahkan tab dan space di akhir tiap baris. Untuk mengextract pesan tersembunyi tersebut kita bisa menggunakan tools **`stegsnow` .**

```bash
┌──(naren㉿NarenTzy)-[~/ctf/fgte/steg/snow]
└─$ stegsnow -C -p snowflake note.txt
frozzen_99_❄️⛄
```

Terdapat pesan `frozzen_99_❄️⛄` yang sepertinya adalah passphrase untuk mengextract data tersembunyi di dalam file `snow.jpg` . Langsung saja kita extract menggunakan passphrase tersebut.

```bash
┌──(naren㉿NarenTzy)-[~/ctf/fgte/steg/snow]
└─$ steghide extract -sf snow.jpg -p 'frozzen_99_❄<fe0f>⛄'
the file "flag.txt" does already exist. overwrite ? (y/n) y
wrote extracted data to "flag.txt".
```

Oke terdapat file `flag.txt` , kita coba lihat file tersebut.

```bash
┌──(naren㉿NarenTzy)-[~/ctf/fgte/steg/snow]
└─$ cat flag.txt
❄⛄❄❄❄⛄⛄❄❄⛄❄❄⛄⛄❄❄❄⛄❄❄❄❄❄⛄❄⛄❄❄❄⛄⛄⛄❄⛄⛄⛄⛄❄⛄⛄❄⛄⛄⛄❄⛄⛄⛄❄⛄⛄❄⛄❄❄⛄❄⛄⛄❄⛄⛄⛄❄❄⛄⛄⛄❄⛄❄❄❄⛄⛄❄❄⛄❄⛄❄⛄⛄⛄❄❄⛄❄❄⛄❄⛄⛄⛄⛄⛄❄⛄⛄❄⛄❄❄⛄❄⛄⛄⛄❄❄⛄⛄❄⛄❄⛄⛄⛄⛄⛄❄⛄⛄❄⛄❄❄❄❄⛄⛄❄❄⛄❄⛄❄⛄⛄⛄❄❄⛄❄❄⛄⛄❄❄⛄❄⛄❄⛄❄⛄⛄⛄⛄⛄❄❄⛄⛄❄❄⛄❄❄❄⛄⛄❄❄❄❄❄❄⛄⛄❄❄⛄❄❄❄⛄⛄❄⛄❄⛄❄⛄⛄⛄⛄⛄❄⛄
```

Ternyata kita belum mendapatkan flagnya, di sini file tersebut hanya berisi 2 emoji yaitu ❄ dan ⛄ yang bisa saja mengarah ke biner. Kita coba replace emoji ❄ dengan angka 0 dan emoji ⛄ dengan angka 1, setelah itu kita decode from binary menggunakan cyberchef.

![image.png](Image/cyberchef.png)

Format flagnya `FGTE` bukan `FLAG` 

**`FGTE{winter_is_here_2025}`**