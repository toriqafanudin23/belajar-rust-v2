# Modul Belajar Rust dari Dasar

Modul ini membawa Anda dari **instalasi**, **dasar pemrograman**, sampai **fitur khas Rust**, dilengkapi **contoh soal dan pembahasan**. Fokusnya murni bahasa Rust (tanpa membuat API, web, atau aplikasi lain).

## Daftar Isi

**Bagian A. Persiapan**
- Bab 1. Mengenal Rust
- Bab 2. Instalasi
- Bab 3. Program Pertama dan Cargo

**Bagian B. Dasar Pemrograman**
- Bab 4. Komentar dan Menampilkan Output
- Bab 5. Variabel, Konstanta, dan Shadowing
- Bab 6. Tipe Data
- Bab 7. Operator
- Bab 8. Input dari Keyboard
- Bab 9. Percabangan `if`
- Bab 10. Percabangan `match`
- Bab 11. Perulangan
- Bab 12. Struktur Bersarang (Nested)
- Bab 13. Fungsi dan Rekursi
- Bab 14. Array, Slice, dan Vector
- Bab 15. String

**Bagian C. Fitur Khas Rust**
- Bab 16. Ownership
- Bab 17. Borrowing dan Reference
- Bab 18. Struct dan Method
- Bab 19. Enum, `Option`, dan Pattern Matching
- Bab 20. Koleksi: `HashMap` dan `HashSet`
- Bab 21. Penanganan Error
- Bab 22. Generics
- Bab 23. Trait
- Bab 24. Lifetime
- Bab 25. Closure
- Bab 26. Iterator
- Bab 27. Module dan Crate
- Bab 28. Testing
- Bab 29. Smart Pointer
- Bab 30. Concurrency
- Bab 31. Macro
- Bab 32. Unsafe Rust (Pengenalan)

**Bagian D. Latihan**
- Bab 33. Contoh Soal dan Pembahasan
- Bab 34. Latihan Mandiri
- Lampiran: Error yang Sering Muncul, Rangkuman Sintaks, Langkah Selanjutnya

## Cara Memakai Modul Ini

1. Buat satu proyek latihan (lihat Bab 3): `cargo new belajar_rust`.
2. Salin **satu blok kode**, tempel ke `src/main.rs` (ganti seluruh isinya).
3. Jalankan dengan `cargo run`.
4. Ubah angka atau teksnya, lalu jalankan lagi. Cara tercepat belajar adalah bereksperimen.

Setiap blok kode `rust` adalah program utuh yang bisa langsung dijalankan, **kecuali** yang diberi tanda:

| Tanda di baris pertama | Arti |
|---|---|
| `// SENGAJA ERROR` | Tidak bisa dikompilasi. Dipakai untuk memahami aturan Rust. |
| `// SENGAJA PANIC` | Bisa dikompilasi, tetapi berhenti dengan *panic* saat dijalankan. |
| `// MODE TEST` | Dijalankan dengan `cargo test`, bukan `cargo run`. |

---

# Bagian A. Persiapan

## Bab 1. Mengenal Rust

Rust adalah bahasa pemrograman sistem yang menekankan tiga hal:

| Pilar | Penjelasan |
|---|---|
| **Cepat** | Dikompilasi langsung ke kode mesin, tanpa *garbage collector*. |
| **Aman** | Banyak bug memori (dangling pointer, data race) ditolak saat kompilasi. |
| **Nyaman** | Pesan error jelas, dan alat bawaan (Cargo) lengkap. |

Istilah penting:

| Istilah | Fungsi |
|---|---|
| `rustup` | Pengelola instalasi dan versi Rust |
| `rustc` | Compiler Rust |
| `cargo` | Pengelola proyek, build, test, dan library |
| `crate` | Satu paket kode Rust (program atau library) |
| `crates.io` | Gudang library publik |

---

## Bab 2. Instalasi

### 2.1 Windows

1. Buka <https://rustup.rs> atau <https://www.rust-lang.org/tools/install>.
2. Unduh dan jalankan `rustup-init.exe`.
3. Rust di Windows (toolchain MSVC) membutuhkan **Microsoft C++ Build Tools**. Jika belum ada, installer akan menawarkan pemasangannya. Jika memasang manual, pilih workload **Desktop development with C++**.
4. Pada menu rustup, pilih opsi **1** (instalasi standar).
5. **Tutup lalu buka kembali** terminal (PowerShell atau Command Prompt).

### 2.2 Linux (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install -y build-essential curl
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"
```

Untuk Fedora, ganti dua baris pertama dengan:

```bash
sudo dnf install -y gcc curl
```

### 2.3 macOS

```bash
xcode-select --install
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"
```

### 2.4 Memeriksa Instalasi

```bash
rustc --version
cargo --version
rustup --version
```

Jika ketiganya menampilkan nomor versi, instalasi berhasil.

### 2.5 Memperbarui, Dokumentasi, dan Menghapus

```bash
# memperbarui Rust
rustup update

# membuka dokumentasi offline di browser
rustup doc

# menghapus Rust (hanya jika diperlukan)
rustup self uninstall
```

### 2.6 Editor yang Disarankan

1. Pasang **Visual Studio Code**.
2. Buka menu Extensions (`Ctrl+Shift+X`), pasang **rust-analyzer** (autocomplete, tipe otomatis, error langsung terlihat).
3. Opsional: **CodeLLDB** untuk debugging.

Lewat terminal:

```bash
code --install-extension rust-lang.rust-analyzer
```

### 2.7 Tanpa Instalasi

Anda bisa mencoba kode langsung di browser lewat **Rust Playground**: <https://play.rust-lang.org>.

---

## Bab 3. Program Pertama dan Cargo

### 3.1 Hello World dengan `rustc`

Buat file `halo.rs`:

```rust
fn main() {
    println!("Halo, dunia!");
}
```

**Output:**

```text
Halo, dunia!
```

Kompilasi dan jalankan:

```bash
rustc halo.rs

# Linux / macOS
./halo

# Windows
.\halo.exe
```

Penjelasan:
- `fn main()` adalah titik awal program.
- `println!` adalah **macro** (ditandai `!`) untuk mencetak satu baris.
- Setiap pernyataan diakhiri `;`.

### 3.2 Membuat Proyek dengan Cargo (Disarankan)

```bash
cargo new belajar_rust
cd belajar_rust
cargo run
```

Struktur proyek:

```text
belajar_rust/
├── Cargo.toml      <- identitas proyek dan daftar library
└── src/
    └── main.rs     <- kode program
```

Isi `Cargo.toml` kurang lebih:

```toml
[package]
name = "belajar_rust"
version = "0.1.0"
edition = "2024"

[dependencies]
```

`edition` menandai "generasi" aturan bahasa. Modul ini memakai edisi **2024**. Jika versi Rust Anda lama, jalankan `rustup update`.

### 3.3 Perintah Cargo yang Penting

```bash
cargo run              # kompilasi lalu jalankan
cargo build            # kompilasi saja (mode debug)
cargo build --release  # kompilasi teroptimasi
cargo check            # cek error dengan cepat
cargo test             # jalankan pengujian
cargo fmt              # rapikan format kode
cargo clippy           # saran perbaikan kode
cargo clean            # hapus hasil build
```

### 3.4 Menyimpan Banyak Latihan dalam Satu Proyek

Buat folder `src/bin`, lalu simpan tiap latihan sebagai file terpisah:

```text
src/
├── main.rs
└── bin/
    ├── latihan_if.rs
    └── latihan_loop.rs
```

```bash
cargo run --bin latihan_if
cargo run --bin latihan_loop
```

---

# Bagian B. Dasar Pemrograman

## Bab 4. Komentar dan Menampilkan Output

### 4.1 Komentar

```rust
/// Komentar dokumentasi: menjelaskan item di bawahnya.
fn main() {
    // komentar satu baris

    /*
       komentar
       banyak baris
    */
    println!("Komentar tidak dijalankan");
}
```

**Output:**

```text
Komentar tidak dijalankan
```

### 4.2 `print!` dan `println!`

```rust
fn main() {
    print!("Satu ");
    print!("baris ");
    println!("yang sama.");

    println!("Baris baru.");
    println!(); // baris kosong
    println!("Tab:\tselesai");
    println!("Kutip: \"Rust\"");
    println!("Dua\nbaris");
}
```

**Output:**

```text
Satu baris yang sama.
Baris baru.

Tab:	selesai
Kutip: "Rust"
Dua
baris
```

### 4.3 Format Output

```rust
fn main() {
    let nama = "Sari";
    let umur = 20;

    println!("Nama: {}, Umur: {}", nama, umur);
    println!("Nama: {nama}, Umur: {umur}");      // langsung nama variabel
    println!("{0} + {0} = {1}", 5, 10);           // berdasarkan posisi
    println!("{:.2}", 3.14159);                   // 2 angka desimal
    println!("[{:>6}]", 42);                      // rata kanan, lebar 6
    println!("[{:<6}]", 42);                      // rata kiri
    println!("[{:^6}]", 42);                      // rata tengah
    println!("[{:06}]", 42);                      // diisi nol
    println!("Biner: {:b}, Heksa: {:X}", 10, 255);
    println!("Debug: {:?}", (1, "dua", true));

    let teks = format!("{nama} ({umur})");        // hasilkan String
    println!("{teks}");

    eprintln!("Ini ditulis ke stderr");
}
```

**Output:**

```text
Nama: Sari, Umur: 20
Nama: Sari, Umur: 20
5 + 5 = 10
3.14
[    42]
[42    ]
[  42  ]
[000042]
Biner: 1010, Heksa: FF
Debug: (1, "dua", true)
Sari (20)
```

---

## Bab 5. Variabel, Konstanta, dan Shadowing

### 5.1 Variabel Bersifat Tetap (Immutable) secara Default

```rust
// SENGAJA ERROR
fn main() {
    let x = 5;
    println!("{x}");
    x = 6; // error: cannot assign twice to immutable variable
    println!("{x}");
}
```

### 5.2 `mut` agar Bisa Diubah

```rust
fn main() {
    let mut skor = 10;
    println!("Skor awal: {skor}");
    skor = 20;
    skor += 5;
    println!("Skor akhir: {skor}");
}
```

**Output:**

```text
Skor awal: 10
Skor akhir: 25
```

### 5.3 Anotasi Tipe

```rust
fn main() {
    let a = 10;             // tipe ditebak: i32
    let b: i64 = 10_000_000_000;
    let c: f64 = 2.5;
    let d: bool;            // boleh dideklarasikan dulu
    d = a > 5;              // asal diisi sebelum dipakai

    println!("{a} {b} {c} {d}");
}
```

**Output:**

```text
10 10000000000 2.5 true
```

### 5.4 Konstanta dan Static

```rust
const PI: f64 = 3.14159265;
const DETIK_PER_JAM: u32 = 60 * 60;
static NAMA_MODUL: &str = "Belajar Rust";

fn main() {
    let r = 7.0;
    println!("{NAMA_MODUL}");
    println!("Luas lingkaran: {:.2}", PI * r * r);
    println!("Detik per jam: {DETIK_PER_JAM}");
}
```

**Output:**

```text
Belajar Rust
Luas lingkaran: 153.94
Detik per jam: 3600
```

| | `let` | `const` | `static` |
|---|---|---|---|
| Bisa `mut` | Ya | Tidak | Bisa, tetapi butuh `unsafe` untuk mengaksesnya |
| Wajib tulis tipe | Tidak | Ya | Ya |
| Nilai dihitung | Saat berjalan | Saat kompilasi | Saat kompilasi |
| Alamat memori tetap | Tidak | Tidak | Ya |

### 5.5 Shadowing

Variabel baru boleh memakai nama yang sama dan "menutupi" yang lama. Tipenya boleh berbeda.

```rust
fn main() {
    let x = 5;
    let x = x + 1;
    {
        let x = x * 2;
        println!("Di dalam blok: {x}");
    }
    println!("Di luar blok: {x}");

    let spasi = "   ";
    let spasi = spasi.len(); // dari teks menjadi angka
    println!("Jumlah spasi: {spasi}");
}
```

**Output:**

```text
Di dalam blok: 12
Di luar blok: 6
Jumlah spasi: 3
```

---

## Bab 6. Tipe Data

Rust bertipe **statis**: tipe setiap nilai diketahui saat kompilasi.

### 6.1 Integer

| Ukuran | Bertanda | Tak bertanda |
|---|---|---|
| 8-bit | `i8` | `u8` |
| 16-bit | `i16` | `u16` |
| 32-bit | `i32` (default) | `u32` |
| 64-bit | `i64` | `u64` |
| 128-bit | `i128` | `u128` |
| sesuai arsitektur | `isize` | `usize` (dipakai untuk indeks) |

```rust
fn main() {
    println!("i8  : {} s.d. {}", i8::MIN, i8::MAX);
    println!("u8  : {} s.d. {}", u8::MIN, u8::MAX);
    println!("i32 : {} s.d. {}", i32::MIN, i32::MAX);

    let desimal = 98_222;
    let heksa = 0xff;
    let oktal = 0o77;
    let biner = 0b1111_0000;
    let byte = b'A';
    println!("{desimal} {heksa} {oktal} {biner} {byte}");
}
```

**Output:**

```text
i8  : -128 s.d. 127
u8  : 0 s.d. 255
i32 : -2147483648 s.d. 2147483647
98222 255 63 240 65
```

### 6.2 Overflow Integer

Dalam mode debug, overflow menyebabkan *panic*. Gunakan method khusus untuk mengatur perilakunya.

```rust
fn main() {
    let x: u8 = 250;

    println!("checked   : {:?}", x.checked_add(10));
    println!("wrapping  : {}", x.wrapping_add(10));
    println!("saturating: {}", x.saturating_add(10));
    println!("overflowing: {:?}", x.overflowing_add(10));
}
```

**Output:**

```text
checked   : None
wrapping  : 4
saturating: 255
overflowing: (4, true)
```

### 6.3 Floating Point

```rust
fn main() {
    let a = 7.5;          // f64 (default)
    let b: f32 = 2.5;
    println!("{a} {b}");

    println!("{}", 0.1 + 0.2);                    // tidak persis 0.3
    println!("{}", (0.1_f64 + 0.2 - 0.3).abs() < 1e-9); // cara membandingkan

    println!("akar     : {}", 16.0_f64.sqrt());
    println!("pangkat  : {}", 2.0_f64.powi(10));
    println!("bulat    : {}", 3.6_f64.round());
    println!("lantai   : {}", 3.6_f64.floor());
    println!("langit   : {}", 3.2_f64.ceil());
}
```

**Output:**

```text
7.5 2.5
0.30000000000000004
true
akar     : 4
pangkat  : 1024
bulat    : 4
lantai   : 3
langit   : 4
```

### 6.4 Boolean dan Char

```rust
fn main() {
    let lulus: bool = true;
    let huruf: char = 'R';      // char memakai kutip tunggal
    let emoji = '🦀';           // char = 4 byte, mendukung Unicode

    println!("{lulus} {huruf} {emoji}");
    println!("Angka? {}", '7'.is_ascii_digit());
    println!("Huruf? {}", huruf.is_alphabetic());
    println!("Kecil : {}", huruf.to_ascii_lowercase());
    println!("Kode  : {}", huruf as u32);
}
```

**Output:**

```text
true R 🦀
Angka? true
Huruf? true
Kecil : r
Kode  : 82
```

### 6.5 Tuple

Tuple menggabungkan beberapa nilai yang tipenya boleh berbeda.

```rust
fn main() {
    let siswa: (&str, u32, f64) = ("Budi", 16, 87.5);

    println!("Nama: {}", siswa.0);

    let (nama, umur, nilai) = siswa; // destructuring
    println!("{nama}, {umur} tahun, nilai {nilai}");

    let mut titik = (1, 2);
    titik.0 = 10;
    println!("{titik:?}");
}
```

**Output:**

```text
Nama: Budi
Budi, 16 tahun, nilai 87.5
(10, 2)
```

Tuple kosong `()` disebut **unit**, artinya "tidak ada nilai".

### 6.6 Array

Array berukuran tetap dan semua elemennya setipe.

```rust
fn main() {
    let angka: [i32; 5] = [10, 20, 30, 40, 50];
    let nol = [0; 4]; // empat buah nol

    println!("Pertama : {}", angka[0]);
    println!("Panjang : {}", angka.len());
    println!("{nol:?}");
    println!("Aman    : {:?}", angka.get(10)); // tidak panic
}
```

**Output:**

```text
Pertama : 10
Panjang : 5
[0, 0, 0, 0]
Aman    : None
```

### 6.7 Konversi Tipe (Casting)

Rust **tidak** mengubah tipe secara otomatis.

```rust
fn main() {
    let a: i32 = 7;
    let b: f64 = 2.0;
    println!("{}", a as f64 / b);

    println!("{}", 3.99_f64 as i32);  // dipotong, bukan dibulatkan
    println!("{}", 300_i32 as u8);    // data terpotong: 300 - 256
    println!("{}", 65_u8 as char);

    let besar = i64::from(a);         // konversi aman
    let kecil = u8::try_from(300_i32); // bisa gagal
    println!("{besar} {}", kecil.is_err());

    let n: i32 = "123".parse().expect("bukan angka");
    let s = n.to_string();
    println!("{} {}", n + 1, s + " teks");
}
```

**Output:**

```text
3.5
3
44
A
7 true
124 123 teks
```

---

## Bab 7. Operator

### 7.1 Aritmetika

```rust
fn main() {
    let a = 17;
    let b = 5;

    println!("{a} + {b} = {}", a + b);
    println!("{a} - {b} = {}", a - b);
    println!("{a} * {b} = {}", a * b);
    println!("{a} / {b} = {}", a / b);   // pembagian bulat
    println!("{a} % {b} = {}", a % b);   // sisa bagi
    println!("17.0 / 5.0 = {}", 17.0 / 5.0);
    println!("2^8 = {}", 2_i32.pow(8));
    println!("|-9| = {}", (-9_i32).abs());
}
```

**Output:**

```text
17 + 5 = 22
17 - 5 = 12
17 * 5 = 85
17 / 5 = 3
17 % 5 = 2
17.0 / 5.0 = 3.4
2^8 = 256
|-9| = 9
```

Catatan: Rust **tidak** memiliki `++` dan `--`. Gunakan `x += 1` dan `x -= 1`.

### 7.2 Perbandingan, Logika, dan Penugasan

```rust
fn main() {
    let x = 10;
    let y = 20;

    println!("== {}", x == y);
    println!("!= {}", x != y);
    println!("<  {}", x < y);
    println!(">= {}", x >= y);

    println!("dan  : {}", x > 5 && y > 5);
    println!("atau : {}", x > 15 || y > 15);
    println!("tidak: {}", !(x > 5));

    let mut n = 10;
    n += 5;
    n -= 3;
    n *= 2;
    n /= 4;
    n %= 4;
    println!("n = {n}");
}
```

**Output:**

```text
== false
!= true
<  true
>= false
dan  : true
atau : true
tidak: false
n = 2
```

### 7.3 Operator Bit

```rust
fn main() {
    let a: u8 = 0b1100;
    let b: u8 = 0b1010;

    println!("AND : {:04b}", a & b);
    println!("OR  : {:04b}", a | b);
    println!("XOR : {:04b}", a ^ b);
    println!("SHL : {:b}", a << 1);
    println!("SHR : {:04b}", a >> 1);
}
```

**Output:**

```text
AND : 1000
OR  : 1110
XOR : 0110
SHL : 11000
SHR : 0110
```

---

## Bab 8. Input dari Keyboard

### 8.1 Membaca Teks

```rust
use std::io;

fn main() {
    println!("Siapa nama Anda?");

    let mut nama = String::new();
    io::stdin()
        .read_line(&mut nama)
        .expect("Gagal membaca input");

    println!("Halo, {}!", nama.trim()); // trim membuang enter
}
```

### 8.2 Membaca Angka

```rust
use std::io::{self, Write};

fn baca(prompt: &str) -> String {
    print!("{prompt}");
    io::stdout().flush().expect("Gagal flush");

    let mut input = String::new();
    io::stdin()
        .read_line(&mut input)
        .expect("Gagal membaca input");
    input.trim().to_string()
}

fn main() {
    let panjang: f64 = baca("Panjang: ").parse().expect("Harus angka");
    let lebar: f64 = baca("Lebar  : ").parse().expect("Harus angka");

    println!("Luas persegi panjang: {}", panjang * lebar);
}
```

### 8.3 Mengulang sampai Input Valid

```rust
use std::io;

fn main() {
    let umur: u32 = loop {
        println!("Masukkan umur:");
        let mut input = String::new();
        let byte = io::stdin().read_line(&mut input).expect("Gagal membaca");
        if byte == 0 {
            println!("Input ditutup.");
            return;
        }

        match input.trim().parse() {
            Ok(n) => break n,
            Err(_) => println!("Itu bukan angka, coba lagi."),
        }
    };

    println!("Umur Anda {umur} tahun");
}
```

### 8.4 Membaca Beberapa Angka dalam Satu Baris

```rust
use std::io;

fn main() {
    println!("Masukkan beberapa angka dipisah spasi:");
    let mut baris = String::new();
    io::stdin().read_line(&mut baris).expect("Gagal membaca");

    let angka: Vec<i32> = baris
        .split_whitespace()
        .filter_map(|s| s.parse().ok())
        .collect();

    let total: i32 = angka.iter().sum();
    println!("Data  : {angka:?}");
    println!("Total : {total}");
}
```

---

## Bab 9. Percabangan `if`

### 9.1 `if`, `else if`, `else`

```rust
fn main() {
    let nilai = 78;

    if nilai >= 85 {
        println!("A");
    } else if nilai >= 70 {
        println!("B");
    } else if nilai >= 55 {
        println!("C");
    } else {
        println!("D");
    }
}
```

**Output:**

```text
B
```

Aturan penting:
- Kondisi **tidak** perlu tanda kurung.
- Kurung kurawal `{}` **wajib**.
- Kondisi harus bertipe `bool`. `if 1 { }` adalah error.

```rust
// SENGAJA ERROR
fn main() {
    let angka = 3;
    if angka { // error: expected `bool`, found integer
        println!("benar");
    }
}
```

### 9.2 `if` sebagai Ekspresi

`if` dapat menghasilkan nilai. Rust tidak punya operator ternary `? :` karena ini sudah cukup.

```rust
fn main() {
    let n = 7;
    let jenis = if n % 2 == 0 { "genap" } else { "ganjil" };
    println!("{n} adalah bilangan {jenis}");
}
```

**Output:**

```text
7 adalah bilangan ganjil
```

Semua cabang harus menghasilkan **tipe yang sama**.

### 9.3 Kondisi Gabungan

```rust
fn main() {
    let tahun = 2024;
    let kabisat = (tahun % 4 == 0 && tahun % 100 != 0) || tahun % 400 == 0;

    if kabisat {
        println!("{tahun} tahun kabisat");
    } else {
        println!("{tahun} bukan tahun kabisat");
    }

    let umur = 25;
    if (18..=30).contains(&umur) {
        println!("Usia dalam rentang 18-30");
    }
}
```

**Output:**

```text
2024 tahun kabisat
Usia dalam rentang 18-30
```

---

## Bab 10. Percabangan `match`

`match` mirip `switch`, tetapi jauh lebih kuat dan **wajib mencakup semua kemungkinan**.

### 10.1 Dasar

```rust
fn main() {
    let hari = 3;

    match hari {
        1 => println!("Senin"),
        2 => println!("Selasa"),
        3 => println!("Rabu"),
        4 => println!("Kamis"),
        5 => println!("Jumat"),
        6 | 7 => println!("Akhir pekan"),
        _ => println!("Tidak valid"), // sisanya
    }
}
```

**Output:**

```text
Rabu
```

### 10.2 Rentang, Guard, dan Binding

```rust
fn main() {
    for n in [-5, 0, 7, 42, 500] {
        let ket = match n {
            0 => String::from("nol"),
            x if x < 0 => format!("negatif ({x})"),     // guard
            1..=9 => String::from("satuan"),            // rentang
            x @ 10..=99 => format!("puluhan: {x}"),     // binding @
            _ => String::from("besar"),
        };
        println!("{n} -> {ket}");
    }
}
```

**Output:**

```text
-5 -> negatif (-5)
0 -> nol
7 -> satuan
42 -> puluhan: 42
500 -> besar
```

### 10.3 Match pada Tuple

```rust
fn main() {
    let titik = (0, 5);

    match titik {
        (0, 0) => println!("Titik pusat"),
        (0, y) => println!("Di sumbu Y, y = {y}"),
        (x, 0) => println!("Di sumbu X, x = {x}"),
        (x, y) if x == y => println!("Di garis y = x"),
        (x, y) => println!("Titik ({x}, {y})"),
    }
}
```

**Output:**

```text
Di sumbu Y, y = 5
```

---

## Bab 11. Perulangan

Rust memiliki tiga jenis: `loop`, `while`, dan `for`.

### 11.1 `loop` (Berulang sampai `break`)

```rust
fn main() {
    let mut i = 0;
    loop {
        i += 1;
        println!("Putaran {i}");
        if i == 3 {
            break;
        }
    }
}
```

**Output:**

```text
Putaran 1
Putaran 2
Putaran 3
```

### 11.2 `loop` yang Mengembalikan Nilai

```rust
fn main() {
    let mut n = 1;
    let hasil = loop {
        n *= 2;
        if n > 100 {
            break n; // nilai dikirim keluar loop
        }
    };
    println!("Pangkat 2 pertama di atas 100: {hasil}");
}
```

**Output:**

```text
Pangkat 2 pertama di atas 100: 128
```

### 11.3 `while`

```rust
fn main() {
    let mut hitung = 3;
    while hitung > 0 {
        println!("{hitung}...");
        hitung -= 1;
    }
    println!("Mulai!");
}
```

**Output:**

```text
3...
2...
1...
Mulai!
```

Rust tidak punya `do-while`. Gantinya: `loop` dengan `break` di akhir.

```rust
fn main() {
    let mut x = 10;
    loop {
        println!("Dijalankan minimal sekali, x = {x}");
        x += 1;
        if !(x < 5) {
            break;
        }
    }
}
```

**Output:**

```text
Dijalankan minimal sekali, x = 10
```

### 11.4 `for` dan Range

```rust
fn main() {
    print!("1..5      : ");
    for i in 1..5 {
        print!("{i} "); // 5 tidak ikut
    }
    println!();

    print!("1..=5     : ");
    for i in 1..=5 {
        print!("{i} "); // 5 ikut
    }
    println!();

    print!("mundur    : ");
    for i in (1..=5).rev() {
        print!("{i} ");
    }
    println!();

    print!("lompat 3  : ");
    for i in (0..=15).step_by(3) {
        print!("{i} ");
    }
    println!();
}
```

**Output:**

```text
1..5      : 1 2 3 4 
1..=5     : 1 2 3 4 5 
mundur    : 5 4 3 2 1 
lompat 3  : 0 3 6 9 12 15 
```

### 11.5 `for` pada Koleksi

```rust
fn main() {
    let buah = ["apel", "mangga", "jeruk"];

    for b in buah.iter() {
        println!("- {b}");
    }

    for (indeks, b) in buah.iter().enumerate() {
        println!("{}. {b}", indeks + 1);
    }

    for huruf in "Rust".chars() {
        print!("[{huruf}]");
    }
    println!();
}
```

**Output:**

```text
- apel
- mangga
- jeruk
1. apel
2. mangga
3. jeruk
[R][u][s][t]
```

### 11.6 `break` dan `continue`

```rust
fn main() {
    for i in 1..=10 {
        if i % 2 == 0 {
            continue; // lewati genap
        }
        if i > 7 {
            break;    // hentikan
        }
        println!("{i}");
    }
}
```

**Output:**

```text
1
3
5
7
```

---

## Bab 12. Struktur Bersarang (Nested)

### 12.1 Nested `if`

```rust
fn main() {
    let umur = 20;
    let punya_ktp = true;
    let punya_sim = false;

    if umur >= 17 {
        if punya_ktp {
            if punya_sim {
                println!("Boleh mengemudi");
            } else {
                println!("Buat SIM dulu");
            }
        } else {
            println!("Buat KTP dulu");
        }
    } else {
        println!("Belum cukup umur");
    }
}
```

**Output:**

```text
Buat SIM dulu
```

Versi yang lebih rata dengan `match` pada tuple:

```rust
fn main() {
    let data = (20, true, false);

    let pesan = match data {
        (umur, _, _) if umur < 17 => "Belum cukup umur",
        (_, false, _) => "Buat KTP dulu",
        (_, true, false) => "Buat SIM dulu",
        (_, true, true) => "Boleh mengemudi",
    };
    println!("{pesan}");
}
```

**Output:**

```text
Buat SIM dulu
```

### 12.2 Nested Loop: Tabel Perkalian

Loop dalam berjalan penuh untuk **setiap satu** putaran loop luar.

```rust
fn main() {
    for baris in 1..=5 {
        for kolom in 1..=5 {
            print!("{:>4}", baris * kolom);
        }
        println!();
    }
}
```

**Output:**

```text
   1   2   3   4   5
   2   4   6   8  10
   3   6   9  12  15
   4   8  12  16  20
   5  10  15  20  25
```

### 12.3 Pola Bintang

```rust
fn main() {
    let n = 4;

    println!("Segitiga siku-siku:");
    for i in 1..=n {
        for _ in 1..=i {
            print!("*");
        }
        println!();
    }

    println!("Piramida:");
    for i in 1..=n {
        for _ in 0..(n - i) {
            print!(" ");
        }
        for _ in 0..(2 * i - 1) {
            print!("*");
        }
        println!();
    }
}
```

**Output:**

```text
Segitiga siku-siku:
*
**
***
****
Piramida:
   *
  ***
 *****
*******
```

Cara singkat dengan `repeat`:

```rust
fn main() {
    let n = 4;
    for i in 1..=n {
        println!("{}{}", " ".repeat(n - i), "*".repeat(2 * i - 1));
    }
}
```

**Output:**

```text
   *
  ***
 *****
*******
```

### 12.4 Label Loop

Gunakan label `'nama:` untuk keluar dari loop luar dari dalam loop dalam.

```rust
fn main() {
    'luar: for a in 1..10 {
        for b in 1..10 {
            if a * b == 12 {
                println!("Ditemukan: {a} x {b}");
                break 'luar;
            }
        }
    }
}
```

**Output:**

```text
Ditemukan: 2 x 6
```

### 12.5 Nested Loop pada Array 2 Dimensi

```rust
fn main() {
    let matriks = [
        [1, 2, 3],
        [4, 5, 6],
    ];

    let mut total = 0;
    for baris in &matriks {
        for nilai in baris {
            print!("{nilai} ");
            total += nilai;
        }
        println!();
    }
    println!("Total: {total}");
}
```

**Output:**

```text
1 2 3 
4 5 6 
Total: 21
```

---

## Bab 13. Fungsi dan Rekursi

### 13.1 Parameter dan Nilai Balik

```rust
fn sapa(nama: &str) {
    println!("Halo, {nama}");
}

fn tambah(a: i32, b: i32) -> i32 {
    a + b // tanpa titik koma = nilai balik
}

fn main() {
    sapa("Dewi");
    println!("{}", tambah(3, 4));
}
```

**Output:**

```text
Halo, Dewi
7
```

Penamaan fungsi dan variabel memakai `snake_case`.

### 13.2 Statement dan Expression

- **Statement** melakukan sesuatu, tidak menghasilkan nilai (`let x = 5;`).
- **Expression** menghasilkan nilai (`5 + 1`, `if ... {}`, blok `{ ... }`).

```rust
fn main() {
    let y = {
        let a = 3;
        a * a + 1 // tanpa ; menjadi nilai blok
    };
    println!("{y}");
}
```

**Output:**

```text
10
```

```rust
// SENGAJA ERROR
fn kuadrat(x: i32) -> i32 {
    x * x; // titik koma membuat fungsi mengembalikan ()
}

fn main() {
    println!("{}", kuadrat(3));
}
```

### 13.3 `return` Lebih Awal

```rust
fn bagi(a: f64, b: f64) -> f64 {
    if b == 0.0 {
        return 0.0;
    }
    a / b
}

fn main() {
    println!("{} {}", bagi(10.0, 4.0), bagi(1.0, 0.0));
}
```

**Output:**

```text
2.5 0
```

### 13.4 Mengembalikan Banyak Nilai

```rust
fn luas_dan_keliling(p: u32, l: u32) -> (u32, u32) {
    (p * l, 2 * (p + l))
}

fn main() {
    let (luas, keliling) = luas_dan_keliling(8, 5);
    println!("Luas {luas}, keliling {keliling}");
}
```

**Output:**

```text
Luas 40, keliling 26
```

### 13.5 Rekursi

Fungsi yang memanggil dirinya sendiri. Selalu butuh **kasus dasar**.

```rust
fn faktorial(n: u64) -> u64 {
    if n <= 1 { 1 } else { n * faktorial(n - 1) }
}

fn fibonacci(n: u32) -> u64 {
    match n {
        0 => 0,
        1 => 1,
        _ => fibonacci(n - 1) + fibonacci(n - 2),
    }
}

fn fpb(a: u64, b: u64) -> u64 {
    if b == 0 { a } else { fpb(b, a % b) }
}

fn main() {
    println!("5! = {}", faktorial(5));
    println!("F(10) = {}", fibonacci(10));
    println!("FPB(48, 18) = {}", fpb(48, 18));
}
```

**Output:**

```text
5! = 120
F(10) = 55
FPB(48, 18) = 6
```

### 13.6 Fungsi sebagai Nilai

```rust
fn dobel(x: i32) -> i32 { x * 2 }
fn kuadrat(x: i32) -> i32 { x * x }

fn terapkan(f: fn(i32) -> i32, x: i32) -> i32 {
    f(x)
}

fn main() {
    println!("{}", terapkan(dobel, 5));
    println!("{}", terapkan(kuadrat, 5));
}
```

**Output:**

```text
10
25
```

---

## Bab 14. Array, Slice, dan Vector

### 14.1 Operasi Array

```rust
fn main() {
    let mut data = [5, 2, 9, 1, 7];

    println!("Asli     : {data:?}");
    println!("Berisi 9?: {}", data.contains(&9));
    println!("Maks     : {:?}", data.iter().max());
    println!("Min      : {:?}", data.iter().min());
    println!("Jumlah   : {}", data.iter().sum::<i32>());

    data.sort();
    println!("Urut     : {data:?}");
    data.reverse();
    println!("Terbalik : {data:?}");
}
```

**Output:**

```text
Asli     : [5, 2, 9, 1, 7]
Berisi 9?: true
Maks     : Some(9)
Min      : Some(1)
Jumlah   : 24
Urut     : [1, 2, 5, 7, 9]
Terbalik : [9, 7, 5, 2, 1]
```

Mengakses indeks di luar batas menyebabkan *panic* (bukan membaca memori sembarangan):

```rust
// SENGAJA PANIC
fn main() {
    let data = [1, 2, 3];
    let i = data.len() + 2;
    println!("{}", data[i]);
}
```

### 14.2 Slice

Slice adalah "jendela" ke sebagian data tanpa menyalinnya.

```rust
fn total(s: &[i32]) -> i32 {
    s.iter().sum()
}

fn main() {
    let a = [10, 20, 30, 40, 50];

    println!("{:?}", &a[1..4]);
    println!("{:?}", &a[..2]);
    println!("{:?}", &a[3..]);
    println!("Total semua   : {}", total(&a));
    println!("Total sebagian: {}", total(&a[1..4]));
}
```

**Output:**

```text
[20, 30, 40]
[10, 20]
[40, 50]
Total semua   : 150
Total sebagian: 90
```

### 14.3 Vector (`Vec<T>`)

Vector adalah daftar yang ukurannya bisa bertambah.

```rust
fn main() {
    let mut v: Vec<i32> = Vec::new();
    v.push(1);
    v.push(2);
    v.push(3);

    let w = vec![10, 20, 30];

    println!("{v:?} {w:?}");
    println!("pop    : {:?}", v.pop());
    v.insert(0, 100);
    println!("insert : {v:?}");
    v.remove(1);
    println!("remove : {v:?}");

    for x in v.iter_mut() {
        *x *= 10; // ubah isi lewat referensi
    }
    println!("x10    : {v:?}");

    v.retain(|&x| x > 100);
    println!("retain : {v:?}, panjang {}", v.len());
}
```

**Output:**

```text
[1, 2, 3] [10, 20, 30]
pop    : Some(3)
insert : [100, 1, 2]
remove : [100, 2]
x10    : [1000, 20]
retain : [1000], panjang 1
```

### 14.4 Vector 2 Dimensi

```rust
fn main() {
    let baris = 3;
    let kolom = 4;
    let mut grid = vec![vec![0; kolom]; baris];

    for i in 0..baris {
        for j in 0..kolom {
            grid[i][j] = i + j;
        }
    }

    for r in &grid {
        println!("{r:?}");
    }
}
```

**Output:**

```text
[0, 1, 2, 3]
[1, 2, 3, 4]
[2, 3, 4, 5]
```

---

## Bab 15. String

Ada dua jenis utama:

| | `&str` | `String` |
|---|---|---|
| Bentuk | Pinjaman potongan teks | Teks milik sendiri di heap |
| Bisa bertambah | Tidak | Ya (jika `mut`) |
| Contoh | `"halo"` | `String::from("halo")` |

### 15.1 Membuat dan Mengubah

```rust
fn main() {
    let mut s = String::from("Halo");
    s.push(' ');
    s.push_str("Rust");
    println!("{s}");

    let a = String::from("Selamat ");
    let b = String::from("pagi");
    let c = a + &b; // `a` berpindah, tidak bisa dipakai lagi
    println!("{c} | {b}");

    let d = format!("{c}, {b}!"); // tidak memindahkan apa pun
    println!("{d}");
}
```

**Output:**

```text
Halo Rust
Selamat pagi | pagi
Selamat pagi, pagi!
```

### 15.2 Method yang Sering Dipakai

```rust
fn main() {
    let s = "  Belajar Rust Itu Seru  ";
    let t = s.trim();

    println!("[{t}]");
    println!("panjang   : {}", t.len());
    println!("besar     : {}", t.to_uppercase());
    println!("kecil     : {}", t.to_lowercase());
    println!("ganti     : {}", t.replace("Seru", "Asyik"));
    println!("contains  : {}", t.contains("Rust"));
    println!("awalan    : {}", t.starts_with("Bel"));
    println!("posisi    : {:?}", t.find("Rust"));

    let kata: Vec<&str> = t.split_whitespace().collect();
    println!("kata      : {kata:?}");
    println!("gabung    : {}", kata.join("-"));

    let csv: Vec<&str> = "a,b,c".split(',').collect();
    println!("split     : {csv:?}");
}
```

**Output:**

```text
[Belajar Rust Itu Seru]
panjang   : 21
besar     : BELAJAR RUST ITU SERU
kecil     : belajar rust itu seru
ganti     : Belajar Rust Itu Asyik
contains  : true
awalan    : true
posisi    : Some(8)
kata      : ["Belajar", "Rust", "Itu", "Seru"]
gabung    : Belajar-Rust-Itu-Seru
split     : ["a", "b", "c"]
```

### 15.3 String adalah UTF-8

String tidak bisa diindeks dengan `s[0]`, karena satu karakter bisa lebih dari satu byte.

```rust
fn main() {
    let s = "aé🦀";

    println!("byte : {}", s.len());
    println!("char : {}", s.chars().count());
    println!("ke-2 : {:?}", s.chars().nth(1));

    for (posisi, c) in s.char_indices() {
        println!("byte ke-{posisi}: {c}");
    }

    let terbalik: String = s.chars().rev().collect();
    println!("{terbalik}");
}
```

**Output:**

```text
byte : 7
char : 3
ke-2 : Some('é')
byte ke-0: a
byte ke-1: é
byte ke-3: 🦀
🦀éa
```

---

# Bagian C. Fitur Khas Rust

> **Catatan jujur:** yang benar-benar menjadi ciri khas Rust adalah **ownership, borrow checker, dan lifetime**. Fitur lain di bagian ini (enum, trait, closure, iterator, dan sebagainya) juga ada dalam bentuk serupa di bahasa lain, tetapi di Rust cara kerjanya khas karena terikat dengan aturan ownership.

## Bab 16. Ownership

### 16.1 Tiga Aturan Ownership

1. Setiap nilai punya satu **pemilik** (*owner*).
2. Pada satu waktu hanya ada **satu** pemilik.
3. Saat pemilik keluar dari *scope*, nilainya dibuang (*drop*).

### 16.2 Stack dan Heap

| Stack | Heap |
|---|---|
| Ukuran diketahui saat kompilasi | Ukuran bisa berubah |
| Sangat cepat | Perlu alokasi |
| `i32`, `bool`, `char`, array | `String`, `Vec`, `Box` |

### 16.3 Scope dan Drop

```rust
fn main() {
    {
        let s = String::from("sementara");
        println!("{s}");
    } // s dibuang otomatis di sini

    println!("s sudah tidak ada");
}
```

**Output:**

```text
sementara
s sudah tidak ada
```

### 16.4 Move (Perpindahan Kepemilikan)

```rust
// SENGAJA ERROR
fn main() {
    let s1 = String::from("halo");
    let s2 = s1;          // kepemilikan PINDAH ke s2
    println!("{s1} {s2}"); // error: borrow of moved value: `s1`
}
```

Analogi: `s1` memberikan buku kepada `s2`. Setelah itu `s1` tidak memegang buku lagi.

### 16.5 Clone (Salinan Penuh)

```rust
fn main() {
    let s1 = String::from("halo");
    let s2 = s1.clone();
    println!("s1 = {s1}, s2 = {s2}");
}
```

**Output:**

```text
s1 = halo, s2 = halo
```

### 16.6 Copy

Tipe sederhana (integer, float, bool, char, tuple/array yang isinya Copy) **disalin otomatis**.

```rust
fn main() {
    let a = 5;
    let b = a; // disalin
    println!("a = {a}, b = {b}");
}
```

**Output:**

```text
a = 5, b = 5
```

### 16.7 Ownership dan Fungsi

```rust
fn ambil(s: String) {
    println!("Mengambil: {s}");
} // s dibuang

fn salin(n: i32) {
    println!("Menyalin: {n}");
}

fn buat() -> String {
    String::from("baru")
}

fn proses(mut s: String) -> String {
    s.push_str(" (diproses)");
    s // kepemilikan dikembalikan
}

fn main() {
    let a = String::from("teks");
    ambil(a); // a tidak bisa dipakai lagi

    let n = 10;
    salin(n);
    println!("n masih ada: {n}");

    let b = buat();
    let c = proses(b);
    println!("{c}");
}
```

**Output:**

```text
Mengambil: teks
Menyalin: 10
n masih ada: 10
baru (diproses)
```

### 16.8 Move di Dalam Loop

```rust
fn main() {
    let daftar = vec![String::from("a"), String::from("b")];

    for item in &daftar {
        println!("pinjam: {item}");
    }
    println!("daftar masih ada: {}", daftar.len());

    for item in daftar {
        println!("ambil: {item}");
    }
    // daftar sudah dipindahkan ke dalam loop di atas
}
```

**Output:**

```text
pinjam: a
pinjam: b
daftar masih ada: 2
ambil: a
ambil: b
```

---

## Bab 17. Borrowing dan Reference

Meminjam nilai tanpa mengambil kepemilikannya, memakai `&`.

### 17.1 Reference Immutable (`&T`)

```rust
fn panjang(s: &String) -> usize {
    s.len()
}

fn main() {
    let teks = String::from("pinjam");
    let n = panjang(&teks);
    println!("'{teks}' panjangnya {n}");
}
```

**Output:**

```text
'pinjam' panjangnya 6
```

Tip: untuk parameter, lebih fleksibel memakai `&str` daripada `&String`, dan `&[T]` daripada `&Vec<T>`.

### 17.2 Reference Mutable (`&mut T`)

```rust
fn tambah_seru(s: &mut String) {
    s.push('!');
}

fn gandakan(v: &mut Vec<i32>) {
    for x in v {
        *x *= 2;
    }
}

fn main() {
    let mut s = String::from("Halo");
    tambah_seru(&mut s);
    println!("{s}");

    let mut angka = vec![1, 2, 3];
    gandakan(&mut angka);
    println!("{angka:?}");
}
```

**Output:**

```text
Halo!
[2, 4, 6]
```

### 17.3 Aturan Borrowing

Pada satu waktu, pilih **salah satu**:
- banyak reference immutable `&T`, **atau**
- tepat satu reference mutable `&mut T`.

```rust
// SENGAJA ERROR
fn main() {
    let mut s = String::from("data");
    let a = &mut s;
    let b = &mut s; // error: dua pinjaman mutable sekaligus
    a.push('1');
    b.push('2');
}
```

```rust
// SENGAJA ERROR
fn main() {
    let mut v = vec![1, 2, 3];
    let pertama = &v[0];
    v.push(4);               // error: v sedang dipinjam
    println!("{pertama}");
}
```

Mengapa dilarang? `push` bisa memindahkan isi vector ke alamat baru, sehingga `pertama` menunjuk memori yang sudah tidak berlaku.

### 17.4 Pinjaman Berakhir Setelah Pemakaian Terakhir

```rust
fn main() {
    let mut s = String::from("data");

    let a = &s;
    let b = &s;
    println!("{a} {b}"); // a dan b selesai dipakai di sini

    let c = &mut s;      // sekarang boleh
    c.push_str(" baru");
    println!("{c}");
}
```

**Output:**

```text
data data
data baru
```

### 17.5 Tidak Ada Dangling Reference

```rust
// SENGAJA ERROR
fn buat() -> &String {
    let s = String::from("hilang");
    &s // error: s dibuang saat fungsi selesai
}

fn main() {
    println!("{}", buat());
}
```

Solusinya: kembalikan `String` (pindahkan kepemilikan).

### 17.6 Slice String

```rust
fn kata_pertama(s: &str) -> &str {
    s.split_whitespace().next().unwrap_or("")
}

fn main() {
    let kalimat = String::from("selamat belajar rust");
    println!("{}", kata_pertama(&kalimat));
    println!("{}", &kalimat[8..15]);
}
```

**Output:**

```text
selamat
belajar
```

---

## Bab 18. Struct dan Method

### 18.1 Mendefinisikan Struct

```rust
#[derive(Debug, Clone)]
struct Siswa {
    nama: String,
    kelas: u8,
    nilai: f64,
}

fn main() {
    let mut a = Siswa {
        nama: String::from("Rina"),
        kelas: 10,
        nilai: 88.0,
    };
    a.nilai = 90.0; // seluruh instance harus mut

    println!("{} kelas {} nilai {}", a.nama, a.kelas, a.nilai);

    // struct update syntax
    let b = Siswa {
        nama: String::from("Tono"),
        ..a.clone()
    };
    println!("{b:?}");
    println!("{a:#?}"); // format debug rapi
}
```

**Output:**

```text
Rina kelas 10 nilai 90
Siswa { nama: "Tono", kelas: 10, nilai: 90.0 }
Siswa {
    nama: "Rina",
    kelas: 10,
    nilai: 90.0,
}
```

### 18.2 Method dan Associated Function

| Parameter pertama | Arti |
|---|---|
| `&self` | Membaca |
| `&mut self` | Mengubah |
| `self` | Mengambil kepemilikan |
| tanpa `self` | Associated function, dipanggil dengan `Tipe::fungsi()` |

```rust
#[derive(Debug)]
struct Persegi {
    lebar: u32,
    tinggi: u32,
}

impl Persegi {
    fn new(lebar: u32, tinggi: u32) -> Self {
        Self { lebar, tinggi } // field init shorthand
    }

    fn sisi(s: u32) -> Self {
        Self::new(s, s)
    }

    fn luas(&self) -> u32 {
        self.lebar * self.tinggi
    }

    fn muat(&self, lain: &Persegi) -> bool {
        self.lebar >= lain.lebar && self.tinggi >= lain.tinggi
    }

    fn perbesar(&mut self, faktor: u32) {
        self.lebar *= faktor;
        self.tinggi *= faktor;
    }

    fn ke_tuple(self) -> (u32, u32) {
        (self.lebar, self.tinggi)
    }
}

fn main() {
    let mut a = Persegi::new(4, 5);
    let b = Persegi::sisi(3);

    println!("Luas a: {}", a.luas());
    println!("a memuat b? {}", a.muat(&b));
    a.perbesar(2);
    println!("{a:?}");
    println!("{:?}", a.ke_tuple()); // a tidak bisa dipakai lagi
}
```

**Output:**

```text
Luas a: 20
a memuat b? true
Persegi { lebar: 8, tinggi: 10 }
(8, 10)
```

### 18.3 Tuple Struct dan Unit Struct

```rust
struct Meter(f64);
struct Rgb(u8, u8, u8);
struct Penanda; // unit struct

fn main() {
    let jarak = Meter(12.5);
    let merah = Rgb(255, 0, 0);
    let _p = Penanda;

    println!("{} m", jarak.0);
    println!("{} {} {}", merah.0, merah.1, merah.2);
}
```

**Output:**

```text
12.5 m
255 0 0
```

Tuple struct satu field (*newtype*) mencegah salah campur satuan: `Meter` tidak bisa tertukar dengan `Kilogram`.

---

## Bab 19. Enum, `Option`, dan Pattern Matching

### 19.1 Enum dengan Data

Setiap varian enum Rust bisa membawa data yang berbeda.

```rust
enum Bangun {
    Lingkaran(f64),
    PersegiPanjang { p: f64, l: f64 },
    Segitiga(f64, f64),
}

impl Bangun {
    fn luas(&self) -> f64 {
        match self {
            Bangun::Lingkaran(r) => std::f64::consts::PI * r * r,
            Bangun::PersegiPanjang { p, l } => p * l,
            Bangun::Segitiga(a, t) => 0.5 * a * t,
        }
    }
}

fn main() {
    let daftar = [
        Bangun::Lingkaran(7.0),
        Bangun::PersegiPanjang { p: 4.0, l: 3.0 },
        Bangun::Segitiga(6.0, 5.0),
    ];

    for b in &daftar {
        println!("{:.2}", b.luas());
    }
}
```

**Output:**

```text
153.94
12.00
15.00
```

Jika Anda menambah varian baru dan lupa menanganinya di `match`, compiler akan menolak.

### 19.2 `Option<T>`: Pengganti `null`

Rust tidak punya `null`. Nilai yang mungkin kosong ditulis sebagai:

```text
enum Option<T> {
    Some(T),  // ada nilai
    None,     // kosong
}
```

```rust
fn cari_genap(data: &[i32]) -> Option<i32> {
    for &x in data {
        if x % 2 == 0 {
            return Some(x);
        }
    }
    None
}

fn main() {
    match cari_genap(&[1, 3, 4, 5]) {
        Some(n) => println!("Genap pertama: {n}"),
        None => println!("Tidak ada"),
    }

    let kosong = cari_genap(&[1, 3]);
    println!("{}", kosong.unwrap_or(-1));
    println!("{}", kosong.is_none());

    let hasil = cari_genap(&[8]).map(|n| n * 10);
    println!("{hasil:?}");
}
```

**Output:**

```text
Genap pertama: 4
-1
true
Some(80)
```

### 19.3 `if let`, `let else`, dan `while let`

```rust
fn proses(input: &str) {
    // let else: keluar lebih awal jika pola tidak cocok
    let Ok(n) = input.parse::<i32>() else {
        println!("'{input}' bukan angka");
        return;
    };
    println!("angka: {n}");
}

fn main() {
    let warna: Option<&str> = Some("biru");

    // if let: hanya peduli pada satu pola
    if let Some(w) = warna {
        println!("Warna {w}");
    } else {
        println!("Tanpa warna");
    }

    proses("42");
    proses("abc");

    // while let: ulangi selama pola cocok
    let mut tumpukan = vec![1, 2, 3];
    while let Some(atas) = tumpukan.pop() {
        println!("ambil {atas}");
    }
}
```

**Output:**

```text
Warna biru
angka: 42
'abc' bukan angka
ambil 3
ambil 2
ambil 1
```

### 19.4 Let Chain (Edisi 2024)

Beberapa pola dan kondisi bisa digabung dalam satu `if`, tanpa nested. Butuh Rust 1.88 atau lebih baru.

```rust
fn main() {
    let input: Option<&str> = Some("15");

    if let Some(teks) = input
        && let Ok(n) = teks.parse::<i32>()
        && n > 10
    {
        println!("{n} lebih dari 10");
    }
}
```

**Output:**

```text
15 lebih dari 10
```

Jika memakai `rustc` langsung, tambahkan `--edition 2024`.

### 19.5 Destructuring Lanjutan dan `matches!`

```rust
struct Titik { x: i32, y: i32 }

enum Perintah {
    Keluar,
    Gerak(Titik),
    Tulis(String),
}

fn jalankan(p: &Perintah) {
    match p {
        Perintah::Keluar => println!("keluar"),
        Perintah::Gerak(Titik { x: 0, y }) => println!("vertikal {y}"),
        Perintah::Gerak(Titik { x, .. }) => println!("x = {x}"),
        Perintah::Tulis(s) if s.is_empty() => println!("kosong"),
        Perintah::Tulis(s) => println!("tulis {s}"),
    }
}

fn main() {
    jalankan(&Perintah::Gerak(Titik { x: 0, y: 3 }));
    jalankan(&Perintah::Gerak(Titik { x: 5, y: 3 }));
    jalankan(&Perintah::Tulis(String::from("hai")));
    jalankan(&Perintah::Tulis(String::new()));
    jalankan(&Perintah::Keluar);

    println!("{}", matches!('c', 'a'..='z'));

    let arr = [1, 2, 3, 4, 5];
    if let [awal, .., akhir] = &arr[..] {
        println!("{awal} ... {akhir}");
    }
}
```

**Output:**

```text
vertikal 3
x = 5
tulis hai
kosong
keluar
true
1 ... 5
```

---

## Bab 20. Koleksi: `HashMap` dan `HashSet`

### 20.1 `HashMap` (Pasangan Kunci dan Nilai)

```rust
use std::collections::HashMap;

fn main() {
    let mut nilai = HashMap::new();
    nilai.insert("Ana", 80);
    nilai.insert("Bima", 75);
    nilai.insert("Ana", 85); // menimpa

    println!("{:?}", nilai.get("Ana"));
    println!("{:?}", nilai.get("Citra"));

    nilai.entry("Citra").or_insert(90); // isi jika belum ada
    if let Some(n) = nilai.get_mut("Bima") {
        *n += 5;
    }
    nilai.remove("Ana");

    // urutan HashMap acak, urutkan dulu agar konsisten
    let mut nama: Vec<_> = nilai.keys().collect();
    nama.sort();
    for k in nama {
        println!("{k}: {}", nilai[k]);
    }
}
```

**Output:**

```text
Some(85)
None
Bima: 80
Citra: 90
```

### 20.2 Menghitung Frekuensi Kata

`BTreeMap` mirip `HashMap`, tetapi kuncinya selalu terurut.

```rust
use std::collections::BTreeMap;

fn main() {
    let kalimat = "saya suka rust saya belajar rust";
    let mut hitung = BTreeMap::new();

    for kata in kalimat.split_whitespace() {
        *hitung.entry(kata).or_insert(0) += 1;
    }

    for (kata, n) in &hitung {
        println!("{kata}: {n}");
    }
}
```

**Output:**

```text
belajar: 1
rust: 2
saya: 2
suka: 1
```

### 20.3 `HashSet` (Himpunan Unik)

```rust
use std::collections::HashSet;

fn urut(it: impl Iterator<Item = i32>) -> Vec<i32> {
    let mut v: Vec<i32> = it.collect();
    v.sort();
    v
}

fn main() {
    let a: HashSet<i32> = [1, 2, 3, 3, 4].into_iter().collect();
    let b: HashSet<i32> = [3, 4, 5].into_iter().collect();

    println!("jumlah a : {}", a.len());
    println!("gabungan : {:?}", urut(a.union(&b).copied()));
    println!("irisan   : {:?}", urut(a.intersection(&b).copied()));
    println!("selisih  : {:?}", urut(a.difference(&b).copied()));
}
```

**Output:**

```text
jumlah a : 4
gabungan : [1, 2, 3, 4, 5]
irisan   : [3, 4]
selisih  : [1, 2]
```

Koleksi lain: `VecDeque` (antrean dua arah), `BTreeSet`, `BinaryHeap` (antrean prioritas).

---

## Bab 21. Penanganan Error

Rust tidak memakai *exception*. Ada dua jenis error:

| Jenis | Alat |
|---|---|
| Tidak bisa dipulihkan (bug) | `panic!` |
| Bisa dipulihkan | `Result<T, E>` |

### 21.1 `panic!` dan `assert!`

```rust
// SENGAJA PANIC
fn main() {
    let saldo = -5;
    assert!(saldo >= 0, "saldo tidak boleh negatif: {saldo}");
}
```

### 21.2 `Result`

```text
enum Result<T, E> {
    Ok(T),   // berhasil
    Err(E),  // gagal
}
```

```rust
fn bagi(a: i32, b: i32) -> Result<i32, String> {
    if b == 0 {
        Err(String::from("pembagi tidak boleh nol"))
    } else {
        Ok(a / b)
    }
}

fn main() {
    for b in [2, 0] {
        match bagi(10, b) {
            Ok(h) => println!("hasil: {h}"),
            Err(e) => println!("error: {e}"),
        }
    }

    println!("{}", bagi(9, 0).unwrap_or(0));
    println!("{}", bagi(9, 3).expect("harus berhasil"));
}
```

**Output:**

```text
hasil: 5
error: pembagi tidak boleh nol
0
3
```

`unwrap()` dan `expect()` akan *panic* jika gagal. Pakai hanya untuk latihan atau saat gagal memang mustahil.

### 21.3 Operator `?`

`?` berarti: jika `Ok`, ambil nilainya. Jika `Err`, langsung kembalikan error ke pemanggil.

```rust
use std::num::ParseIntError;

fn jumlahkan(a: &str, b: &str) -> Result<i32, ParseIntError> {
    let x: i32 = a.trim().parse()?;
    let y: i32 = b.trim().parse()?;
    Ok(x + y)
}

fn main() {
    println!("{:?}", jumlahkan("10", "20"));
    println!("{:?}", jumlahkan("10", "dua"));
}
```

**Output:**

```text
Ok(30)
Err(ParseIntError { kind: InvalidDigit })
```

### 21.4 Tipe Error Buatan Sendiri

```rust
use std::error::Error;
use std::fmt;
use std::num::ParseIntError;

#[derive(Debug)]
enum UmurError {
    BukanAngka(ParseIntError),
    TerlaluBesar(u32),
}

impl fmt::Display for UmurError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            UmurError::BukanAngka(e) => write!(f, "bukan angka: {e}"),
            UmurError::TerlaluBesar(n) => write!(f, "umur {n} tidak masuk akal"),
        }
    }
}

impl Error for UmurError {}

// agar `?` bisa mengubah ParseIntError menjadi UmurError
impl From<ParseIntError> for UmurError {
    fn from(e: ParseIntError) -> Self {
        UmurError::BukanAngka(e)
    }
}

fn baca_umur(s: &str) -> Result<u32, UmurError> {
    let n: u32 = s.parse()?;
    if n > 150 {
        return Err(UmurError::TerlaluBesar(n));
    }
    Ok(n)
}

fn main() -> Result<(), Box<dyn Error>> {
    for s in ["25", "abc", "999"] {
        match baca_umur(s) {
            Ok(n) => println!("umur {n}"),
            Err(e) => println!("{e}"),
        }
    }

    let n = baca_umur("40")?; // main juga boleh memakai ?
    println!("selesai, {n}");
    Ok(())
}
```

**Output:**

```text
umur 25
bukan angka: invalid digit found in string
umur 999 tidak masuk akal
selesai, 40
```

---

## Bab 22. Generics

Menulis satu kode untuk banyak tipe.

### 22.1 Fungsi Generik

```rust
fn terbesar<T: PartialOrd + Copy>(data: &[T]) -> T {
    let mut maks = data[0]; // asumsi data tidak kosong
    for &x in data {
        if x > maks {
            maks = x;
        }
    }
    maks
}

fn main() {
    println!("{}", terbesar(&[3, 9, 2]));
    println!("{}", terbesar(&[1.5, 0.2]));
    println!("{}", terbesar(&['a', 'z', 'm']));
}
```

**Output:**

```text
9
1.5
z
```

`T: PartialOrd + Copy` disebut **trait bound**: `T` harus bisa dibandingkan dan disalin.

### 22.2 Struct dan Enum Generik

```rust
use std::fmt::Display;

struct Pasangan<T, U> {
    kiri: T,
    kanan: U,
}

impl<T: Display, U: Display> Pasangan<T, U> {
    fn tampil(&self) {
        println!("({}, {})", self.kiri, self.kanan);
    }
}

struct Tumpukan<T> {
    isi: Vec<T>,
}

impl<T> Tumpukan<T> {
    fn new() -> Self {
        Self { isi: Vec::new() }
    }
    fn push(&mut self, x: T) {
        self.isi.push(x);
    }
    fn pop(&mut self) -> Option<T> {
        self.isi.pop()
    }
}

fn main() {
    Pasangan { kiri: 1, kanan: "satu" }.tampil();

    let mut t = Tumpukan::new();
    t.push("a");
    t.push("b");
    println!("{:?}", t.pop());
    println!("{:?}", t.pop());
    println!("{:?}", t.pop());
}
```

**Output:**

```text
(1, satu)
Some("b")
Some("a")
None
```

### 22.3 Klausa `where` dan Const Generics

```rust
use std::fmt::Debug;

fn cetak<T>(x: T)
where
    T: Debug + Clone,
{
    println!("{:?}", x.clone());
}

fn jumlah<const N: usize>(a: [i32; N]) -> i32 {
    println!("ukuran array: {N}");
    a.iter().sum()
}

fn main() {
    cetak(vec![1, 2]);
    println!("{}", jumlah([1, 2, 3]));
    println!("{}", jumlah([1, 2, 3, 4, 5]));
}
```

**Output:**

```text
[1, 2]
ukuran array: 3
6
ukuran array: 5
15
```

Generics di Rust tidak menambah biaya saat program berjalan, karena compiler membuat versi khusus untuk tiap tipe (*monomorphization*).

---

## Bab 23. Trait

Trait mendefinisikan **perilaku** yang bisa dimiliki banyak tipe (mirip *interface*).

### 23.1 Definisi, Implementasi, dan Default Method

```rust
trait Suara {
    fn nama(&self) -> String;
    fn bunyi(&self) -> String;

    // default method
    fn perkenalan(&self) -> String {
        format!("{} berbunyi {}", self.nama(), self.bunyi())
    }
}

struct Kucing;
struct Sapi;

impl Suara for Kucing {
    fn nama(&self) -> String { "Kucing".into() }
    fn bunyi(&self) -> String { "meong".into() }
}

impl Suara for Sapi {
    fn nama(&self) -> String { "Sapi".into() }
    fn bunyi(&self) -> String { "moo".into() }
    fn perkenalan(&self) -> String { "Saya sapi, moo!".into() }
}

fn main() {
    println!("{}", Kucing.perkenalan());
    println!("{}", Sapi.perkenalan());
}
```

**Output:**

```text
Kucing berbunyi meong
Saya sapi, moo!
```

### 23.2 Trait sebagai Parameter: Static dan Dynamic Dispatch

```rust
trait Luas {
    fn luas(&self) -> f64;
}

struct Persegi(f64);
struct Lingkaran(f64);

impl Luas for Persegi {
    fn luas(&self) -> f64 { self.0 * self.0 }
}

impl Luas for Lingkaran {
    fn luas(&self) -> f64 { 3.14 * self.0 * self.0 }
}

// static dispatch: ditentukan saat kompilasi (cepat)
fn cetak(x: &impl Luas) {
    println!("{:.2}", x.luas());
}

fn cetak_generik<T: Luas>(x: &T) {
    cetak(x);
}

// dynamic dispatch: koleksi berisi tipe berbeda
fn total(daftar: &[Box<dyn Luas>]) -> f64 {
    daftar.iter().map(|b| b.luas()).sum()
}

// mengembalikan "sesuatu yang punya trait Luas"
fn default_bangun() -> impl Luas {
    Persegi(1.0)
}

fn main() {
    cetak(&Persegi(3.0));
    cetak_generik(&Lingkaran(2.0));
    cetak(&default_bangun());

    let daftar: Vec<Box<dyn Luas>> =
        vec![Box::new(Persegi(2.0)), Box::new(Lingkaran(1.0))];
    println!("total {:.2}", total(&daftar));
}
```

**Output:**

```text
9.00
12.56
1.00
total 7.14
```

### 23.3 Derive

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Hash, Default)]
struct Versi {
    mayor: u32,
    minor: u32,
}

fn main() {
    let a = Versi { mayor: 1, minor: 2 };
    let b = a; // Copy
    let c = Versi::default();

    println!("{a:?}");
    println!("{}", a == b);
    println!("{}", a > c);

    let mut daftar = vec![a, c];
    daftar.sort();
    println!("{daftar:?}");
}
```

**Output:**

```text
Versi { mayor: 1, minor: 2 }
true
true
[Versi { mayor: 0, minor: 0 }, Versi { mayor: 1, minor: 2 }]
```

### 23.4 `Display` dan Operator Overloading

```rust
use std::fmt;
use std::ops::Add;

#[derive(Clone, Copy)]
struct Vektor {
    x: i32,
    y: i32,
}

impl Add for Vektor {
    type Output = Vektor; // associated type

    fn add(self, lain: Vektor) -> Vektor {
        Vektor { x: self.x + lain.x, y: self.y + lain.y }
    }
}

impl fmt::Display for Vektor {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "({}, {})", self.x, self.y)
    }
}

fn main() {
    let a = Vektor { x: 1, y: 2 };
    let b = Vektor { x: 3, y: 4 };
    println!("{a} + {b} = {}", a + b);
}
```

**Output:**

```text
(1, 2) + (3, 4) = (4, 6)
```

### 23.5 Menambah Method pada Tipe yang Sudah Ada

```rust
trait Cek {
    fn genap(&self) -> bool;
}

impl Cek for i32 {
    fn genap(&self) -> bool {
        self % 2 == 0
    }
}

fn main() {
    println!("{} {}", 4.genap(), 7.genap());
}
```

**Output:**

```text
true false
```

Aturan **orphan rule**: Anda hanya boleh membuat `impl Trait for Tipe` jika trait atau tipenya milik crate Anda.

---

## Bab 24. Lifetime

Lifetime memberi tahu compiler **berapa lama sebuah reference tetap valid**. Biasanya ditebak otomatis. Anotasi diperlukan saat compiler tidak bisa menebak.

### 24.1 Masalahnya

```rust
// SENGAJA ERROR
fn lebih_panjang(a: &str, b: &str) -> &str {
    // error: hasil meminjam dari a atau b?
    if a.len() >= b.len() { a } else { b }
}

fn main() {
    println!("{}", lebih_panjang("ab", "c"));
}
```

### 24.2 Anotasi Lifetime

```rust
fn lebih_panjang<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() >= b.len() { a } else { b }
}

fn main() {
    let x = String::from("panjang sekali");
    let y = String::from("pendek");
    println!("{}", lebih_panjang(&x, &y));
}
```

**Output:**

```text
panjang sekali
```

`'a` dibaca: "hasil hanya valid selama `a` **dan** `b` sama-sama valid". Anotasi **tidak** memperpanjang umur data.

```rust
// SENGAJA ERROR
fn lebih_panjang<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() >= b.len() { a } else { b }
}

fn main() {
    let x = String::from("panjang sekali");
    let hasil;
    {
        let y = String::from("pendek");
        hasil = lebih_panjang(&x, &y);
    } // y dibuang di sini
    println!("{hasil}"); // error: `y` does not live long enough
}
```

### 24.3 Lifetime pada Struct

```rust
struct Kutipan<'a> {
    isi: &'a str,
}

impl<'a> Kutipan<'a> {
    fn kata_pertama(&self) -> &'a str {
        self.isi.split_whitespace().next().unwrap_or("")
    }
}

fn main() {
    let buku = String::from("Rajin pangkal pandai");
    let k = Kutipan { isi: &buku };
    println!("{} | {}", k.isi, k.kata_pertama());
}
```

**Output:**

```text
Rajin pangkal pandai | Rajin
```

### 24.4 `'static`

Reference yang valid sepanjang program, misalnya teks literal.

```rust
fn slogan() -> &'static str {
    "Aman dan cepat"
}

fn main() {
    println!("{}", slogan());
}
```

**Output:**

```text
Aman dan cepat
```

---

## Bab 25. Closure

Closure adalah fungsi tanpa nama yang bisa **menangkap variabel** di sekitarnya.

### 25.1 Sintaks

```rust
fn main() {
    let tambah_satu = |x: i32| x + 1;
    let kali = |a, b| a * b;
    let blok = |x: i32| {
        let y = x * x;
        y + 1
    };

    println!("{} {} {}", tambah_satu(5), kali(3, 4), blok(3));
}
```

**Output:**

```text
6 12 10
```

### 25.2 Cara Menangkap Variabel

```rust
fn main() {
    let batas = 10;
    let lebih = |x| x > batas; // pinjam immutable
    println!("{}", lebih(15));

    let mut hitung = 0;
    let mut naik = || hitung += 1; // pinjam mutable
    naik();
    naik();
    println!("{hitung}");

    let nama = String::from("Rust");
    let sapa = move || println!("Halo {nama}"); // pindahkan kepemilikan
    sapa();
}
```

**Output:**

```text
true
2
Halo Rust
```

### 25.3 `Fn`, `FnMut`, `FnOnce`

| Trait | Arti |
|---|---|
| `Fn` | Hanya membaca, bisa dipanggil berkali-kali |
| `FnMut` | Mengubah tangkapan |
| `FnOnce` | Bisa jadi mengonsumsi tangkapan, minimal bisa dipanggil sekali |

```rust
fn dua_kali(f: impl Fn(i32) -> i32, x: i32) -> i32 {
    f(f(x))
}

fn ulang(mut f: impl FnMut(), n: u32) {
    for _ in 0..n {
        f();
    }
}

fn sekali(f: impl FnOnce() -> String) -> String {
    f()
}

fn pembuat_pengali(k: i32) -> impl Fn(i32) -> i32 {
    move |x| x * k
}

fn main() {
    println!("{}", dua_kali(|x| x + 3, 10));

    let mut total = 0;
    ulang(|| total += 5, 4);
    println!("{total}");

    let s = String::from("milikku");
    println!("{}", sekali(move || s));

    let tiga = pembuat_pengali(3);
    println!("{}", tiga(7));
}
```

**Output:**

```text
16
20
milikku
21
```

---

## Bab 26. Iterator

Iterator menghasilkan elemen satu per satu. Iterator bersifat **lazy**: tidak bekerja sebelum "dikonsumsi".

### 26.1 Tiga Cara Mengiterasi

| Method | Menghasilkan | Koleksi setelahnya |
|---|---|---|
| `iter()` | `&T` | Masih bisa dipakai |
| `iter_mut()` | `&mut T` | Masih bisa dipakai |
| `into_iter()` | `T` | Dikonsumsi |

```rust
fn main() {
    let v = vec![1, 2, 3];
    let mut it = v.iter();

    println!("{:?}", it.next());
    println!("{:?}", it.next());
    println!("{:?}", it.next());
    println!("{:?}", it.next());
}
```

**Output:**

```text
Some(1)
Some(2)
Some(3)
None
```

### 26.2 Adapter dan Consumer

```rust
fn main() {
    let a = [1, 2, 3, 4, 5, 6];

    let kuadrat: Vec<i32> = a.iter().map(|x| x * x).collect();
    let genap: Vec<&i32> = a.iter().filter(|x| *x % 2 == 0).collect();
    let total: i32 = a.iter().sum();
    let kali: i32 = a.iter().product();
    let gabung = a.iter().fold(String::new(), |acc, x| acc + &x.to_string());

    println!("{kuadrat:?}");
    println!("{genap:?}");
    println!("{total} {kali} {gabung}");

    println!("{:?}", a.iter().find(|&&x| x > 3));
    println!("{:?}", a.iter().position(|&x| x == 4));
    println!("{}", a.iter().any(|&x| x == 6));
    println!("{}", a.iter().all(|&x| x > 0));
    println!("{}", a.iter().filter(|&&x| x > 2).count());
}
```

**Output:**

```text
[1, 4, 9, 16, 25, 36]
[2, 4, 6]
21 720 123456
Some(4)
Some(3)
true
true
4
```

### 26.3 Merangkai Iterator

```rust
fn main() {
    let nama = ["Ani", "Budi", "Cici"];
    let nilai = [80, 65, 90];

    let lulus: Vec<String> = nama
        .iter()
        .zip(nilai.iter())
        .filter(|(_, n)| **n >= 70)
        .map(|(nm, n)| format!("{nm}:{n}"))
        .collect();
    println!("{lulus:?}");

    let r: Vec<u32> = (1..).filter(|x| x % 7 == 0).skip(1).take(3).collect();
    println!("{r:?}");

    let c: Vec<i32> = (1..=3).chain(7..=8).collect();
    println!("{c:?}");

    for potong in [1, 2, 3, 4, 5].chunks(2) {
        print!("{potong:?}");
    }
    println!();

    for jendela in [1, 2, 3, 4].windows(2) {
        print!("{jendela:?}");
    }
    println!();
}
```

**Output:**

```text
["Ani:80", "Cici:90"]
[14, 21, 28]
[1, 2, 3, 7, 8]
[1, 2][3, 4][5]
[1, 2][2, 3][3, 4]
```

### 26.4 Membuat Iterator Sendiri

```rust
struct Hitung {
    n: u32,
}

impl Iterator for Hitung {
    type Item = u32;

    fn next(&mut self) -> Option<u32> {
        if self.n < 5 {
            self.n += 1;
            Some(self.n)
        } else {
            None
        }
    }
}

fn main() {
    for x in (Hitung { n: 0 }) {
        print!("{x} ");
    }
    println!();

    // semua method iterator otomatis tersedia
    let s: u32 = Hitung { n: 0 }.map(|x| x * 10).sum();
    println!("{s}");
}
```

**Output:**

```text
1 2 3 4 5 
150
```

---

## Bab 27. Module dan Crate

### 27.1 Module dalam Satu File

Semua item bersifat **private** kecuali diberi `pub`.

```rust
mod geometri {
    pub mod datar {
        pub fn luas_persegi(s: f64) -> f64 {
            kuadrat(s)
        }

        fn kuadrat(x: f64) -> f64 {
            x * x
        }
    }

    pub struct Titik {
        pub x: i32,
        rahasia: i32,
    }

    impl Titik {
        pub fn new(x: i32) -> Self {
            Self { x, rahasia: x * 100 }
        }
        pub fn intip(&self) -> i32 {
            self.rahasia
        }
    }
}

use geometri::Titik;
use geometri::datar::luas_persegi;

fn main() {
    println!("{}", luas_persegi(4.0));
    let t = Titik::new(3);
    println!("{} {}", t.x, t.intip());
}
```

**Output:**

```text
16
3 300
```

### 27.2 Module dalam File Terpisah

```text
src/
├── main.rs
├── matematika.rs
└── matematika/
    └── statistik.rs
```

Isi `src/matematika.rs`:

```text
pub mod statistik;

pub fn tambah(a: i32, b: i32) -> i32 {
    a + b
}
```

Isi `src/matematika/statistik.rs`:

```text
pub fn rata(d: &[f64]) -> f64 {
    d.iter().sum::<f64>() / d.len() as f64
}
```

Isi `src/main.rs`:

```text
mod matematika;

use matematika::statistik;

fn main() {
    println!("{}", matematika::tambah(1, 2));
    println!("{}", statistik::rata(&[2.0, 4.0]));
}
```

Kata kunci jalur: `crate::` (akar proyek), `super::` (induk), `self::` (modul ini).

### 27.3 Memakai Crate dari Luar

```bash
cargo add rand
```

Perintah itu menambahkan library ke bagian `[dependencies]` pada `Cargo.toml`. Dokumentasi tiap library tersedia di <https://docs.rs>. Modul ini sengaja hanya memakai *standard library*.

---

## Bab 28. Testing

Pengujian sudah tersedia bawaan. Salin kode ini ke `src/main.rs`, lalu jalankan `cargo test`.

```rust
// MODE TEST
pub fn tambah(a: i32, b: i32) -> i32 {
    a + b
}

pub fn bagi(a: i32, b: i32) -> i32 {
    if b == 0 {
        panic!("pembagi nol");
    }
    a / b
}

fn main() {
    println!("{} {}", tambah(1, 2), bagi(6, 3));
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn tambah_benar() {
        assert_eq!(tambah(2, 3), 5);
        assert_ne!(tambah(2, 3), 6);
        assert!(tambah(1, 1) > 0, "harus positif");
    }

    #[test]
    #[should_panic(expected = "pembagi nol")]
    fn bagi_nol_panic() {
        bagi(1, 0);
    }

    #[test]
    fn pakai_result() -> Result<(), String> {
        if bagi(8, 2) == 4 {
            Ok(())
        } else {
            Err(String::from("salah"))
        }
    }
}
```

---

## Bab 29. Smart Pointer

| Tipe | Kegunaan |
|---|---|
| `Box<T>` | Menaruh data di heap, satu pemilik |
| `Rc<T>` | Banyak pemilik (satu thread) |
| `RefCell<T>` | Mengubah data lewat reference immutable, dicek saat berjalan |
| `Arc<T>` | Seperti `Rc`, aman antar thread |
| `Weak<T>` | Reference yang tidak menambah kepemilikan |

### 29.1 `Box<T>` dan Tipe Rekursif

```rust
#[derive(Debug)]
enum Daftar {
    Isi(i32, Box<Daftar>),
    Habis,
}

use Daftar::{Habis, Isi};

fn total(d: &Daftar) -> i32 {
    match d {
        Isi(x, sisa) => x + total(sisa),
        Habis => 0,
    }
}

fn main() {
    let d = Isi(1, Box::new(Isi(2, Box::new(Isi(3, Box::new(Habis))))));
    println!("{}", total(&d));

    let b = Box::new(5);
    println!("{}", *b + 1);
}
```

**Output:**

```text
6
6
```

### 29.2 `Drop`

```rust
struct Penjaga(&'static str);

impl Drop for Penjaga {
    fn drop(&mut self) {
        println!("membuang {}", self.0);
    }
}

fn main() {
    let _a = Penjaga("a");
    let b = Penjaga("b");
    let _c = Penjaga("c");

    drop(b); // buang lebih awal
    println!("akhir main");
}
```

**Output:**

```text
membuang b
akhir main
membuang c
membuang a
```

### 29.3 `Deref`

```rust
use std::ops::Deref;

struct Bungkus<T>(T);

impl<T> Deref for Bungkus<T> {
    type Target = T;
    fn deref(&self) -> &T {
        &self.0
    }
}

fn sapa(s: &str) {
    println!("halo {s}");
}

fn main() {
    let b = Bungkus(String::from("dunia"));
    println!("{}", b.len()); // method String langsung bisa dipakai
    sapa(&b);                // &Bungkus<String> -> &String -> &str
}
```

**Output:**

```text
5
halo dunia
```

### 29.4 `Rc<T>`

```rust
use std::rc::Rc;

fn main() {
    let a = Rc::new(String::from("bersama"));
    println!("pemilik: {}", Rc::strong_count(&a));

    let b = Rc::clone(&a);
    {
        let c = Rc::clone(&a);
        println!("{c}, pemilik: {}", Rc::strong_count(&a));
    }
    println!("{b}, pemilik: {}", Rc::strong_count(&a));
}
```

**Output:**

```text
pemilik: 1
bersama, pemilik: 3
bersama, pemilik: 2
```

### 29.5 `Rc<RefCell<T>>`

```rust
use std::cell::RefCell;
use std::rc::Rc;

fn main() {
    let saldo = Rc::new(RefCell::new(100));
    let ayah = Rc::clone(&saldo);
    let ibu = Rc::clone(&saldo);

    *ayah.borrow_mut() += 50;
    *ibu.borrow_mut() -= 30;

    println!("saldo: {}", saldo.borrow());
}
```

**Output:**

```text
saldo: 120
```

`RefCell` tetap menegakkan aturan borrowing, tetapi pelanggarannya menjadi *panic* saat program berjalan.

### 29.6 `Weak<T>`: Mencegah Siklus

```rust
use std::rc::{Rc, Weak};

fn main() {
    let lemah: Weak<i32>;
    {
        let kuat = Rc::new(7);
        lemah = Rc::downgrade(&kuat);
        println!("{:?}", lemah.upgrade());
    }
    println!("{:?}", lemah.upgrade()); // data sudah dibuang
}
```

**Output:**

```text
Some(7)
None
```

---

## Bab 30. Concurrency

Sistem ownership membuat *data race* ditolak saat kompilasi.

### 30.1 Thread

```rust
use std::thread;

fn main() {
    let pegangan: Vec<_> = (1..=3)
        .map(|i| thread::spawn(move || i * i))
        .collect();

    for p in pegangan {
        println!("{}", p.join().expect("thread gagal"));
    }
}
```

**Output:**

```text
1
4
9
```

### 30.2 Scoped Thread (Meminjam Data)

```rust
use std::thread;

fn main() {
    let data = vec![1, 2, 3, 4, 5, 6];
    let (kiri, kanan) = data.split_at(3);

    let total = thread::scope(|s| {
        let a = s.spawn(|| kiri.iter().sum::<i32>());
        let b = s.spawn(|| kanan.iter().sum::<i32>());
        a.join().unwrap() + b.join().unwrap()
    });

    println!("{total}");
}
```

**Output:**

```text
21
```

### 30.3 Channel (Mengirim Pesan)

```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel();

    let pengirim = thread::spawn(move || {
        for pesan in ["satu", "dua", "tiga"] {
            tx.send(pesan).expect("gagal kirim");
        }
    }); // tx dibuang, channel tertutup

    for p in rx {
        println!("terima {p}");
    }
    pengirim.join().unwrap();
}
```

**Output:**

```text
terima satu
terima dua
terima tiga
```

### 30.4 `Arc<Mutex<T>>`

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let penghitung = Arc::new(Mutex::new(0));
    let mut daftar = Vec::new();

    for _ in 0..10 {
        let p = Arc::clone(&penghitung);
        daftar.push(thread::spawn(move || {
            for _ in 0..100 {
                *p.lock().unwrap() += 1;
            }
        }));
    }

    for t in daftar {
        t.join().unwrap();
    }

    println!("{}", *penghitung.lock().unwrap());
}
```

**Output:**

```text
1000
```

Compiler menolak berbagi `Rc` antar thread karena tidak aman:

```rust
// SENGAJA ERROR
use std::rc::Rc;
use std::thread;

fn main() {
    let a = Rc::new(1);
    let t = thread::spawn(move || println!("{a}")); // error: Rc bukan Send
    t.join().unwrap();
}
```

Dua trait penanda: **`Send`** (aman dipindahkan ke thread lain) dan **`Sync`** (aman direferensikan dari banyak thread).

> Rust juga punya `async/await`. Topik itu membutuhkan *runtime* dari library luar dan lebih cocok dipelajari setelah dasar kuat.

---

## Bab 31. Macro

Macro menulis kode saat kompilasi. Contoh bawaan: `println!`, `vec!`, `format!`, `assert!`.

### 31.1 `macro_rules!`

```rust
macro_rules! sapa {
    () => {
        println!("Halo!")
    };
    ($nama:expr) => {
        println!("Halo, {}!", $nama)
    };
}

macro_rules! terkecil {
    ($x:expr) => { $x };
    ($x:expr, $($sisa:expr),+) => {
        std::cmp::min($x, terkecil!($($sisa),+))
    };
}

macro_rules! buat_fungsi {
    ($nama:ident) => {
        fn $nama() {
            println!("fungsi {}", stringify!($nama));
        }
    };
}

buat_fungsi!(alfa);
buat_fungsi!(beta);

fn main() {
    sapa!();
    sapa!("Rani");
    println!("{}", terkecil!(8, 3, 11));
    alfa();
    beta();
}
```

**Output:**

```text
Halo!
Halo, Rani!
3
fungsi alfa
fungsi beta
```

Macro jenis lain, yaitu *procedural macro* (misalnya `#[derive(...)]` buatan sendiri), dibuat dalam crate khusus.

---

## Bab 32. Unsafe Rust (Pengenalan)

Blok `unsafe` membolehkan hal yang tidak bisa diverifikasi compiler, misalnya membaca *raw pointer*. Tanggung jawab keamanannya ada pada penulis kode.

```rust
unsafe fn baca(p: *const i32) -> i32 {
    // SAFETY: pemanggil menjamin p valid
    unsafe { *p }
}

fn main() {
    let mut n = 10;
    let p = &mut n as *mut i32;

    // SAFETY: p menunjuk ke n yang masih hidup
    unsafe {
        *p += 5;
        println!("{}", baca(p));
    }
}
```

**Output:**

```text
15
```

Sebagai pemula, **hindari `unsafe`** sampai benar-benar memahami ownership dan borrowing.

---

# Bagian D. Latihan

## Bab 33. Contoh Soal dan Pembahasan

Cobalah kerjakan **sebelum** membaca jawaban yang ada di bawah setiap soal.

### A. Variabel, Tipe Data, dan Operator

#### Soal 1. Konversi Suhu

Ubah 100 derajat Celsius ke Fahrenheit dan Kelvin. Rumus: `F = C × 9/5 + 32`, `K = C + 273.15`.

**Jawaban:**

```rust
fn main() {
    let c: f64 = 100.0;
    let f = c * 9.0 / 5.0 + 32.0;
    let k = c + 273.15;
    println!("{c} C = {f} F = {k} K");
}
```

**Output:**

```text
100 C = 212 F = 373.15 K
```

#### Soal 2. Konversi Detik

Ubah 3725 detik menjadi jam, menit, dan detik.

**Jawaban:**

```rust
fn main() {
    let total = 3725;
    let jam = total / 3600;
    let menit = (total % 3600) / 60;
    let detik = total % 60;
    println!("{jam} jam {menit} menit {detik} detik");
}
```

**Output:**

```text
1 jam 2 menit 5 detik
```

#### Soal 3. Tukar Nilai

Tukar isi `a = 3` dan `b = 8`.

**Jawaban:**

```rust
fn main() {
    let mut a = 3;
    let mut b = 8;

    (a, b) = (b, a); // atau: std::mem::swap(&mut a, &mut b);
    println!("a = {a}, b = {b}");
}
```

**Output:**

```text
a = 8, b = 3
```

### B. Percabangan `if`

#### Soal 4. Positif, Negatif, atau Nol

**Jawaban:**

```rust
fn main() {
    for n in [7, -2, 0] {
        if n > 0 {
            println!("{n} positif");
        } else if n < 0 {
            println!("{n} negatif");
        } else {
            println!("{n} nol");
        }
    }
}
```

**Output:**

```text
7 positif
-2 negatif
0 nol
```

#### Soal 5. Bilangan Terbesar dari Tiga Angka

**Jawaban:**

```rust
fn main() {
    let (a, b, c) = (14, 27, 9);

    let maks = if a >= b && a >= c {
        a
    } else if b >= c {
        b
    } else {
        c
    };

    println!("Terbesar: {maks}");
}
```

**Output:**

```text
Terbesar: 27
```

#### Soal 6. Diskon Belanja

Belanja minimal 500000 diskon 20%, minimal 200000 diskon 10%, selain itu tanpa diskon. Hitung total bayar untuk belanja 350000.

**Jawaban:**

```rust
fn main() {
    let belanja: u64 = 350_000;

    let persen = if belanja >= 500_000 {
        20
    } else if belanja >= 200_000 {
        10
    } else {
        0
    };

    let diskon = belanja * persen / 100;
    println!("Diskon {persen}%: {diskon}");
    println!("Total bayar: {}", belanja - diskon);
}
```

**Output:**

```text
Diskon 10%: 35000
Total bayar: 315000
```

#### Soal 7. Jenis Segitiga (Nested `if`)

Periksa apakah sisi 5, 5, 8 membentuk segitiga. Jika ya, tentukan jenisnya.

**Jawaban:**

```rust
fn main() {
    let (a, b, c) = (5, 5, 8);

    if a + b > c && a + c > b && b + c > a {
        if a == b && b == c {
            println!("Sama sisi");
        } else if a == b || b == c || a == c {
            println!("Sama kaki");
        } else {
            println!("Sembarang");
        }
    } else {
        println!("Bukan segitiga");
    }
}
```

**Output:**

```text
Sama kaki
```

#### Soal 8. Akar Persamaan Kuadrat

Tentukan akar-akar `x² - 5x + 6 = 0` berdasarkan diskriminan.

**Jawaban:**

```rust
fn main() {
    let (a, b, c) = (1.0_f64, -5.0, 6.0);
    let d = b * b - 4.0 * a * c;

    if d > 0.0 {
        let x1 = (-b + d.sqrt()) / (2.0 * a);
        let x2 = (-b - d.sqrt()) / (2.0 * a);
        println!("Dua akar real: {x1} dan {x2}");
    } else if d == 0.0 {
        println!("Akar kembar: {}", -b / (2.0 * a));
    } else {
        println!("Tidak ada akar real");
    }
}
```

**Output:**

```text
Dua akar real: 3 dan 2
```

### C. `match`

#### Soal 9. Nilai Huruf

Ubah nilai angka menjadi huruf: 85–100 A, 70–84 B, 55–69 C, 0–54 D.

**Jawaban:**

```rust
fn huruf(n: u32) -> char {
    match n {
        85..=100 => 'A',
        70..=84 => 'B',
        55..=69 => 'C',
        0..=54 => 'D',
        _ => '?',
    }
}

fn main() {
    for n in [92, 70, 60, 10, 120] {
        println!("{n} -> {}", huruf(n));
    }
}
```

**Output:**

```text
92 -> A
70 -> B
60 -> C
10 -> D
120 -> ?
```

#### Soal 10. Kalkulator Sederhana

**Jawaban:**

```rust
fn hitung(a: f64, op: char, b: f64) -> Option<f64> {
    match op {
        '+' => Some(a + b),
        '-' => Some(a - b),
        '*' => Some(a * b),
        '/' if b != 0.0 => Some(a / b),
        _ => None,
    }
}

fn main() {
    let soal = [(8.0, '+', 2.0), (8.0, '/', 2.0), (8.0, '/', 0.0)];

    for (a, op, b) in soal {
        match hitung(a, op, b) {
            Some(h) => println!("{a} {op} {b} = {h}"),
            None => println!("{a} {op} {b} tidak bisa dihitung"),
        }
    }
}
```

**Output:**

```text
8 + 2 = 10
8 / 2 = 4
8 / 0 tidak bisa dihitung
```

### D. Perulangan

#### Soal 11. Jumlah 1 sampai 100

**Jawaban:**

```rust
fn main() {
    let mut total = 0;
    for i in 1..=100 {
        total += i;
    }
    println!("{total}");
    println!("{}", (1..=100).sum::<i32>()); // cara singkat
}
```

**Output:**

```text
5050
5050
```

#### Soal 12. FizzBuzz

Cetak 1–15. Kelipatan 3 cetak `Fizz`, kelipatan 5 `Buzz`, kelipatan keduanya `FizzBuzz`.

**Jawaban:**

```rust
fn main() {
    for i in 1..=15 {
        match (i % 3, i % 5) {
            (0, 0) => println!("FizzBuzz"),
            (0, _) => println!("Fizz"),
            (_, 0) => println!("Buzz"),
            _ => println!("{i}"),
        }
    }
}
```

**Output:**

```text
1
2
Fizz
4
Buzz
Fizz
7
8
Fizz
Buzz
11
Fizz
13
14
FizzBuzz
```

#### Soal 13. Jumlah Digit

Hitung jumlah digit dari 98765 memakai `while`.

**Jawaban:**

```rust
fn main() {
    let mut n = 98765;
    let mut jumlah = 0;

    while n > 0 {
        jumlah += n % 10;
        n /= 10;
    }

    println!("{jumlah}");
}
```

**Output:**

```text
35
```

#### Soal 14. Membalik Angka dan Palindrom

**Jawaban:**

```rust
fn balik(mut n: u64) -> u64 {
    let mut hasil = 0;
    while n > 0 {
        hasil = hasil * 10 + n % 10;
        n /= 10;
    }
    hasil
}

fn main() {
    for n in [1234, 12321] {
        let b = balik(n);
        println!("{n} dibalik {b}, palindrom: {}", n == b);
    }
}
```

**Output:**

```text
1234 dibalik 4321, palindrom: false
12321 dibalik 12321, palindrom: true
```

#### Soal 15. Deret Collatz

Mulai dari 6. Jika genap dibagi 2, jika ganjil dikali 3 lalu ditambah 1. Ulangi sampai 1 dan hitung langkahnya.

**Jawaban:**

```rust
fn main() {
    let mut n = 6;
    let mut langkah = 0;
    print!("{n}");

    while n != 1 {
        n = if n % 2 == 0 { n / 2 } else { 3 * n + 1 };
        langkah += 1;
        print!(" -> {n}");
    }

    println!("\nLangkah: {langkah}");
}
```

**Output:**

```text
6 -> 3 -> 10 -> 5 -> 16 -> 8 -> 4 -> 2 -> 1
Langkah: 8
```

#### Soal 16. Barisan Aritmetika dan Geometri

Tampilkan 6 suku pertama dan jumlahnya: aritmetika (a = 3, b = 4) dan geometri (a = 2, r = 3).

**Jawaban:**

```rust
fn main() {
    let aritmetika: Vec<u32> = (0..6).map(|i| 3 + i * 4).collect();
    let geometri: Vec<u32> = (0..6).map(|i| 2 * 3_u32.pow(i)).collect();

    println!("{aritmetika:?} jumlah {}", aritmetika.iter().sum::<u32>());
    println!("{geometri:?} jumlah {}", geometri.iter().sum::<u32>());
}
```

**Output:**

```text
[3, 7, 11, 15, 19, 23] jumlah 78
[2, 6, 18, 54, 162, 486] jumlah 728
```

### E. Nested Loop

#### Soal 17. Segitiga Angka

Cetak pola angka bertingkat sampai 5.

**Jawaban:**

```rust
fn main() {
    for i in 1..=5 {
        for j in 1..=i {
            print!("{j} ");
        }
        println!();
    }
}
```

**Output:**

```text
1 
1 2 
1 2 3 
1 2 3 4 
1 2 3 4 5 
```

#### Soal 18. Segitiga Floyd

**Jawaban:**

```rust
fn main() {
    let mut n = 1;
    for baris in 1..=4 {
        for _ in 0..baris {
            print!("{n:>3}");
            n += 1;
        }
        println!();
    }
}
```

**Output:**

```text
  1
  2  3
  4  5  6
  7  8  9 10
```

#### Soal 19. Persegi Berongga

**Jawaban:**

```rust
fn main() {
    let n = 5;
    for i in 0..n {
        for j in 0..n {
            if i == 0 || i == n - 1 || j == 0 || j == n - 1 {
                print!("* ");
            } else {
                print!("  ");
            }
        }
        println!();
    }
}
```

**Output:**

```text
* * * * * 
*       * 
*       * 
*       * 
* * * * * 
```

#### Soal 20. Belah Ketupat

**Jawaban:**

```rust
fn main() {
    let n: i32 = 4;
    for i in -(n - 1)..=(n - 1) {
        let baris = n - i.abs();
        let spasi = " ".repeat((n - baris) as usize);
        let bintang = "*".repeat((2 * baris - 1) as usize);
        println!("{spasi}{bintang}");
    }
}
```

**Output:**

```text
   *
  ***
 *****
*******
 *****
  ***
   *
```

#### Soal 21. Bilangan Prima 1 sampai 50

**Jawaban:**

```rust
fn main() {
    for n in 2..=50 {
        let mut prima = true;
        let mut d = 2;
        while d * d <= n {
            if n % d == 0 {
                prima = false;
                break;
            }
            d += 1;
        }
        if prima {
            print!("{n} ");
        }
    }
    println!();
}
```

**Output:**

```text
2 3 5 7 11 13 17 19 23 29 31 37 41 43 47 
```

#### Soal 22. Tripel Pythagoras

Cari semua `a < b < c <= 20` yang memenuhi `a² + b² = c²`.

**Jawaban:**

```rust
fn main() {
    for a in 1..=20 {
        for b in (a + 1)..=20 {
            for c in (b + 1)..=20 {
                if a * a + b * b == c * c {
                    println!("({a}, {b}, {c})");
                }
            }
        }
    }
}
```

**Output:**

```text
(3, 4, 5)
(5, 12, 13)
(6, 8, 10)
(8, 15, 17)
(9, 12, 15)
(12, 16, 20)
```

#### Soal 23. Perkalian Matriks 2×2

**Jawaban:**

```rust
fn main() {
    let a = [[1, 2], [3, 4]];
    let b = [[5, 6], [7, 8]];
    let mut c = [[0; 2]; 2];

    for i in 0..2 {
        for j in 0..2 {
            for k in 0..2 {
                c[i][j] += a[i][k] * b[k][j];
            }
        }
    }

    for baris in c {
        println!("{baris:?}");
    }
}
```

**Output:**

```text
[19, 22]
[43, 50]
```

### F. Fungsi dan Rekursi

#### Soal 24. Kombinasi C(n, r)

**Jawaban:**

```rust
fn faktorial(n: u64) -> u64 {
    (1..=n).product()
}

fn kombinasi(n: u64, r: u64) -> u64 {
    faktorial(n) / (faktorial(r) * faktorial(n - r))
}

fn main() {
    println!("C(5, 2) = {}", kombinasi(5, 2));
    println!("C(10, 3) = {}", kombinasi(10, 3));
}
```

**Output:**

```text
C(5, 2) = 10
C(10, 3) = 120
```

#### Soal 25. Menara Hanoi

**Jawaban:**

```rust
fn hanoi(n: u32, asal: char, bantu: char, tujuan: char) {
    if n == 0 {
        return;
    }
    hanoi(n - 1, asal, tujuan, bantu);
    println!("Pindahkan cakram {n}: {asal} -> {tujuan}");
    hanoi(n - 1, bantu, asal, tujuan);
}

fn main() {
    hanoi(3, 'A', 'B', 'C');
}
```

**Output:**

```text
Pindahkan cakram 1: A -> C
Pindahkan cakram 2: A -> B
Pindahkan cakram 1: C -> B
Pindahkan cakram 3: A -> C
Pindahkan cakram 1: B -> A
Pindahkan cakram 2: B -> C
Pindahkan cakram 1: A -> C
```

### G. Array, Vector, dan String

#### Soal 26. Statistik Data

Cari rata-rata, median, dan modus dari `[7, 8, 5, 8, 9, 6, 8]`.

**Jawaban:**

```rust
use std::collections::BTreeMap;

fn main() {
    let mut data = vec![7, 8, 5, 8, 9, 6, 8];
    data.sort();

    let n = data.len();
    let rata = data.iter().sum::<i32>() as f64 / n as f64;
    let median = if n % 2 == 1 {
        data[n / 2] as f64
    } else {
        (data[n / 2 - 1] + data[n / 2]) as f64 / 2.0
    };

    let mut frekuensi = BTreeMap::new();
    for &x in &data {
        *frekuensi.entry(x).or_insert(0) += 1;
    }
    let modus = frekuensi.iter().max_by_key(|&(_, f)| f).map(|(x, _)| x);

    println!("Rata-rata: {rata:.2}");
    println!("Median   : {median}");
    println!("Modus    : {modus:?}");
}
```

**Output:**

```text
Rata-rata: 7.29
Median   : 8
Modus    : Some(8)
```

#### Soal 27. Bubble Sort

**Jawaban:**

```rust
fn bubble_sort(v: &mut [i32]) {
    let n = v.len();
    for i in 0..n {
        let mut tukar = false;
        for j in 0..n.saturating_sub(i + 1) {
            if v[j] > v[j + 1] {
                v.swap(j, j + 1);
                tukar = true;
            }
        }
        if !tukar {
            break;
        }
    }
}

fn main() {
    let mut data = [64, 34, 25, 12, 22, 11, 90];
    bubble_sort(&mut data);
    println!("{data:?}");
}
```

**Output:**

```text
[11, 12, 22, 25, 34, 64, 90]
```

#### Soal 28. Binary Search

**Jawaban:**

```rust
fn cari(v: &[i32], target: i32) -> Option<usize> {
    let mut kiri = 0;
    let mut kanan = v.len(); // batas kanan tidak ikut

    while kiri < kanan {
        let tengah = kiri + (kanan - kiri) / 2;
        if v[tengah] == target {
            return Some(tengah);
        } else if v[tengah] < target {
            kiri = tengah + 1;
        } else {
            kanan = tengah;
        }
    }
    None
}

fn main() {
    let data = [2, 5, 8, 12, 16, 23, 38];
    println!("{:?}", cari(&data, 23));
    println!("{:?}", cari(&data, 7));
}
```

**Output:**

```text
Some(5)
None
```

#### Soal 29. Hitung Vokal dan Konsonan

**Jawaban:**

```rust
fn main() {
    let teks = "Belajar Rust Menyenangkan";
    let (mut vokal, mut konsonan) = (0, 0);

    for c in teks.to_lowercase().chars() {
        match c {
            'a' | 'i' | 'u' | 'e' | 'o' => vokal += 1,
            'a'..='z' => konsonan += 1,
            _ => {}
        }
    }

    println!("Vokal {vokal}, konsonan {konsonan}");
}
```

**Output:**

```text
Vokal 8, konsonan 15
```

#### Soal 30. Kalimat Palindrom

**Jawaban:**

```rust
fn palindrom(s: &str) -> bool {
    let bersih: Vec<char> = s
        .chars()
        .filter(|c| c.is_alphanumeric())
        .map(|c| c.to_ascii_lowercase())
        .collect();

    bersih.iter().eq(bersih.iter().rev())
}

fn main() {
    println!("{}", palindrom("Kasur ini rusak"));
    println!("{}", palindrom("Belajar Rust"));
}
```

**Output:**

```text
true
false
```

### H. Ownership dan Borrowing

#### Soal 31. Perbaiki Kode Ini

```rust
// SENGAJA ERROR
fn tampil(v: Vec<i32>) {
    println!("{v:?}");
}

fn main() {
    let data = vec![1, 2, 3];
    tampil(data);
    println!("{}", data.len());
}
```

**Jawaban:**

`data` dipindahkan ke `tampil`. Solusinya meminjam:

```rust
fn tampil(v: &[i32]) {
    println!("{v:?}");
}

fn main() {
    let data = vec![1, 2, 3];
    tampil(&data);
    println!("{}", data.len());
}
```

**Output:**

```text
[1, 2, 3]
3
```

#### Soal 32. Perbaiki Kode Ini

```rust
// SENGAJA ERROR
fn main() {
    let mut nama = vec![String::from("Ani")];
    let pertama = &nama[0];
    nama.push(String::from("Budi"));
    println!("{pertama}");
}
```

**Jawaban:**

Salin nilainya dengan `clone`, atau pakai `pertama` sebelum `push`.

```rust
fn main() {
    let mut nama = vec![String::from("Ani")];
    let pertama = nama[0].clone();
    nama.push(String::from("Budi"));
    println!("{pertama} {nama:?}");
}
```

**Output:**

```text
Ani ["Ani", "Budi"]
```

### I. Struct, Enum, dan Error

#### Soal 33. Rekening Bank

Buat struct `Rekening` dengan setor dan tarik. Tarik gagal jika saldo kurang.

**Jawaban:**

```rust
enum BankError {
    SaldoKurang { saldo: u64, diminta: u64 },
}

struct Rekening {
    saldo: u64,
}

impl Rekening {
    fn setor(&mut self, n: u64) {
        self.saldo += n;
    }

    fn tarik(&mut self, n: u64) -> Result<(), BankError> {
        if n > self.saldo {
            return Err(BankError::SaldoKurang { saldo: self.saldo, diminta: n });
        }
        self.saldo -= n;
        Ok(())
    }
}

fn main() {
    let mut r = Rekening { saldo: 0 };
    r.setor(100);

    for n in [30, 100] {
        match r.tarik(n) {
            Ok(()) => println!("Berhasil tarik {n}, sisa {}", r.saldo),
            Err(BankError::SaldoKurang { saldo, diminta }) => {
                println!("Gagal: saldo {saldo}, diminta {diminta}")
            }
        }
    }
}
```

**Output:**

```text
Berhasil tarik 30, sisa 70
Gagal: saldo 70, diminta 100
```

#### Soal 34. Lampu Lalu Lintas

**Jawaban:**

```rust
#[derive(Debug, Clone, Copy)]
enum Lampu {
    Merah,
    Kuning,
    Hijau,
}

impl Lampu {
    fn berikut(self) -> Self {
        match self {
            Lampu::Merah => Lampu::Hijau,
            Lampu::Hijau => Lampu::Kuning,
            Lampu::Kuning => Lampu::Merah,
        }
    }

    fn durasi(self) -> u32 {
        match self {
            Lampu::Merah => 60,
            Lampu::Kuning => 3,
            Lampu::Hijau => 30,
        }
    }
}

fn main() {
    let mut l = Lampu::Merah;
    for _ in 0..4 {
        println!("{l:?} {} detik", l.durasi());
        l = l.berikut();
    }
}
```

**Output:**

```text
Merah 60 detik
Hijau 30 detik
Kuning 3 detik
Merah 60 detik
```

#### Soal 35. Validasi Daftar Nilai

Ubah teks menjadi angka 0–100. Berhenti pada error pertama.

**Jawaban:**

```rust
fn parse_nilai(s: &str) -> Result<u32, String> {
    let n: u32 = s.parse().map_err(|_| format!("'{s}' bukan angka"))?;
    if n > 100 {
        return Err(format!("{n} di luar rentang"));
    }
    Ok(n)
}

fn semua(data: &[&str]) -> Result<Vec<u32>, String> {
    data.iter().map(|s| parse_nilai(s)).collect()
}

fn main() {
    println!("{:?}", semua(&["80", "90"]));
    println!("{:?}", semua(&["80", "x"]));
    println!("{:?}", semua(&["101"]));
}
```

**Output:**

```text
Ok([80, 90])
Err("'x' bukan angka")
Err("101 di luar rentang")
```

### J. Trait, Generics, Closure, dan Iterator

#### Soal 36. Trait untuk Gaji

**Jawaban:**

```rust
trait Digaji {
    fn nama(&self) -> &str;
    fn gaji(&self) -> u64;
    fn slip(&self) -> String {
        format!("{}: {}", self.nama(), self.gaji())
    }
}

struct Tetap { nama: String, pokok: u64 }
struct Honorer { nama: String, jam: u64, tarif: u64 }

impl Digaji for Tetap {
    fn nama(&self) -> &str { &self.nama }
    fn gaji(&self) -> u64 { self.pokok }
}

impl Digaji for Honorer {
    fn nama(&self) -> &str { &self.nama }
    fn gaji(&self) -> u64 { self.jam * self.tarif }
}

fn main() {
    let pegawai: Vec<Box<dyn Digaji>> = vec![
        Box::new(Tetap { nama: "Eka".into(), pokok: 4_000_000 }),
        Box::new(Honorer { nama: "Dodi".into(), jam: 24, tarif: 50_000 }),
    ];

    for p in &pegawai {
        println!("{}", p.slip());
    }
}
```

**Output:**

```text
Eka: 4000000
Dodi: 1200000
```

#### Soal 37. Fungsi Generik Mencari Terkecil

Buat fungsi yang aman untuk data kosong.

**Jawaban:**

```rust
fn terkecil<T: PartialOrd>(data: &[T]) -> Option<&T> {
    let mut iter = data.iter();
    let mut min = iter.next()?;
    for x in iter {
        if x < min {
            min = x;
        }
    }
    Some(min)
}

fn main() {
    let kosong: [i32; 0] = [];
    println!("{:?}", terkecil(&[4, 1, 7]));
    println!("{:?}", terkecil(&["pir", "apel"]));
    println!("{:?}", terkecil(&kosong));
}
```

**Output:**

```text
Some(1)
Some("apel")
None
```

#### Soal 38. Peringkat Siswa

Saring siswa dengan nilai minimal 75, urutkan dari tertinggi.

**Jawaban:**

```rust
fn main() {
    let siswa = [("Ani", 82), ("Budi", 68), ("Cici", 95), ("Dedi", 75)];

    let mut lulus: Vec<_> = siswa.iter().filter(|(_, n)| *n >= 75).collect();
    lulus.sort_by(|a, b| b.1.cmp(&a.1));

    for (i, (nama, nilai)) in lulus.iter().enumerate() {
        println!("{}. {nama} ({nilai})", i + 1);
    }
}
```

**Output:**

```text
1. Cici (95)
2. Ani (82)
3. Dedi (75)
```

#### Soal 39. Jumlah Kuadrat Bilangan Ganjil

Hitung jumlah kuadrat bilangan ganjil dari 1 sampai 10 tanpa loop manual.

**Jawaban:**

```rust
fn main() {
    let hasil: u32 = (1..=10)
        .filter(|x| x % 2 == 1)
        .map(|x| x * x)
        .sum();
    println!("{hasil}");
}
```

**Output:**

```text
165
```

#### Soal 40. Jumlah Paralel

Jumlahkan 1 sampai 1000 dengan 4 thread.

**Jawaban:**

```rust
use std::thread;

fn main() {
    let data: Vec<u64> = (1..=1000).collect();

    let total: u64 = thread::scope(|s| {
        let pegangan: Vec<_> = data
            .chunks(250)
            .map(|bagian| s.spawn(move || bagian.iter().sum::<u64>()))
            .collect();

        pegangan.into_iter().map(|p| p.join().unwrap()).sum()
    });

    println!("{total}");
}
```

**Output:**

```text
500500
```

---

## Bab 34. Latihan Mandiri

Kerjakan tanpa melihat contoh. Centang jika sudah berhasil.

**Dasar**
- [ ] 1. Hitung luas dan keliling lingkaran dari jari-jari yang diinput pengguna.
- [ ] 2. Hitung BMI dan tampilkan kategorinya.
- [ ] 3. Tentukan apakah sebuah bilangan habis dibagi 3 **dan** 7.
- [ ] 4. Tampilkan nama bulan dari angka 1–12 dengan `match`.

**Perulangan dan nested**
- [ ] 5. Cetak tabel perkalian 1–10.
- [ ] 6. Buat segitiga siku-siku terbalik dari bintang.
- [ ] 7. Buat pola papan catur 8×8 dengan karakter `#` dan `.`.
- [ ] 8. Cetak segitiga Pascal 7 baris.
- [ ] 9. Buat permainan tebak angka (angka rahasia tetap, beri petunjuk "terlalu besar/kecil").
- [ ] 10. Cari semua bilangan sempurna di bawah 10000.

**Koleksi dan string**
- [ ] 11. Cari nilai terbesar kedua dalam vector.
- [ ] 12. Hapus duplikat dari vector tanpa mengubah urutan.
- [ ] 13. Hitung frekuensi setiap huruf dalam kalimat.
- [ ] 14. Cek apakah dua kata merupakan anagram.
- [ ] 15. Buat sandi Caesar (enkripsi dan dekripsi).

**Fitur Rust**
- [ ] 16. Buat struct `Pecahan` dengan penjumlahan (overload `+`) dan penyederhanaan.
- [ ] 17. Buat `Antrean<T>` generik dengan `VecDeque`.
- [ ] 18. Buat enum `Ekspresi` rekursif (angka, tambah, kali) lalu evaluasi nilainya.
- [ ] 19. Buat tipe error sendiri untuk kalkulator.
- [ ] 20. Tulis unit test untuk soal 11 sampai 15.

---

## Lampiran A. Error yang Sering Muncul

Jalankan `rustc --explain E0382` untuk penjelasan lengkap suatu kode error.

| Kode | Pesan | Penyebab umum | Solusi |
|---|---|---|---|
| E0382 | use of moved value | Nilai sudah dipindahkan | Pinjam `&` atau `clone()` |
| E0499 | borrow as mutable more than once | Dua `&mut` aktif | Pisahkan pemakaiannya |
| E0502 | borrow as mutable ... also borrowed as immutable | Campur `&` dan `&mut` | Selesaikan pinjaman lama dulu |
| E0384 | cannot assign twice to immutable variable | Lupa `mut` | Tambahkan `mut` |
| E0308 | mismatched types | Tipe tidak cocok, atau `;` berlebih | Konversi tipe, cek titik koma |
| E0106 | missing lifetime specifier | Reference dikembalikan tanpa lifetime | Tambah `'a` atau kembalikan nilai milik sendiri |
| E0597 | borrowed value does not live long enough | Data dibuang terlalu cepat | Perluas scope data |
| E0004 | non-exhaustive patterns | `match` belum lengkap | Tambah cabang atau `_` |
| E0277 | trait bound is not satisfied | Tipe belum punya trait | Tambah `derive` atau trait bound |
| E0425 | cannot find value in this scope | Salah ketik atau di luar scope | Periksa nama dan blok |

## Lampiran B. Rangkuman Sintaks

```text
let x = 5;                    let mut y = 0;
const MAKS: u32 = 10;
fn f(a: i32) -> i32 { a }

if a > 0 { } else if a < 0 { } else { }
match x { 1 => {}, 2 | 3 => {}, 4..=9 => {}, _ => {} }
loop { break; }               while x < 10 { }
for i in 0..10 { }            'luar: for i in 0..3 { break 'luar; }

struct S { a: i32 }           enum E { A, B(i32) }
impl S { fn m(&self) {} }     trait T { fn m(&self); }
impl T for S { fn m(&self) {} }

&x        pinjam              &mut x    pinjam dan boleh ubah
Option<T> Some / None         Result<T, E> Ok / Err
?         teruskan error      |x| x + 1  closure
Vec<T>    daftar dinamis      String / &str  teks
```

## Lampiran C. Urutan Belajar yang Disarankan

| Minggu | Materi | Soal |
|---|---|---|
| 1 | Bab 1–8 | 1–3 |
| 2 | Bab 9–12 | 4–23 |
| 3 | Bab 13–15 | 24–30 |
| 4 | Bab 16–19 | 31–34 |
| 5 | Bab 20–23 | 35–37 |
| 6 | Bab 24–28 | 38–39 |
| 7 | Bab 29–32 | 40 |
| 8 | Latihan mandiri | 1–20 |

Beri waktu lebih untuk **Bab 16, 17, dan 24**. Di situlah kebanyakan pemula perlu mengulang, dan itu wajar.

## Sumber Belajar Lanjutan

- The Rust Programming Language (buku resmi, gratis): <https://doc.rust-lang.org/book/>
- Rust by Example: <https://doc.rust-lang.org/rust-by-example/>
- Rustlings (latihan interaktif): <https://github.com/rust-lang/rustlings>
- Dokumentasi standard library: <https://doc.rust-lang.org/std/>
