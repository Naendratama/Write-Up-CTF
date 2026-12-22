# Video QR

### 📋 Challenge Description

- **Category: Misc**
- **Difficulty: Easy**

Video ini berisi banyak QR code.

---

Kita diberikan file video `video.mp4` yang berisi banyak sekali QR code.

![image.png](image.png)

Sepertinya QR code tersebut berubah tiap frame, kita bisa mengextract semua frames pada video tersebut menggunakan tools `ffmpeg` 

```bash
┌──(naren㉿NarenTzy)-[~/ctf/fgte/misc/Video QR]
└─$ ffmpeg -i video.mp4 frames/frame_%04d.png
```

```bash
┌──(naren㉿NarenTzy)-[~/ctf/fgte/misc/Video QR]
└─$ ls frames
frame_0001.png  frame_0011.png  frame_0021.png  frame_0031.png  frame_0041.png  frame_0051.png  frame_0061.png
frame_0002.png  frame_0012.png  frame_0022.png  frame_0032.png  frame_0042.png  frame_0052.png  frame_0062.png
frame_0003.png  frame_0013.png  frame_0023.png  frame_0033.png  frame_0043.png  frame_0053.png  frame_0063.png
frame_0004.png  frame_0014.png  frame_0024.png  frame_0034.png  frame_0044.png  frame_0054.png  frame_0064.png
frame_0005.png  frame_0015.png  frame_0025.png  frame_0035.png  frame_0045.png  frame_0055.png  frame_0065.png
frame_0006.png  frame_0016.png  frame_0026.png  frame_0036.png  frame_0046.png  frame_0056.png  frame_0066.png
frame_0007.png  frame_0017.png  frame_0027.png  frame_0037.png  frame_0047.png  frame_0057.png  frame_0067.png
frame_0008.png  frame_0018.png  frame_0028.png  frame_0038.png  frame_0048.png  frame_0058.png
frame_0009.png  frame_0019.png  frame_0029.png  frame_0039.png  frame_0049.png  frame_0059.png
frame_0010.png  frame_0020.png  frame_0030.png  frame_0040.png  frame_0050.png  frame_0060.png
```

Terdapat 67 frames pada video tersebut, langsung saja kita buat script buat scan QR code pada setiap frames video tersebut.

```python
from PIL import Image
from pyzbar.pyzbar import decode

string = ""

gambar = Image.open(f"frames/frame_0001.png")
text = decode(gambar)[0].data.decode("utf-8")
string += text

with open('data.txt', 'w') as f:
    f.write(string)
```

Kita coba tes scriptnya pada frame pertama terlebih dahulu.

Output :

```
┌──(naren㉿NarenTzy)-[~/ctf/fgte/misc/Video QR]
└─$ cat data.txt
IDX:000/67|/9j/4AAQSkZJRgABAQIAJQAlAAD/2wBDAAMCAgICAgMCAgIDAwMDBAYEBAQEBAgGBgUGCQgKCgkICQkKDA8MCgsOCwkJDRENDg8QEBEQCgwSExIQEw8QEBD/2wBDAQMDAwQDBAgEBAgQCwkLEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBD/wAARCADFAV4DAREAAhEBAxEB/8QAHQAAAgMBAQEBAQAAAAAAAAAABQYDBAcIAgEJAP/EAEQQAAIBAwMDAgQEBAQEAwgDAQECAwQFEQAGIQcSMRNBFCJRYQgycYEVI0KRFlKhwSQzYrFD0fAJFyVTcoKi4RgmsvH/xAAcAQACAwEBAQEAAAAAAAAAAAADBAECBQYABwj/xAA5EQACAgICAgAFAwIDBwMFAAABAgADBBESIQUxBhMiQVEUMmEjQhVxgQczUmJykbEWJKElQ5Kywf/aAAwDAQACEQMRAD8A/MhfOmDPGSoD24x76vXAN7kyg5GjCRJkzknux9fvoqSrQhR0zTw1Upp0kSKEue+UIRyMFRnLnn8oz7/TTtcWb1JaZFVS7MSPIwBg49z9tOIm4BjGCnqHtNNcrXLQ0NUasLTPUSIsxpysivmnkBwrHHacZypOMadrUxZwZLSxMEVvTOMZzp5E1Fz1GC2QMxGQBkeWGRzxq47grm6ml7Ks3qVAUKWyRydPePo+fYFnPZt4qDO32ndv4QOmSXbcP+Jq2DNLagDHkcGU+Mf99C+LPIfo6P0qH3OI+EvH
```

Oke hasilnya adalah string base64, dan terdapat string yang menganggu yaitu `IDX:000/67|` , kita perlu pisahkan string menganggu tersebut pada setiap output kita.

```python
from PIL import Image
from pyzbar.pyzbar import decode

string = ""

for i in range(1, 68):  # frame 1 sampai 67
    gambar = Image.open(f"frames/frame_{i:04d}.png")
    text = decode(gambar)[0].data.decode("utf-8")
    string += text.split("|", 1)[1]

with open('data.txt', 'w') as f:
    f.write(string)
```

Karena output berupa base64, langsung saja kita decode.

```bash
┌──(naren㉿NarenTzy)-[~/ctf/fgte/misc/Video QR]
└─$ cat data.txt | base64 -d > foto
```

```bash
┌──(naren㉿NarenTzy)-[~/ctf/fgte/misc/Video QR]
└─$ file foto
foto: JPEG image data, JFIF standard 1.01, resolution (DPCM), density 37x37, segment length 16, baseline, precision 8, 350x197, components 3
```

Setelah didecode, munculah file berekstensi `jpg` , langsung saja kita buka.

![foto.jpg](foto.jpg)

Lowres sekali, tapi kita masih bisa baca itu ada string base64, langsung saja kita decode.

```bash
┌──(naren㉿NarenTzy)-[~/ctf/fgte/misc/Video QR]
└─$ echo RkdURXtyZWNvbnN0cnVjdF9xcl92aWRlb30= | base64 -d
FGTE{reconstruct_qr_video}
```

**`FGTE{reconstruct_qr_video}`**