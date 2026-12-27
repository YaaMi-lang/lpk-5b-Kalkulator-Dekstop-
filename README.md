# LKP 5B: Aplikasi Kalkulator Desktop

Praktikum Pertemuan 10 (Event Handling Lanjutan & Aplikasi Kalkulator).
Kalkulator yang sama dibuat dengan dua teknologi: **JavaFX** dan **C# WPF**.

## Struktur Folder

```
Pertemuan_10/
├── JavaFX/
│   └── lpk-5b-kalkulator/   (project Maven + JavaFX)
├── CSharp/
│   └── Lpk5bWpf/            (project C# WPF, .NET 8)
└── README.md
```

## Fitur

- Operasi dasar: tambah (+), kurang (-), kali (×), bagi (÷)
- Input desimal (.)
- Tombol `C` untuk reset dan `±` untuk ganti tanda
- Validasi pembagian dengan nol: tampil pesan `Error: div by 0`, tidak crash

## Cara Menjalankan

**JavaFX**

```bash
cd JavaFX/lpk-5b-kalkulator
mvn javafx:run
```

**C# WPF** (butuh .NET 8 SDK)

```bash
cd CSharp/Lpk5bWpf
dotnet run
```

## Skenario Pengujian

| No | Skenario | Hasil yang diharapkan |
|----|----------|-----------------------|
| 1 | `12 + 8 =` | `20` |
| 2 | `7 ÷ 0 =` | `Error: div by 0` |
| 3 | `3.5 × 2 =` | `7` |
| 4 | Tekan `C` | Layar kembali ke `0` |

## Screenshot JavaFX

**1. Penjumlahan (12 + 8 = 20)**

![JavaFX penjumlahan](JavaFX/Screenshot%202026-12-27%20063933.png)

**2. Pembagian dengan nol**

![JavaFX div by zero](JavaFX/Screenshot%202026-12-27%20064009.png)

**3. Perkalian desimal (3.5 × 2 = 7)**

![JavaFX desimal](JavaFX/Screenshot%202026-12-27%20064028.png)

**4. Reset dengan tombol C**

![JavaFX reset](JavaFX/Screenshot%202026-12-27%20063950.png)

## Screenshot C# WPF

**1. Penjumlahan (12 + 8 = 20)**

![WPF penjumlahan](CSharp/Screenshot%202026-12-27%20074650.png)

**2. Pembagian dengan nol**

![WPF div by zero](CSharp/Screenshot%202026-12-27%20074756.png)

**3. Perkalian desimal (3.5 × 2 = 7)**

![WPF desimal](CSharp/Screenshot%202026-12-27%20074732.png)

**4. Reset dengan tombol C**

![WPF reset](CSharp/Screenshot%202026-12-27%20074715.png)
