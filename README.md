# 🎲 Lotto Quest

**Przeglądarkowa gra w stylu roguelike.**

Stworzona w [Phaser 3](https://phaser.io/) podczas **Hackathonu Bydgoszcz 2025**.

<!-- Wskazówka: dodaj tu screenshot albo GIF, np. ![Rozgrywka](docs/screenshot.png) -->

---

## 🕹️ Jak grać

1. Kliknij **GRAJ** i wpisz swoją nazwę.
2. Zaczynasz przy ognisku ze **100 punktami** i **3 życiami** ❤️.
3. Na każdym poziomie wybierasz jedną z maksymalnie trzech ścieżek strzałkami:

   | Klawisz | Ruch |
   |---------|------|
   | `←` | lewa ścieżka |
   | `↑` | środkowa ścieżka |
   | `→` | prawa ścieżka |

4. Wejście na teren potwora oznacza **rzut kością D100**. Każdy potwór ma widoczny próg (np. `D65+`) — wyrzuć tyle albo więcej, żeby wygrać.
5. Dotrzyj do **Bossa** na szczycie mapy i zagraj o wszystko rzutem monetą: punkty **×2** albo **×0,5**.
6. Twój wynik trafia do lokalnego rankingu **Top 10**.

Gra kończy się wcześniej, jeśli stracisz wszystkie 3 życia albo twoje punkty spadną prawie do zera — wtedy wynik wynosi 0.

## 👹 Potwory

| Potwór | Szansa na wygraną | Wygrana | Przegrana |
|--------|------------------|---------|-----------|
| 🟢 **Niskie ryzyko** | 60–90% | mały zysk | tracisz 20–35% punktów i 1 życie |
| 🔴 **Wysokie ryzyko** | 20–50% | duży zysk | tracisz 50–80% punktów i 1 życie |
| 💀 **Boss** | 50% | punkty ×2 | punkty ×0,5 |

Szanse każdego potwora są losowane od nowa, więc liczba nad nim ma znaczenie — przyjrzyj się mapie, zanim ruszysz.

## 🚀 Uruchomienie lokalnie

Bez budowania i bez instalowania zależności — Phaser ładuje się z CDN.

```bash
git clone https://github.com/pilarhz/Lotto-Quest.git
cd Lotto-Quest
python3 -m http.server 8000
```

Następnie otwórz <http://localhost:8000>.

## 📁 Struktura projektu

```
Lotto-Quest/
├── index.html    # szkielet strony + okno wpisywania nazwy gracza
├── main.js       # logika gry: model szans, sceny, ranking
├── style.css     # wygląd strony i okna nakładki
└── assets/       # mapa, potwory, boss, postać gracza, ognisko
```

Sceny: `PreloadScene` → `MenuScene` → `GameScene` / `RulesScene` / `LeaderboardScene`.
Wyniki są zapisywane w `localStorage` przeglądarki (klucz `lottoScores`), więc ranking jest osobny dla każdego urządzenia.

## 🛠️ Technologie

- [Phaser 3.87](https://phaser.io/) (Arcade Physics, tweeny, kamery)
- Czysty JavaScript, HTML, CSS

