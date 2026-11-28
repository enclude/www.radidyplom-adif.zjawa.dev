# CLAUDE.md — RadioDyplom ADIF Exporter

## Opis projektu

Pojedynczy plik PHP (`index.php`) działający jako proxy między przeglądarką a API radiodyplom.pl. Pobiera dane o łączności krótkofalowców i eksportuje je do formatu ADIF.

## Architektura

Wszystko w jednym pliku `index.php`. Obsługa różnych akcji przez `$_GET['action']` i `$_GET['page']`:

| Endpoint | Opis |
|----------|------|
| `GET /` | Formularz główny |
| `GET /?action=sessions&callsign=X` | AJAX — lista sesji (scraping myAwards.php) |
| `GET /?action=stats&callsign=X` | AJAX — liczba unikalnych QSO (fetchuje wszystkie sesje) |
| `POST /` | Generowanie pliku ADIF (jedna sesja lub wszystkie) |
| `GET /?page=stats` | Strona statystyk z SQLite |

## Zewnętrzne API (radiodyplom.pl)

Nie wymaga autoryzacji — oba endpointy są publiczne:

### Detekcja botów (od ~2026-06)

`myAwards.php` blokuje "boty" zwracając **HTTP 403** + `{"error":true,"code":"BOT_DETECTED"}`.
Aby przejść, każde zapytanie curl MUSI wysyłać oba nagłówki naraz:

- przeglądarkowy `User-Agent` (stała `HTTP_USER_AGENT`)
- `Accept-Language: pl-PL,pl;q=0.9,en;q=0.8` — **brak tego nagłówka = blokada**, sam UA nie wystarcza

`get_participant_details.php` nie jest objęty blokadą, ale dla spójności wysyłamy te same nagłówki.

- `myAwards.php?callsign=X` — zwraca HTML ze strukturą sesji (scraping regexem)
- `get_participant_details.php?ses_id=X&callsign=Y` — zwraca JSON `{"html": "..."}`; w HTML jest tabela `participant-qso-table` z wszystkimi QSO uczestnika w sesji (bez paginacji). `fetch_qsos()` parsuje regexem wiersze `<tr data-datetime="YYYY-MM-DD HH:MM:SS">` i komórki `data-label` (Znak, Stacja, Pasmo, Emisja, Punkty).
- ~~`ajax_participant_qso.php`~~ — **usunięty przez radiodyplom.pl (HTTP 404, 2026-11)**; stąd błąd „Brak łączności w odpowiedzi”.

### Struktura wyniku fetch_qsos()
Tablica rekordów (RST i komentarz nie są już dostępne, więc nie trafiają do ADIF):
```json
{ "qso_date": "2026-10-04", "time_on": "20:42:06", "callsign": "SP3M", "operator": "LB4JJ", "band": "2m", "mode": "FM", "points": 1 }
```
Tabela zawiera też QSO niepunktowane (`data-valid="0"`).

### Parsowanie myAwards.php

Regex wyciągający ID sesji, nazwę, status i liczbę QSO z jednego przebiegu:
```
/<h2 class="ses-title"[^>]*>\s*<a href="\/ses\/(\d+)">\s*(.*?)\s*<\/a>.*?status-label\s+(status-\w+)[^>]*>\s*(.*?)\s*<\/span>.*?(\d+)\s*QSO/s
```

Klasy statusów: `status-ongoing` (trwa), `status-finished` (zakończona), `status-upcoming` (nadchodząca).

## Warstwa prezentacji (UI)

Obie strony (eksporter + `?page=stats`) współdzielą CSS przez funkcje PHP zamiast duplikować bloki `<style>`:

- `app_styles()` — jeden blok `<style>` z tokenami w `:root` (kolory, promienie, cienie, focus-ring) i kompletem klas komponentów. Override ciemnego motywu przez `[data-theme="dark"]`.
- `theme_init_script()` — inline `<script>` w `<head>`, ustawia `data-theme` na `<html>` przed renderem (brak FOUC). Źródło: `localStorage['theme']` → `prefers-color-scheme`.
- `theme_toggle_html()` — pływający przycisk ☾/☀ + jego obsługa; zapisuje wybór w `localStorage`.

Wykres Chart.js czyta kolory ze zmiennych CSS (`themeColors()`) i przerysowuje się przy zmianie motywu (`MutationObserver` na `data-theme`). Tom Select ma override'y dla dark mode w `app_styles()`.

Kolory/odstępy zmieniaj **tylko** w tokenach `:root` / `[data-theme="dark"]` — nie wpisuj wartości na sztywno w komponentach ani inline w HTML.

## SQLite

Plik: `stats.db` w katalogu aplikacji (`__DIR__ . '/stats.db'`).

```sql
CREATE TABLE queries (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    callsign   TEXT    NOT NULL,
    sessions   INTEGER NOT NULL DEFAULT 0,
    qso_total  INTEGER NOT NULL DEFAULT 0,
    queried_at TEXT    NOT NULL DEFAULT (datetime('now','localtime'))
);
```

Logowanie: przy każdym udanym `?action=sessions` (czyli przy każdym wpisaniu znaku).

## Deduplikacja QSO

Klucz: `operator|qso_date|time_on|band|mode`

Stosowana przy eksporcie "wszystkich sesji" — ten sam QSO w różnych akcjach pojawi się tylko raz.

## Format ADIF

Wersja 3.1.4. Każde pole: `<NAZWA:długość>wartość`. Rekord kończy `<EOR>`.

Mapowanie trybów cyfrowych: FM→FM, DMR/C4FM/DSTAR→DIGITALVOICE z SUBMODE.

## Środowisko Docker

```
webdevops/php-nginx:8.3-alpine
document root: /app
port: 80
```

Zalecane: zablokowanie `/app/stats.db` przez nginx (`deny all` dla `*.db`).

### Wersja wdrożenia w stopce

`app_version()` / `app_version_html()` w `index.php` pokazują w stopce „wersja `abc1234` z YYYY-MM-DD HH:MM” (link do commita na GitHubie, strefa Europe/Warsaw). Dane czytane wprost z `.git` czystym PHP (bez binarki `git`):

- hash: `.git/HEAD` → ref → `packed-refs` (po `git gc`),
- data commitu: linia `committer` z luźnego obiektu (`.git/objects/xx/...`, `gzuncompress`). Obiekty spakowane nie są czytane — wtedy fallback na `filemtime` refa i napis „wdrożono …” (czas wdrożenia, nie commitu),
- brak `.git` → brak wersji w stopce.

Deploy = `git pull` w katalogu zamontowanym do kontenera (tak samo jak w piro-kalkulator). Nginx powinien blokować HTTP do `/.git` (`location ~ /\.  { deny all; }`). Nie wprowadzać GitHub Actions commitujących plik wersji ani zmiennej `APP_COMMIT_DATE` — świadomie zrezygnowano.

## Pliki projektu

```
index.php       — cała aplikacja
favicon.svg     — ikona SVG (antena + fale radiowe, białe tło)
stats.db        — baza SQLite (auto-tworzona, nie commitować)
README.md       — dokumentacja dla użytkownika
CLAUDE.md       — dokumentacja techniczna dla Claude
```
