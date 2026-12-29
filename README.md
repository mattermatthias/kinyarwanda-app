# Intambwe – Learn Kinyarwanda (EN / DE)

*Intambwe* means "step". A free, offline-capable web app that takes you from the first greeting to telling your own story in Kinyarwanda – with an interface in **English or German**.

## Features
- **Learning path** in 5 stages (Imizi → Igihimba → Amashami → Amababi → Imbuto), 37 lessons, checkpoints with "test out"
- Each lesson: theory card → flashcards → 10–20 varied exercises (multiple choice both ways, typing with typo tolerance, sentence builder, morpheme builder, gap fill, dialogue choice, matching, speaking with self-recording)
- **Spaced review** (SM-2) of every word and sentence, weak-word practice
- **Verb Lab** (build any form slot by slot, colour-coded, plus drill), **Class Explorer**, **Number Trainer** (prices in RWF), **Clock Trainer** (Rwandan time), **Lightning Round**
- **Library**: dictionary with search & favourites, grammar reference, pronunciation guide, culture notes, proverbs, sources
- **Motivation**: XP, levels, daily goal, streak & streak freezes, daily quests, achievements, heatmap, calendar reminder
- Light/dark theme, keyboard shortcuts (1–4, Enter, Space), installable PWA, works offline, progress export/import

## Publish on GitHub Pages
1. Create a repository (e.g. `kinyarwanda`) – or open your existing one.
2. Upload these files to the repository root (no folders needed):
   ```
   index.html  sw.js  manifest.webmanifest  icon-192.png  icon-512.png
   ```
   `index.html` contains the whole app (styles, content, logic). `sw.js`, the manifest and icons are only needed for offline use and "Add to Home Screen". From a phone: github.com → repository → Add file → Upload files.
3. *Settings → Pages → Build and deployment*: Source **Deploy from a branch**, branch **main**, folder **/ (root)** → Save.
4. After ~1 minute open `https://<user>.github.io/<repo>/`. On iPhone: Share → *Add to Home Screen*.
5. When you change files later, bump `VERSION` in `sw.js` so installed apps fetch the new version.

## Editing content
All learning content lives in `js/content.js` (lessons) and `js/reference.js` (classes, verbs, achievements, sources). Each word entry is `["kinyarwanda","english","deutsch","note-en","note-de"]`. Custom exercises: `fill`, `morph`, `dlg`, `pick` (see existing lessons).

## Deutsch – Kurzanleitung
Alle Dateien (inkl. Ordner `js`) ins Repository-Hauptverzeichnis hochladen, unter *Settings → Pages* den Branch `main` / Ordner `/ (root)` wählen. Die Oberflächensprache stellst du beim Start oder oben rechts (EN/DE) um. Fortschritt wird lokal im Browser gespeichert – über *Ich → Sicherung* exportieren.

## Sources
Peace Corps Rwanda *Trainee Kinyarwanda Book*; *Kinyarwanda Lessons*; Sumner & Ndayisaba, *Understanding Kinyarwanda* (2018); Rwanda Official Gazette 41bis (2014) orthography; IRIZA pronunciation guide; UT Austin phonology notes; proverb collections (REB readers, Toobi). See `CURRICULUM.md` and the in-app *Sources* page.
