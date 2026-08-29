# Scaniverse GLB Web Viewer

Lekki viewer modeli 3D działający bezpośrednio w przeglądarce. Obsługuje **GLB / glTF / PLY** i został przygotowany jako koncepcja komponentu do prezentowania klientom zeskanowanych produktów, wnętrz i wykonanych realizacji.

```text
rzeczywisty obiekt / realizacja
        ↓
skan 3D telefonem (np. Scaniverse)
        ↓
eksport GLB
        ↓
web viewer
        ↓
interaktywna prezentacja dla klienta
```

## Co potrafi

- ładowanie teksturowanych modeli GLB / glTF,
- obsługa klasycznych plików PLY,
- obsługa PLY Gaussian Splat przez Spark,
- obrót, przesuwanie i zoom,
- sterowanie klawiaturą i urządzeniami dotykowymi,
- reset kamery,
- dwuklik / podwójne stuknięcie — płynny przelot do wskazanego miejsca,
- wybór modelu z listy.

## Zastosowanie

Projekt powstał jako prototyp komponentu, który można osadzić na stronie firmy zamiast ograniczać prezentację realizacji do zwykłych zdjęć.

Przykładowe zastosowania:

- portfolio wykonanych realizacji,
- wizualizacja wnętrz,
- meble i zabudowy,
- produkty przestrzenne i elementy techniczne,
- dokumentacja wykonanych prac.

Klient nie musi instalować specjalistycznego programu — model ogląda w zwykłej przeglądarce.

## Technologie

- JavaScript
- Three.js
- GLTFLoader
- PLYLoader
- OrbitControls
- Spark / Gaussian Splatting
- WebGL
- HTML / CSS
- opcjonalnie Node.js + Express do lokalnego uruchomienia

## Uruchomienie lokalne

```bash
npm install
npm start
```

Następnie otwórz:

```text
http://localhost:7600
```

Node/Express służy tutaj wyłącznie jako wygodny lokalny serwer HTTP.

## GitHub Pages — live demo bez Node.js

Repozytorium jest przygotowane również jako całkowicie statyczna strona. GitHub Pages nie uruchamia `server.js`; viewer korzysta wtedy z `index.html`, `models.json` i plików z `input/`.

Aby opublikować demo:

1. wrzuć zawartość repozytorium na GitHub,
2. otwórz **Settings → Pages**,
3. w **Build and deployment** wybierz **Deploy from a branch**,
4. ustaw **Branch: `main`**,
5. ustaw **Folder: `/(root)`**,
6. kliknij **Save**.

Dla repozytorium `scaniverse-glb-web-viewer` adres będzie zwykle wyglądał tak:

```text
https://TWOJ_LOGIN.github.io/scaniverse-glb-web-viewer/
```

## Dodawanie modeli

Dodaj plik do:

```text
input/
```

i dopisz jego nazwę w `models.json`:

```json
[
  "sample-interior-01.glb",
  "sample-interior-02.glb",
  "my-project.glb"
]
```

Po pushu GitHub Pages opublikuje nową wersję.

## Modele demonstracyjne

Repozytorium zawiera dwa przykładowe teksturowane eksporty GLB ze Scaniverse. Nazwy plików zostały zanonimizowane na potrzeby publicznego portfolio. Każdy zawiera osadzoną teksturę JPEG 8192×8192.

```text
input/sample-interior-01.glb
input/sample-interior-02.glb
```

## Sterowanie

**Desktop**

- lewy przycisk myszy — obrót,
- prawy przycisk — przesuwanie,
- rolka — zoom,
- strzałki — ruch widza,
- dwuklik — przelot do wskazanego miejsca,
- `R` — reset kamery.

**Urządzenia dotykowe**

- 1 palec — obrót,
- 2 palce — przesuwanie,
- `+ / −` — zoom,
- podwójne stuknięcie — przelot do miejsca.

## Struktura

```text
.
├── index.html
├── models.json
├── input/
│   ├── sample-interior-01.glb
│   └── sample-interior-02.glb
├── screenshots/
├── server.js
├── package.json
├── package-lock.json
└── .nojekyll
```

## Status

**Portfolio / working prototype**

Viewer działa zarówno lokalnie, jak i jako statyczna witryna GitHub Pages.

---

Scaniverse jest nazwą produktu firmy trzeciej i jest używane wyłącznie do opisania źródła przykładowych eksportów 3D. Projekt nie jest oficjalnie powiązany ze Scaniverse.
