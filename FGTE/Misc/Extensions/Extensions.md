# Extensions

### 📋 Challenge Description

- **Category: Misc**
- **Difficulty: Easy**

Saya diberitahu bahwa flag tersebut terbagi menjadi 3 file, tetapi saya tidak dapat mengambilnya dan saya tidak tahu apa yang salah…

---

Diberikan file `extension.zip` , langsung saja kita unzip.

```bash
┌──(naren㉿NarenTzy)-[~/ctf/fgte/misc/Extensions]
└─$ unzip extension.zip
Archive:  extension.zip
  inflating: file1.csv
  inflating: file2.go
  inflating: file3.sh
```

Setelah di-unzip, akan muncul 3 file dengan masing-masing ekstensinya adalah `.csv` , `.go` , `sh` . Kita coba cek tipe asli dari ketiga file tersebut.

```bash
┌──(naren㉿NarenTzy)-[~/ctf/fgte/misc/Extensions]
└─$ file file*
file1.csv: PNG image data, 1024 x 1024, 8-bit/color RGBA, non-interlaced
file2.go:  PDF document, version 1.4, 1 page(s)
file3.sh:  GIF image data, version 89a, 1920 x 1080
```

Ketiga file tersebut ekstensinya salah semua, langsung saja kita perbaiki ekstensi masing-masing 3 file tersebut sesuai dengan tipe aslinya.

```bash
┌──(naren㉿NarenTzy)-[~/ctf/fgte/misc/Extensions]
└─$ mv file1.csv file1.png

┌──(naren㉿NarenTzy)-[~/ctf/fgte/misc/Extensions]
└─$ mv file2.go file2.pdf

┌──(naren㉿NarenTzy)-[~/ctf/fgte/misc/Extensions]
└─$ mv file3.sh file3.gif
```

Setelah kita perbaiki ekstensinya, langsung saja kita buka satu-satu.

`file1.png` :

![image.png](image.png)

`file2.pdf` :

![image.png](image%201.png)

Oke karena file kedua itu file PDF, kita coba `ctrl+a` (select all) barangkali ada strings tersembunyi di file ini dan ada yaitu **`3xp3rt_4t_3x` ,** atau kita pake tools `pdftotext` 

```bash
┌──(naren㉿NarenTzy)-[~/ctf/fgte/misc/Extensions]
└─$ pdftotext file2.pdf -
3xp3rt_4t_3x
```

`file3.gif` :

![image.png](image%202.png)

Oke di file 3 udah kelihatan lah ya ada string yang mirip penutup flag, `T3N51ONS}` .

Dari 2/3 potongan flag sudah ketemu, tinggal 1 lagi yaitu di file `file1.png` , karena tipe filenya `png` kita coba pake zsteg.

```bash
┌──(naren㉿NarenTzy)-[~/ctf/fgte/misc/Extensions]
└─$ zsteg file1.png
b1,rgb,lsb,xy       .. text: "FGTE{steg4n0_"
b2,r,msb,xy         .. text: "UUUUUUUUETUUUUU"
```

`FGTE{steg4n0_` , oke sekarang tinggal kita susun aja ketiga string yang sudah kita temukan menjadi string flag.

`FGTE{steg4n0_3xp3rt_4t_3xT3N51ONS}` , oke kita ubah string ke 3 menjadi lowercase semua.

**`FGTE{steg4n0_3xp3rt_4t_3xt3n51ons}`**