# Plan: Orca85.github.io — Personlig samlingssida

## Beskrivning

En statisk HTML-sida som fungerar som portfölj och nav för alla Orca85:s projekt.
Publiceras via GitHub Pages på `https://orca85.github.io/`.

Sidan delas in i två typer av projektkort:

- **Webbappar** — direktlänk till live-sidan
- **Verktyg / appar** — beskrivning + länk till GitHub-repot

---

## Projekt att visa

### Webbappar (live-länk)

| Projekt | URL | Beskrivning |
|---------|-----|-------------|
| Ellara | `https://orca85.github.io/ellara/` | Interaktiv studieguide för elteknik — 2 kurser, kalkylatorer, quiz, flashcards |
| Matriallista | `https://orca85.github.io/matriallista/` | Materiallista för elektriker med PDF-export, leverantörsval och CSV-import |

### Verktyg / appar (GitHub-länk)

| Projekt | GitHub-repo | Beskrivning |
|---------|-------------|-------------|
| Terminal Control Spotify | `https://github.com/Orca85/Terminal-Control-Spotify` | PowerShell CLI för Spotify — 89 funktioner, interaktiv navigation, enhetsstyrning |

---

## Mappstruktur

Skapa en ny mapp (som sedan blir ett eget GitHub-repo):

```
orca85.github.io/
└── index.html        ← hela sidan (single-file, ingen CSS/JS separat)
```

Single-file är enklast för ett så litet projekt och kräver inga build-steg.

---

## Design

- Mörkt tema (neutral, inte kopplat till något enskilt projekts stil)
- Kort i ett responsivt grid (2 kolumner desktop, 1 kolumn mobil)
- Varje kort innehåller:
  - Projektnamn och kategori-tagg (Webbapp / PowerShell / etc.)
  - Kort beskrivning (1–2 meningar)
  - Knapp: "Öppna" (webbapp) eller "GitHub" (verktyg)
- Kort header med namn/alias och kort bio
- Footer med länk till GitHub-profil

---

## TODO

- [x] Skapa mapp `orca85.github.io/`
- [x] Bygg `index.html` med kort för alla projekt
- [ ] Testa lokalt i webbläsare
- [ ] Skapa nytt GitHub-repo med namnet `Orca85.github.io` (exakt stavning)
- [ ] Pusha koden
- [ ] Aktivera GitHub Pages (Settings → Pages → main branch)
- [ ] Verifiera att `https://orca85.github.io/` fungerar

---

## Noteringar

- Repot måste heta exakt `Orca85.github.io` (matchar GitHub-användarnamnet) för att publiceras på rotur-len.
- Lägg inte in `index.html` i en undermapp — den ska ligga i roten av repot.
- Nya projekt läggs till genom att redigera `index.html` och pusha.
