# Amakhosi: werkregels voor Claude

Website van Amakhosi, privésauna en wellness in Hamont-Achel: https://amakhosi.be (zonder www).
Gebouwd en onderhouden door EM Launchpad. Antwoord in het Nederlands.

Deze repo is publiek. Zet hier nooit interne informatie (tarieven van EM Launchpad, klantcommunicatie, notities,
tokens of wachtwoorden). Interne kennis staat buiten de repo, in de instructies van het project.

## Hoe de site werkt
- Statische site op Cloudflare Workers (static assets, Worker `amakhosi`).
- **De productiebranch heet `claude/stoic-planck-vzyg5j`** (er is geen `main`). Elke wijziging op die branch gaat
  automatisch live. Andere branches (`demo-*`, `blog/*`) zijn voorbeelden of voorstellen.
- Pas de bron aan, niet de gebouwde `.html`-bestanden: `src/pages/`, `src/partials/`, `src/blog/` en de gegevens
  bovenaan `build.py` (prijzen, arrangementen, deals, FAQ, titels, blog). `README.md` deel 1 tot 4 en 9 beschrijven
  de techniek; de status en de verwijzingen naar plakken in een websitebuilder daarin (en deel 5 tot 7) zijn
  achterhaald. Bij twijfel gelden `build.py` en dit bestand.
- Deze repo is publiek, ook `src/`, `build.py`, commentaar en commitberichten. Zet daar geen interne info in:
  namen van gasten, berichten van de klant, tarieven.
- Bouwen: `python3 build.py` (Windows: `py build.py`). Alleen de standaardbibliotheek. Werk in een volledige clone
  (niet shallow): `lastmod` in de sitemap komt uit `git log`. Commit de bron en de gebouwde bestanden samen.
- Nieuwe foto's: het origineel staat eerst in de mediabibliotheek (`MEDIA`), daarna een regel in `FOTOS`, dan
  `beelden.py` (Pillow nodig, haalt het origineel online op) en `build.py`. Lukt de download niet, meld het.
- Laat het IndexNow-sleutelbestand (`190b1858d0c348f7b973c446107c3d14.txt`) staan. Na een live wijziging: IndexNow
  pingen (README deel 9) of het melden.
- `styles.css` en `scripts.js` hebben een browsercache van 1 dag: kijk live na met een query string (`?v=...`).
- Blog nakijken vóór de publicatiedatum: `python3 build.py --voorbeeld`, maar commit altijd een build zonder optie
  (anders staan ongepubliceerde artikels online).
- Alles wat niet publiek mag (zoals `src/`, `build.py`, `README.md`, dit bestand), staat in `.assetsignore`. Voeg je
  een intern bestand toe, zet het daar ook in.
- Uit ons platform komen alleen: het boekingssysteem (iframe op `/reserveren`, deals via `/reserveren?deal=<slug>`,
  zie `scripts.js` deel 18), de digitale cadeaubon (`GIFTCARD_URL`) en de reviews. De rest is eigen code.

## Werkwijze
1. Werk op een eigen branch en open een pull request naar `claude/stoic-planck-vzyg5j`. Merge alleen op vraag van
   de beheerder bij EM Launchpad: een merge zet het meteen live. Uitzondering (31/12/2026, beslist door de beheerder):
   de wekelijkse blogroutine merget haar eigen pull request `blog/<slug>` zelf, zodra al haar controles en de
   Cloudflare-build geslaagd zijn.
2. Er loopt een blogroutine die artikels voorstelt via branches `blog/...`. Haal eerst de laatste productiebranch op
   en raak geen artikels van een andere branch aan. Een zin waarover twijfel bestaat, laat ze weg.
3. Test voor je oplevert: desktop (1440 px) en gsm (375 en 320 px), geen horizontale scroll, geen JavaScript-fouten,
   alle foto's laden. Animaties enkel met `transform`/`opacity` en uit bij `prefers-reduced-motion`.
4. Na de merge: de live site nakijken (de nieuwe versie in de live HTML) voor je zegt dat het klaar is.
5. **Nooit formulieren versturen, reserveren, betalen of een cadeaubon kopen**, ook niet om te testen.
6. Commit nooit testresten (screenshots, `node_modules`): alles in deze map komt online, behalve wat in `.assetsignore` staat.

## Vaste regels voor de inhoud (niet onderhandelbaar)
- **Verzin nooit bedrijfsgegevens**: prijzen, duur, openingsuren, afstanden, reviewaantallen, faciliteiten, deals.
  Gebruik alleen wat in `build.py` en `src/` staat. Ontbreekt iets, markeer het als "nog te controleren" en vraag het na.
  Zet nooit een schatting of placeholder live (ook niet in de JSON-LD).
- Openingsuren zijn er niet: Amakhosi werkt op afspraak. Vul geen uren in.
- Aanspreekvorm op de site: **"je"**. Geen emoji.
- Een arrangement is voor **maximaal 2 personen**.
- Auteur van de blog: "je gastvrouw Connie". Noem op de site en in de blog geen andere personen (ook niet in JSON-LD,
  alt-teksten of meta).
- `/reserveren` toont alleen het boekingssysteem, meteen onder de header. Zet daar geen tekst, foto's of FAQ terug.
- Deals boek je alleen via de knop op `/koninklijke-deals`. Artikels linken voor deals naar `/koninklijke-deals`,
  nooit naar `/reserveren?deal=...`. Een deal verdwijnt vanzelf na zijn einddatum (`end` in `DEALS`) bij de volgende build.
- Link niet naar de algemene boekingspagina `booking/amakhosi`: die toont ook de deals.
- Gebruik geen beeldproxy van de mediabibliotheek; foto's komen uit `assets/foto/` via `FOTOS` in `build.py`.
- Footer: "© {jaar} Amakhosi · Privésauna & wellness in Hamont-Achel" met "In samenwerking met EM Launchpad" (link
  naar emlaunchpad.com). Laat die staan.

## Bevestigde gegevens (bron: `build.py`)
| Onderwerp | Waarde |
|---|---|
| Naam | Amakhosi (in de schemadata ook "Amakhosi Privésauna & Wellness"), "Koninklijk genieten, helemaal privé." |
| Adres | Watertorenstraat 64, 3930 Hamont-Achel |
| Telefoon | +32 (0)469 217 550 |
| E-mail | info@amakhosi.be |
| Wellness | Even ontsnappen 3 uur €169 · Een dagdeel 4 uur €199 · Ultieme verwennerij 5 uur €239 · Extra long stay 6 uur €279 |
| Overnachting | Kom overnachten 20:00–10:00 €335 · Slaap lekker uit 20:00–12:00 €399 |
| Ontbijt voor 2 | €38, alleen bij een overnachting |
| Deals | Zie `DEALS` in `build.py` (Koninklijke Winterdagen tot 28/2/2027, Koninklijk Uitslapen tot 31/3/2027) |

Wijzig je een vast gegeven, doe het in `build.py` zodat pagina's, tabellen en JSON-LD gelijk blijven.

## Huisstijl
- Altijd donker: ebbenhout `#1d0000`, diep `#140000`, cacao `#331802`; goud `#e0bb02` / `#d6a833`, zonverloop
  `#ffec03` → `#fbb239`, roest `#913e00`, crème tekst `#fbeee0`.
- Lettertypes: Playfair Display (titels) en Manrope (tekst).
- Motieven: de halve zon, de kroon en het giraffepatroon (`assets/patroon/`). Alle klassen beginnen met `amk-`.
- Het boekingssysteem in ons platform gebruikt dezelfde kleuren; verander de sitekleuren niet zonder dat te melden.
- De huidige look behouden en verfijnen; een design-skill gaat nooit voor op deze regels.
