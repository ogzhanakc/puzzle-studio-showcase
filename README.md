# Puzzle Studio

Offline word games for iOS, built with Flutter. Two apps are live on the App Store: **Harf Harf (Word by Word)** and **Dört Dakika (Four Minutes)**.

I designed, built, tested and released both apps on my own. The source code is private; this repository describes the products and how they are built.

## Apps

### Harf Harf — Word by Word

A word-guessing game. The first letter of the hidden word is shown and you type guesses on the phone's keyboard; colours show how close each guess is. After every word you can read what it means.

- Tours start with 4-letter warm-up words and continue through 5-, 6- and 7-letter stages
- Relaxed or timed play
- Pass-and-play for up to 6 players on the same phone
- Turkish and English

[App Store link]

<!-- Screenshots: replace the placeholders below -->
| | | |
| --- | --- | --- |
| ![Harf Harf screenshot 1](screenshots/harf-harf-1.png) | ![Harf Harf screenshot 2](screenshots/harf-harf-2.png) | ![Harf Harf screenshot 3](screenshots/harf-harf-3.png) |

### Dört Dakika — Four Minutes

A quiz where you find the word from its dictionary-style definition, inspired by the TV format: 14 questions from 4 to 10 letters, four minutes in total. Revealing a letter helps but lowers the question's points.

- Turkish and English
- Unfinished contests can be resumed from the home screen

[App Store link]

<!-- Screenshots: replace the placeholders below -->
| | | |
| --- | --- | --- |
| ![Dört Dakika screenshot 1](screenshots/dort-dakika-1.png) | ![Dört Dakika screenshot 2](screenshots/dort-dakika-2.png) | ![Dört Dakika screenshot 3](screenshots/dort-dakika-3.png) |

Both apps work fully offline: no account, no server, no ads, no in-app purchases. Progress is stored only on the device.

## Tech

- **Flutter & Dart**
- **Riverpod** for state management, with `riverpod_lint`
- **GitHub Actions** for continuous integration
- **Python** tooling for content checks and release automation

## Architecture

The apps live in a single **monorepo**. Each app is a thin Flutter project on top of shared packages:

```text
App (screens, app state)
   │
   ├── Shared UI layer        theme and common components
   ├── Shared storage layer   local saves with versioned save formats
   └── Game rules package     pure Dart, no Flutter
            │
       Shared core
```

- **Game rules in pure Dart packages.** Rules know nothing about Flutter, files or assets, so they can be tested in isolation and reused.
- **Layered apps.** Each app separates application state, infrastructure (file and asset access) and presentation. Dependencies point one way: towards the rules.
- **Reliable local saves.** Saves carry a schema version and old saves are migrated step by step.
- **Strict static analysis** and a single formatting style across all packages.

## Quality and delivery

- **Unit tests** for the game-rule packages
- **Widget tests**, including small-screen and tablet layouts and a check that every language has the same set of texts
- **On-device integration tests**, including a test that fully closes and reopens the app
- **CI on GitHub Actions**: on every push to `main` and every pull request, content is validated, code is format-checked and analyzed, and all tests run
- **Release automation**: scripts build and sign the iOS apps, upload them to TestFlight, set up internal testing and update store texts and screenshots

---

<details>
<summary>🇹🇷 Türkçe özet</summary>

Puzzle Studio, Flutter ile geliştirdiğim çevrimdışı kelime oyunlarıdır. App Store'da iki uygulama yayında: **Harf Harf** (ilk harfi verilen gizli kelimeyi tahminlerle bulma) ve **Dört Dakika** (tanımdan kelime bulma yarışması). İki uygulamayı da tek başıma tasarlayıp geliştirdim, test ettim ve yayınladım.

Uygulamalar tek bir monorepo'da; ortak çekirdek, arayüz ve kayıt katmanlarını paylaşıyor. Oyun kuralları Flutter'dan bağımsız saf Dart paketlerinde. Unit, widget ve cihaz üzerinde entegrasyon testleri var. GitHub Actions her push ve PR'da kontrolleri çalıştırıyor; TestFlight ve App Store yayını script'lerle otomatik. Kaynak kod private.

</details>
