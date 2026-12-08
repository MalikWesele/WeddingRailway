# Strona ślubna — 09.01.2027

Minimalna strona ślubna przygotowana do wdrożenia na Railway.

## Uruchomienie lokalne

Wymagany Node.js 20 lub nowszy.

```bash
npm start
```

Następnie otwórz:

```text
http://localhost:8080
```

Port można zmienić zmienną środowiskową `PORT` (PowerShell: `$env:PORT = "3000"; npm start`).

## Wdrożenie na Railway

1. Utwórz repozytorium na GitHubie.
2. Wrzuć do niego całą zawartość tego folderu.
3. W Railway utwórz nowy projekt i wybierz wdrożenie z repozytorium GitHub.
4. Wybierz swoje repozytorium.
5. Railway wykryje aplikację Node.js i uruchomi skrypt `npm start`.
6. W ustawieniach usługi przejdź do `Networking` i wygeneruj publiczną domenę.

Serwer korzysta z `process.env.PORT`, czyli portu przekazywanego przez Railway.

## Edycja strony

- `public/index.html` — tekst i zawartość strony
- `public/styles.css` — wygląd, kolory i typografia
- `server.js` — prosty serwer HTTP potrzebny do uruchomienia na Railway

## Zasoby graficzne

- `assets-src/` — pliki źródłowe (eksport z edytora), nie są serwowane.
- `public/assets/` — wersje zoptymalizowane (SVGO), używane przez stronę:
  - `wing-left.svg` — lewe skrzydło (viewBox 1407×1950, jedna ścieżka evenodd); prawe = to samo odbite poziomo.
    Prawa krawędź (x = 1407) to środek kompozycji: pionowa belka o szerokości ok. 118 j.
  - `bg-green.svg` — plansza 2800×1950 w kolorze `#03321b`.
  - `couple-frame.svg` — para w ramce, wszystkie warstwy razem.
  - `couple-gold.svg` — tylko złoto: ramka art déco (`#naroznik` > `#ramka`) i pełna sylwetka pary (`#sylwetka`).
  - `couple-fills.svg` — tylko jasne wypełnienia postaci (jeden kolor); kładzione na `couple-gold.svg`
    dają kontur.
  - `church-outline.webp` — obrys kościoła św. Floriana, przezroczyste tło, 1200 px szerokości.
