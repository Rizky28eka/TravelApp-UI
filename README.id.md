<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Jelajah: aplikasi destinasi wisata

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Jelajah adalah beranda aplikasi wisata dengan sapaan dan foto profil, kolom pencarian, kartu destinasi teratas, dan rekomendasi.

**Bentuk produk:** aplikasi Flutter satu layar. Ini studi UI dengan tempat contoh.

## Daftar isi

- [Tangkapan layar](#tangkapan-layar)
- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Tangkapan layar

|   |
|---|
| <img src="https://i.postimg.cc/bNcRx5vQ/Jepretan-Layar-2023-06-08-pukul-15-42-01.png" alt="Jelajah 1" width="200" /> |

## Latar belakang

Proyek ini melatih daftar horizontal dan vertikal dalam satu layar, pola umum di aplikasi wisata dan makanan.

## Fitur

**Beranda**
- Header Good Morning dengan foto profil.
- Kolom pencarian.
- Kartu destinasi teratas horizontal.
- Daftar rekomendasi.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| Antarmuka | Google Fonts |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.10 atau rilis 3.x yang lebih baru (Dart SDK `>=3.0.2 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/jelajah.git
cd jelajah
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
