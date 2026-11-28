# RadioDyplom ADIF Exporter

Narzędzie webowe do eksportu łączności z [radiodyplom.pl](https://radiodyplom.pl) do formatu **ADIF** (Amateur Data Interchange Format), który można zaimportować do logów takich jak QRZ.com, HAMLOG, Log4OM itp.

🌐 Strona działa też online pod adresem: **<https://rdadi.zjawa.dev/>**

## Funkcje

- Wpisanie znaku wywoławczego automatycznie ładuje listę sesji (akcji dyplomowych)
- Eksport pojedynczej sesji do pliku `.adi`
- Eksport wszystkich sesji naraz (z deduplikacją — te same QSO w różnych akcjach są scalane)
- Pełny eksport niezależnie od liczby łączności — API radiodyplom.pl zwraca maks. 100 QSO na stronę, aplikacja pobiera kolejne strony automatycznie
- Podsumowanie: liczba akcji, wszystkie QSO, unikalne QSO, najaktywniejsza akcja
- Statystyki zapytań zapisywane w SQLite (`?page=stats`) z wykresem historii QSO dla wybranego znaku
- Timestamp w nazwie pliku wg czasu warszawskiego

## Uruchomienie (Docker)

```bash
git clone https://github.com/enclude/www.radidyplom-adif.zjawa.dev.git /opt/nginx/radidyplom-adif.zjawa.dev
chown -R 1000:1000 /opt/nginx/radidyplom-adif.zjawa.dev

docker run -d \
  --name radidyplom-adif_zjawa_dev \
  -p 8135:80 \
  -v /opt/nginx/radidyplom-adif.zjawa.dev:/app:rw \
  webdevops/php-nginx:8.3-alpine
```

Strona dostępna pod: `http://localhost:8135/`  
Statystyki: `http://localhost:8135/?page=stats`

### Aktualizacja (deploy)

Wdrożenie = `git pull` w katalogu zamontowanym do kontenera:

```bash
cd /opt/nginx/radidyplom-adif.zjawa.dev && git pull
```

W stopce strony widać wersję wdrożenia (hash z linkiem do commita i data commitu), odczytaną wprost z katalogu `.git`. Bez `.git` (np. kopia plików) wersja się nie wyświetla.

## Uruchomienie lokalne (PHP CLI)

```bash
cd /ścieżka/do/plików
php -S localhost:8080
```

Strona dostępna pod: `http://localhost:8080/`

## Pliki

| Plik | Opis |
|------|------|
| `index.php` | Główna aplikacja |
| `favicon.svg` | Ikona (antena + fale radiowe) |
| `stats.db` | Baza SQLite z logiem zapytań (tworzona automatycznie) |

## Uprawnienia katalogu

PHP w kontenerze działa jako użytkownik `application` (UID 1000). Katalog na hoście musi być jego własnością:

```bash
chown 1000:1000 /opt/nginx/radidyplom-adif.zjawa.dev
```

Bez tego zapis `stats.db` zakończy się błędem `unable to open database file`.

Ścieżka bazy (wybierana automatycznie w kolejności):
1. `$STATS_DB_PATH` (env var)
2. `/data/stats.db` (osobny volume Docker)
3. `/tmp/radiodyplom_stats.db` (fallback — ginie po restarcie kontenera)

## Bezpieczeństwo

Ponieważ katalog aplikacji zawiera `.git`, nginx musi blokować do niego dostęp przez HTTP (analogicznie do `stats.db`):

```nginx
location ~ /\. {
    deny all;
    return 403;
}
```

Plik `stats.db` jest dostępny jako plik statyczny przez nginx. Zaleca się zablokowanie dostępu do niego przez konfigurację nginx:

```nginx
location ~* \.db$ {
    deny all;
    return 403;
}
```

Dla obrazu `webdevops/php-nginx` utwórz plik `nginx-deny-db.conf` i zamontuj go:

```bash
-v /opt/nginx/radidyplom-adif.zjawa.dev/nginx-deny-db.conf:/opt/docker/etc/nginx/vhost.common.d/deny-db.conf:ro
```

Zawartość pliku `nginx-deny-db.conf`:
```nginx
location ~* \.db$ {
    deny all;
    return 403;
}
```

## Format ADIF — mapowanie trybów

| Tryb na radiodyplom.pl | ADIF MODE | ADIF SUBMODE |
|------------------------|-----------|--------------|
| FM | FM | — |
| DMR | DIGITALVOICE | DMR |
| C4FM | DIGITALVOICE | C4FM |
| DSTAR | DIGITALVOICE | D-STAR |
| SSB | SSB | — |
| CW | CW | — |

## Deduplikacja

Klucz unikalności QSO: `operator + data + czas + pasmo + tryb`.  
QRZ.com dodatkowo nie doda ponownie łączności, która już istnieje w logu.

## Skąd pochodzą liczby QSO

Liczba QSO przy każdej sesji jest odczytywana ze strony radiodyplom.pl i odpowiada **QSO zaliczonym w rankingu** danej akcji. Serwis może zmieniać zasady zaliczania (np. deduplikacja po swojej stronie), więc liczby w historii (`?page=stats`) mogą z czasem spaść — to odzwierciedla zmiany w danych źródłowych, nie błąd eksportera.

## Autor

Zjawa.IT — [GitHub](https://github.com/enclude/www.radidyplom-adif.zjawa.dev)
