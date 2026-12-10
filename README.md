# Convertor JSON ↔ XML

Un convertor simplu, care rulează în browser, între formatele JSON și XML. Încarci un fișier, primești celălalt format și îl poți descărca sau copia.

## Funcționalități

- Încărcare prin click sau drag and drop
- Detectarea automată a formatului (după extensie sau, dacă lipsește, după conținut)
- Conversie JSON → XML și XML → JSON
- Previzualizarea rezultatului și butoane pentru copiere și descărcare
- Mesaje clare când fișierul nu este valid
- Fără server, fără dependințe externe: fișierele nu părăsesc calculatorul

## Utilizare

### Varianta 1: local

1. Descarcă sau clonează repository-ul.
2. Deschide fișierul `index.html` într-un browser modern (Chrome, Firefox, Edge, Safari).
3. Încarcă un fișier `.json` sau `.xml` și apasă **Convertește**.

### Varianta 2: online (GitHub Pages)

Dacă ai activat GitHub Pages pentru acest repository, aplicația este disponibilă la adresa afișată în Settings → Pages.

## Reguli de conversie

### JSON → XML

- Dacă JSON-ul are o singură cheie la rădăcină, aceasta devine elementul rădăcină XML. În caz contrar, rădăcina se numește `root`.
- Listele devin elemente repetate, cu același nume ca cheia din care fac parte.
- `null` devine un element gol (`<cheie />`).
- Cheile care nu sunt nume XML valide sunt înlocuite cu caractere `_`.

Exemplu:

```json
{ "carte": { "titlu": "Ion", "an": 1920 } }
```

devine:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<carte>
  <titlu>Ion</titlu>
  <an>1920</an>
</carte>
```

### XML → JSON

- Atributele apar ca chei cu prefixul `@` (de exemplu, `@id`).
- Un element fără copii devine valoarea textului său.
- Elementele cu același nume devin o listă.
- Textul unui element care are și copii este ignorat.

Exemplu:

```xml
<carte id="1"><titlu>Ion</titlu></carte>
```

devine:

```json
{
  "carte": {
    "@id": "1",
    "titlu": "Ion"
  }
}
```

## Limitări

- Ordinea exactă a elementelor XML nu este păstrată în JSON, mai ales când există elemente cu nume diferite.
- Namespace-urile XML nu sunt tratate special.
- Textul amestecat cu elemente (mixed content) nu este păstrat.
- Conversia se face integral în memoria browserului, deci fișierele foarte mari pot încetini pagina.

## Structura proiectului

```
.
├── index.html   # Aplicația (HTML, CSS și JavaScript într-un singur fișier)
└── README.md    # Această documentație
```

## Licență

Alege o licență pentru proiect (de exemplu MIT) și adaug-o în acest fișier.
