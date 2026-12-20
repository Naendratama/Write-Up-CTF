# Mind Your Ps and Qs

### 📋 Challenge Description

- **Category: Cryptography**
- **Difficulty: Medium**

In RSA, a small value can be problematic, but what about N? Can you decrypt this?

---

Kita diberikan file yang berisi nilai c, n, e dari enkripsi RSA.

```
Decrypt my super sick RSA:
c: 113815914841190289296425191641118935155953983869095402172304937986819079549138339
n: 1151428899067860260779841794907413229716898380797680489797318306289509174418607217
e: 65537
```

Oke di sini nilai n nya itu kecil, kita dapat memfaktorkan nilai n tersebut menggunakan website `factordb.com` .

![image.png](Image/Mind-Your-Ps-Qs.png)

Ternyata bisa difaktorkan, dan kita pun mendapat dua bilangan prima hasil dari pemfaktoran di atas yaitu `2460411243986209591807298359973702975011` dan `467982294375465765692231785555830876934747` .

Oke di sini kita langsung saja buat script solvernya.

```python
from Crypto.Util.number import long_to_bytes

c = 113815914841190289296425191641118935155953983869095402172304937986819079549138339
n = 1151428899067860260779841794907413229716898380797680489797318306289509174418607217
e = 65537
p = 2460411243986209591807298359973702975011
q = 467982294375465765692231785555830876934747

phi = (p - 1) * (q - 1)
d = pow(e, -1, phi)

flag = long_to_bytes(pow(c, d, n))

print(flag.decode())
```

Oke jadi langkah pertama, kita cari nilai Totient eulernya terlebih dahulu, setelah itu kita cari nilai d nya dengan inverse menggunakan nilai e dan nilai Totient euler yang kita dapatkan tadi, setelah itu kita dekripsi nilai c nya menggunakan nilai d dan modulus dari n. Seperti ini kira-kira rumusnya

```bash
φ(n) = (p − 1)(q − 1)
d    = e⁻¹ mod φ(n)
m    = c^d mod n
```

Oke langsung saja kita jalankan script tersebut.

```bash
┌──(cryptohack-env)─(naren㉿NarenTzy)-[~/ctf/cylab/crypto/Mind-Your-Ps-Qs]
└─$ python3 solver.py

}905bdf5a_do0g_0n_N_11ams{ymedaca
```

Oke flagnya kebalik, tinggal kita balik ulang aja.

```bash
┌──(cryptohack-env)─(naren㉿NarenTzy)-[~/ctf/cylab/crypto/Mind-Your-Ps-Qs]
└─$ echo }905bdf5a_do0g_0n_N_11ams{ymedaca | rev
academy{sma11_N_n0_g0od_a5fdb509}
```

**`academy{sma11_N_n0_g0od_a5fdb509}`**