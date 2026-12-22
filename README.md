<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Jelajah: travel destination app

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Jelajah is a travel app home screen with a greeting and profile photo, a search bar, top destination cards and recommendations.

**Product form:** a single-screen Flutter app. It is a UI study with sample places.

## Table of contents

- [Screenshots](#screenshots)
- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Screenshots

|   |
|---|
| <img src="https://i.postimg.cc/bNcRx5vQ/Jepretan-Layar-2023-06-08-pukul-15-42-01.png" alt="Jelajah 1" width="200" /> |

## Background

This project practises horizontal and vertical lists on one screen, a common pattern in travel and food apps.

## Features

**Home**
- Good Morning header with profile picture.
- Search bar.
- Horizontal top destination cards.
- Recommendation list.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| Interface | Google Fonts |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.10 or a later 3.x release (Dart SDK `>=3.0.2 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/jelajah.git
cd jelajah
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
