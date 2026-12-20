# GDB Baby step 1

### 📋 Challenge Description

- **Category: Reverse Engineering**
- **Difficulty: Easy**

Can you figure out what is in the **`eax`** register at the end of the **`main`** function? Put your answer in the academy flag format: **`academy{n}`** where **`n`** is the contents of the **`eax`** register in the decimal number base. If the answer was **`0x11`** your flag would be **`academy{17}`**.

---

Kita diberikan file `debugger0_a` yang merupakan file executable linux yang kalau kita disassemble masih kelihatan beberapa function (karena filenya not stripped).

```bash
┌──(naren㉿NarenTzy)-[~/…/cylab/rev/gdb baby/step-1]
└─$ file debugger0_a
debugger0_a: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=c493499e7d12705006009934ee0a6225376448bf, for GNU/Linux 3.2.0, not stripped
```

Jadi chall ini menyuruh kita untuk mencari nilai register `eax` pada function `main` , lalu nilai tersebut akan dikonversi menjadi decimal yang akan menjadi flag dari chall ini.

Di sini kita bisa menggunakan `gdb` untuk mencari nilai register `eax` function `main` chall ini.

```bash
┌──(naren㉿NarenTzy)-[~/…/cylab/rev/gdb baby/step-1]
└─$ gdb ./debugger0_a
```

Oke setelah itu kita coba lihat function apa saja yang ada di file ini.

```bash
(gdb) info functions
All defined functions:

Non-debugging symbols:
0x0000000000001000  _init
0x0000000000001030  __cxa_finalize@plt
0x0000000000001040  _start
0x0000000000001070  deregister_tm_clones
0x00000000000010a0  register_tm_clones
0x00000000000010e0  __do_global_dtors_aux
0x0000000000001120  frame_dummy
0x0000000000001129  main
0x0000000000001140  _fini
```

Oke nama function `main` nya masih terlihat jelas, langsung saja kita disassemble function `main` tersebut.

```bash
(gdb) disas main
Dump of assembler code for function main:
   0x0000000000001129 <+0>:     endbr64
   0x000000000000112d <+4>:     push   %rbp
   0x000000000000112e <+5>:     mov    %rsp,%rbp
   0x0000000000001131 <+8>:     mov    %edi,-0x4(%rbp)
   0x0000000000001134 <+11>:    mov    %rsi,-0x10(%rbp)
   0x0000000000001138 <+15>:    mov    $0x86342,%eax
   0x000000000000113d <+20>:    pop    %rbp
   0x000000000000113e <+21>:    ret
End of assembler dump.
```

Di sini terlihat nilai register `eax` yaitu `0x86342` , yang kalau kita konversikan ke decimal akan menjadi `549698` , jadi nilai register `eax` nya yaitu `549698` .

**`academy{549698}`**

---