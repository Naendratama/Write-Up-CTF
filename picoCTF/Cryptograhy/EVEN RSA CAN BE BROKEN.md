# EVEN RSA CAN BE BROKEN???

### 📋 Challenge Description

- **Category: Cryptography**
- **Difficulty: Easy**

This service provides you an encrypted flag. Can you decrypt it with just N & e?

---

Kita diberikan nilai n, e dan ciphertext dari enkripsi RSA.

```
N: 17013483606957356568341097306420794487682919823683005271115383675896266316649569060796584355058586302358156590037083402947359569114562648745419347353459878
e: 65537
cyphertext: 14318086899895004498528366543131857994949115349153207088186788731414934028303207437559926035069663252427710377414661437836966178680170799899730044416825533
```

Pada nilai n, angka terakhirnya yaitu bilangan genap yaitu `8` , jadi dapat disimpulkan kalau salah satu dari bilangan prima yang membentuk nilai n adalah `2` , oleh karena itu kita bisa mendapatkan nilai dari bilangan prima kedua dengan rumus **`q = N // p`**

```
# Rumus Awal
N = p * q
# Rumus mencari bilangan prima kedua
q = N // p
```

Jadi langsung saja kita buat script solvernya.

```python
from Crypto.Util.number import bytes_to_long, long_to_bytes

N = 17013483606957356568341097306420794487682919823683005271115383675896266316649569060796584355058586302358156590037083402947359569114562648745419347353459878
e = 65537
cyphertext = 14318086899895004498528366543131857994949115349153207088186788731414934028303207437559926035069663252427710377414661437836966178680170799899730044416825533
p = 2
q = N // p 

euler = (p - 1) * (q - 1)

d = pow(e, -1, euler)

flag = pow(cyphertext, d, N)

print(long_to_bytes(flag).decode())
```

Oke jadi langkah pertama kita cari bilangan prima kedua, lalu kita cari nilai Totient eulernya, setelah itu kita cari nilai d nya dengan inverse menggunakan nilai e dan nilai Totient euler yang kita dapatkan tadi, setelah itu kita dekripsi nilai c nya menggunakan nilai d dan modulus dari n. Seperti ini kira-kira rumusnya.

```
φ(n) = (p − 1)(q − 1)
d    = e⁻¹ mod φ(n)
m    = c^d mod n
```

Langsung saja kita jalankan script tersebut.

```bash
┌──(cryptohack-env)─(naren㉿NarenTzy)-[~/ctf/cylab/crypto/EVEN-RSA-BROKEN?]
└─$ python3 solver.py
academy{tw0_1$_pr!m3cfb893a9}
```

**`academy{tw0_1$_pr!m3cfb893a9}`**