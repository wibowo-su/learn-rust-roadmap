# 🦀 Roadmap Interaktif Belajar Rust — 8 Minggu
> Target: dari *nol sampai bisa bikin proyek nyata (CLI/API)*  
> Estimasi: 5–8 jam per minggu  
> Format: ✅ checklist → centang setiap langkah yang sudah kamu kuasai

---

## 🗓️ Minggu 1 — Fondasi & Cargo
**🎯 Tujuan:** Paham sintaks dasar dan bisa bikin program pertama

### ✅ Checklist
- [ ] Instal Rust & Cargo → [https://rustup.rs](https://rustup.rs)
- [ ] Baca *The Rust Book* Bab 1–3 → [https://doc.rust-lang.org/book/](https://doc.rust-lang.org/book/)
- [ ] Coba perintah `cargo new`, `cargo run`, `cargo check`
- [ ] Pelajari `let`, `mut`, `const`
- [ ] Latihan `if`, `loop`, `while`, `for`, `match`

### 💻 Praktik
```bash
cargo new suhu_converter
cd suhu_converter
```
Buat program konversi suhu (C ↔ F) dari input CLI.

### 🧠 Challenge
- [ ] Program CLI `cargo run 37C` → output `98.6F`
- [ ] Bonus: tampilkan error kalau format input salah.

---

## 🗓️ Minggu 2 — Ownership, Borrowing, Lifetimes
**🎯 Tujuan:** Memahami sistem memori unik Rust

### ✅ Checklist
- [ ] Baca *The Rust Book* Bab 4
- [ ] Pelajari konsep “move”, “clone”, dan “borrow”
- [ ] Coba error typical: “borrow of moved value”
- [ ] Tulis fungsi yang menerima `&String` dan `String`

### 💻 Praktik
```rust
fn greet(name: &String) {
    println!("Halo, {name}!");
}
```
Eksperimen: ubah parameter ke `String`, lihat efek ownership.

### 🧠 Challenge
- [ ] Buat fungsi yang membaca & mengubah teks tanpa `clone()`
- [ ] Tambahkan lifetime `'a` untuk fungsi yang mengembalikan reference.

---

## 🗓️ Minggu 3 — Struct, Enum, dan Match
**🎯 Tujuan:** Pahami data custom dan logika bercabang elegan

### ✅ Checklist
- [ ] Baca *The Rust Book* Bab 5–6
- [ ] Buat `struct` dengan method `impl`
- [ ] Buat `enum` dengan beberapa varian
- [ ] Gunakan `match` untuk handle semua varian

### 💻 Praktik
```rust
enum Command {
    Add(String),
    Delete(u32),
    Exit,
}
```

### 🧠 Challenge
- [ ] Buat CLI todo-list sederhana dengan enum Command
- [ ] Gunakan `match` untuk handle perintah.

---

## 🗓️ Minggu 4 — Koleksi & Error Handling
**🎯 Tujuan:** Belajar koleksi data dan cara tangani error aman

### ✅ Checklist
- [ ] Baca *The Rust Book* Bab 8–9
- [ ] Pelajari `Vec`, `HashMap`, `Option`, `Result`
- [ ] Coba `unwrap`, `expect`, dan operator `?`

### 💻 Praktik
Baca file teks:
```rust
use std::fs;
fn main() -> std::io::Result<()> {
    let data = fs::read_to_string("data.txt")?;
    println!("{data}");
    Ok(())
}
```

### 🧠 Challenge
- [ ] Buat program pembaca CSV sederhana
- [ ] Tampilkan data di terminal, tangani error file tidak ditemukan.

---

## 🗓️ Minggu 5 — Modul, Crate, dan JSON
**🎯 Tujuan:** Memahami modularisasi dan penggunaan library pihak ketiga

### ✅ Checklist
- [ ] Baca *The Rust Book* Bab 7 & 14
- [ ] Gunakan `mod`, `pub`, `use`
- [ ] Tambah crate di `Cargo.toml` (`serde`, `serde_json`, `reqwest`)

### 💻 Praktik
Parsing JSON dari file atau API:
```toml
# Cargo.toml
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
```

### 🧠 Challenge
- [ ] Buat CLI untuk mengambil data cuaca dari API publik (`reqwest`)
- [ ] Format hasilnya jadi output JSON yang rapi.

---

## 🗓️ Minggu 6 — Trait, Generic, dan Iterator
**🎯 Tujuan:** Pahami abstraksi kuat di Rust

### ✅ Checklist
- [ ] Baca *The Rust Book* Bab 10 & 13
- [ ] Pelajari trait (mirip interface)
- [ ] Pelajari generic `<T>`
- [ ] Eksperimen `iter()`, `map()`, `filter()`, `collect()`

### 💻 Praktik
```rust
trait Printable {
    fn print(&self);
}
```

### 🧠 Challenge
- [ ] Buat trait `Statistics` untuk menghitung rata-rata, min, max
- [ ] Gunakan iterator untuk proses data angka dari file.

---

## 🗓️ Minggu 7 — Async, Thread, dan Concurrency
**🎯 Tujuan:** Pahami cara Rust menangani paralelisme aman

### ✅ Checklist
- [ ] Baca *The Rust Book* Bab 16
- [ ] Pelajari `std::thread` dan `mpsc`
- [ ] Instal `tokio` dan coba async/await

### 💻 Praktik
```rust
use tokio::time::sleep;
#[tokio::main]
async fn main() {
    sleep(std::time::Duration::from_secs(2)).await;
    println!("Selesai!");
}
```

### 🧠 Challenge
- [ ] Buat downloader paralel dari beberapa URL
- [ ] Tampilkan waktu total eksekusi.

---

## 🗓️ Minggu 8 — Mini Proyek Akhir
**🎯 Tujuan:** Menerapkan semua konsep dalam 1 aplikasi nyata

### ✅ Pilih Salah Satu Proyek:
1. **CLI Todo App** (persist ke file JSON)  
2. **Mini REST API** (pakai `axum` atau `actix-web`)  
3. **File Watcher** (pantau folder & log perubahan)

### 💻 Praktik
- [ ] Struktur proyek modular (`src/lib.rs`, `src/main.rs`)
- [ ] Tambahkan dokumentasi (`cargo doc --open`)
- [ ] Tambahkan unit test (`cargo test`)

### 🧠 Challenge
- [ ] Gunakan trait, enum, dan Result dengan error handling yang rapi  
- [ ] Upload proyek ke GitHub 🚀

---

## 🎓 Tips Tambahan
- Gunakan VSCode + ekstensi **rust-analyzer**
- Jalankan `cargo fmt` dan `cargo clippy` untuk linting otomatis
- Join komunitas Rust Indonesia → [https://t.me/rust_id](https://t.me/rust_id)
- Rekomendasi channel YouTube:
  - [Let's Get Rusty](https://www.youtube.com/@letsgetrusty)
  - [No Boilerplate](https://www.youtube.com/@NoBoilerplate)

---

> ✨ **Selamat belajar!**  
> Kuasai ownership, cintai borrow checker, dan jadilah Rustacean sejati 🦀
