# Archetipi RPG - pacchetto GitHub Pages

## Contenuto
- `index.html`: sito pubblico per i giocatori.
- `archetipi.json`: 50 archetipi, senza immagini Base64.
- `immagini/`: inserisci qui i 50 ritratti.
- `.nojekyll`: pubblicazione statica diretta su GitHub Pages.

## Nomi delle immagini
Il sito prova automaticamente `.png`, poi `.jpg`, poi `.jpeg`.
I nomi devono essere in minuscolo e separati da trattini, per esempio:
- `duellante.png`
- `cavaliere-nero.jpg`
- `custode-dell-albero-sacro.jpeg`
- `strega-del-crepuscolo.png`

Consulta `ELENCO_IMMAGINI.txt` per i nomi esatti attesi.

## Test locale
Il caricamento JSON usa `fetch`, quindi alcuni browser non lo consentono aprendo direttamente `index.html` con doppio clic. Su GitHub Pages funziona normalmente. Per provarlo in locale, avvia un piccolo server nella cartella, per esempio con Python: `python -m http.server 8000`, poi apri `http://localhost:8000`.

## Pubblicazione
Carica il contenuto della cartella nella radice di un repository GitHub e abilita GitHub Pages dal branch principale e cartella root.
