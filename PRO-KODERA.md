# Brave Development – podklady pro kodéra

Upravená verze webu Brave Development (demo Bytový dům Hálkova) je **vrstva nad stávající šablonou**: jeden CSS a jeden JS soubor, které se načtou až za styly a skripty šablony. Latte šablony, PHP ani databáze se nemění. Jen modul panoramatu potřebuje upravit jeden řádek a do CMS je potřeba zadat obsah z kapitoly 4.

- **Živý náhled:** https://grafika-imptest.github.io/brave-development-ui/ (přepínač vlevo dole: Původní / Upravená)
- **Zdrojové kódy:** https://github.com/grafika-imptest/brave-development-ui
- **Stažení jako ZIP:** https://github.com/grafika-imptest/brave-development-ui/archive/refs/heads/main.zip

> Stav k 26. 11. 2026.

---

## 1. Co se nasazuje

| Soubor v repozitáři | Velikost | Kam na server |
|---|---|---|
| `refine/brave-refine.css` | 198 kB | `/refine/brave-refine.css` |
| `refine/brave-refine.js` | 48 kB | `/refine/brave-refine.js` |
| `refine/media/halkova-loop-1920.mp4` | 5,8 MB | `/refine/media/` |
| `refine/media/halkova-loop-1080.mp4` | 2,1 MB | `/refine/media/` |
| `refine/media/halkova-loop-poster.jpg` | 0,2 MB | `/refine/media/` |

**Nenasazovat** (slouží jen statickému náhledu): `tools/static-shim.js` (přepínač verzí, náhrada AJAXu), složka `docs/`, stránka `/v3/` (návrh „Upravená V2“), složka `tools/`.

---

## 2. Postup nasazení

1. Nahrajte soubory z tabulky výše na server.
2. V hlavním layoutu (`@layout.latte`) přidejte styly **až za** CSS balíček šablony:
   ```html
   <link rel="stylesheet" href="/refine/brave-refine.css?v=1">
   ```
3. Ve stejném layoutu přidejte skript **až za** JS balíček šablony (jQuery, UIkit), před `</body>`:
   ```html
   <script src="/refine/brave-refine.js?v=1" defer></script>
   ```
4. **Modul panoramatu** (`www/assets/panorama360.js`, resp. jeho zdroj): zpřístupněte instanci prohlížeče na jeho kontejneru. Ve zdroji hned po vytvoření prohlížeče (`new Viewer({ container: … })`) přidejte `container.__psv = viewer;`. V sestaveném souboru jde o záměnu `h = new sf({` za `h = t.__psv = new sf({`. Bez toho nefunguje samorotace panoramatu, karta projektu v panoramatu a filtr bodů. Zbytek stránky funguje.
5. Zadejte do CMS body panoramatu a oblasti pater (kapitola 4).
6. Vyčistěte mezipaměť (Nette cache, CDN) a při každé další změně zvyšte `?v=` u obou souborů.

Cesta k videím je v JS na řádku `var MEDIA = BASE + '/refine/media/'`. Pokud soubory dáte jinam, upravte ji tam. Při výměně videa zvyšte `MEDIA_V` o řádek níž, jinak prohlížeče použijí staré video z mezipaměti.

Vrstva nemá vlastní vypínač. Vypnete ji odebráním obou řádků z layoutu.

---

## 3. Struktura a build

```
refine/src/00-tokens.css … 95-mobile.css   zdroj stylů (číslované části, skládají se podle čísla)
refine/src/85-audit.css                     úpravy podle auditu + homepage, výpis bytů, Lokalita
refine/src/86-contrast.css                  GENEROVANÝ kontrast WCAG AA (needitovat)
refine/src/brave-refine.js                  zdroj skriptu
refine/brave-refine.css, .js                složené soubory k nasazení (needitovat)
refine/media/                               video do hlavního banneru
tools/                                      build, statický náhled, testy (pro provoz webu nejsou potřeba)
```

Lokálně: Node ≥ 20, `npm install`.

```bash
node tools/build.mjs --refine-only   # složí refine/brave-refine.css a .js ze zdrojů
node tools/contrast-css.mjs          # po změně CSS šablony přegeneruje 86-contrast.css
```

Plný build statického náhledu (`node tools/build.mjs`) potřebuje stažený web ve složce `mirror/` (`node tools/mirror.mjs`). Pro nasazení na ostrý web není potřeba.

---

## 4. Obsah do CMS

### Body zájmu v panoramatu

Ve statickém náhledu je doplňuje build skript `tools/panorama-pois.mjs`. Na ostrém webu je zadejte v administraci panoramatu. Názvy, adresy a kategorie pocházejí z bodů mapy Lokalita. **Polohy `yaw` / `pitch` u nových bodů jsou orientační**, rozmístěné rovnoměrně dokola. Správce je musí umístit podle skutečné fotky. Vzdálenost v popisku je vzdušnou čarou z GPS bodu mapy.

| Bod | Nový | Ikona | yaw | pitch | Popisek (detail) |
|---|---|---|---|---|---|
| Zastávka MHD Náměstí Republiky | — | mdi-bus-stop | -80.8 | -35.6 | náměstí Republiky, Brno · 0,1 km od projektu |
| ZŠ a MŠ Sluníčko — Montessori | — | mdi-school-outline | 50 | -7.5 | Hálkova 84, Brno · 0,3 km od projektu |
| ZŠ a MŠ J. A. Komenského | — | mdi-teddy-bear | -35.5 | -7.5 | nám. Republiky 1536/10, Brno · 0,1 km od projektu |
| Obchody a lékárna | — | mdi-store-outline | 27.4 | -15.7 | — |
| Restaurace | — | mdi-silverware-fork-knife | -59.5 | -19.3 | — |
| Park Tišnovka | — | mdi-tree-outline | 139.2 | -6.6 | Svitavská, Brno · 0,4 km od projektu |
| Kostel Nejsvětějšího Srdce Páně | ano | mdi-church | 3 | -29.9 | nám. Republiky 1200/22, Brno · 0,1 km od projektu |
| Restaurace Mikulášek | ano | mdi-silverware-fork-knife | 39 | -20.4 | Elgartova 8, Brno · 0,1 km od projektu |
| Na Musilce | ano | mdi-silverware-fork-knife | 75 | -15.5 | Musilova 407/2, Brno · 0,1 km od projektu |
| Potraviny | ano | mdi-cart-outline | 93 | -10.9 | Hálkova 1313/13, Brno · 0,2 km od projektu |
| Urban Park Brno | ano | mdi-tree-outline | 111 | -8.4 | Mostecká, Brno · 0,3 km od projektu |
| Béo Asian Fusion | ano | mdi-silverware-fork-knife | 129 | -7.9 | Dukelská tř. 22, Brno · 0,4 km od projektu |
| Paintball Hall Brno – Husovice | ano | mdi-basketball | 165 | -5.8 | Bří Mrštíků 1552/34, Brno · 0,6 km od projektu |
| Lékárna v Husovicích | ano | mdi-pill | -177 | -25.5 | Nováčkova 967/17, Brno · 0,1 km od projektu |
| Park Marie Restituty | ano | mdi-tree-outline | -159 | -16.3 | Nováčkova / Hálkova, Brno · 0,1 km od projektu |
| Orel – Jednota Brno-Husovice | ano | mdi-basketball | -141 | -10.9 | Vranovská 1033/93, Brno · 0,2 km od projektu |
| Nábřeží řeky Svitavy | ano | mdi-tree-outline | -123 | -8.4 | Svitavské nábřeží, Brno · 0,3 km od projektu |
| Lékárna Cistronica | ano | mdi-pill | -105 | -8 | Hálkova 354/2, Brno · 0,3 km od projektu |
| TJ Sokol Brno – Husovice | ano | mdi-basketball | -69 | -6.9 | Dukelská tř. 9, Brno · 0,4 km od projektu |

Ikony musí být z této sady. Filtr bodů v panoramatu na Lokalitě řadí body do kategorií mapy podle názvu ikony: MHD, škola, školka, obchod, lékárna → Občanská vybavenost; příbor, kostel → Aktivity v okolí; míč → Sportoviště; strom → Přírodní zajímavosti.

### Oblasti pater ve vizualizaci domu

Data šablony mají horní ustoupené patro přes celou šířku domu a přízemí zasahuje do zeleně. Vrstva je dnes přepisuje sama (konstanta `FLOOR_SHAPES` v JS, jen pro obrázek `20260831070015086`). Čistší je zadat je v CMS. Souřadnice jsou v pixelech originálu 1600 × 800, obdélník `x1,y1,x2,y1,x2,y2,x1,y2`:

| Patro | Souřadnice |
|---|---|
| Dům A – 4. NP | 252,286,705,286,705,344,252,344 |
| Dům A – 3. NP | 185,344,737,344,737,414,185,414 |
| Dům A – 2. NP | 185,414,737,414,737,477,185,477 |
| Dům A – 1. NP | 185,477,737,477,737,537,185,537 |
| Dům B – 6. NP | 892,255,1273,255,1273,303,892,303 |
| Dům B – 5. NP | 849,303,1326,303,1326,355,849,355 |
| Dům B – 4. NP | 849,355,1326,355,1326,405,849,405 |
| Dům B – 3. NP | 849,405,1326,405,1326,456,849,456 |
| Dům B – 2. NP | 849,456,1326,456,1326,506,849,506 |
| Dům B – 1. NP | 849,506,1326,506,1326,556,849,556 |

Pulzující obrys budov má vlastní siluety v konstantě `SILHOUETTES`. Při výměně obrázku vizualizace je potřeba obě konstanty změřit znovu, nebo je smazat. Pak se použijí data šablony a obrys bude obdélník.

---

## 5. Co vrstva dělá

V závorce je funkce v `refine/src/brave-refine.js`, která to obsluhuje. Styly jsou v `refine/src/85-audit.css`, pokud není uvedeno jinak.

**Všechny stránky**
- Kompaktní hlavička: při scrollu dolů se schová, při scrollu nahoru vrátí (`smartHeader`).
- Kontrast textů WCAG AA (`86-contrast.css`, generované z CSS šablony).
- Mobil: lišta Zavolat · Nabídka · Prohlídka a v menu tlačítko „Volné byty a ceník“ s telefonem (`mobileActions`).
- Desetinná čárka v číslech (`decimals`), plovoucí kontakt vpravo, kratší náběhové animace.

**Homepage**
- Video smyčka v hlavním banneru místo panoramatu (`videoHero`).
- Vyhledávání vpravo dole v banneru s výběrem budovy (`buildingFilter`). Budova se odešle jako patra dané budovy, tedy stávající parametr `quickFloor[]`. Na mobilu je vyhledávání pod bannerem (`heroSearch`).
- Panoráma v sekci Lokalita místo mapy, samorotace, štítek 360° a nápověda (`panoAttract`), karta projektu s logem (`panoEnhance`).
- Ikony u bodů Lokality (`localityIcons`).
- Vizualizace domu: nápověda, pulzující obrys budov a oblasti pater podle siluety (`houseViz`, `houseOutline`).
- Formulář „Domluvte si prohlídku“ s kartou makléřky nad patičkou (`leadBlock`).

**Volné byty a ceník**
- Od 1200 px: vlevo zafixovaná fotka domu a velký půdorys patra, vpravo zafixovaná lišta filtrů a výpis (`listingLayout`). Lišta používá formuláře z okna filtru šablony a počítá nad jeho maticí (`script[data-reo-unit-filter-matrix]`). Cena a plocha jsou posuvníky přímo v liště.
- 768–1199 px: tlačítko a okno filtru šablony. Po odscrollování se nad ním objeví zmenšená fotka s patry (`listingMiniViz`).
- Seznam: stav bytu u ceny, sloupec „Cena · stav“ (`stateAtPrice`). Drátěné modely budov jsou skryté.

**Detail bytu**
- Místo zhruba 20 podobných bytů jen 4 (CSS).

**Lokalita**
- Sekce „Rozhlédněte se po okolí“ s přepínačem Pohled 360° / Mapa 2D. Panoráma s filtrem bodů podle kategorií a mapa šablony jsou ve stejném rámu (`lokalitaPanorama`, `panoEnhance`).
- Legenda 2D mapy s jedním čistým zaškrtávacím políčkem.

---

## 6. Rizika a omezení

- **Filtry ve výpisu a stránkování.** Lišta filtruje v prohlížeči jen byty, které jsou na stránce načtené. Počet „X bytů odpovídá výběru“ je správně z matice, ale s tlačítkem „Načíst další“ se ve výpisu zobrazí jen shody z načtené části. Doporučení: ve výpisu vypnout stránkování (u 50 bytů to stačí), nebo napojit lištu na parametr `reoUnitFilter-filter`, který šablona už umí. Řazení v liště je také jen v prohlížeči a do URL se nepíše.
- **Formulář na homepage** se načítá dotazem ze stránky `/kontakty/` a odesílá se tam. Ověřte antispam, potvrzení a doručení do CRM. Čistší je vykreslit komponentu přímo v šabloně homepage.
- **Panoráma na Lokalitě** se načítá dotazem z HTML homepage (jeden požadavek navíc). Čistší je vykreslit komponentu panoramatu přímo v šabloně Lokality.
- **Závislost na šabloně.** Vrstva cílí na třídy a atributy šablony (`section.*`, `#reo-unit-filter-modal`, `data-unit-floor-*`, `data-panorama-*`, `[data-map-legend]`). Po změně šablony projděte kontrolu v kapitole 7. Po změně CSS šablony přegenerujte kontrast (`node tools/contrast-css.mjs`, pak `node tools/build.mjs --refine-only`).
- **Video v banneru je ukázkové.** Je vygenerované z vizualizací (AI), nejde o skutečné záběry. Pro ostrý projekt ho nahraďte.
- **Velikost videa.** Verze pro desktop má 5,8 MB a načítá se hned. Na mobilu se použije verze 2,1 MB. Při pomalém serveru zvažte CDN.
- **Dlouhodobě** je vrstva přes šablonu technický dluh. Pro demo je v pořádku, ale pokud se Upravená verze stane výchozí, vyplatí se ji převést do zdrojů šablony (SCSS, Latte).

---

## 7. Kontrola po nasazení

- [ ] Homepage: video běží, vyhledávání s budovou odešle správná patra, panoráma se otáčí a má kartu projektu s logem.
- [ ] Homepage: najetí na patro ve vizualizaci zvýrazní správné patro a klik vede na stránku patra.
- [ ] Homepage: formulář nad patičkou se odešle a dorazí do CRM.
- [ ] Volné byty (≥ 1200 px): lišta filtrů filtruje, posuvníky ceny a plochy fungují, půdorys se mění podle karty pod myší.
- [ ] Volné byty (tablet, mobil): tlačítko a okno filtru fungují jako dřív.
- [ ] Lokalita: přepínač 360° / Mapa 2D, filtr bodů v panoramatu i v mapě.
- [ ] Mobil: spodní lišta, menu s telefonem, vyhledávání pod bannerem.
- [ ] Konzole prohlížeče bez chyb `brave-refine:`.
- [ ] Safari / iOS: video se přehrává automaticky bez zvuku.

V repozitáři je automatická kontrola pro statický náhled (`node tools/check.mjs`, potřebuje lokální server `node tools/serve.mjs 5320`). Proti ostrému webu ji bez úpravy adres nepoužívejte.
