# Die Partei der Gerechten (i. Gr.)

Kommunale Wählergemeinschaft für Kronach und den Frankenwald.
Repo-Vorlage: Landingpage + Gründungsdokumente.

**Live:** `https://intelligentresponder-max.github.io/partei-der-gerechten/`

---

## Struktur

```
partei-der-gerechten/
├── index.html              # Landingpage (Waage-Hero, Programm, Weg, Mitmachen)
├── impressum.html          # PFLICHT vor Veröffentlichung — Platzhalter ausfüllen!
├── README.md
└── docs/
    ├── satzung.md          # Satzungsvorlage nach Parteiengesetz
    ├── programm.md         # Programm-Langfassung (6 §)
    └── gruendung.md        # Checkliste: von 0 auf ersten Sitz
```

## Deploy (GitHub Pages)

```bash
cd ~/partei-der-gerechten
git init
git add .
git commit -m "Gründung: Landingpage + Satzung"
git branch -M main
git remote add origin git@github.com:intelligentresponder-max/partei-der-gerechten.git
git push -u origin main
```

Dann auf GitHub: **Settings → Pages → Branch: main / (root) → Save.**

## Anpassen

| Was | Wo |
|---|---|
| Name / Ort | `index.html`, Suche nach `Kronach` |
| E-Mail | `index.html`, Suche nach `mailto:` |
| Zähler `1 / 7` | `index.html`, Klasse `.zaehler` |
| Farben | `index.html`, `:root` (Forstgrün / Franken-Rot / Papier) |

```bash
# Ort tauschen — schnell per sed
sed -i 's/Kronach/Nordhalben/g' index.html
```

## Vor dem Livegang

- [ ] **Impressum ausfüllen** (§ 5 DDG — ohne geht gar nichts)
- [ ] Namensprüfung: Verwechslungsgefahr mit „Die PARTEI"? Kürzel **PdG** mitführen.
- [ ] 7 Gründungsmitglieder → Gründungsversammlung protokollieren
- [ ] Satzung + Programm + Vorstandsliste an den Bundeswahlleiter

## Design-Notizen

- Palette: Forstgrün `#16281F` (Frankenwald), Franken-Rot `#A6242B`, Papier `#E8E6DE`
- Schriften: Fraunces (Display), Public Sans (Text), JetBrains Mono (Paragraphen)
- Signature: die **interaktive Waage** im Hero — links „Herkunft", rechts „Leistung".
  Kippt beim Antippen. Das ist die These der Partei in einem Bild.
