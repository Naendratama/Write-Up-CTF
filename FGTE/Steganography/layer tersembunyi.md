# layer tersembunyi

### 📋 Challenge Description

- **Category : Steganography**
- **Difficulty : Easy**

Gambar ini tampak biasa saja…

Tapi apakah benar-benar tidak ada apa-apa di balik warnanya?

Kadang rahasia tersembunyi bukan di atas permukaan, melainkan di “lapisan terdalam” sebuah gambar.

---

Kita diberikan file `png` yang isinya itu gambar kucing imoet kiyut.

![cat.png](Image/cat.png)

Oke desc challnya menyebut “**Lapisan terdalam**” yang bisa saja mengarah ke LSB atau bit plane terendah pada channel R, G, B atau alpha. Kita coba taruh file gambar tersebut ke website **apperisolve** karena web tersebut bisa mengextract data tersembunyi yang terkait dengan LSB dan bit plane. [https://www.aperisolve.com/](https://www.aperisolve.com/)

![image.png](Image/image.png)

**`FGTE{4_bit_Plane}`**