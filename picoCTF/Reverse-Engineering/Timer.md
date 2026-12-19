### 📋 Challenge Description

- **Category: Reverse Engineering**
- **Difficulty: Medium**

---

Kita berikan file `timer.apk` , kita bisa mengextract file tersebut menggunakan `unzip` .

```bash
┌──(naren㉿NarenTzy)-[~/ctf/cylab/rev/timer]
└─$ unzip timer.zip
```

Setelah diekstrak, akan muncul beberapa file dan direktori.

```bash
┌──(naren㉿NarenTzy)-[~/ctf/cylab/rev/timer]
└─$ ls
AndroidManifest.xml  classes2.dex  classes3.dex  classes.dex  kotlin  META-INF  res  resources.arsc
```

Di sini kita coba cari file yang isinya mengandung format flag `academy{` dari hasil extract file tersebut.

```bash
┌──(naren㉿NarenTzy)-[~/ctf/cylab/rev/timer]
└─$ grep -rl "academy{" .
./classes3.dex
```

Di sini file `classes3.dex` mengandung format flag, langsung saja kita baca file tersebut.

```bash
┌──(naren㉿NarenTzy)-[~/ctf/cylab/rev/timer]
└─$ strings classes3.dex | grep academy
*academy{t1m3r_r3v3rs3d_succ355fully_17496}
```

**`academy{t1m3r_r3v3rs3d_succ355fully_17496}`**
