<div align="center">

# Retro Game Collection

**A neon arcade-themed collection of 10 retro games that runs in the browser**

Single HTML file · No installation · Works offline

![JavaScript](https://img.shields.io/badge/JavaScript-ES2019-F7DF1E?logo=javascript&logoColor=black)
![WebGL](https://img.shields.io/badge/WebGL-3D-990000?logo=webgl&logoColor=white)
![Web Audio](https://img.shields.io/badge/Web%20Audio-API-6E40C9)
![esbuild](https://img.shields.io/badge/esbuild-bundler-FFCF00?logo=esbuild&logoColor=black)
![License](https://img.shields.io/badge/license-MIT-3fb950)

[Live demo](https://iremasyaa.github.io/Retro-Game-Collection/) · [Features](#features) · [Getting started](#getting-started) · [Development](#development) · [Türkçe](#-türkçe)

<img src="docs/ekran/giris.png" alt="Retro Game Collection start screen" width="820">

</div>

## About

Retro Game Collection brings classic board games such as chess, backgammon and checkers together with arcade classics such as Minesweeper and Snake. All games, styles, the font and the sounds are bundled into a single `index.html` file. The app needs no server, plugin or internet connection.

> The game interface is in Turkish.

## Games

| Game | View | Single player | Two players |
|---|:---:|:---:|:---:|
| Chess | 3D | vs. computer, 3 levels | ✓ |
| Checkers | 3D | vs. computer, 3 levels | ✓ |
| Backgammon | 3D | vs. computer, 3 levels | ✓ |
| Battleship | 2D | vs. computer, 3 levels | ✓ |
| Memory Match | 2D | Solo or vs. computer | ✓ |
| Hangman | 2D | 8 categories, 490 Turkish words | ✓ |
| Snake | 2D | ✓ | ✓ (same keyboard) |
| Minesweeper | 2D | ✓ | — |
| Breakout | 2D | ✓ | — |
| Pixel Escape | 2D | ✓ | — |

## Features

- **3D game boards:** Chess, checkers and backgammon are played on rotatable, zoomable 3D scenes rendered by a lightweight WebGL engine written for this project.
- **AI opponents:** Alpha-beta search for chess, negamax for checkers and probability-based move selection for backgammon. The AI runs in a Web Worker, so the interface stays smooth.
- **Real-time audio:** All sound effects and music are generated live with the Web Audio API; the project contains no audio files.
- **Custom pixel font:** The RetroPix font, with full Turkish character support, is generated with Python and embedded in the file.
- **Animated start screen:** A pixel-art arcade scene.
- **Responsive design:** Works on desktop, tablet and phone with keyboard, mouse or touch.
- **Persistent saves:** High scores and settings are kept in the browser's local storage.
- **Accessibility:** Menus are keyboard-navigable and the OS reduced-motion setting is respected.

## Difficulty levels

Levels were tuned with simulated games so that each step is equally harder. The measurements can be reproduced with `npm test`.

| Game | Metric | Easy | Medium | Hard |
|---|---|:---:|:---:|:---:|
| Chess | Search depth (plies) | 1 | 2 | 3 |
| Checkers | Search depth (plies) | 1 | 3 | 8 |
| Backgammon | Games won against the level below | — | 67% | 66% |
| Memory Match | Pairs found by the computer vs. an average player | 38% | 50% | 63% |
| Battleship | Computer's win rate vs. an average player | 23% | 48% | 76% |
| Hangman | Lives / word length | 10 / 3-6 | 8 / 5-8 | 6 / 7+ |
| Minesweeper | Board / mines | 9×9 / 10 | 16×16 / 40 | 30×16 / 88 |

In chess and checkers, each level wins 93-97% of games against the level below.

## Screenshots

| Game menu | Chess |
|:---:|:---:|
| ![Game menu](docs/ekran/menu.png) | ![3D chess](docs/ekran/satranc.png) |
| **Backgammon** | **Hangman** |
| ![3D backgammon](docs/ekran/tavla.png) | ![Hangman](docs/ekran/adam-asmaca.png) |
| **Pixel Escape** | **Minesweeper** |
| ![Pixel Escape](docs/ekran/piksel-kacis.png) | ![Minesweeper](docs/ekran/mayin-tarlasi.png) |

## Getting started

**Play in the browser:** https://iremasyaa.github.io/Retro-Game-Collection/

**Run locally:**

```bash
git clone https://github.com/iremasyaa/Retro-Game-Collection.git
```

Then open `index.html` in any modern browser.

## Controls

| Key | Action |
|---|---|
| `↑` `↓` `←` `→` | Navigate menus |
| `Enter` | Select / confirm |
| `Esc` | Pause or go back |
| `P` | Pause in action games |
| `R` | Rotate ship in Battleship |

The **?** button inside each game shows its rules and controls.

## Development

**Requirements:** [Node.js](https://nodejs.org) 18 or later

```bash
npm install
npm run build
npm test
```

| Command | Description |
|---|---|
| `npm install` | Installs development dependencies |
| `npm run build` | Rebuilds `index.html` and the `dist/` folder |
| `npm test` | Runs the chess, backgammon and difficulty tests |

To regenerate the pixel font, Python 3 and fontTools are required:

```bash
pip install fonttools
python3 tools/makefont.py src/fonts.css
```

## Project structure

```text
Retro-Game-Collection/
├── index.html          Built single-file app
├── build.mjs           Bundling script
├── package.json
├── LICENSE             MIT license
├── src/
│   ├── main.js         Entry point
│   ├── styles.css      UI styles
│   ├── fonts.css       Embedded RetroPix font
│   ├── core/           UI shell, audio, drawing and start scene
│   ├── gl/             WebGL engine
│   ├── ai/             AI Web Worker
│   └── games/          Games
├── tests/              Automated tests
├── tools/              Font generator
└── docs/ekran/         Screenshots
```

## Tech stack

| Area | Used |
|---|---|
| Language | JavaScript (ES2019+), no framework |
| Graphics | WebGL 1, Canvas 2D |
| Audio | Web Audio API |
| Concurrency | Web Worker |
| Bundling | esbuild |
| Font generation | Python, fontTools |

## Browser support

Current versions of Chrome, Edge, Firefox and Safari. WebGL is required for the 3D games.

## License

Released under the [MIT License](LICENSE).

---

## 🇹🇷 Türkçe

**Tarayıcıda çalışan, neon atari salonu temalı 10 oyunluk retro oyun koleksiyonu.** Tek HTML dosyası, kurulum gerektirmez, internetsiz çalışır.

### Hakkında

Retro Oyun Koleksiyonu; satranç, tavla ve dama gibi klasik masa oyunlarını, mayın tarlası ve yılan gibi atari klasiklerini tek bir çatı altında toplayan bir web uygulamasıdır. Tüm oyunlar, stiller, yazı tipi ve sesler tek bir `index.html` dosyasına paketlenir. Uygulama hiçbir sunucuya, eklentiye ya da internet bağlantısına ihtiyaç duymaz.

### Oyunlar

| Oyun | Görünüm | Tek oyuncu | İki oyuncu |
|---|:---:|:---:|:---:|
| Satranç | 3D | Bilgisayara karşı, 3 seviye | ✓ |
| Dama | 3D | Bilgisayara karşı, 3 seviye | ✓ |
| Tavla | 3D | Bilgisayara karşı, 3 seviye | ✓ |
| Amiral Battı | 2D | Bilgisayara karşı, 3 seviye | ✓ |
| Kart Eşleştirme | 2D | Tek başına ya da bilgisayara karşı | ✓ |
| Adam Asmaca | 2D | 8 kategori, 490 Türkçe kelime | ✓ |
| Yılan | 2D | ✓ | ✓ (aynı klavye) |
| Mayın Tarlası | 2D | ✓ | — |
| Tuğla Kırma | 2D | ✓ | — |
| Piksel Kaçış | 2D | ✓ | — |

### Özellikler

- **3D oyun tahtaları:** Satranç, dama ve tavla, projeye özel yazılmış hafif bir WebGL motoruyla döndürülebilir ve yakınlaştırılabilir 3D sahnelerde oynanır.
- **Yapay zekâ rakipler:** Satrançta alfa-beta budamalı arama motoru, damada negamax, tavlada olasılık hesabına dayalı hamle seçimi kullanılır. Hesaplamalar Web Worker üzerinde çalıştığı için arayüz akıcı kalır.
- **Gerçek zamanlı ses:** Tüm efektler ve müzik Web Audio API ile anlık olarak üretilir; projede ses dosyası bulunmaz.
- **Özel piksel yazı tipi:** Türkçe karakterleri destekleyen RetroPix yazı tipi Python ile üretilir ve dosyaya gömülür.
- **Canlı giriş ekranı:** Piksel sanatıyla çizilmiş, hareketli bir atari salonu sahnesi.
- **Duyarlı tasarım:** Masaüstü, tablet ve telefonda çalışır; klavye, fare ve dokunmatik ekranla kullanılabilir.
- **Kalıcı kayıt:** Rekorlar ve ayarlar tarayıcının yerel depolamasında saklanır.
- **Erişilebilirlik:** Menüler klavyeyle gezilebilir; işletim sisteminin hareket azaltma tercihine uyulur.

### Zorluk Seviyeleri

Seviyeler, simüle edilmiş oyunlarla ölçülerek eşit adımlarla zorlaşacak şekilde ayarlanmıştır. Ölçümler `npm test` ile tekrarlanabilir.

| Oyun | Ölçüt | Kolay | Orta | Zor |
|---|---|:---:|:---:|:---:|
| Satranç | Hesaplanan yarım hamle | 1 | 2 | 3 |
| Dama | Hesaplanan yarım hamle | 1 | 3 | 8 |
| Tavla | Bir alt seviyeye karşı kazanılan el | — | %67 | %66 |
| Kart Eşleştirme | Ortalama oyuncuya karşı bilgisayarın bulduğu çift | %38 | %50 | %63 |
| Amiral Battı | Ortalama oyuncuya karşı bilgisayarın kazanma oranı | %23 | %48 | %76 |
| Adam Asmaca | Hak / harf sayısı | 10 / 3-6 | 8 / 5-8 | 6 / 7+ |
| Mayın Tarlası | Tarla / mayın | 9×9 / 10 | 16×16 / 40 | 30×16 / 88 |

Satranç ve damada her seviye bir alttakine karşı oyunların %93-97'sini kazanır.

### Kurulum

#### Tarayıcıda oynama

Oyun GitHub Pages üzerinden doğrudan oynanabilir: **https://iremasyaa.github.io/Retro-Game-Collection/**

#### Yerel olarak çalıştırma

```bash
git clone https://github.com/iremasyaa/Retro-Game-Collection.git
```

Ardından `index.html` dosyasını herhangi bir güncel tarayıcıda açmak yeterlidir.

### Kontroller

| Tuş | İşlev |
|---|---|
| `↑` `↓` `←` `→` | Menülerde gezinme |
| `Enter` | Seçme ve onaylama |
| `Esc` | Duraklatma ya da geri dönme |
| `P` | Aksiyon oyunlarında duraklatma |
| `R` | Amiral Battı'da gemiyi döndürme |

Her oyunun içindeki **?** düğmesi, o oyunun kurallarını ve kontrollerini gösterir.

### Geliştirme

**Gereksinimler:** [Node.js](https://nodejs.org) 18 veya üzeri

```bash
npm install
npm run build
npm test
```

| Komut | Açıklama |
|---|---|
| `npm install` | Geliştirme bağımlılıklarını kurar |
| `npm run build` | `index.html` dosyasını ve `dist/` klasörünü yeniden üretir |
| `npm test` | Satranç, tavla ve zorluk seviyesi testlerini çalıştırır |

Piksel yazı tipini yeniden üretmek için Python 3 ve fontTools gerekir:

```bash
pip install fonttools
python3 tools/makefont.py src/fonts.css
```

### Proje Yapısı

```text
Retro-Game-Collection/
├── index.html          Derlenmiş, tek dosyalık uygulama
├── build.mjs           Paketleme betiği
├── package.json
├── LICENSE             MIT lisans metni
├── src/
│   ├── main.js         Giriş noktası
│   ├── styles.css      Arayüz stilleri
│   ├── fonts.css       Gömülü RetroPix yazı tipi
│   ├── core/           Arayüz kabuğu, ses, çizim ve giriş sahnesi
│   ├── gl/             WebGL motoru
│   ├── ai/             Yapay zekâ için Web Worker
│   └── games/          Oyunlar
├── tests/              Otomatik testler
├── tools/              Yazı tipi üretici
└── docs/ekran/         Ekran görüntüleri
```

### Teknolojiler

| Alan | Kullanılan |
|---|---|
| Dil | JavaScript (ES2019+), çerçevesiz |
| Grafik | WebGL 1, Canvas 2D |
| Ses | Web Audio API |
| Eşzamanlılık | Web Worker |
| Paketleme | esbuild |
| Yazı tipi üretimi | Python, fontTools |

### Tarayıcı Desteği

Chrome, Edge, Firefox ve Safari'nin güncel sürümleri desteklenir. 3D oyunlar için WebGL desteği gereklidir.

### Lisans

Bu proje [MIT lisansı](LICENSE) ile yayınlanmıştır.
