# Mob Psycho

### 📋 Challenge Description

- **Category: Forensics**
- **Difficulty: Medium**

---

Kita diberikan file berekstensi `.apk` ,  kita coba extract file tersebut menggunakan `unzip` .

```bash
┌──(naren㉿NarenTzy)-[~/ctf/cylab/foren/mob-psycho]
└─$ unzip mobpsycho.zip
```

Setelah kita extract akan muncul file dan direktori baru.

```bash
┌──(naren㉿NarenTzy)-[~/ctf/cylab/foren/mob-psycho]
└─$ ls
AndroidManifest.xml  classes2.dex  classes3.dex  classes.dex  META-INF  mobpsycho.zip  res  resources.arsc
```

Di sini kita coba cari file `flag.txt`  dari hasil extract tadi.

```bash
┌──(naren㉿NarenTzy)-[~/ctf/cylab/foren/mob-psycho]
└─$ find . -type f -name flag.txt
./res/color/flag.txt
```

Oke ternyata ada file `flag.txt` dari hasil extract file tadi, langsung saja kita baca file flag tersebut.

```bash
┌──(naren㉿NarenTzy)-[~/ctf/cylab/foren/mob-psycho]
└─$ cat ./res/color/flag.txt
61636164656d797b6178386d433052553676655f4e5838356c346178386d436c5f31396232346265397d
```

Flagnya masih dalam format hex, kita perlu decode flag tersebut.

```python
flag = "61636164656d797b6178386d433052553676655f4e5838356c346178386d436c5f31396232346265397d"

print(bytes.fromhex(flag).decode())
```

```python
┌──(naren㉿NarenTzy)-[~/ctf/cylab/foren/mob-psycho]
└─$ python3 solve.py
academy{ax8mC0RU6ve_NX85l4ax8mCl_19b24be9}
```

**`academy{ax8mC0RU6ve_NX85l4ax8mCl_19b24be9}`**