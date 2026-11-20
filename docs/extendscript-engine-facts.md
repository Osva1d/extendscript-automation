# ExtendScript engine — co bylo změřeno

Naměřeno **2026-09-07** v běžícím Adobe Illustrator **30.8.1** (macOS 26.6.2,
Apple Silicon, `$.locale = cs_CZ`, `$.version = 4.5.6`, engine `main`).

Vzniklo proto, že dvě tvrzení, se kterými se tu pracovalo, měření nevydržela.
Každý řádek níž je `typeof` nebo návratová hodnota z živé aplikace, ne položka
z ES5 kompatibilní tabulky. Přeměřit: `tools/ai-eval.sh -e '<výraz>'`.

Platí zásada z [`decisions.md`](decisions.md): *konvenci vytěženou z kódu je
pořád nutné ověřit proti mechanismu, který ji vyrábí.*

---

## Opravy dřívějších tvrzení

**`Array.prototype.indexOf` v ExtendScriptu NEEXISTUJE.**
Hlavička `zund-summa-marks/tests/test_es3_compliance.js` ho uváděla pod SAFE
jako „ES5 but supported". Změřeno:

```
typeof "abc".indexOf           = function      ← String.indexOf JE
typeof [].indexOf              = undefined
typeof Array.prototype.indexOf = undefined
var a=[1,2,3]; a.indexOf(2)    → THROWS: a.indexOf není funkce
```

Sanity check: `push`, `join`, `sort`, `slice` jsou `function`, engine tedy není
rozbitý. Všechna čtyři místa v kódu, kde se `.indexOf(` volá
(`batch-relink-export/src/ui.js:115,209`, `src/core.js:363,393`), jsou na
**stringu** — živý bug to není. Past to je: rozlišení string/pole nejde udělat
bez typové informace, proto ho hlídá `tools/typecheck.sh`, ne ESLint.

**`$.hiresTimer` je na téhle platformě nepoužitelný.**
Třikrát po sobě týž `$.sleep(1000)`: `31585000`, `25064000`, `23586000`
— ±25 % rozptyl na identické práci. `$.sleep(2000)` vrátil `-943338000`,
tedy přetečení do záporu. Škáluje nelineárně a dokumentované mikrosekundy
nedrží ani řádově.

Použitelná náhrada je `new Date().getTime()`:

| `$.sleep()` | naměřeno |
|---|---|
| 250 ms | 253 ms |
| 500 ms | 506 ms |
| 1000 ms | 1010 ms |
| 2000 ms | 2019 ms |

Lineární, ~1 % režie. `Date.now` je v enginu rovněž přítomné (`function`).

**Engine není pomalý.** Smyčka 200 000 iterací `s += i` = **20 ms**
(~10 M op/s, měřeno přes `Date`). Úzké hrdlo skriptů je DOM, ne JS —
profiling JS kódu tady nic nevyřeší. **Výjimkou jsou velká pole**, viz níž.

### Velká pole: čtení `a[i]` zdražuje s velikostí pole (naměřeno 2026-10-03, AI 30.8.2)

Průchod polem je zhruba kvadratický — jedno čtení `a[i]` je tím dražší, čím
je pole větší. Měřeno přes `Date`, uložená délka:

| prvků | prázdná smyčka | průchod se čtením `a[i]` |
|---|---|---|
| 10 000 | 1 ms | 40 ms |
| 20 000 | 1 ms | 163 ms |
| 40 000 | 2 ms | 669 ms |

Platí pro pole skládané postupně: `push`, `a[k] = k` i `new Array(N)` dávají
při 20 000 prvcích ~190 ms. Pole stejné délky z `"…".split(",")` se čte za
30 ms; proč, neměřeno. 300 000 prvků × 10 průchodů zablokovalo Illustrator na
desítky minut (AppleEvent timeout `-1712`, nakonec vynucené ukončení). Pro
běžná pole nástrojů (desítky až stovky položek) platí věta výš, pro desítky
tisíc už ne.

**Uložená délka je ~40 % rychlejší** — `for (var i = 0, len = a.length; i < len; i++)`:
20 000 prvků 280 → 163 ms (5 kol, stabilně), 200 prvků × 500 průchodů 30 → 17 ms.

Vše měřeno přes `tools/ai-eval.sh` (`do javascript` z AppleScriptu); běh přes
Soubor › Skripty neměřen.

---

## Co engine má a nemá

Vše `typeof`, ověřeno jednotlivě.

| chybí (`undefined`) | je (`function`) |
|---|---|
| `[].map` `.forEach` `.filter` `.reduce` | `[].push` `.pop` `.join` `.sort` `.slice` |
| `[].some` `.every` `.indexOf` `.lastIndexOf` | `"".indexOf` `.replace` `.split` `.substring` |
| `"".trim` `.trimRight` `.includes` | `Date.now` |
| `Object.keys` `.create` `.defineProperty` | |
| `Array.isArray` | |
| `Function.prototype.bind` | |
| `JSON` (proto `shared/lib/json2.js`) | |
| `PageItemType` (enum vůbec neexistuje) | |
| `Date.prototype.toISOString` (naměřeno 2026-10-03, AI 30.8.2; `json2.js` přidává jen `toJSON`) | |

## Syntaxe

| konstrukce | engine |
|---|---|
| `let x = 1` | **odmítá** — „Bylo očekáváno: ;" |
| arrow `(a) => a` | **odmítá** — „> nemá hodnotu" |
| template literal `` `x` `` | **odmítá** — „Chyba syntaxe" |
| `const x = 1` | **přijímá** (zákaz v conventions.md je styl, ne prevence pádu) |
| `{a: 1,}` trailing comma | **přijímá** |
| `[1, 2,]` trailing comma | **přijímá**, `length === 2` (ne stará IE chyba) |
| `"use strict"` | přijímá |
| `a ? x : b ? y : z` | **přijímá, ale počítá zleva** — viz níž |

Trailing comma je důvod, proč `eslint.config.mjs` parsuje jako `ecmaVersion: 5`
a ne `3`: `grommet-marks/src/illustrator.js:172` jeden má a prokazatelně běží.
ES3 parser by nahlásil chybu, která žádná není.

### Řetězený ternár se vyhodnocuje zleva (naměřeno 2026-09-18, AI 30.8.1)

Specifikace i Node sdružují `a ? x : b ? y : z` zprava, tedy
`a ? x : (b ? y : z)`. Engine ho počítá jako `(a ? x : b) ? y : z`:

| výraz | Node | engine |
|---|---|---|
| `true ? 0 : false ? 2 : 1` | 0 | **1** |
| `true ? "x" : false ? "y" : "z"` | x | **y** |
| `true ? 5 : false ? 2 : 1` | 5 | **2** |
| `false ? 0 : true ? 2 : 1` | 2 | 2 |
| `true ? 0 : (false ? 2 : 1)` | 0 | 0 |
| `true ? false ? 1 : 2 : 3` | 2 | **chyba syntaxe** „Bylo očekáváno: :" |
| `true ? (false ? 1 : 2) : 3` | 2 | 2 |

Liší se to jen tehdy, když je **první** podmínka pravdivá — proto vada přežije,
dokud někdo nezvolí první možnost. Rozepsání na víc řádků nepomůže, závorka
kolem vnořeného ternáru ano, v obou větvích.

Testy v Node to nevidí, protože Node počítá podle specifikace. Tak prošla
`tile-export` N14: dialog otevíral uložené „Půl na každou stranu" jako „Celý na
levý" a „Šířku" jako „Vodítka". Audit parserem přes všechny zdroje našel ještě
`shared/lib/json2.js:66` a `:87` — neškodné, prázdné `[]` a `{}` jen zapíše
s odřádkováním.

**Hlídá to lint:** vlastní pravidlo `engine/no-bare-nested-ternary`
v `eslint.config.mjs` hlásí vnořený ternár bez vlastních závorek. Vestavěné
`no-nested-ternary` by hlásilo i závorkované tvary, které jsou správně
a v `tile-export/src/grid.js` a `shared/lib/ui_state.js` jich je devět.

---

## Chybové hlášky mají dva jazyky

```
engine (null.foo)      : null není objekt          ← lokalizováno
engine (a.indexOf)     : a.indexOf není funkce     ← lokalizováno
DOM (chybějící swatch) : No such element           ← anglicky
DOM (bez dokumentu)    : No such element           ← anglicky
```

Skill `robust-error-handling` matchuje na text chyby. **DOM vzory
(`No such element`, `locked`, `PARM Error`) jsou bezpečné, engine vzory ne** —
na českém systému nesednou.

Vedlejší potvrzení: `[Registration]` na čerstvém dokumentu vyhodí
`No such element`. CMYK fallback není opatrnost navíc, je nutný.

---

## Typings vs. skutečnost

`doc.reflect.properties` na živém 30.8.1: Document má **85** vlastností.
`types-for-adobe/Illustrator/2022` jich zná **77 (91 %)**. Chybí osm:

`assets`, `cloudPath`, `gridRepeatItems`, `isCloudDocument`, `listStyles`,
`radialRepeatItems`, **`scaleFactor`**, `symmetryRepeatItems`

Deklarovaná je jen `scaleFactor` (jediná, kterou tenhle kód používá) —
v `typings/illustrator-augment.d.ts`. Zbylých sedm je tady, aby doplnění
další bylo dohledání, ne nové měření.

---

## Provozní poznámky k mostu

- **Specifier pro `.vscode/launch.json`**: `BridgeTalk.appSpecifier` vrací
  `illustrator-30.064` (`appName = illustrator`, `appVersion = 30.064`).
- **`with timeout` je povinné.** Bez něj padá Apple event na `-1712` už při
  ~7 s práce v Illustratoru a vypadá to jako zamrznutí, ne jako timeout.
- **Neodchycená chyba** dá nenulový exit a hlášku s číslem řádku:
  `Error 2: neexistuje je nedefinovaný.Line: 1->  neexistuje.foo() (5001)`
- **Mutující sondy** patří do dokumentu, který si sonda sama založí. Vzor:

  ```js
  if (app.documents.length !== 0) { "PRERUSENO: otevrene dokumenty"; }
  else {
      var doc = app.documents.add();
      // … měření …
      doc.close(SaveOptions.DONOTSAVECHANGES);
  }
  ```

  Platí i pro sondu, která si otevírá **kopie** dokumentů: jsou-li otevřené
  dokumenty uživatele, přerušit a zeptat se.
- **Globální proměnné přežívají mezi skripty** v jedné relaci Illustratoru
  (naměřeno 2026-09-18): sonda narazila na `TE.UI` z dřívějšího běhu, starší
  než kód na disku. Sonda, která nahrává moduly, musí nahrát všechny a ověřit,
  že v enginu je aktuální kód — třeba hledáním řetězce z poslední změny
  v `String(funkce)`.
- **`$.evalFile` uvnitř funkce vyhodnocuje v rozsahu té funkce** (naměřeno
  2026-09-18): `var` ze souboru zůstane lokální, jen nedeklarované přiřazení
  uteče do globálu. Moduly s `var TE = TE || {}` nahrané z funkce tak skončí
  v lokální proměnné a globální `TE` zůstane, jaký byl. Moduly nahrávat na
  nejvyšší úrovni skriptu.
- **`copy()` je příkaz Illustratoru** (Úpravy → Kopírovat), dostupný jako
  globální funkce. Vlastní `function copy()` ho nepřekryje — volání spustí
  menu příkaz; bez dokumentu skončí „No documents are open". Stejně tak
  `alert` nejde nahradit přes `$.global.alert = …`. Pomocné funkce v sondách
  pojmenovávat jinak než příkazy aplikace.
- **Zavření posledního dokumentu může vrátit `-1712`, i když proběhlo**
  (naměřeno 2026-09-26). Samostatné volání `close(SaveOptions.DONOTSAVECHANGES)`
  bez `DONTDISPLAYALERTS` skončilo timeoutem AppleEventu, dokument se přesto
  zavřel a další volání odpovědělo normálně. Příčina neprokázaná; zavírání
  ve `finally` se `DONTDISPLAYALERTS` proběhlo v tomtéž sezení bez potíží.
  Po timeoutu nejdřív čtecím dotazem zjistit stav, nic dalšího nespouštět.
- **Otevření dokumentu s propojenými PDF přepíše uživateli předvolbu importu PDF**
  (naměřeno 2026-09-27). Sonda, která takové dokumenty otevírá nebo relinkuje,
  si `app.preferences.PDFFileOptions.pageToOpen` a `.pDFCropToBox` uloží na
  začátku a ve `finally` je vrátí. Jinak po ní v Illustratoru zůstane jiná
  výchozí strana a ořez. Podrobnosti v sekci „Relink umístěných PDF a předvolby
  importu".

## Export, artboardy a vodítka (naměřeno 2026-09-13, AI 30.8.1)

### `rasterize(item)` nahradí objekt na místě (naměřeno 2026-09-25)

`doc.rasterize(placedItem, undefined, opts)` vrátí `RasterItem`, který stojí
v pořadí vrstev **tam, kde byl původní objekt**, a je oříznutý na artboard
(grafika přesahující artboard na všech stranách → rastr přesně na artboard).
Co leží nad ním, zůstane nad ním. Proto tile-export rastruje jen grafiku
a linku nechá vektorem navrchu (N19). Sbírat objekty do skupiny smyčkou přes
živou kolekci `pageItems` je naopak past: linka ze skupiny vypadla.

### Odsazená cesta, maska a skryté vrstvy v PDF (naměřeno 2026-09-25)

Ze studie maskování plátu (`docs/reports/2026-09-25-maskovani-platu.md`):

- **Offset objektu s tahem** vrátí po `expandStyle` **skupinu dvou cest**
  (výplň a tah). Pro jednu cestu odsazovat kopii s výplní a bez tahu.
- **Offset otevřené cesty** dá uzavřený obrys kolem čáry, ne plochu.
- **Složená cesta nejde jako maska přes DOM:** `group.clipped = true` hlásí
  „The top item in the group must be a path item", i s `clipping = true`
  na podcestě. `executeMenuCommand("makeMask")` nad výběrem funguje, díra
  zůstane prázdná.
- **Maska na `RasterItem`** funguje. Rastrování maskované skupiny dá rastr přes
  celý artboard, mimo masku bílý.
- **Skrytá vrstva jde do PDF jako vypnutá vrstva (OCG), data zůstanou uvnitř**,
  pokud se nenastaví `acrobatLayers = false`. Nová instance `PDFSaveOptions`
  přitom čte `acrobatLayers` jako `false` — i po nastavení presetu PDF/X-4 —
  takže čtení nic neříká. Nastavovat výslovně; pořadí vůči `pDFPreset` je
  jedno.

### Přečtené `PDFSaveOptions` neodpovídají presetu (naměřeno 2026-09-26)

Po `o.pDFPreset = "pass4press"` čte `bleedOffsetRect` `0,0,0,0`, `trimMarks`
i `registrationMarks` `false` — a uložené PDF přesto má 3 mm spadávky
a ořezové značky (MediaBox o 35,5 pt větší na každé straně, TrimBox na
artboardu). Stejně jako u `acrobatLayers`: vlastnosti po nastavení presetu
nic neříkají o tom, co preset udělá. Ověřovat na uloženém PDF (`pdfinfo -box`).

### Rozlišení rastru od 72 DPI (naměřeno 2026-09-26)

`RasterizeOptions.resolution` pod 72 (71, 50) přijme, ale `rasterize()` pak
vyhodí „Specified value less than minimum allowed value". 72 a víc projde.
Horní mez neměřena — 2400 DPI na malém objektu vyčerpalo časový limit mostu.

### Neexistující PDF preset selže až při uložení (naměřeno 2026-09-25)

`pdfOptions.pDFPreset = "neexistuje"` **nevyhodí**. Chyba přijde až
v `saveAs`: `an Illustrator error occurred: 1129270854 ('FNOC')`. Try/catch
kolem přiřazení tak nic nechytí. Názvy presetů jsou lokalizované
(`[Výchozí Illustratoru]`, ne `[Illustrator Default]`) — anglický název na
české instalaci je „neexistující". A soubor sondy bez BOM, který český název
obsahuje, ho přečte s rozbitou diakritikou a skončí stejně; v sondách psát
`\u00fd` apod.

Vzniklo při návrhu `tile-export`; platí ale mimo něj.

### Editovatelné PDF: vrstvy po otevření a cena (naměřeno 2026-10-04, AI 30.8.2)

- **Vrstvy dokumentu přežijí jen v editovatelném PDF**
  (`preserveEditability = true`). Obyčejné PDF s `acrobatLayers = false`
  Illustrator po otevření načte do jedné vrstvy. Ověřeno produkčním
  `exportTile` z tile-exportu: vektor `CutContour | Graphics`, rastr jediná
  `Vrstva 1`, Zünd `Regmarks | Cut | Graphics`.
- **Nastavení až po presetu platí:** `preserveEditability` přiřazené po
  `pDFPreset = "[Kvalitní tisk]"` se v uloženém souboru projeví oběma směry.
- **Cena**, stránka 300 × 300 mm s umístěným PDF, preset `[Kvalitní tisk]`:

  | obsah | obyčejné | editovatelné |
  |---|---|---|
  | vektor | 74 KB | 933 KB |
  | rastr 100 DPI | 91 KB | 995 KB |
  | rastr 200 DPI | 141 KB | 1103 KB |

  Pevná část kolem 0,9 MB; u plátu ze Zünd režimu 2026-09-26 vyšlo ~320 KB.
  Propojená grafika se nezdvojuje, **rastr ano**: ze 100 na 200 DPI přibylo
  obyčejnému PDF 50 KB, editovatelnému 108 KB.
- S `[PDF/X-4:2008]` (1570 KB) i `[PDF/X-1a:2001]` (1025 KB) se editovatelné
  PDF uloží bez chyby. Shodu s normou nikdo neověřoval.

### Illustrator objekty neořezává, jen vynechá ty mimo stránku

**Opraveno 2026-10-10** (AI 30.8.2). Původní titulek zněl „Illustrator neořezává
obsah. Nikdy." a vycházel ze zdroje z několika velkých objektů (tabulka níž).
Přesně platí: **každý objekt, který do stránky zasahuje, jde do PDF celý**,
i přes hranu; **objekty, které do stránky nezasahují, PDF nenese**. Zdroj
2006 × 1006 mm, plát 520 × 1000 mm (čtvrtina s přelepem), preset `[Kvalitní tisk]`:

| zdroj | celé PDF | plát z dočasného dokumentu | plát jako artboard v jednom dokumentu | 4 pláty v jednom PDF |
|---|---|---|---|---|
| vektor, 20 000 obdélníků | 553 KB | 210 KB (5 448 obdélníků) | 203 KB | 572 KB (21 083 obdélníků) |
| jeden obrázek, 72 DPI | 1710 KB | 1716 KB (celý obrázek) | 1716 KB | 1718 KB (obrázek jednou) |

- Samostatný soubor na plát má stejnou velikost, ať vznikne v dočasném
  dokumentu, nebo jako artboard v jednom dokumentu.
- **Vícestránkové PDF z jednoho dokumentu uloží umístěný obrázek jednou** a
  všechny stránky ho sdílejí. Objekty se na stránky rozdělí, přebývají jen ty na
  švech.
- Počty obdélníků z rozbalených proudů obsahu PDF (`re` operátory).

Měření 2026-09-13, zdroj z několika velkých objektů — proto tu plát nesl
skoro všechno:

| Co | Velikost | Poměr k celku |
|---|---|---|
| zdroj (vektorové PDF) | 74 199 B | — |
| export celé plochy | 43 407 B | 100 % |
| **plát 1/8 plochy, jen artboard** | **43 391 B** | **99,96 %** |
| plát 1/8 + clipping maska (linked) | 44 766 B | 103 % |
| plát 1/8 + clipping maska (embedded) | 43 451 B | 100 % |
| plát 1/8 s „Preserve Editing Capabilities" | 358 966 B | 827 % |
| rastrový zdroj | 51 794 B | — |
| rastrový plát 1/8 | 52 841 B | 102 % |
| rasterizovaný plát **ze zdroje vektorového** | 51 406 B | — |
| rasterizovaný plát **ze zdroje rastrového** | 51 406 B | — |

- **Clipping maska nepomůže** — přidá pár bajtů za masku samotnou.
- **Embedded ani linked** na tom nic nemění.
- `PDFSaveOptions` nemá ekvivalent InDesignového „Crop Image Data to Frames".
- **U obrázku přes hranu plátu je rasterizace jediný únik.** Poslední dva
  řádky: stejná velikost na bajt bez ohledu na zdroj. Velikost pak závisí na
  ploše a DPI, ne na zdroji.

### `scaleFactor` nejde nastavit a selže tiše

`app.documents.add()` dá dokument se `scaleFactor = 1`. Přiřazení
`doc.scaleFactor = 10` proběhne **bez výjimky** a hodnota zůstane 1.
`DocumentPreset` tu vlastnost nemá vůbec — vlastnosti jsou `title, width,
height, numArtboards, artboardLayout, artboardSpacing, artboardRowsOrCols,
colorMode, units, previewMode, rasterResolution, transparencyGrid,
documentBleedOffset, documentBleedLink`.

**Důsledek:** skriptem vytvořený dokument nikdy není Large Canvas.

### Mez artboardu

Měřeno **vycentrovaně** (plátno je centrované kolem počátku, takže artboard
vedený z počátku narazí mnohem dřív a měření pak měří něco jiného):

| šířka | výsledek |
|---|---|
| 16 200 pt (225 in) | OK |
| 16 300 pt (226 in) | `CoOA` (1095724867) |
| 16 384 pt a výš | `MRAP` (1346458189) |

Mez u Large Canvas neověřena. Spolehlivější než konstanta je `try/catch`
kolem přiřazení `artboardRect` — konstanta zestárne s verzí.

### Vodítka

- **Ručně tažené vodítko JE `pathItem`** s `guides === true`, geometrie
  v `pathPoints[].anchor`.
- **Přesahuje artboard o řády.** Naměřeno: artboard vysoký 1000 pt, vodítko
  od `y = 7691` do `y = −8692`. Filtrovat podle `geometricBounds` **nelze**.
- **Orientace** z bodů: `x₁ = x₂` svislé, `y₁ = y₂` vodorovné.
- **Pozice nejsou celá čísla** — naměřeno 1553,0909 · 962,1818 · 425,8181 pt.
- **Čitelná i na zamčené i na skryté vrstvě** (3 ze 3). Skryté je nutné
  ignorovat: uživatel je nevidí, nemůže podle nich chtít dělit.
- Pořadí v kolekci je stacking order, ne prostorové — řadit podle souřadnice.
- **Vodítko jde udělat skriptem** (naměřeno 2026-10-10, AI 30.8.2): obdélník
  s `guides = true` čte `guides` jako `true`, má dál 4 body a jako vodítko
  přežije uložení i znovuotevření. Kód, který čte vodítka jen z prvních dvou
  bodů, takový rámeček vezme za vodítko své strany — vlastní vodítka skriptu
  je proto nutné od uživatelových odlišit (vrstvou).

### Vlastní hodnota v metadatech dokumentu (naměřeno 2026-10-10, AI 30.8.2)

`doc.XMPString` jde přepsat. Vlastní `rdf:Description` s vlastním jmenným
prostorem, vložený řetězcem před `</rdf:RDF>`, je hned čitelný a přežije
`saveAs` do `.ai`, zavření i znovuotevření. Dokument si tak může pamatovat
hodnotu skriptu (tile-export: měřítko kresby), aniž by kreslil cokoli na
plátno.

**Prefix ale nemusí přežít** (naměřeno 2026-10-11, AI 30.8.2). Illustrator
zapsaný paket přeformátuje: vlastní popis vloží do hlavního `rdf:Description`
a prefix `te` vrátil jako `te_1_` (`xmlns:te_1_="…"`,
`<te_1_:drawingScale>10</te_1_:drawingScale>`). Nejspíš proto, že `te` už měl
v téže relaci jiný jmenný prostor z dřívější sondy; po restartu může vyjít
jinak. Hodnotu je tedy nutné hledat přes URI jmenného prostoru, ne přes prefix
(tile-export `TE.Doc.scalePatterns`, N43).

### Aktivní vrstva po skriptu (naměřeno 2026-10-11, AI 30.8.2)

- `doc.layers.add()` i `layer.layers.add()` udělají novou vrstvu aktivní: běh
  tile-export nechal aktivní podvrstvu posledního plátu.
- Odebraná aktivní vrstva se do konce skriptu dál čte jako `doc.activeLayer`.
  `artboards.add()` i nová cesta fungují dál (cesta skončí v jiné vrstvě).
- `doc.activeLayer = vrstva` změní, co vlastnost vrací, i v dalším skriptu.
  Cesta, kterou další skript vytvoří bez kontejneru (`doc.pathItems.add()`),
  ale skončila v horní vrstvě `TE_panels`, kterou předchozí skript založil,
  ne v nastavené `Vrstva 1`. Vodítko tažené rukou z pravítka po takovém
  běhu ale skončilo ve `Vrstva 1` (ruční test tile-export 1.10): pro práci
  rukou platí `doc.activeLayer`, skript bez kontejneru kreslí jinam.

Doměřeno 2026-11-07 (AI 30.8.2): `doc.activeLayer =` projde i na skrytou a zamčenou
vrstvu, bez výjimky; skrytí nebo zamčení aktivní vrstvy ji aktivní nechá.

### Názvy vrstev a `getByName` (naměřeno 2026-11-07, AI 30.8.2)

- **`getByName` nerozlišuje velikost písmen**, u vrstev, přímých barev i vzorníků:
  `layers.getByName("cut")` najde `Cut`, `"ZÜND"` najde `Zünd`. Diakritiku rozlišuje
  (`"Zund"` hodí výjimku) a mezery také (`"Cut "` i `" Cut"` hodí výjimku).
- Vrstvy `cut` a `Cut` můžou existovat vedle sebe. `getByName` pak vrátí horní z nich,
  i když se druhá shoduje přesně: s `cut` nahoře vrátí `getByName("Cut")` vrstvu `cut`.
- Mezery **na konci** názvu Illustrator zahodí (`"Trail  "` se přečte jako `Trail`),
  mezeru na začátku a tabulátory nechá. Spolu s předchozím bodem: řádek `Cut ` v
  dokumentu s vrstvou Cut hledání nenajde a založí druhou `Cut`.
- `"ZÜND".toLowerCase() === "zünd"` platí.
- Kód, který poznává vlastní vrstvu přesným `===`, se proto s `getByName` rozejde:
  zund-summa-marks kreslil do vrstvy `regmarks`, měřil ji jako grafiku a artboard rostl
  o 20 mm každým během. Porovnání je `ZSM.Utils.sameName`.

### Přímá barva z `doc.spots.add()` (naměřeno 2026-11-07, AI 30.8.2)

- Nová barva je hned i vzorník: `swatches.getByName` ji ve stejném skriptu najde,
  `swatch.color` je `SpotColor` s tintem 100 a cesta s touto výplní ji čte zpět.
- Bez pojmenování se jmenuje `Přímá barva` (česky).
- Zástupná CMYK 100/0/0/0 se v CMYK dokumentu přečte stejně, v RGB dokumentu jako
  `RGBColor` 0/157/224.
- Běh zund-summa-marks s mapováním, který barvu založil, vrátí příkaz menu Zpět takto:
  1. značky, vrstvy a barva (aktivní vrstva je zase ta původní), 2. artboard,
  3. úprava operátora. Přepnutí aktivní vrstvy tedy krok nepřidává.

### Maska vrstvy ze skriptu (naměřeno 2026-11-07, AI 30.8.2)

`Layer` nemá žádnou vlastnost s `clip` nebo `mask` v názvu (`reflect.properties`).
`path.clipping = true` na volné cestě ve vrstvě projde a hned se přečte `true`, po
`app.redraw()` ale `false` a PNG je stejné jako před ním: masku vrstvy to nevytvoří.
Maska udělaná v panelu Vrstvy měřená není.

### PDF a vrstvy (naměřeno 2026-11-07, AI 30.8.2)

Uloženo přes `PDFSaveOptions`, Acrobat 7, obsah stránky čten přímo z PDF:

| | `acrobatLayers = true` | `acrobatLayers = false` |
|---|---|---|
| vrstvy v PDF | jen nejvyšší úrovně; podvrstvy Zünd a Summa jsou v jediné Regmarks | žádné |
| skrytá vrstva nejvyšší úrovně | **v PDF zůstane celá**, jen vypnutá (`/D /OFF`) | v PDF není |
| skrytá podvrstva | v PDF není | v PDF není |

Ořezový soubor uložený s vrstvami a se skrytou grafikou tedy grafiku pořád obsahuje.
Jestli ji Zünd Cut Center, GoSign nebo RIP přečtou, neměřeno.

### Běh nástroje bez dialogu (naměřeno 2026-11-07, AI 30.8.2)

`$.global.alert = f` ani `$.global.Window = f` vestavěné nepřepíše. Funguje stínění
lokálním jménem, se skutečným `Window` předaným zvenku, protože `var Window` uvnitř
funkce se vyzvedne a `Window` by tam bylo `undefined`:

```js
var __RW = Window;
(function (RealWindow) {
    var alert = function (m) { /* zapsat */ };
    var Window = function (t, title, b, p) {
        var w = new RealWindow(t, title, b, p);
        w.close = function () {};
        w.show = function () { /* najít tlačítko ok a zavolat onClick */ return 1; };
        return w;
    };
    // sem kód nástroje bez #target, s přepsaným Storage.load a Storage.save
})(__RW);
```

Skutečné ScriptUI se tak postaví i validuje. Soubor s nastavením zůstal nedotčený (SHA).

### Pathfinder z ExtendScriptu

- Panelové příkazy `Pathfinder Crop`, `Pathfinder Intersect`,
  `Pathfinder Divide` **neexistují** — `executeMenuCommand` vrací
  `yeKB` (1112237433).
- Funguje `group` → `Live Pathfinder Intersect` → `expandStyle`. **Bez
  seskupení se efekt neaplikuje** a tvar zůstane neoříznutý.
- Pathfinder pracuje **s plochami, ne s obrysy** — kontura musí mít po dobu
  operace výplň.
- **Odečítání, ne průnik.** `Live Pathfinder Subtract` ořízne správně jeden
  tvar, compound path **i s dírou**, i víc samostatných tvarů. `Intersect`
  u posledních dvou neořízne vůbec. Zakrývající obdélník musí být navrchu —
  Minus Front odečítá horní objekt od spodního.
- **`compoundPathItems.add()` + `moveToBeginning` NEVYTVOŘÍ compound path.**
  Vznikne plná plocha s kružnicí navrchu, ne díra, a `compoundPathItems.length`
  přesto hlásí 1. Správně je vybrat cesty a zavolat
  `executeMenuCommand("compoundPath")`. Dřívější závěr „Pathfinder rozbíjí
  compound path" byl artefaktem tohohle omylu — čísla vypadala správně
  (`rightmost` sedělo), ale vizuální kontrola ukázala, že díra tam nikdy
  nebyla. **U geometrických operací kontroluj výsledek očima, ne jen čísly.**

### Odsazená cesta s parametrem — jedině přes `applyEffect()`

`executeMenuCommand("Live Offset Path")` **existuje, ale hodnotu předat neumí** —
aplikuje se s nulou a geometrie se nezmění. Panelový `Offset Path` neexistuje
(`yeKB`).

Parametrizovaně to jde přes Live Effect XML:

```js
item.applyEffect('<LiveEffect name="Adobe Offset Path">'
               + '<Dict data="R mlim 10 R ofst ' + offsetPt + ' I jntp 0 "/>'
               + '</LiveEffect>');
app.executeMenuCommand("expandStyle");   // efekt -> skutečná geometrie
```

**Mapování `jntp` naměřeno na šesticípé hvězdě, offset 5 mm (14,17 pt):**

| `jntp` | roh | rozšíření bounds |
|---|---|---|
| **0** | zaoblený | **14,17 pt — přesně zadaná hodnota** |
| 1 | uříznutý | 10,90 pt (ubírá) |
| 2 | prodloužená špička | 35,48 pt (přidává) |

Kontrola na kruhu (bez rohů) dala 14,17 pt při každém nastavení — matematika
offsetu je správná, liší se jen chování v rozích. **Pro ořezovou konturu
`jntp 0`.**

### Odsazení dovnitř pro grommet-marks (AI 30.8.2)

Postup `GM.Illustrator.offsetPath`: čistá kopie řezové linky (kotvy a úchyty
přepsané do nové cesty, výplň, bez tahu a bez vzhledu) →
`applyEffect('<LiveEffect name="Adobe Offset Path"><Dict data="R mlim 4 R ofst -D I jntp 2 "/></LiveEffect>')`
→ `expandStyle` → čtení geometrie z výběru → smazání výsledku → vrácení výběru.
`jntp 2` je ostrý spoj (miter), `mlim 4` výchozí mez Illustratoru. Efekty se
skládají, proto kopie z kotev, ne `duplicate()`; objekt s výplní i tahem by po
`expandStyle` dal skupinu dvou cest (viz výš).

**Přesnost a tvary** (naměřeno 2026-10-09, AI 30.8.2, vlastní dokumenty,
D = 56,69 pt = 20 mm):

| tvar | výsledek |
|---|---|
| kruh r 500 pt | r 443,31–443,46 pt (čekáno 443,31), 4 → 16 kotev |
| trojúhelník, štít (po i proti směru hodin) | vrcholy přesně (0,00 pt) |
| zaoblený obdélník R 150 / R 30 | přesně; R 30 < D dá ostré rohy; 8 → 12 kotev |
| pruh 100 pt (užší než 2D) | **vrátí původní cestu beze změny**, bez chyby |
| činka s hrdlem 80 pt | `CompoundPathItem` se 2 smyčkami |

- Záporné `ofst` posouvá dovnitř u obou směrů kreslení (2026-10-09).
- 33–123 ms na tvar (2026-10-09); obdélník a zaoblený obdélník z M1 níže
  93–112 ms (2026-10-13).
- Celý běh (kopie, efekt, `expandStyle`, smazání, nová vrstva, značky) je
  **jeden krok Zpět** (2026-10-09).
- Odsazená cesta je nová: její kotvy nesouvisí s kotvami řezové linky
  (2026-10-09).
- Kontrola značek k toleranci 0,5 pt přičítá největší průhyb tětiv řezové
  linky, protože vzdálenost měří k jejím navzorkovaným tětivám (2026-10-13):
  kruh r 2400 mm ze 4 kotev, D 20 mm, dal k tětivám 0,525 pt a dřív byl
  odmítnut; průhyb 0,556 pt, mez teď 1,056 pt. Kruh r 2000 mm: 0,458 pt,
  průhyb 0,463 pt.

**Přímý výběr** (naměřeno 2026-10-05):

- Klik na rovný úsek → obě kotvy `ANCHORPOINT`; sousedé hlásí jen úchyt
  (`LEFTDIRECTION` / `RIGHTDIRECTION`).
- Výběr kotev u oblouků se čte stejně (hvězda, 20 bodů, 11 z 20 úseků).
- Živé rohy jsou skutečná geometrie: 8 kotev, oblouk = jeden Bézierův úsek
  s úchyty ≈ 0,552·R.

**Měření přes sestavený skript** (2026-10-13, AI 30.8.2): sondy nahrály
`dist/illustrator-grommet-marks.jsx` (bez BOM, bez řádků `#`, `GM.Main.run();`
nahrazeno vyvedením `GM`), každá ve vlastním dokumentu zavřeném bez uložení.

- **M1 — kopie bez vzhledu.** Obdélník 1000 × 600 pt s výplní, přerušovaným
  tahem 5 pt a vlastním efektem Offset Path +30 na originálu; vybrán celý
  (všechny kotvy `ANCHORPOINT`). `offsetPath` s D 56,6929: jedna smyčka,
  4 segmenty, odstup od kotev originálu vlevo / nahoře / vpravo / dole
  56,6929 / 56,6929 / 56,6929 / 56,6934. Vlastní efekt (+30), tah ani čárkování
  se nepřenesly. Po běhu v dokumentu pořád 1 objekt (po `app.redraw()`),
  originál má tah 5 pt, čárkování [10, 6] zachováno, 4 body a je vybraný jako
  předtím. Zaoblený obdélník 1000 × 600, R 100 (8 kotev, úchyty 0,5523·R)
  s D 56,6929: 8 segmentů, odstup 56,6929–56,6934, `findCorners` na výsledku 4 zaoblené rohy,
  po běhu 2 objekty ze dvou.
- **M2 — Large Canvas.** `documents.add(CMYK, 17007,87, 2834,65)` → `scaleFactor`
  10, artboard vnitřně 1700,79 × 283,47. Čtverec 100 × 100 (vnitřní jednotky),
  `offsetPath` s D 5,6693 → odstup 5,6694 / 5,6693 / 5,6694 / 5,6691. `ofst` se
  zadává ve vnitřních jednotkách dokumentu tak, jak jsou: ne děleno 10, ne
  krát 10. Fyzické D se proto dělí `scaleFactor` jednou, před voláním
  (`unitFactor` v `main.js` už dělí).
- **M3 — výběr.** Pětibodová uzavřená cesta (domek). Čerstvá: všechny body
  `NOSELECTION`, `doc.selection.length` 0. `pathPoints[0].selected =
  ANCHORPOINT` **vybere cestu** (`doc.selection.length` 1); sousední body
  hlásí jen úchyt, stavy `A,L,N,N,R`, po bodu 1 `A,A,L,N,R`. Obnova po bodech
  vrátí i ty úchytové stavy: před i po `A,A,L,N,R`, `doc.selection.length` 1,
  druhé čtení dá stejný běh jako první, druhý běh dopadne stejně; celá cesta
  před i po `A,A,A,A,A`, `doc.selection.length` 1.
- **M3 — `doc.selection = null` neodznačí přímý výběr.** Cesta s vybranými
  jen některými kotvami (`A,A,L,N,R`) po `doc.selection = null` zůstane vybraná:
  `item.selected` true, `doc.selection.length` 1, stavy beze změny. Cesta
  s všemi kotvami vybranými (nástroj Výběr) po něm podle M1 odznačená je:
  první verze `offsetPath` (jen `doc.selection = null`) řezovou linku
  s vybranými všemi kotvami při úklidu nesmazala. Přímý výběr odznačí
  `item.selected = false` (stavy `N,N,N,N,N`, `doc.selection.length` 0)
  i `null` doplněné nastavením všech bodů na `NOSELECTION`. Vybraná kopie pak
  dala výběr dvou objektů a po `expandStyle` zůstaly vybrané oba, výsledek
  i řezová linka (ta s nezměněnou geometrií). První verze `offsetPath` proto
  při přímém výběru smazala při úklidu **i řezovou linku**: dokument měl po
  běhu 0 objektů, `loops` 2.
  Oprava: `src.selected = false` před `doc.selection = null` a kontrola, že po
  výběru kopie je vybraný právě jeden objekt, tím objektem je kopie
  (`tmp.selected`) a řezová linka vybraná není (`src.selected`); jinak chyba
  „could not isolate the offset copy" a nic se nerozbaluje. Počet vybraných
  objektů sám nestačí: prošel by i s řezovou linkou jako jediným vybraným
  objektem. Getter `selected` čte to, co se nastavilo (sonda 2026-10-13,
  celá cesta i přímý výběr jednoho úseku): nová kopie z `pathItems.add()`
  vybraná není (`false`); po `src.selected = false` a `doc.selection = null`
  čte řezová linka `false` (stavy `N,N,N,N,N`) a po `tmp.selected = true` kopie
  `true`, `doc.selection.length` 1 a tím objektem je kopie. Celé běhy skriptu
  přes tuto kontrolu prošly (Úkol 10, S1 a S5).
- **Otevřený bod (neměřeno).** Kdyby `expandStyle` kopii nahradil, ale nic
  nevybral, `offsetPath` ohlásí chybu a rozbalený výsledek by v dokumentu
  zůstal (nikdy se to nestalo, nepravděpodobné).
- **Pozor v sondách na `NOSELECTION` u sousedů.** Po `pathPoints[0..1].selected
  = ANCHORPOINT` (stavy `A,A,L,N,R`) nastavení ostatních bodů na `NOSELECTION`
  změní i ty dvě kotvy: stavy `R,L,N,N,N`, úsek už vybraný není
  (2026-10-13). Přímý výběr úseku se v sondě napodobí jen dvěma kotvami.
- **M4 — vnitřní roh.** Tvar L `[[0,0],[1000,0],[1000,400],[400,400],[400,1000],[0,1000]]`
  posunutý o (300, 300), D 56,69, `jntp 2`: 6 kotev (stejně jako řezová linka),
  odstup rovných hran 56,69, **vnitřní (reflexní) roh linky ok leží v
  (400 − D, 400 − D) = (343,31; 343,31)**, tedy D od obou hran, ostrý spoj bez
  zkosení a zaoblení. Odchylka od očekávaných rohů nejvýš 0,0006 pt. Obrázek
  (PNG 20 % a 60 %, černá řezová linka a červená linka ok): červený obrys je
  uvnitř černého s rovnoměrnou mezerou, na vnitřním rohu pravý úhel, nikde
  se nekříží.
- **Vnitřní roh v kontrole (2026-10-17).** Roh linky ok z M4 je D od obou
  hran, ale od vrcholu vnitřního rohu řezové linky D·√2 (pravý úhel; obecně
  víc, nejvýš Limit úkosu × D). Kontrola, která měří k nejbližšímu bodu
  řezové linky, ho proto odmítala: tvar L 600 mm při D 20 mm, činka
  (kruhy 150 mm, hrdlo 28 mm) při D 10 i 5 mm — značky u hrdla 12,99 mm od
  řezu při D 10. Opraveno výjimkou pro značku, jejímž nejbližším bodem je
  zlom řezové linky (kotva, kde se směr zlomí o víc než 1°). Hladká kotva ji
  dostat nesmí: na kruhu ze 4 kotev s Počtem ok 4 leží každá značka na
  paprsku kotvy, takže by prošlo i trojnásobné odsazení (Node sonda
  2026-10-17).
- **Cesta sama ve skupině: výběr hlásí cestu, nebo skupinu (2026-10-17).**
  Skupina s jedinou cestou, všechny kotvy `ANCHORPOINT` ve všech případech;
  `doc.selection` přesto hlásí podle toho, jak se cesta vybrala:
  `selection = null; path.selected = true` → **skupina**;
  `selection = null; path.selected = false; path.selected = true` → cesta
  (jednou, v jiném dokumentu skupina); všechny kotvy po jedné → cesta;
  `doc.selection = [path]` → cesta; `group.selected = true` → skupina;
  výsledek `expandStyle` (efekt Pathfinder) → skupina. Po vrácení přímého
  výběru po bodech (`_restoreSelection`) se cesta z efektu Pathfinder
  překlopila z cesty na skupinu (při D 20 odmítnuto, při D 10 i 5 prošlo).
  `getSelectedPathInfo` proto bere skupinu s jedinou cestou (i vnořenou) jako
  tu cestu.
- **Odmítnutý běh nechá krok Zpět (2026-10-17).** Čtyři samostatná volání:
  dokument a řezová linka, pak obdélník jako „poslední krok uživatele", pak
  běh odmítnutý kontrolou (pruh 35 mm, D 20), pak jedno `app.undo()`:
  obdélník zůstal — Zpět vrátilo neviditelný krok skriptu (kopie založená
  a smazaná, výběr). V dokumentu po odmítnutém běhu nic nezůstane.
- **České názvy (Illustrator.zbin, 2026-10-17).** Lokalizace leží v
  `Support Files/Resources/cs_CZ/Lang-Resources/Illustrator.zbin` (UTF-16LE,
  řetězce bez oddělovačů). Offset Path = `Objekt ▸ Cesta ▸ Odsazená cesta…`,
  v dialogu „Posun", „Spoje čar" s volbami Ostré / Zkosené / Oblé a „Limit
  úkosu"; menu panelu Vzhled „Nová kresba má základní vzhled"; příkaz
  „Obrátit směr cesty" existuje (místo v menu neověřeno); Pathfinder
  „Sjednotit". Ruční test měl „Posunout cestu" a „Nový objekt má základní
  vzhled" zpaměti — obojí špatně.
- **J10 — klik Přímým výběrem přímo na zakřivený úsek (ruční test, 2026-10-17).**
  Zaoblený obdélník z živých rohů (R 50 mm), nevybraný, klik doprostřed
  oblouku v rohu: Vybraná cesta dostupná, šedý řádek „Uzavřená cesta ·
  4 zaoblené rohy", Jen vybraná část obvodu použitelná; běh s ní dal značky
  na oba konce oblouku a doprostřed, odsazené dovnitř. Klik na zakřivený úsek
  se tedy chová jako výběr jeho dvou koncových kotev. Text s počtem úseků
  a výběr po běhu nezapsány.
- **J11 — vypnutá „Nová kresba má základní vzhled" (ruční test, 2026-10-17).**
  Štít, D 20 mm, Rozestup 300 mm: výsledek stejný jako se zapnutou volbou,
  bez hlášky, v dokumentu nic navíc. Kopie z `offsetPath` vzhled posledního
  objektu nepřevezme (výplň a tah jí skript nastaví sám).

### Měřítko kresby a rozměry dialogu grommet-marks 1.4.0 (naměřeno 2026-10-21, AI 30.8.2)

Sondy přes sestavený `dist/illustrator-grommet-marks.jsx` stejně jako výš
(vyvedené `GM`, zachycené hlášky, nastavení v souboru sondy), každý běh
skriptu ve vlastním volání `ai-eval.sh`, jen vlastní dokumenty. Dialog se
nezobrazil (`show()` nahrazené); rozměry jsou `window.size` po
`layout.layout(true)`, tedy po prvním rozvržení, jaké udělá `show()`.
Šířky s dlouhým koncem řádku jsou z buildu před zkrácením (6a06a47,
`GM.L.INFO_SCALE` přepsané v sondě před `buildDialog`), ostatní z buildu
s krátkým koncem (96e0a22).

**Měřítko 1:10 proti 1:1.** Stejné hodnoty v dialogu (Velikost 10 mm, Kruh
i Kříž, Reg. tah 1 pt, Bílé halo 3 pt; u cesty Odsazení od kraje 20 mm
a Rozteč 300 mm, u Hran Rozteč 105 mm), tvar i artboard v 1:10 desetkrát
menší, měřítko napsané do pole:

| tvar | značek | největší odchylka od 1:1 ÷ 10 (poloha / rozměr / tah) |
|---|---|---|
| štít z J1 | 6 / 6 | 0,0008 / 0,0000 / 0,00000001 pt |
| zaoblený obdélník z J2 (R 50) | 6 / 6 | 0,0008 / 0,0000 / 0,00000001 pt |
| Hrany artboardu 800 × 600 mm | 28 / 28 | 0,0000 / 0,0000 / 0,00000001 pt |

Tahy v 1:10 vyšly 0,3 a 0,1 pt (halo, registrace), značka 2,835 pt místo
28,346 pt. Štít v 1:1 dal na tisícinu bodu tytéž polohy jako 1.3.0 v J1
(2026-10-17); zaoblený obdélník se od J2 liší nejvýš o 0,001 pt (J2 měl
dokument 800 × 520 mm, tady 800 × 700 mm).

**Large Canvas × 1:10.** `documents.add` 6000 × 1000 mm → `scaleFactor` 10,
artboard vnitřně 1700,79 × 283,46 pt. Štít zmenšený stokrát proti 1:1:
6 značek, poloha nejvýš 0,0008 pt od 1:1 ÷ 100, tahy 0,03 a 0,01 pt, značka
0,283 pt. Hrany artboardu (Odsazení 700 mm, Velikost 300 mm, tahy 10 a 30 pt,
Rozteč 5000 mm) proti běžnému dokumentu 600 × 100 mm v 1:1 s hodnotami ÷ 100:
28 / 28 značek, odchylka 0,00005 pt. Šedý řádek „1 artboard · 60000 × 10000 mm
· 1:10“ (artboard × `scaleFactor` × N).

**Měřítko v dokumentu (XMP).** Volání nad jedním vlastním dokumentem
800 × 600 mm, po řadě:

1. `GM.DrawingScale.save(doc, 10)` → v paketu `te:drawingScale` 10, `load` 10.
2. Běh bez zásahu: pole „10“, řádek „1 artboard · 8000 × 6000 mm · 1:10“, běh
   paket nezměnil (týž řetězec před i po). **Paket ale roste mezi skripty:**
   po běhu, který nakreslil značky, měl na začátku dalšího volání 409 668
   znaků místo 40 753 — Illustrator přepsal náhled `xmp:Thumbnails` (base64);
   `te:drawingScale` zůstal 10. Porovnávat celý paket napříč voláními proto
   nejde, jen hodnotu.
3. Běh s polem „2,5“ → `load` 2,5, v paketu `te:drawingScale` 2.5.
4. **Jedno `app.undo()` vrátí značky, ne měřítko.** Značek 72 → 36 (zmizely
   jen ty z běhu 2,5), `load` dál 2,5, paket stejný jako po běhu. Zápis do
   `XMPString` v kroku Zpět běhu není. Po Zpět tedy další otevření nabídne
   měřítko vráceného běhu. Druhé `undo()` neměřeno.
5. Odmítnutý běh (pruh 35 × 350 mm, Vybraná cesta, Měřítko 5, Odsazení od
   kraje 100 mm): jediná hláška „CHYBA: Odsazení 100 mm je na tento tvar moc
   velké … Dokument nebyl změněn.“, měřítko zůstalo 2,5, paket, značky
   i vrstvy beze změny.

**Rozměry dialogu** (px, `window.size` bez záhlaví okna; `frameSize`
nejvyššího stavu 465 × 832; změřeno znovu 2026-10-23 po zkrácení textů
šedého řádku a s šířkou řádku podle pixelů, viz níž — výšky se nezměnily):

| stav | CS | EN |
|---|---|---|
| Hrany artboardu, zrcadlení zapnuté (výchozí) | 465 × 758 | 481 × 758 |
| Hrany artboardu bez zrcadlení (nejvyšší) | 465 × 804 | 481 × 804 |
| Vybraná cesta (štít, Odsazení od kraje 20) | 465 × 678 | 481 × 678 |
| nejširší důvod (Rohové zóny, Rozteč `x`) | 465 × 758 | 481 × 758 |
| měřítko 99,9, přepnutí režimu a jednotek | šířka beze změny | šířka beze změny |

Panely mají 425 px (EN 441), oba popisky šedého řádku 389 × 15 (EN 405 × 15),
tlačítka beze změny (Uložit jako… 103 px s textem 75 px). Do 2026-10-22 měl
dialog 535 × 758 / 804 / 678 (EN 534), viz tabulka konců řádku níž.

V 1.3.0 měřil dialog 521 × 731 / 777 / 651 (2026-10-13). Přibylo 27 px na
výšku; strop 850 px drží i s `frameSize`.

**Šířku dělá šedý řádek** (odstavec a tabulka popisují stav do
2026-10-22). Popisek se založí s textem `longestInfoText()`
a `buildDialog` mu ještě před prvním rozvržením přepíše text na skutečný
nález; po `layout(true)` má přesto šířku nejdelšího textu (459 px proti
162 px textu, který ukazuje). (Rozměry v tabulkách výš jsou z doby, kdy byl
řádek jeden popisek; od ruling R15 jsou to dva popisky ve stohu, oba založené
s `longestInfoText()`, takže stopa má zůstat stejná. Po změně neměřeno,
ověřuje K7.) Šířka dialogu podle konce řádku (nejdelší
vzorek je v obou jazycích nález kruhu s Odsazením 0 a konec s 99,9):

| konec řádku | CS | EN |
|---|---|---|
| bez konce | 485 | neměřeno |
| ` · měřítko 1:%s` / ` · scale 1:%s` | 583 | 566 |
| ` · 1:%s` (v 1.4.0) | 535 | 534 |

Bez konce by dialog měl 485 px; co v 1.3.0 drželo 521 px, tady neměřeno.
Tehdy byl nejdelší text podle počtu znaků i nejširší v pixelech (CS 459 px,
EN 458 px); nejširší skutečný důvod „✗ Rohové zóny — Rozteč: zadejte číslo od
0,01 do 9999 mm.“ má 357 px (EN „✗ Corner zones — Spacing: …“ 393 px).
Měřítko přepsané v otevřeném dialogu na 99,9 dá nález 459 px — vejde se.

**Znaky nejsou pixely (2026-10-23).** Po zkrácení tří textů nálezu („bez
odsazení“, „začátek nahoře“, „Cesta není vybraná — značí se artboard.“; EN
„no offset“, „starts at the top“, „No path selected — marking the
artboard.“) byl anglický vzorek nejdelší podle počtu znaků („Closed path ·
no corners · starts at the top · no offset · 1:99.9“, 65 znaků, 361 px)
užší než důvod v zónách (62 znaků, 393 px) a popisek 379 px by ho uřízl.
`graphics.measureString` měří i před rozvržením okna (statictext i panel
dávají stejné číslo), takže `buildDialog` dá oběma popiskům
`preferredSize.width` nejširšího vzorku v pixelech (`GM.UI.widestInfoWidth`):
CS 389 px (nález kruhu s Odsazením 0 a 1:99,9), EN 405 px (syntetický důvod
„✗ Corner zones — Spacing: enter a whole number from 0.01 to 9999.“).
Řádek ukazuje měřítko zaokrouhlené na jedno desetinné místo (33,3333 jako
1:33,3; pole, běh i dokument drží přesnou hodnotu), takže mez šířky je
naměřený vzorek s 99,9.

**Ostatní prvky.** Tlačítka předvoleb v přirozené šířce: ↺ 30 px, Uložit
80, Uložit jako… 103 (text 75 px), Smazat 80; EN Save 80, Save As… 85,
Delete 80. Rohové zóny jsou v jednom řádku (obsah končí na 387 z 495 px,
EN „Densify at corners — first [5] marks, spacing [100]“ na 395 z 494 px),
řádek Jednotky a Měřítko kresby 1: končí na 349 px (EN 323 px), nic se
nepřekrývá. Hvězdička v pravém ScriptUI: změna pole u předvolby `Test A`
přepíše vybranou položku na „Test A *“, návrat hodnoty hvězdičku odebere
a Uložit zhasne.

**Vlastní pero pole se před zobrazením přečíst nedá.** Po `buildDialog`
(první `liveValidateAll` proběhne ještě v něm) mají všech 19 edittextů
zapamatované pero `null`: `graphics.foregroundColor` se před zobrazením čte
jako `undefined` (změřeno znovu 2026-10-23 na edittextu i statictextu).
`FieldPaint.field(…, true)` jim proto do 2026-10-23 nastavoval `FALLBACK`
(šedá 0,75) už při prvním průchodu — stejně jako `paintField` v 1.3.0
a `paintField` Tile Exportu 1.1.0. Na tmavém UI to nevadí, na **Medium Light
a Light vypadaly hodnoty všech aktivních polí jako zašedlé** (snímky
uživatele 2026-10-23, všechny čtyři jasy). Od té doby se pole, které nebylo
červené, nemaluje vůbec (kreslí ho Illustrator), a po opravě dostane pero
z motivu (níž). Jestli se vlastní pero dá přečíst po `show()`, neměřeno.

**Barvy motivu Adobe jsou skriptu k dispozici** (Illustrator 30.8.2,
2026-10-23, okno nezobrazené). `graphics.newPen(PenType.THEME_COLOR, název,
1)` přijme `foreground`, `disabledForeground` a `selection` (název je
necitlivý na velikost prvního písmene); `newBrush(BrushType.THEME_COLOR, …)`
přijme `background`, `selection` a `focusRing`. Odmítnuté („Chybný argument“):
`text`, `error`, `warning`, `border`, `label`, `link`, `hilite`,
`highlight`, `appDialogBackground`, `dialogBackground`, `panelForeground`,
`fieldForeground`, `fieldBackground` — **chybová barva motivu neexistuje**.
Pero nese barvu aktuálního jasu UI (`pen.color`): na Light `foreground`
0,28, `disabledForeground` 0,74, štětec `background` 0,94 (zašedlý text má
proti pozadí kontrast jen 1,65 : 1); na Dark `foreground` 0,60,
`disabledForeground` 0,32, `selection` (pero) 0,60, štětec `background`
0,20, `focusRing` modrá 0,27 / 0,63 / 0,96. Pero
`THEME_COLOR` jde zapsat do `foregroundColor` edittextu i statictextu
a přečte se zpátky s `type = 1` a `theme = "foreground"`, i po předchozím
červeném peru. Jas UI je i v předvolbách: `app.preferences.
getRealPreference("uiBrightness")` — 1 na Light, 0 na Dark (Medium Dark
a Medium Light neměřeno). **Na obrazovce** (snímky uživatele 2026-10-23):
na Light je pole s perem `foreground` k nerozeznání od nativního, na Dark je
0,60 znatelně tmavší než nativní bílá ostatních polí — tam odpovídá nativní
bílé šedá 0,75. `FieldPaint.field` proto po červené volá podle štětce
`background` (průměr < 0,5 = tmavé UI): tmavé UI 0,75, světlé pero motivu.

**Zápis `null` (nebo `undefined`) do `graphics.foregroundColor` shodí
Illustrator** — sonda 2026-10-23 v nezobrazeném okně, po předchozím červeném
peru; nezkoušet znovu. Pero se tak nedá „vrátit“ nativnímu kreslení, jen
nahradit jiným.

**Šedý řádek tohle pero nedostává (ruling R15).** Nález je zakázaný
statictext, do jehož `graphics.foregroundColor` se nikdy nezapisuje: má
nativní zašedlý vzhled jako v 1.3.0, ne `FALLBACK` 0,75. Jak ScriptUI kreslí
vlastní pero na zakázaném statictextu, **neměřeno**; na Medium Light UI může
být 0,75 téměř neviditelná, proto se nález nemaluje vůbec. Důvod je druhý
statictext ve stejném stohu (`orientation = "stack"`), povolený a při
založení jednou obarvený `FieldPaint.text(lbl, "ERR")` (zobrazuje jen důvody,
pero se nevrací). Viditelný je vždy právě jeden z nich (`visible`). Čitelnost
obou na čtyřech jasech uživatelského rozhraní Illustratoru ověřuje K4.

**Ověřeno 2026-10-23:** dialog je na displeji 13" vidět celý i v nejvyšším
stavu (ruční test K7, uživatel); měřítko zapsané z GM přečte vydaný Tile
Export 1.1.0 (`TE.Doc.loadDrawingScale`) a naopak — automatický průchod K1.

**Neměřeno:** zalomení hlášky `ERR_CRITICAL`, běh přes Soubor › Skripty,
zobrazený dialog Tile Exportu s měřítkem z GM (klíč je tentýž).

### Čistý tah, měřítko kresby, Zpět a rozměry dialogu zund-summa-marks 1.2.0 (naměřeno 2026-10-24, AI 30.8.2)

Sondy přes sestavený `dist/illustrator-zund-summa-marks.jsx` z větve
`feat/zund-summa-marks-1.2.0` (vydaná 1.1.0 a vydaný Tile Export 1.1.0 pro
srovnání, jen ke čtení). Moduly se nahrály `eval` uvnitř funkce, takže každý
`var ZSM = ZSM || {}` vznikl nový a lokální; `alert`, `confirm` a `prompt`
zachycené, `Window` obalené tak, že `show()` a `close()` instance nic
nezobrazí a dialog „klikne“ sonda (Generovat přes `onClick`, jen když je
povolené), soubor nastavení přesměrovaný do složky sondy. Každý běh skriptu ve
vlastním volání `ai-eval.sh`, před každým zvlášť kontrola
`app.documents.length`, jen vlastní dokumenty. Illustrator 30.8.2,
`cs_CZ`, `$.version` 4.5.6.

**Čistý tah (P3).** Vybraná cesta s čárkami `[8,4]`, kulatými konci a spoji
(`doc.defaultStrokeDashes` před během `[8,4]`, `defaultStrokeCap` ROUND), běh
SUMMA s ořezovými linkami: OPOS pruh `strokeDashes` `[]`, BUTT, 8,504 pt,
délka geometrická i viditelná 566,93 pt (200 mm, šířka grafiky — dřív
viditelně o 8,5 pt delší); obě ořezové linky `[]`, BUTT, 1 pt, geometricky
i viditelně stejně dlouhé. Perforace operátora si čárky nechala. PNG
prohlédnuté: pruh plný s rovnými konci, linky plné.

**Měřítko 1:10 proti 1:1.** Grafika 600 × 300 mm v dokumentu 1000 × 800 mm
a táž desetkrát menší v dokumentu 100 × 80 mm s polem „10“; výchozí hodnoty,
Pouze značky. Polohy vztažené k levému hornímu rohu grafiky, × 10:

| běh | objektů | největší odchylka 1:10 × 10 od 1:1 (poloha / rozměr / tah / artboard) |
|---|---|---|
| ZUND, Dle grafiky | 7 značek | 9·10⁻¹² / 1·10⁻¹¹ / 0 / 1·10⁻¹¹ pt |
| SUMMA s ořezovými linkami | 4 značky, pruh, 2 linky | 3·10⁻⁵ / 1·10⁻¹¹ / 4·10⁻⁷ / 3·10⁻⁵ pt |

Značka Zünd 5 → 0,5 mm, Summa 3 → 0,3 mm, pruh 8,504 → 0,850 pt, linky
1 → 0,1 pt. Táž grafika v 1:1 dala ve vydané 1.1.0 a v 1.2.0 **shodné**
záznamy (polohy, rozměry, tahy i artboard, ZUND i SUMMA).

**Měřítko z Tile Exportu.** Vydaný Tile Export 1.1.0 (`TE.Doc.saveDrawingScale`)
zapsal do dokumentu 800 × 600 mm měřítko 10 (`<te:drawingScale>10</…>`,
jmenný prostor `…/ns/tile-export/1.0/`), dokument uložen a zavřen. Po otevření:
pole „10“, titulek „Zünd & Summa Marks v… — 1:10“, stavový řádek „ZUND ·
artboard 8 000 × 6 000 mm · pouze značky · 1:10“. Běh bez zásahu do pole
`DrawingScale.save` nezavolal a prvek v paketu zůstal stejný. Běh s polem „4“
zapsal 4 jednou a Tile Export 1.1.0 přečetl 4.

**Zpět: `app.undo()` a příkaz menu Zpět se liší.** Dokument otevřený ze
souboru (historie Zpět začíná prázdná), úprava operátora (posun grafiky
o 10 mm) a běh ZUND Dle grafiky s mapováním Cut ← Cut; každý krok Zpět
samostatné volání:

| běh | `app.undo()` | `app.executeMenuCommand("undo")` |
|---|---|---|
| ZUND s mapováním | 1:2,5 i 1:1: 1: značky a vrstvy · 2: jen počátek pravítek · 3: **úprava operátora**; artboard zvětšený ani po 5. kroku (1:2,5) | 1:1: 1: značky a vrstvy · 2: **artboard** (i s počátkem pravítek) · 3: úprava operátora |
| SUMMA s mapováním a ořezovými linkami, 1:2,5 | — | 1: linky · 2: vrstva Trim · 3: značky, pruh, vrstvy · 4: **artboard** · 5: úprava operátora |

Vydaná 1.1.0 se s `app.undo()` chovala stejně (tři kroky, artboard zůstal).
V dokumentu založeném skriptem (historie obsahuje založení) vrátil
`app.undo()` artboard až čtvrtým krokem, **po** akci z doby před během.
Sondy, které měří Zpět, proto mají volat příkaz menu, ne `app.undo()`;
tabulka výš („Změnu artboardu spolu s jinými změnami Zpět nevrátí“) byla
měřená `app.undo()`. Klávesa Cmd+Z po běhu z menu Soubor › Skripty neměřena
(ruční test ZSM, oddíl 3).

**Měřítko a Zpět.** Zápis měřítka (2,5) v žádném z kroků Zpět není, ani
s `app.undo()`, ani s příkazem menu: po vrácení celého běhu i úpravy
operátora zůstalo v paketu 2,5 (jako grommet-marks 1.4.0).

**Odmítnutý běh vrací počátek pravítek** (ruling R4). Počátek posunutý na
[100, 50]: běh odmítnutý kolizí značek (Dle artboardu, artboard 100 × 100 mm,
„CHYBA: Značka by přesahovala artboard o 10 mm… Dokument nebyl změněn.“)
i odmítnutý prázdný dokument (Dle grafiky) nechaly počátek [100, 50]
a dokument beze změny. Běh, který kreslil, nechal počátek v rohu artboardu
([0, 0]), jak je zamýšleno.

**Cizí obsah ve vrstvě Regmarks.** Regmarks se 4 objekty přímo ve vrstvě
a podvrstvou „Zünd“ se 3 starými značkami: běh nechal 4 objekty, podvrstvu
nahradil novou s 5 značkami a ohlásil „objektů: 4“ — `layer.pageItems` jsou
jen přímí potomci (mock v Node je vrací rekurzivně, proto filtr přes
`parent`).

**Měření grafiky před dialogem by nebylo levné.** `ZSM.Bounds.get` v režimu
Dle grafiky, nejlepší ze tří, dokument s obdélníky ve dvou vrstvách, skupinách
a ořezových skupinách:

| cest v dokumentu | ZUND | SUMMA |
|---|---|---|
| 1 006 | 15 ms | 15 ms |
| 5 026 | 246 ms | 245 ms |
| 20 101 | 3 949 ms | 3 959 ms |

Čtyřikrát víc cest, šestnáctkrát delší měření — roste kvadraticky (nejspíš
čtení `layer.pageItems[i]` z velké kolekce, viz „Velká pole“ výš). Totéž
měření bez `doc.selection = null` trvá stejně, dává stejné hranice a výběr
nechá (3 vybrané objekty i potom 3); ZUND a SUMMA se liší (podvrstva Zünd se
počítá jen v SUMMA), takže by se měřilo pro každý režim zvlášť. Dialog by se
na 20 000 cestách otevřel o 4–8 s později i pro Storno; stavový řádek proto
v Dle grafiky a SUMMA rozměr grafiky neuvádí (`docData.artwork` zůstává
`null`). Sám běh to měření platí jednou (4 s na 20 000 cestách). Ostatní
dotazy před dialogem (vzorníky, vrstvy, řezová barva, artboard) pod 1 ms.

**Rozměry dialogu** (px, `window.size` po `layout.layout(true)`; dialog
sestavený `buildDialog` má výšku o `RELAYOUT_PAD` 10 px větší, 730 a 766;
stavy přepínané jako člověk — přepínače, zaškrtávátko, + Přidat, přepnutí
režimu):

| stav | 1.2.0 CS | 1.2.0 EN | 1.1.0 CS i EN |
|---|---|---|---|
| ZUND Dle grafiky / Dle artboardu / Pouze značky, 1 řádek mapování | 465 × 720 | 465 × 720 | 448 × 717 |
| SUMMA / Pouze značky, 1 řádek | 465 × 756 | 465 × 756 | 448 × 753 |
| SUMMA, 8 řádků mapování | 465 × 932 | 465 × 932 | 448 × 932 |
| ZUND, 8 řádků mapování | 465 × 923 | 465 × 923 | 448 × 920 |
| ZUND, Měřítko kresby 99,9 | šířka beze změny | šířka beze změny | — |

Výška +3 px proti 1.1.0 je panel předvoleb (96 místo 93): ↺ ve vlastní
skupině má přirozenou výšku 27 px místo 24 (SUMMA s osmi řádky vyšla v obou
verzích 932). S osmi řádky mapování přesahuje dialog strop rodiny (~850 px)
stejně jako 1.1.0; každý řádek mapování přidá 25–29 px. Tlačítka: ↺ 30 px, Výchozí 80, Uložit 80, **Uložit jako… 103** (text
75 px), Smazat 80, Storno 80, Generovat 88; EN Save As… 85. Popisky
v pevném sloupci 178 px se vejdou (nejdelší „Odsazení orientační značky:“
164 px, „Měřítko kresby 1:“ 102 px, EN „Drawing scale 1:“ 97 px); kontrola
všech statictextů, tlačítek a zaškrtávátek nenašla žádný uříznutý text.

**Stavový řádek: `M.STATUS_W` změřen.** Do 2026-10-23 odhad 415 px podle
modelu písma. `graphics.measureString` v písmu popisku (oba popisky stejné):

| text | CS | EN |
|---|---|---|
| ZUND · artboard 99 999,9 × 99 999,9 mm · řez „CUTCONTOUR“ · 1:99,9 | **425** | 424 |
| totéž s „CutContour“ | 409 | 408 |
| totéž s „grafika“ (kdyby se měřila grafika) | 415 | 418 |
| ✗ Barva „CUTCONTOUR“ je přiřazena více vrstvám — odeberte duplicitu. | 418 | 391 |
| ✗ Odsazení orientační značky — povolený rozsah 10–2000. | 346 | — |
| reálný nález 1:10, artboard 15 600 × 30 500 mm, „CUTCONTOUR“ | 391 | — |

`detectCutColor` vrací název barvy, jak ho má dokument, takže „CUTCONTOUR“
velkými písmeny je reálný případ — a duplicitní řádek vznikne hned po
„+ Přidat“, který nový řádek předvyplní touž řezovou barvou. Šířka je teď
425 px a dialog 465 px. V 1.1.0 se tentýž důvod uřízl (414 px v 408 px, EN
„Colour CUTCONTOUR is mapped to more than one layer…“ 489 px).

Doměřeno 2026-10-28 (stejná metoda, kalibrace: první řádek tabulky znovu
425 px): řádek nálezu bez řezové barvy — `ZUND · artboard 99 999,9 ×
99 999,9 mm · 1:99,9` 298 px (EN 298), s „pouze značky“ 390 px (EN „marks
only“ 374). Varianty se seznamem barev ze Vzorníku, které uživatel odmítl:
`… 1 560 × 3 050 mm · řezy ve Vzorníku: „Thru-cut“, „Kiss-cut“, „Cut“`
492 px, s „Vzorník:“ 440 px, čtyři barvy a 1:10 až 630 px. Nejširší text
řádku je teď důvod duplicitní „CUTCONTOUR“ (418 px).

**Most: `saveAs` a `-1712`.** Z osmi volání, která dokument uložila do
`.ai` (`saveAs` s `IllustratorSaveOptions`), pět skončilo na straně
AppleScriptu timeoutem `-1712` (60–200 s), přestože skript doběhl: soubor
existoval a dokument byl zavřený nebo otevřený podle skriptu. Jednou při
timeoutu 60 s soubor nevznikl a dokument byl zavřený; s timeoutem 300 s
stejné volání doběhlo normálně. Po timeoutu nejdřív čtecí dotaz (jak píše
oddíl „Provozní poznámky k mostu“).

**Neměřeno:** dialog zobrazený na obrazovce (vzhled, barvy, 13" displej —
ruční test ZSM oddíl 6), Cmd+Z po běhu z menu Soubor › Skripty.

### Pozor na menu příkazy s dialogem

`executeMenuCommand("Expand3")` otevře modální okno `Objekt ▸ Rozdělit…`.
V sondě přes `ai-eval.sh` to **zablokuje Illustrator**, AppleScript most spadne
na `-609 („Propojení je neplatné")` a neuložené dokumenty se ztratí. Naměřeno
tvrdě, ztrátou dokumentu.

Před testováním neznámého menu příkazu si ověř, že nevyvolává dialog.

### ScriptUI: volné místo v řádku dostanou všechny prvky (naměřeno 2026-10-11, AI 30.8.2)

Řádek přes celou šířku dialogu (1148 px): popisek 150 px, seznam s `fill`
a čtyři tlačítka. Bez úprav dostala volné místo i tlačítka (↺ 137 px,
Uložit jako… 210 px) a seznam jen 192 px. Se stropem na tlačítkách
(`maximumSize`) zůstala tlačítka v přirozené šířce, ale jejich podíl nikdo
nedostal: seznam 236 px, zhruba 340 px řádku prázdných; `maximumSize` seznamu
2000 px nepomohl. Tlačítka ve vlastní skupině s `alignment = ["right",
"center"]`: seznam **621 px**, tlačítka 30/80/103/80 px. Prvky, které růst
nemají, tedy patří do skupiny, ne pod strop. Jinde v témže dialogu (cesta
a Vybrat…) volné místo nebylo, tam se to neukáže.

V řádku cesty se to ukáže, jakmile je panel širší než řádek (sonda UI kitu
2026-11-07, panel 504 a 594 px): popisek zamčený na 110 px, pole 26 znaků
s `fill`, `Vybrat…` se stropem 90 px. Tlačítko dostane podíl volného místa,
strop ho utne a zbytek se ztratí: řádek skončil o 2 px (panel 504) až 14 px
(panel 594) dřív než řádek s polem a seznamem, v dialogu sondy o 8 px.
`preferredSize` 90 px k tomu ztratí další 2 px, zamčení na 90 px vezme poli
všechno nad 160 px. Stačí samotné tlačítko s `alignment = ["right",
"center"]`, bez vlastní skupiny: zůstane nativních 80 px, pole vezme celé volné
místo a řádek končí na pixel stejně jako řádek s polem. Zamčený popisek
podíl neztrácí, řádek textu končí přesně.

Rozbalovací seznam navíc roste s nejdelší položkou: název předvolby o 30
znacích rozšířil dialog tile-export ze 1178 na 1315 px, dokud byl seznam
v úzkém sloupci.

### ScriptUI: kliknutí jinam vezme edittextu kurzor (naměřeno 2026-10-11, AI 30.8.2)

Pozici kurzoru ScriptUI nezpřístupňuje; `textselection` podle dokumentace vkládá
„na místo vložení“. Vyzkoušeno s uživatelem: kliknout do pole mezi dvě
podtržítka, pak na prvek, který nastaví `textselection = "{n}"`:

| prvek | kam `{n}` padlo |
|---|---|
| `button` | na začátek pole |
| `iconbutton` se stylem `toolbutton` | na začátek |
| `statictext` s `mousedown`, i v rámečku `panel` | na konec |
| `button`, který před vložením nastaví `et.active = true` | jednou přepsalo celý text, jednou na začátek |

Kurzor tedy nepřežije kliknutí na žádný jiný prvek a `active = true` může
vybrat celý text. Tlačítko, které má něco vložit do pole, může spolehlivě jen
připsat na konec (tile-export `TE.UI.insertToken`).

**Klávesa kurzor nechá.** Zkratka stisknutá v poli (`keydown` na poli,
`textselection =`, `preventDefault()`) vložila `{n}` přesně na místo kurzoru,
v samostatném okně i několikrát po sobě; ve skutečném dialogu tile-export
zůstal po vložení a přepočtu Výsledku fokus v poli. Control+2 přijde na české
klávesnici jako klávesa „ě“: `keyName` undefined, `keyIdentifier` `U+011B`;
s Shiftem jako `'2'` (`U+0032`). Option+N napsalo „‚“. tile-export zkratky
nemá — uživateli nevyhovovaly.

**Text ke kopírování klik nehlásí.** `edittext` s `readonly` a `borderless`
vypadá jako text a jde z něj označit a zkopírovat (Cmd+C a Cmd+V do jiného
pole vložilo na místo kurzoru), ale `mouseup` z něj skript nedostal ani
jednou. Prvek, který jde zkopírovat i odkliknout — třeba odkaz — v ScriptUI
tedy není: `statictext` kliknutí hlásí, ale označit nejde.

### ScriptUI: skrytá skupina si drží místo

`group.visible = false` **nezmenší dialog** — layout manager pro ni prostor
rezervuje dál. Nepomůže ani `group.maximumSize.height = 0`. Naměřeno na dialogu
`tile-export`: přepnutí obou vlastností pohnulo výškou okna o **0 px**.

Důsledek: dynamickou viditelnost nelze použít jako nástroj na výšku dialogu.
Výšku musí vyřešit rozložení (sloupce, zkrácení polí). `visible` má smysl jen
na to, aby nerušil obsah, který právě neplatí.

### ScriptUI: strop okna a meze nativních prvků (naměřeno 2026-11-07, AI 30.8.2)

Nezobrazené okno, tmavé UI, obrazovka 1512 × 982 logických px.

**Okno má strop, a co přesahuje, je pod okrajem.** Výchozí `maximumSize` okna byl
`[1462, 932]`, tedy obrazovka minus 50 px; v jiné session hlásil host místo toho
2^32 − 50 (`batch-text-edit/tests/probes/probe_dialog.jsx`). Zünd & Summa Marks v režimu
SUMMA s 8 řádky vrstev vyžaduje 959 px: `size` i `preferredSize` okna zůstanou na 932
a primární tlačítko končí na y 947. Jestli to tak vypadá i po zobrazení, měření neříká.
`$.screens` tu vrací `[0, 31, 756, 474]`, tedy polovinu logických px bez lišty a Docku.

| co | výsledek |
|---|---|
| písmo okna | Lucida Grande 11 |
| `background`, `foreground`, `selection` motivu | 0,196 / 0,60 / 0,30 0,33 0,39 |
| `getRealPreference("uiBrightness")` | 0 |
| `edittext`, `characters` 4 / 7 / 26 | 48 / 72 / 224 px, výška 23 |
| `button` | nejméně 80 px, výška 27; `Uložit jako…` 103 px |
| `checkbox`, `radiobutton` / `statictext` / `progressbar` | výška 19 / 15 / 17 |
| `button.graphics.backgroundColor =` | vyhodí „Cannot set backgroundColor property for this element type“ |
| `button.graphics.foregroundColor =` skutečné pero, `button.graphics.font =` | projde bez chyby; po zobrazení bez účinku (oddíl níž) |
| `panel.graphics.backgroundColor =` | projde bez chyby, vzhled neověřen |
| `tabbedpanel` se dvěma `tab` | jde vytvořit (213 × 70 px); po zobrazení oddíl níž |
| `button.addEventListener("mouseover", …)` | jde připojit, spuštění neověřeno |
| `ScriptUI.newFont(jméno, "REGULAR", 14)` | vrátí velikost 14, vzhled neověřen |

Rozměry skutečných dialogů se měří přes `tools/ui-probe`, která na okně nahradí `show()`
a dialog ukončí jako Storno.

### ScriptUI: co je vidět po zobrazení (pohled obsluhy 2026-11-07, AI 30.8.2)

Specimen `shared/tests/probes/specimen_ui.jsx` spuštěný obsluhou ve všech čtyřech jasech
UI, macOS; důkazem jsou snímky obrazovky a to, co obsluha nahlásila z klávesnice. Pozadí
čte specimen z motivu (`newBrush(THEME_COLOR, "background")`).

| co | výsledek |
|---|---|
| pozadí motivu ve čtyřech jasech | 0,196 / 0,326 / 0,726 / 0,941 |
| `ScriptUI.newFont(jméno, "BOLD")` i `"Bold"` na `statictext` | tučně se nezobrazí: úsek `1234 × 567 mm` má na snímku stejnou šířku jako v běžném řádku |
| pero `graphics.foregroundColor` na `statictext` a `edittext` | barva se zobrazí |
| pero i písmo na `button` | bez účinku, text zůstane nativní |
| `button` | nativní zaoblené tlačítko; `{name: "ok"}` má silnější obrys a jiné odlišení nemá; šedé má plnou šedou výplň |
| `button` zamčený na 30 px | kruh; `↺` se kreslí menší než `+ − ↑ ↓` |
| `edittext` s `enabled = false` | hodnota je ve všech jasech sotva vidět |
| `statictext` s `enabled = false` | na tmavých jasech čitelný, na 0,726 a 0,941 slabý |
| `tabbedpanel` | nativní záložky, vybraná podtržená, přepínání funguje; Tab záložky přeskočí |
| fokus po otevření, když žádný prvek nemá `active` | nikde, psaní nikam nepadne |
| Tab | zastaví se i na `dropdownlist` (obrys fokusu na snímku); mezi panely je potřeba jedno stisknutí navíc a není vidět, na čem se zastaví |
| okno s jediným tlačítkem `{name: "ok"}` | zavře ho Esc i Enter |
| `confirm(text)` | nativní dialog macOS s ikonou Illustratoru, tlačítka `Ne` a `Ano`, výchozí (modré) je `Ano`; Enter nezkoušen |

### ScriptUI: `layout(true)` nepřeměří změněný text (naměřeno 2026-10-03, AI 30.8.2)

Sondy přes `tools/ai-eval.sh`, okna nezobrazená i krátce zobrazená (`onShow` →
měření → `close()`); obojí dalo stejné výsledky.

| po prvním rozvržení okna | výsledek |
|---|---|
| label „Ready" (35 px) dostane delší text, pak `layout(true)` | label **35 px**, okno beze změny |
| totéž + `preferredSize = [-1, -1]`, nebo `measureString` → `preferredSize` | 35 px |
| totéž + `layout.resize()` | 35 px |
| `size = [400, 15]` bez layoutu | label 400 px, okno zůstane 65 px |
| label vytvořený s delším textem, pak kratší a znovu delší | drží **280 px** |
| `preferredSize.width = 420` nastavené před zobrazením | drží 420 px |
| prvek přidaný po `show()` | bez rozměru, dokud nepřijde `layout(true)`; ten ho umístí a okno zvětší (75 → 105 px) |
| skupina skrytá při zobrazení, pak `visible = true` | místo už má, layout netřeba (viz výš) |

Důsledek: label se dimenzuje jednou, při prvním rozvržení. Text, který se mění
po zobrazení, potřebuje šířku předem — vytvořit label s nejdelším textem, nebo
rezervu v bloku `M`. `layout(true)` má po zobrazení smysl jen po přidání či
odebrání prvku.

### ScriptUI: programová změna výběru spustí `onChange` (naměřeno 2026-10-17, AI 30.8.2)

| změna ze skriptu | událost |
|---|---|
| `dropdownlist.selection` na jinou položku (indexem i položkou) | `onChange` jednou |
| `selection` na tutéž položku | nic |
| `edittext.text` | nic, ani `onChange`, ani `onChanging` |
| `radiobutton.value = true` | nic, žádný `onClick` |

Důsledek: dialog, který po napojení událostí načítá hodnoty, třeba předvolbu,
spustí obsluhu seznamů ještě před zobrazením. Když ta obsluha přepočítává
a rozvrhuje, proběhne první rozvržení se skutečnými texty — a text si drží
šířku prvního rozvržení (výš). tile-export N50: při měřítku 100 useknutý spad
a čistý formát; rozvržení s nejširšími texty patří hned za stavbu ovládacích
prvků, před napojení a načtení.

**Enter na zašedlém výchozím tlačítku nic nespustí.** Tlačítko s `{ name:
"ok" }` a `enabled = false`: Enter dialog nezavřel ani nespustil `onClick`
(ověřil uživatel v dialogu tile-export 1.1.0, překlep v poli Přelep,
2026-10-17, AI 30.8.2). Zašednutí tedy jako brána stačí, druhá kontrola
v `onClick` není potřeba.

### ScriptUI: simulované události (naměřeno 2026-11-20, AI 31.0.0)

`ScriptUI.events.createEvent()` vrátí pro `"KeyboardEvent"`, `"MouseEvent"`
i `"UIEvent"` objekt události a `initKeyboardEvent` / `initMouseEvent` na něm
existují, i když je `for…in` nevypíše a reference na indesignjs.de třídy
`KeyboardEvent` a `MouseEvent` vůbec neuvádí. ScriptUI 6.1.8, framework
Drover, core 6.2.2. Sonda v paletě i v modálním dialogu, který se z `onShow`
sám zavřel:

| simulace přes `dispatchEvent` | výsledek |
|---|---|
| `keydown` „Up“ do `edittext` | posluchač `addEventListener("keydown")` proběhne s `keyName` `Up`; po `preventDefault()` vrátí `dispatchEvent` `false` |
| modifikátor v `initKeyboardEvent` (`"Shift"`, `"shift"`, `"Shift Meta"`, `"shiftKey"`) | `shiftKey` zůstane `false` |
| `keydown` „A“ do `edittext` | do pole se nic nenapíše |
| `keydown` „Enter“ a „Escape“ do pole i do okna dialogu | tlačítko `{ name: "ok" }` ani `{ name: "cancel" }` se nespustí, ani s povoleným OK |
| `MouseEvent` „click“ přes `initMouseEvent` na tlačítko | `onClick` neproběhne (podpis `initMouseEvent` jsem neověřil); `notify("onClick")` ano |

Důsledek: harness otestuje logiku posluchače kláves, tedy co udělá
s `keyName`, ne nativní chování — psaní, Enter, Esc a Shift. Shift čte
posluchač stejně spíš z `ScriptUI.environment.keyboardState`, a ten hlásí
fyzickou klávesnici.

Drobnosti z téže sondy:

- `w.defaultElement` a `w.cancelElement` jsou ve výchozím stavu `undefined`,
  i když tlačítka nesou `{ name: "ok" }` a `{ name: "cancel" }`. Enter a Esc
  se napojují přes jméno (viz Enter na zašedlém tlačítku výš), ne přes tyto
  vlastnosti.
- `w.close(7)` volané v `onShow` modálního dialogu: `show()` vrátilo 2, ne 7.

### ScriptUI: víceřádkový `statictext` se zalamuje na 200 px (naměřeno 2026-10-03, AI 30.8.2)

`{ multiline: true }` bez šířky: text, který jednořádkově měří 760 px, dostane
**200 × 60 px** (okno 230 px). Nastavená šířka výšku nepřepočítá:

| `preferredSize` | výsledek |
|---|---|
| `width = 120` | 120 × 60 — text by potřeboval ~7 řádků, prostor má na 4 |
| `width = 200` | 200 × 60 |
| `width = 500` | 500 × 60 — prázdné řádky |
| `[120, 120]` | 120 × 120 |

Text rozdělený `\n` na krátké řádky se bez šířky přizpůsobí obsahu (3 řádky →
59 × 45 px). Že se text ve 120 × 60 skutečně ořízne, je odvozené z rozměrů,
vizuálně neověřeno.

### ScriptUI: tabulka v `listbox`, tučný a barevný text (naměřeno 2026-10-15, AI 30.8.2)

`listbox` s `numberOfColumns`, `showHeaders`, `columnTitles` a `columnWidths`
je tabulka: první sloupec nese `item.text`, další `item.subItems[i].text`.
Přirozená výška s hlavičkou je **33 px + 20 px na řádek** (bez hlavičky
14 + 20; `itemSize` hlásí řádek 19 px), prázdná tabulka 54 px. Tři řádky bez
posouvání tedy chtějí 93 px. Odhad bez okrajů (hlavička 19 + 3 × 20 = 79 px)
o 14 px chybí; že 80 px třetí řádek uřízne, je odvozené z rozměrů, vizuálně
neověřeno. tile-export dává tabulce 93 px.

Víceřádkový `edittext` (`readonly`, `scrolling`) se šířkou 455 px chce
přirozeně 8 + 30 px na řádek (1 řádek 38 px, 5 řádků 158 px), i když se
krátké řádky do šířky vejdou — jako `statictext` výš výšku z nastavené šířky
nepočítá. Výšku nastav sám a ověř okem.

`graphics.font = ScriptUI.newFont(font.name, "BOLD", font.size)`
a `graphics.foregroundColor = graphics.newPen(PenType.SOLID_COLOR, [r, g, b], 1)`
na `statictext` se vykreslí tučně a barevně (náhled s uživatelem 2026-10-15).
`measureString` po změně písma vrací stejné šířky jako předtím — tučně 176 px
jako obyčejně, Menlo 31/42 px pro „1111"/„WWWW" jako výchozí písmo — na
rozměr tučného textu se tedy nehodí.

### Illustrator 2027: po kliknutí na checkbox se změny ukážou až při další události (naměřeno 2026-11-15, AI 31.0.0)

Měřeno s uživatelem v batch-text-edit 1.1.0c: dialog skutečně zobrazený, klikal
uživatel a hlásil, co vidí; co dialog drží, ukázal snímek okna nebo log buildu.
Vydaná 1.0.0 se chová stejně, v AI 30.8.2 její ruční test prošel. Podrobný záznam:
`batch-text-edit/docs/findings.md`, sekce „Illustrator 2027: checkboxes and the
step list".

- **Po kliknutí na `checkbox` se změny, které handler udělá v jiných prvcích**
  (náhled, `enabled`, text), objeví na obrazovce až při další události — klik
  jinam, přepnutí aplikace. Dialog je drží hned, snímek okna je ukáže. Enter
  v poli a klik na tlačítko své změny ukážou hned. Rádiová tlačítka
  a `dropdownlist` měřené nebyly.
- **`w.visible` je u zobrazeného dialogu `false`;** `onShow` se volá. Stráž na
  `visible` nepustí nic.

Šest způsobů, jak změnu dostat na obrazovku, každý v samostatném dialogu,
uživatel jednou klikl na checkbox Aktivní:

| po změně v handleru | změna vidět hned |
|---|---|
| `w.update()` | ne |
| `w.layout.layout(true)` | **ano** — 3–8 ms na dialogu s 240 řádky náhledu, okno zůstane 1008 × 768 px |
| panel náhledu `hide()` + `show()` | ano |
| `listbox.enabled` `false` + `true` | ano |
| fokus na seznam (`active = true`) | ne |
| znovu nastavený výběr seznamu | ne |

Layout tu nic nepřeměřuje (viz výš: `layout(true)` nepřeměří změněný text),
jen okno překreslí; stavová řádka a náhled si při změně textu drží rozměry.
Kód, který na konci každé změny `w.layout.layout(true)` už volá, by měl být
v pořádku — neověřeno. Paleta průběhu (`shared/lib/progress.js`, `dlg.update()`)
v 2027 neměřena; měření se týkalo modálního dialogu.

**Seznam se zaškrtávátky (`ListItem.checked`):**

- zaškrtávátko je šedé a klik ho nepřepne (v 30.8.2 šlo);
- sloupec zaškrtávátek se vykreslí až při prvním pohybu myši po otevření
  dialogu a po každém přestavění seznamu, řádky přitom poskočí do strany
  (záznam obrazovky uživatele);
- `ListItem.enabled = false` řádek hned zešedí, ale klik na šedý řádek nic
  nevybere (`onChange` nepřijde) — na „vypnutý, ale vybratelný“ se nehodí;
  `ListItem` barvu nemá.

Oprava v batch-text-edit 1.1.0 — příznak z `onShow` a `repaint()` na konci
`refresh()`:

```js
var onScreen = false;
w.onShow = function () { onScreen = true; };
function repaint() {
    if (!onScreen) { return; }
    try { w.layout.layout(true); } catch (e) { U.log("repaint: " + e.message); }
}
```

Stav kroku místo zaškrtávátka nese text řádku („(vypnutý)“), přepínačem je
checkbox Aktivní v editoru kroku.

### Spot barva a artboardy

- `doc.spots.add()` + `colorType = ColorModel.SPOT` + `SpotColor.spot`
  vytvoří použitelnou přímou barvu; `strokeColor.typename` je pak `SpotColor`.
- `doc.artboards.add([left, top, right, bottom])` přijme rect se **záporným**
  spodkem. `MRAP` znamená špatné pořadí nebo příliš velký rect.
- **`documents.add(space, w, h)` položí artboard na `[0, h, w, 0]`**, tedy od
  `y = h` dolů k nule — ne od nuly do záporna. Kód, který kreslí dolů od
  počátku, tak míří **pod** artboard a export vyjde prázdný. Naměřeno:
  `documents.add(CMYK, 600, 400)` → `[0, 400, 600, 0]`. Po `documents.add()`
  proto vždy `artboardRect` nastav explicitně.
- **`duplicate()` napříč dokumenty** zachová přímou barvu, nevytvoří duplicitní
  swatche a kopie přežije zavření zdroje. Pozici ale drží **vůči středu
  artboardu**, ne absolutně: kontura na `x = 44…815` se v dokumentu s poloviční
  šířkou objevila na `−168…603`, tedy o 212,5 pt jinde — přesně rozdíl středů.
  Při shodných artboardech je posun nulový. **Offset měř, nepředpovídej.**
- Výchozí artboard se v české lokalizaci jmenuje **„Kreslicí plátno 1"** —
  detekce vlastních artboardů podle prefixu je proto jazykově nezávislá,
  detekce podle výchozího jména by nebyla.

### Tah je vždy na střed cesty a zarovnání není v DOM

Panel Tah nabízí zarovnání dovnitř / na střed / ven, ale **PathItem tu vlastnost
nemá**. Naměřeno (Illustrator 30.8.1): `"strokeAlignment" in pathItem` → `false`,
`typeof pathItem.strokeAlignment` → `"undefined"`.

Tah tedy vždy přesahuje **půl své šířky na každou stranu** cesty. Naměřeno na
obdélníku s `geometricBounds` `10,80,60,30` a tahem 10 pt: `visibleBounds` jsou
`5,85,65,25`, tedy 5 pt ven po celém obvodu.

Důsledek: když má vnější hrana tahu ležet na konkrétním obdélníku, musí se
**cesta nakreslit zmenšená o půl tahu** na každé straně. Tak to do 2026-09-18
dělal `TE.Draw.drawTileLine` (naměřená odchylka vnější hrany od cíle 0 pt při
1:1 i 1:10, pro 0,3 i 3 pt). Od tile-export N13 jde opačně: cesta leží přímo
na hraně stránky a tah je dvojnásobný, protože vnější polovinu ořízne stránka.
V PDF to Illustrator navíc sám obalí ořezovou cestou artboardu (`re W n`).

### Strop nastavení velikosti a jak ho obejít

Nastavovač `pageItem.width` (a `.height`) odmítne hodnotu nad **16 347,7 pt
(≈ 5767 mm)** hláškou `Specified value greater than maximum allowed value` —
změřeno půlením intervalu, platí pro cestu i umístěné PDF a **nezávisí na poloze**
objektu. Je to strop nastavovače, ne velikosti objektu: `pageItem.resize(%, %)`
tentýž objekt zvětší bez chyby a okamžitě — změřeno až do **200 000 pt (70 m)**,
mez nenalezena — a dokument se pak normálně uloží jako PDF (ověřeno vykreslením
při 18 433 pt a v produkčním exportu s grafikou 6,5 m).

`doc.rasterize(skupina, undefined, volby)` v dočasném dokumentu, kde umístěná
grafika přesahuje artboard, vytvořila obraz přesně o rozměru artboardu:
11 930 × 5 906 px pro plát 2020 × 1000 mm při 150 dpi. Přesah se nerasterizuje.

**Maskovaná skupina hlásí šířku celého obsahu, ne masky.** Skupina s ořezovou
cestou 293 pt kolem umístěného PDF o šířce 879 pt má `width = 879`. Nastavení
`group.width` proto zvětšuje podle obsahu: `group.width = 6153` dá obsah 6153 pt
a masku jen 2051 pt, ne zamýšlených 6153. Kdo chce masku dostat na přesný rozměr,
musí počítat poměr z masky sám a zvětšovat přes `resize()`.

### Plátno: kde leží a co se děje za jeho okrajem (naměřeno 2026-10-10, AI 30.8.2)

- Plátno má **16 383 × 16 383 pt** a je vycentrované na první artboard tak, jak
  dokument vznikl. Posun artboardu ho nehne. Dokument 600 × 300 mm: x −7341 …
  9042, y −7766,6 … 8616,4. Large Canvas má plátno stejně velké ve vnitřních
  jednotkách, ve skutečnosti tedy 57,8 m.
- **Ukáže ho prázdná cesta** (opraveno 2026-10-28, AI 30.8.2; dřív tu stálo
  „DOM ho neukazuje“). `pathItems.add().position` nové prázdné cesty je přesně
  **pravý dolní roh plátna** `[r, b]`; zbytek dopočítá konstanta:
  `l = r − 16383`, `t = b + 16383`. Trik je ze sbírky S. Osokina
  (`MoveArtboards.jsx`, „Thanks to @moodyallen“), jeho přepočet přes `delta`
  a obdélník 300 × 300 je zbytečná oklika. Shoda s bisekcí na desetinu bodu:

  | dokument | prázdná cesta `[r, b]` | bisekce l, t | čas trik / bisekce |
  |---|---|---|---|
  | 600 × 300 mm | 9042, −7766,6 | −7341, 8616,4 | 4 / 50 ms |
  | 210 × 297 mm | 8490, −7771,1 | −7893, 8611,9 | 1 / 42 ms |
  | 600 × 300 mm, artboard posunutý o 2000 pt | 9042, −7766,6 | −7341, 8616,4 | 1 / 44 ms |
  | Large Canvas 6000 × 1000 mm, `scaleFactor` 10 | 9042, −8050,5 | −7341, 8332,5 | — |
  | testovací soubor ZSM (1560 × 3050 mm, 1353 objektů, 338 masek) | 10 403, −3869,3 | −5980, 12 513,7 | 1 / 441 ms |

  **Bisekce zdražuje s obsahem dokumentu:** v prázdném 42–50 ms, v souboru
  s 1353 objekty 441 ms, trik v obou 1–4 ms.

  Bisekce ve všech čtyřech naměřila šířku i výšku 16 383; trik ji
  předpokládá, takže s novou verzí Illustratoru ji přeměřit (viz „Mez
  artboardu“). Na **zamčené nebo skryté aktivní vrstvě** `doc.pathItems.add()`
  hází „Target layer cannot be modified“; v dočasné vrstvě
  (`doc.layers.add().pathItems.add()`) projde a po `remove()` cesty i vrstvy
  zůstane dokument beze změny. Měřit dál před první změnou dokumentu:
  odebraná dočasná vrstva je odebrání jako každé jiné, viz následující oddíl.
- Druhá cesta je bisekce: `artboards.add()` mimo plátno hází, zhruba sto
  přidání a odebrání trvá 0,1 s (tak měří `TE.Check.canvasBounds`). **Jen než
  skript cokoli odebere** — odmítnuté přidání pak odebrané vrací, viz
  následující oddíl.
- **Za okrajem neplatí `geometricBounds`, kotvy ano** (opraveno 2026-10-11).
  Obdélník 10 × 10 pt posunutý `translate()` celý 40 000 pt za pravý okraj má
  kotvy přesně v cíli (40 295 … 40 305), `geometricBounds` ale hlásí
  8492 … 40 305, levou mez na okraji plátna; posun doleva a nahoru vrátí meze
  posunuté o celé plátno. Dřívější „obdélník přes okraj vyšel 1200 pt široký,
  levá hrana zůstala na okraji" četl jen `geometricBounds`. Generované cesty
  i artboardy dál patří dovnitř: artboard tam nevznikne a mezím cest tam nejde
  věřit.
- **Umístěná grafika přes okraj smí.** Kopie posunutá tak, že přesahuje okraj
  o 670 pt, zachovala šířku 1729,13 pt a ořezová skupina s maskou uvnitř
  plátna funguje.
- Deset zamaskovaných kopií téže umístěné grafiky stojí pod 2 ms a 93 ms
  překreslení. `.ai` s 11 umístěními jednoho linku má 2,1 MB při zdrojovém PDF
  1,75 MB — obraz je v souboru jednou.

### Odmítnuté `artboards.add` vrací, co skript odebral (naměřeno 2026-10-11, AI 30.8.2)

Každý řádek je samostatné volání `tools/ai-eval.sh`, tedy samostatný skript,
jako běhy nástroje v provozu:

| skript | co dělá | artboardy potom |
|---|---|---|
| 1 | tile-export postaví tři kontrolní pláty | `1, TE_01, TE_02, TE_03` |
| 2 | odebere `TE_*` a vrstvu plátů, pak bisekce | `1`, vrstva plátů **zpátky**; každé `add` po prvním odmítnutém hází „there is no document", plátno vyjde jako bod |
| 3 | totéž znovu | `1, TE_01, TE_02, TE_03` — **odebrané artboardy zpátky** |

Všechna měření sedí na jedno pravidlo: **odmítnuté `add` vrátí dokument do
stavu po posledním `app.redraw()`, jinak od začátku skriptu.** Kolekce
`doc.artboards` to ukáže až po dalším redraw (viz „Kolekce na úrovni dokumentu
se aktualizují až po `app.redraw()`"), vrstvy hned — proto ve skriptu 2 vrstva
zpátky a artboardy zdánlivě pryč. Skript, který pak s takovým dokumentem
pracuje, se rozbije: další `add` hází „there is no document", odebrání
zkušebních artboardů, které už vnitřně nejsou, chybu `MRAP`.

- Bisekce sama nic nezanechá: každé zkušební `add` hned odebere, takže stav po
  posledním redraw se nemění. Dvakrát po sobě dá stejné plátno (`−7766 … 8617`,
  16 383 pt) a po `app.redraw()` je artboard pořád jeden.
- Artboard a vrstva odebrané **před** `app.redraw()` zůstaly pryč i po
  odmítnutém `add`. Artboard odebraný ve skriptu, kde po odebrání přišlo
  odmítnuté `add`, se ukázal po redraw v příštím skriptu.
- Odebrání v jednom skriptu a odmítnuté `add` až v dalším nevadí.

**Důsledek:** plátno měřit dřív, než skript cokoli odebere (druhá možnost:
`app.redraw()` po odebrání, za cenu kroku Zpět navíc). tile-export ho od 1.1.0
měří v `main.js` před `removeAll()` (N42). Sonda, která pouští víc běhů
v jednom skriptu, tuhle chybu nevidí: vrátí se vše k začátku skriptu
a výsledek náhodou sedí.

### Large Canvas jde založit skriptem

`app.documents.add(DocumentColorSpace.CMYK, w, h)` s rozměrem nad strop běžného
plátna (16 383 pt ≈ 5779 mm) založí **Large Canvas s `scaleFactor` 10** — bez
dialogu, za ~0,3 s. Změřeno na 6000 × 1000 mm: artboard vnitřně 600 × 100 mm.

**Jednotky dokumentu jdou zadat jen přes `addDocument()`** (naměřeno 2026-10-04,
AI 30.8.2). `documents.add()` je nastavit neumí a `Document.rulerUnits` je jen
pro čtení (typings). `app.documents.addDocument(app.startupPresetsList[0],
preset, false)` s `DocumentPreset` (`units = RulerUnits.Millimeters`,
`colorMode`, `width` a `height` v bodech) dá dokument s pravítky v mm, nad
stropem plátna Large Canvas s faktorem 10 jako `documents.add()`, za 0,4–1,4 s.
Názvy úvodních předvoleb jsou lokalizované: `Tisk ; Mobilní ; Sociální sítě ;
Branding ; Umění a ilustrace ; Web ; Film a video`.

Dřívější sonda volala `addDocument("Print", DocumentPreset)`, tedy předvolbu,
která na české instalaci neexistuje, vypršela na časový limit a nechala **oba**
dokumenty otevřené. Nejspíš právě kvůli názvu; znovu nezkoušeno. V sondách
dál úklid ve `finally` a `app.userInteractionLevel =
UserInteractionLevel.DONTDISPLAYALERTS`.

## Undo, kolekce, skryté vrstvy a masky (naměřeno 2026-09-26, AI 30.8.1)

Zdroj: code review zund-summa-marks
([`reports/2026-09-26-code-review-zund-summa-marks.md`](reports/2026-09-26-code-review-zund-summa-marks.md)).
Vše běželo přes `tools/ai-eval.sh`, tedy AppleScript `do javascript`, ve
vlastních dočasných dokumentech. **Běh přes Soubor › Skripty neměřen** — u undo
se to může lišit.

### `app.redraw()` dělí historii Zpět

Skript vytvořil šest cest ve třech dvojicích a mezi dvojice vložil
`app.redraw()`. Každé Zpět jako samostatné volání mostu: **6 → 4 → 2 → 0** cest.
Kontrola: čtyři cesty bez redraw, jedno Zpět → 0. Skript bez redraw je tedy
jeden krok a každé `app.redraw()` krok uzavře.

Skutečný běh zund-summa-marks (SUMMA s mapováním a ořezovými linkami) = 3 kroky
Zpět.

### Změnu artboardu spolu s jinými změnami Zpět nevrátí

| obsah skriptu | Zpět #1 | Zpět #2 |
|---|---|---|
| jen `artboardRect` | artboard zpět | předchozí akce |
| `artboardRect` + nová vrstva + cesta | vrstva a cesta zpět, **artboard ne** | předchozí akce zpět, **artboard ne** |
| `rulerOrigin` + `artboardRect` + vrstva + cesta | vrstva a cesta zpět, **artboard ne** | — |
| vrstva + cesta · `redraw` · `artboardRect` · `redraw` · cesta | cesta zpět | **artboard zpět** |

V běhu zund-summa-marks vrátily tři kroky Zpět vrstvy i cesty a artboard zůstal
zvětšený. Čtvrtý krok ho vrátil — spolu s akcí provedenou **před** spuštěním
skriptu. Chování tedy není ani stálé: jednou se artboard vrátil s předchozím
krokem, jindy ani tak.

**Důsledek:** změna artboardu patří do vlastního kroku, tedy mezi dvě
`app.redraw()` (poslední řádek tabulky).

*Doměřeno 2026-10-24 (AI 30.8.2):* `app.undo()` a příkaz menu Zpět
(`app.executeMenuCommand("undo")`) se po běhu zund-summa-marks liší — `app.undo()`
změnu artboardu nevrátil vůbec, příkaz menu ji vrátil jako samostatný krok.
Tabulka i odstavec výš jsou měřené `app.undo()`; podrobnosti v oddílu
„Čistý tah, měřítko kresby, Zpět a rozměry dialogu zund-summa-marks 1.2.0“.

### Kolekce na úrovni dokumentu se aktualizují až po `app.redraw()`

Uvnitř jednoho skriptu:

```
doc.pathItems.length    0 → (2 nové cesty) 0 → redraw → 2 → (2 další) 2 → redraw → 4
layer.pathItems.length  po 2 nových cestách hned 2
doc.layers.length       po add() hned 2, po remove() hned 1
```

Skript, který vytvořil šest cest se dvěma redraw, vrátil `doc.pathItems.length`
4. Samostatné čtení hned potom vrátilo 6. Kdo po změně ve stejném skriptu počítá
nebo prochází `doc.pathItems`, potřebuje předtím `app.redraw()` — nebo kolekci
vrstvy, ta je aktuální. Nejspíš proto nástroje volají redraw jako „commit".
Cena je, že každý takový redraw přidá krok Zpět.

### Skrytá vrstva je pro zápis zamčená

| operace | výsledek |
|---|---|
| nová cesta ve skryté vrstvě | „Cannot modify a layer that is locked" |
| nová podvrstva ve skryté vrstvě | projde |
| nová cesta v podvrstvě skryté vrstvy | „Cannot modify a layer that is locked" |
| `move()` do skryté vrstvy | „Cannot modify a layer that is locked" |
| `move()` do zamčené vrstvy | „Cannot modify a layer that is locked" |
| `move()` ze skryté vrstvy | „Target layer cannot be modified" |
| `move()` ze zamčené podvrstvy (nadřazená vrstva odemčená) | „Target layer cannot be modified" |
| `move()` objektu s vlastním `locked = true` | projde, zámek zůstane |
| `move()` objektu s vlastním `hidden = true` | projde, objekt zůstane skrytý |
| `move()` cesty z ořezové skupiny ven | projde |
| `remove()` podvrstvy uvnitř skryté vrstvy (podvrstva sama viditelná) | projde |

Hlášky klamou dvakrát. Skrytá vrstva se hlásí jako „locked" a u přesunu ze
zdrojové vrstvy mluví hláška o cíli. Kdo do vrstvy zapisuje, musí ji nejdřív
**zviditelnit i odemknout**, jinak zápis selže. Když selhání spolkne tichý catch,
nezůstane po něm stopa (zund-summa-marks K12: žádné značky, žádná hláška).

### Přímí potomci, nebo všechno

- `layer.pageItems`, `layer.pathItems` i `group.pageItems` vracejí **jen přímé
  potomky**. Změřeno na vrstvě se skupinou (3 cesty + vnořená skupina se 2),
  podvrstvou (2 cesty) a jednou volnou cestou:

  | kolekce | délka |
  |---|---|
  | `layer.pageItems` | 2 |
  | `layer.pathItems` | 1 |
  | `group.pageItems` | 4 |

- `doc.pathItems` vrací **všechno**: cesty vnořené ve skupinách i v ořezových
  maskách, ve skrytých vrstvách, v zamčených podvrstvách i skryté objekty
  (15 z 15).
- `doc.layers.add()` vkládá novou vrstvu na **index 0** (nahoru).
- DOM objekty jde porovnat přes `===`. `item.parent === layer`,
  `doc.layers[0] === doc.layers[0]` i `layer.layers[0] === podvrstva` vrátí `true`.

### Registrace v české lokalizaci a `remove()` bez účinku

Swatch registrace je `swatches[1]` s názvem **`[Registrační]`**
(`spot.colorType === ColorModel.REGISTRATION`). Stejný název vrací i
`strokeColor.spot.name` cesty v registrační barvě. Že
`getByName("[Registration]")` hází `No such element`, je výš v „Chybové hlášky
mají dva jazyky".

`remove()` na registraci — přes `swatches[1]`, přes `getByName` i přes spot
v `doc.spots` — projde **bez chyby a bez účinku**, seznam swatchů zůstane beze
změny. Skript registraci smazat nemůže. Jestli jde smazat v UI, neověřeno.

### Ořezová cesta nemusí být `pageItems[0]`

`item.move(clipGroup, ElementPlacement.PLACEATBEGINNING)` vloží běžný objekt
**nad** ořezovou cestu. `pageItems[0]` je pak on (`clipping === false`),
`clipped` zůstane `true` a Illustrator dál ořezává původní cestou (vykresleno:
vidět je jen okno 20 mm). `group.visibleBounds` ale hlásí 60 mm, tedy rozměr
vloženého objektu. Masku hledat přes `clipping === true`, ne podle indexu.

Skupina, kde má `clipping = true` spodní cesta, po `group.clipped = true` udělá
ořezovou cestou tu **horní**, která ztratí barvu. Spodní hlásí `clipping === true`,
ale vykreslí se jako běžný obsah.

Viz i „Maskovaná skupina hlásí šířku celého obsahu" výš.

### Maska z compound path (naměřeno 2026-10-28, AI 30.8.2)

Compound path 200 × 200 pt s dírou 100 × 100 nad obsahem 500 × 500 pt:

- **`CompoundPathItem.clipping` je `undefined`**, ne `false` (v typings
  vlastnost chybí). Příznak nesou dílčí cesty: `pathItems[0].clipping` i
  `pathItems[1].clipping` jsou `true`. Podmínka `sub.clipping` takovou masku
  nenajde; dřívější `getVisualBounds` ve skillu `manipulating-illustrator-items`
  pak vrátil `visibleBounds` celé skupiny, 501 × 501 místo 200 × 200.
  Compound path jako běžný obsah pod maskou z cesty má
  `pathItems[0].clipping === false`.
- **Masku z compound path DOM nevytvoří ani nevypne.** `group.clipped = true`
  s compound path navrchu hází „The top item in the group must be a path item
  to create a mask“. Tutéž hlášku hodí i `group.clipped = false` na skupině,
  kde compound maska už je, a skupina zůstane maskovaná. Maska z cesty se
  přes `clipped = false` a zpět `true` vypne i zapne bez chyby.
- **Vytvoří ji `executeMenuCommand("makeMask")`** nad vybraným obsahem a
  compound path navrchu: skupina `clipped === true`, děti
  `CompoundPathItem, PathItem`. Uvolnění menu příkazem neměřeno.
- `executeMenuCommand("compoundPath")` nad dvěma cestami **uvnitř skupiny**:
  některé z dalších volání (`doc.selection = null`,
  `group.pathItems.rectangle()` na téže skupině, `move()`) skončilo `MRAP`;
  které, sonda nezaznamenala. Compound path z cest ve vrstvě a pak `move()`
  do skupiny funguje.
- Bez `app.userInteractionLevel = UserInteractionLevel.DONTDISPLAYALERTS`
  běžela první verze sondy přes 90 s (`-1712`), s ním 0,5 s. Nejspíš čekal
  dialog Illustratoru; který, nevím.

Ověřený vzor hledání masky je ve skillu `manipulating-illustrator-items` §3
(`isClipPath`): cesta podle `clipping`, compound path podle
`pathItems[0].clipping`, nikdy podle indexu. Compound path bez `pathItems`
jako maska neměřena.

### `pageItem.note`

Existuje (`typeof` vrací `string`) a jde zapsat i přečíst. Hodí se jako značka
objektů, které vytvořil skript: mazat pak jde jen je, ne celou vrstvu podle
jména.

## Styl nových cest, Large Canvas a geometrie cest (naměřeno 2026-09-26, AI 30.8.1)

Zdroj: code review grommet-marks
([`reports/2026-09-26-code-review-grommet-marks.md`](reports/2026-09-26-code-review-grommet-marks.md)).
Stejný kontext jako předchozí sekce: `tools/ai-eval.sh`, vlastní dočasné
dokumenty, **běh přes Soubor › Skripty neměřen**. Moduly grommet-marks se
nahrály přes `$.evalFile` do funkce, která si předtím založila lokální
`var GM = {}`. Celý kód tak běžel nad lokálním `GM` a v enginu žádný globál
nezůstal (viz „`$.evalFile` uvnitř funkce" výš).

### Nová cesta dědí výchozí styl tahu — a výběr ho mění

Cesta vytvořená skriptem (`pathItems.add()`, `pathItems.ellipse()`) přebírá
`strokeDashes`, `strokeCap` a `strokeJoin` z výchozího stylu dokumentu
(`doc.defaultStrokeDashes`, `defaultStrokeCap`, `defaultStrokeJoin`). Barvu,
šířku a přetisk skripty obvykle nastaví, tyhle tři ne — a zdědí je. Změřeno na
značce grommet-marks: po nastavení výchozího stylu na `[6,3]`, kulaté konce
a zkosené spoje mělo totéž všech šest cest značky.

Výchozí styl se mění výběrem:

| krok | `doc.defaultStrokeDashes` | `doc.defaultStrokeCap` |
|---|---|---|
| nový dokument | `[]` | BUTTENDCAP |
| vytvořit cestu `[8,4]` s kulatými konci, nic nevybráno | `[]` | nečteno |
| `cesta.selected = true` | `[8,4]` | ROUNDENDCAP |

Značky vytvořené potom (režim „Vybraná cesta") byly čárkované — registrační
kruh i bílé halo; PDF vykreslené a prohlédnuté. Výběr myší neměřen; stav po
zrušení výběru viz „Doměřeno 2026-10-19" níže.

Doměřeno 2026-09-29 (AI 30.8.2): po výběru cesty s `[8,4]`, posunem čárek 3,
kulatými konci, kulatým spojem, limitem úhlu 9, průhledností 50 a režimem
Násobit dostala nová cesta (`add()` i `ellipse()`) čárky, posun, konce, spoj
i limit úhlu. **Průhlednost a režim prolnutí se nedědí** (100, `NORMAL`),
u nové skupiny taky ne.

**Důsledek:** cesta ze skriptu, na jejímž vzhledu záleží, si musí
`strokeDashes = []`, `strokeCap` a `strokeJoin` nastavit výslovně.

Doměřeno 2026-10-19 (AI 30.8.2) na zund-summa-marks: **`doc.selection = null`
výchozí styl nevrátí.** Po výběru cesty s `[8,4]` a kulatými konci zůstalo
`[8,4]` s kulatými konci výchozím i po zrušení výběru; OPOS pruh nakreslený
potom byl čárkovaný s kulatými konci a jeho `visibleBounds` měla 508,5 pt
místo 500 pt (pruh silný 8,5 pt; PNG prohlédnuté). Zrušit výběr tedy není
oprava — styl si musí nastavit cesta sama (`ZSM.Draw._plainStroke`).
Dvě drobnosti ze stejného měření: přiřazení `strokeColor` zapne `stroked`
a přiřazení `fillColor` zapne `filled` (výslovné `stroked = true` je pojistka);
`doc.defaultStrokeDashes = [6,3]` se bez výběru tiše neprovede — bez chyby
a bez účinku.

Doměřeno 2026-10-20 (AI 30.8.2) na tile-exportu: s vybranou čárkovanou cestou
`[12,6]` s kulatými konci a spoji vyšly ve stejném dokumentu čárkované
i linky kontrolních plátů a řez Zünd, které `rectangle()` kreslí do
pracovního dokumentu (oprava `TE.Draw.plainStroke`). **Nový dokument
(`documents.add()`) začíná čistý** — `[]`, BUTTENDCAP, MITERENDJOIN — i když je
v jiném dokumentu vybraná čárkovaná cesta; export do dočasného dokumentu se
tedy netýká.

### Large Canvas: všechno v bodech ×`scaleFactor`, PDF s `/UserUnit`

Stejná značka ve fyzicky stejném artboardu 300 × 300 mm — v normálním
dokumentu a v dokumentu se `scaleFactor` 10 (založen jako 6000 × 1000 mm, pak
`artboardRect` zmenšen na vnitřních 30 × 30 mm). PDF obou vykreslená vedle
sebe a prohlédnutá:

| zapsáno | normální | Large Canvas |
|---|---|---|
| průměr 8,5 pt (3 mm) | 3 mm | 30 mm |
| střed 7 mm od rohu, v bodech | 7 mm | 70 mm |
| tahy 1 a 3 pt | 1 a 3 pt | 10 a 30 pt |

Každá hodnota v bodech, kterou skript zapíše — pozice, rozměr i `strokeWidth` —
je fyzicky `scaleFactor`krát větší. Fyzické míry se musí dělit
`doc.scaleFactor`; `zund-summa-marks` a `tile-export` to dělají, grommet-marks
ne (review G1).

PDF uložené z takového dokumentu má MediaBox ve vnitřních jednotkách
(85,04 pt) a `/UserUnit 10.0`. `pdfinfo` hlásí nezvětšenou velikost 85 × 85 pt;
fyzickou velikost prozradí až `/UserUnit` (`grep -a /UserUnit soubor.pdf`).
`pdftoppm -scale-to` stránku vykreslí správně, takže normální a Large Canvas
výstup jde porovnat vedle sebe.

`exportFile(…, ExportType.PNG24, …)` z dokumentu Large Canvas nezapíše nic
a nehlásí chybu (naměřeno 2026-10-11, AI 30.8.2; měřítko 13,4 i 133 %, bez
ořezu artboardem). Náhled Large Canvasu proto přes PDF a `pdftoppm`.

### Geometrie cest

- `setEntirePath()` s posledním bodem shodným s prvním a `closed = true` nechá
  **5** `pathPoints` — Illustrator bod nesloučí. Segment nulové délky má
  nulovou tečnu a detekce rohů podle odchylky tečen ten roh nevidí
  (grommet-marks G6: 3 rohy ze 4).
- `pathItems.rectangle()` = 4 body. `pathItems.roundedRectangle()` = 8 bodů,
  rohy jsou hladké oblouky (detekce rohů jich najde 0) a první kotva leží na
  levé hraně na začátku levého dolního oblouku (200 × 100 mm, R 20: 80 mm od
  horní hrany).

### Rychlost a undo při tvorbě značek

- Skupina + 2 cesty (kruh s halem) **0,1 ms**, skupina + 6 cest (kruh a kříž
  s halem) **0,2 ms**; 200 kusů za sebou, bez `app.redraw()`. Tisíce objektů
  jsou otázka sekund.
- Odemknout vrstvu, vytvořit 8 značek, vrstvu zamknout, `app.redraw()` na konci:
  **jedno Zpět** vrátí značky i zámek. `app.redraw()` na úplném konci skriptu
  tedy prázdný krok nepřidá.

### Drobnosti

- `doc.layers.getByName()` hledá jen vrstvy nejvyšší úrovně; podvrstvu stejného
  jména nenajde a vyhodí výjimku.
- `app.coordinateSystem` přepnutý na ARTBOARD v jednom volání mostu byl
  v dalším volání zase DOCUMENT (bez otevřeného dokumentu). Že by nastavení
  přežívalo mezi skripty, se neprojevilo; s otevřeným dokumentem a přes
  Soubor › Skripty neměřeno.
- **Y roste nahoru v obou souřadnicových systémech** (naměřeno 2026-10-03,
  AI 30.8.2). `rectangle(80, 10, 50, 20)` na artboardu 200 × 100 pt:
  DOCUMENT `geometricBounds` `[10,80,60,60]`, artboard `[0,100,200,0]`;
  ARTBOARD `[10,-20,60,-40]`, artboard `[0,0,200,-100]`. ARTBOARD jen posouvá
  počátek do levého horního rohu artboardu — pod jeho horní hranou je Y
  záporné. Nic se nepřeklápí.
- ScriptUI: `edittext.text = null` zobrazí text „null", `undefined` text
  „undefined", bez výjimky. `parseFloat` z nich dá `NaN`.

## Relink umístěných PDF a předvolby importu (naměřeno 2026-09-27, AI 30.8.2)

Zdroj: code review batch-relink-export
([`reports/2026-09-27-code-review-batch-relink-export.md`](reports/2026-09-27-code-review-batch-relink-export.md)).
Stejný kontext jako předchozí sekce: `tools/ai-eval.sh`, vlastní dokumenty,
**běh přes Soubor › Skripty neměřen**. Illustrator mezitím povýšil na 30.8.2.

Testovací data: vícestránková PDF 100 × 70 mm s ořezovými značkami (MediaBox je
větší než TrimBox), každá strana jiné barvy a s vlastním číslem. Šablona má čtyři
pozice umístěné skriptem s ořezem TrimBox a stranami 1–4, dvě z nich v ořezové
masce. Výstupy jsou vyrenderované a prohlédnuté.

### `PlacedItem.pageNumber` neexistuje

`"pageNumber" in item` vrací `false` a `item.reflect.properties` ji nemá — ani
u pozic, které skript umístil s `PDFFileOptions.pageToOpen` 2–4. Kterou stranu PDF
pozice ukazuje, ze skriptu zjistit nejde. Úplný seznam vlastností `PlacedItem`:

```
file matrix boundingBox contentVariable typename uRL note layer locked hidden
selected position width height geometricBounds visibleBounds controlBounds name
uuid blendingMode opacity isIsolated artworkKnockout zOrderPosition
absoluteZOrderPosition editable sliced top left visibilityVariable tags
pixelAligned wrapped wrapOffset wrapInside parent
```

Typings ji nemají taky. `tools/typecheck.sh` ji nahlásí, jen když má proměnná typ.

### `relink()` zachová stranu i ořez pozice

| relink na | výsledek |
|---|---|
| PDF stejného formátu | každá pozice ukáže svou stranu, rozměr beze změny |
| totéž, `pageToOpen = 2` a `pDFCropToBox = PDFMEDIABOX` nastavené těsně před relinkem | beze změny — předvolby relink neovlivní |
| PDF s méně stranami (2 místo 4) | pozice pro chybějící strany ukážou **stranu 1**, bez chyby |
| PDF jiného formátu (TrimBox 110 × 60 mm) | pozice 107,16 × 58,45 mm, střed zachován, bez chyby |
| PDF 106 × 76 mm bez TrimBoxu (spadávka v ploše stránky) | 99,20 × 71,13 mm, spadávka uvnitř pozice, bez chyby |

Obě změny rozměru sedí na 0,01 mm s tímto popisem: Illustrator ponechá typ ořezu
(bez TrimBoxu tedy celou stránku) i střed pozice a novou stranu přeškáluje tak,
aby zůstala úhlopříčka pozice. Poměr stran nové strany zůstane přesný. Kdo po
relinku potřebuje jistotu rozměru, porovná `geometricBounds` před a po.

### Chybějící soubor, zámky a odebrání

| operace | výsledek |
|---|---|
| `item.file`, když propojený soubor chybí | hází „There is no file associated with this item" |
| `item.relink()` na takové pozici | projde, strana zachována |
| relink v zamčené vrstvě nejvyšší úrovně | „Target layer cannot be modified" |
| relink v zamčené podvrstvě (nadřazená vrstva odemčená) | „Target layer cannot be modified" |
| relink ve skryté vrstvě | „Target layer cannot be modified" |
| relink objektu s vlastním `locked = true` | projde, zámek zůstane |
| relink uvnitř zamčené ořezové skupiny | projde |
| `remove()` na PlacedItem, který je obsahem ořezové masky | projde; skupina s ořezovou cestou zůstane |
| `doc.placedItems` | všech 5 pozic včetně skryté vrstvy, zamčené podvrstvy a ořezové masky |
| `saveAs` do existujícího PDF (`DONTDISPLAYALERTS`) | přepíše bez dotazu |

Pořadí `doc.placedItems` po otevření neodpovídá pořadí vytvoření. Mezi sedmi
otevřeními téhož souboru bylo stejné; obecně to prokázané není.

### Otevření dokumentu i relink přepisují předvolbu importu PDF

`app.preferences.PDFFileOptions` je globální předvolba pro Otevřít a Umístit PDF.

| krok | `pageToOpen` | `pDFCropToBox` |
|---|---|---|
| nastaveno | 1 | PDFBOUNDINGBOX |
| `app.open()` šablony s propojenými PDF | 3 | PDFTRIMBOX |
| relink čtyř pozic se stranami 3, 2, 4, 1 | 3 → 2 → 4 → 1 | PDFTRIMBOX |
| `saveAs` do PDF, `close()` | beze změny | beze změny |

Po skriptu tedy zůstane taková, jakou měl poslední načtený link. Jestli to ovlivní
i Umístit s dialogem možností importu, neměřeno. Vlastnost se jmenuje
`pDFCropToBox`; `pDFCropBounds` neexistuje a čte se bez chyby jako `undefined`.

### Nové umístění bere ořez z předvolby, `duplicate()` ho drží (naměřeno 2026-10-10, AI 30.8.2)

PDF s TrimBoxem 210 × 98 mm a BleedBoxem i MediaBoxem 214 × 102 mm:

| grafika | rozměr |
|---|---|
| `placedItems.add()` + `file`, předvolba PDFBLEEDBOX | 214 × 102 mm |
| totéž v jiném dokumentu, předvolba PDFTRIMBOX | 210 × 98 mm |
| totéž, předvolba PDFMEDIABOX | 214 × 102 mm |
| `duplicate()` první pozice do jiného dokumentu (`layers[0]`) | 214 × 102 mm, `PlacedItem` |

Skript, který grafiku do jiného dokumentu umisťuje znovu ze souboru, dostane
ořez podle toho, co v předvolbě zrovna je — po otevření jiné zakázky třeba
TrimBox. Kopie pozice přes `duplicate()` ořez drží. Stranu tím ověřit nešlo
(`pageNumber` neexistuje), ale `pageToOpen` větší než počet stran
jednostránkového PDF umístění nerozbije: se stranou 2 i 4 prošel celý export
plátu bez chyby.

Kopie přes `duplicate()` **dědí `locked` i `hidden`** pozice. Zamčenou kopii
`resize()` přesto změní. Kopie z dokumentu **Large Canvas** do běžného nese
obsah ve vnitřních jednotkách a PDF ho zapíše s transformací ×100 místo ×10
u nového umístění. Výsledný rozměr se shoduje na 1e-7 a rendery se liší jen
vlasovými švy vyhlazování na styku ploch, raz u jednoho, raz u druhého
(pdftoppm, 150 dpi v rohu plátu 2 m od počátku: text, hrany i linka na
stejných pixelech).

### Drobnosti

- `new Folder("")` i `new File("")` mají `fsName` `/tmp00000001` a
  `exists === false`. `Folder.current` je `/`.
- `app.system` neexistuje (`typeof` → `undefined`). Shell ze skriptu spustit nejde.
- Binární čtení (`encoding = "binary"`, `read()`) 8 MB souboru trvá 17 ms. Dva
  průchody `indexOf` + `charAt` přes takový řetězec 25 ms.
- S presetem `[Tisková kvalita]` nemá PDF dokumentu se skrytou vrstvou
  `/OCProperties`. Jiné presety neměřeny; srovnej „Skrytá vrstva jde do PDF jako
  vypnutá vrstva" výš.
- Názvy PDF presetů v české instalaci, v pořadí `app.PDFPresetsList`:
  `[Výchozí Illustratoru]`, `[Kvalitní tisk]`, `[Nejmenší velikost souboru]`,
  `[Nejmenší velikost souboru (PDF 1.6)]`, `[PDF/X-1a:2001]`, `[PDF/X-3:2002]`,
  `[PDF/X-4:2008]`, `[Tisková kvalita]`. Podle pořadí odpovídají anglickým
  High Quality Print (druhý) a Press Quality (poslední); EN instalace neměřena.



### Soubory, složky a neuložený dokument (naměřeno 2026-11-12 a 2026-11-15, AI 31.0.0)

Sonda `batch-relink-export/tests/probes/inspect_template.jsx` a `tools/ai-eval.sh`,
vlastní dokumenty, Illustrator bez otevřených dokumentů.

- **`fullName` nikdy neuloženého dokumentu nevyhodí.** Vrátí `File` s `fsName`
  `/Bez názvu -1` a `exists === false`. Neuložený dokument se pozná podle `exists`,
  ne podle výjimky (skill handling-adobe-files to dřív popisoval jako výjimku).
- **`new Folder(cesta k souboru)` je `Folder`, který existuje.** `instanceof Folder`
  je `true`, `exists` `true` a `getFiles()` vrátí prázdné pole bez chyby. Funkční tvar
  bez `new`, `Folder(cesta k souboru)`, vrátí `File`; `File(cesta ke složce)` vrátí
  `Folder`. Složku od souboru proto rozliší `Folder(cesta) instanceof Folder`.
- `fsName` odstraní koncové lomítko: `new Folder("/a/b/").fsName` je `/a/b`.
- `doc.placedItems` vrací naposledy umístěnou pozici první (pořadí vrstvení).
- **Cesty z Illustratoru jsou rozložené (NFD), cesty ze `Folder.getFiles`
  ne vždy** (naměřeno 2026-11-15). `PlacedItem.file.fsName` po umístění i po
  `relink()` a `Document.fullName.fsName` vracejí název s diakritikou vždy
  v NFD („C“ + háček). `Folder.getFiles()` a text napsaný do pole vracejí tvar
  uložený na disku; soubor pojmenovaný v Terminálu nebo převzatý z Windows ho
  má složený (NFC). Porovnání `===` dvou cest k témuž souboru pak vyjde
  `false`. `app.open()` na NFC cestu už otevřeného dokumentu otevře **druhou
  kopii** místo vrácení otevřené instance. Soubory rozdělené v Acrobatu jsou
  v NFD.
- Otevření dočasné kopie šablony (`app.open` na jiný soubor) a její zavření bez
  uložení nechá aktivním dokument, který byl aktivní předtím, a otevřený originál
  nezmění, i když má neuložené změny.

---

## Kódování zdroje a živé kolekce (naměřeno 2026-09-27, AI 30.8.2)

Zdroj: úklid dokumentace. Kódování přes `$.evalFile` a přes AppleScript
`do javascript` se souborem, kolekce přes `tools/ai-eval.sh` ve vlastním
dočasném dokumentu. Locale `cs_CZ`.

### Čeština se přečte i bez BOM

Soubor s řádkem `var s = "čřž";`, jednou jako UTF-8 s BOM, jednou bez něj.
Výsledek je délka řetězce a kódy prvních dvou znaků (`č` = 269, `ř` = 345):

| načtení | s BOM | bez BOM |
|---|---|---|
| `$.evalFile(file)` | `3:269:345` | `3:269:345` |
| `do javascript (POSIX file …)` | `3:269:345` | `3:269:345` |

Komentáře v `tools/build.sh` u GM, ZSM a tile-exportu tvrdily, že BOM je pro
Illustrator nutný, a totéž psala `zund-summa-marks/docs/architecture.md`.
V AI 30.8.2 to neplatí. Zdrojové soubory v `src/` BOM nemají, dist ho dostane
od buildu. Běh z menu Soubor › Skripty a starší verze (skripty cílí na CC 2020+)
změřené nejsou, proto BOM v distu zůstává jako pojistka.

### Dopředná smyčka nad živou kolekcí přeskakuje

Čtyři cesty ve vrstvě a smyčka
`for (i = 0; i < src.pathItems.length; i++) src.pathItems[i].move(dst, …)`:
přesunuly se **2 ze 4**. Kolekce se po každém `move` přečísluje a index přeskočí
následující prvek. Zbylé dvě cesty, zkopírované předem do pole, se přesunuly
obě. Kolekce na úrovni dokumentu se navíc aktualizují až po `app.redraw()`
(viz „Kolekce na úrovni dokumentu…" výš).

## Velká pole a řetězce s NUL (naměřeno 2026-09-28, AI 30.8.2)

Zdroj: opravy z review batch-relink-export — dekodér Flate pro počet stran PDF
(`batch-relink-export/src/pdf.js`, nález B3). Kontext: `tools/ai-eval.sh`, bez
dokumentu.

### Velká pole zpomalují kvadraticky

Čas v ms pro n zápisů nebo čtení:

| operace | n = 10 000 | n = 40 000 |
|---|---|---|
| `a.push(x)` | 96 | 1 582 |
| `a[i] = x` do rostoucího pole | 37 | 1 232 |
| `a[i] = x` do `new Array(n)` | 34 | 641 |
| `a[i & 32767] = x` do pole 32 768 prvků | 40 | 908 |
| `s += znak` | 10 | 147 |
| pole jednoznakových řetězců, `join("")` | 186 | 3 437 |
| bloky po 4 096 znacích, každý `join("")` | 80 | 253 |
| `s.charCodeAt(i)` | 10 | 42 |

Čtyřikrát víc prvků stojí u pole šestnáctkrát víc času. Zpomaluje i předem
alokované pole a pole pevné velikosti, takže cena roste s velikostí pole, ne
s počtem zápisů. Lineárně se chovají jen malá pole spojovaná do řetězců
a `charCodeAt`. `String.fromCharCode.apply(null, pole)` se 4 096 prvky funguje,
ale jedno volání trvá ~84 ms.

V praxi: první dekodér držel výstup jako jedno pole čísel a 102 kB textu
rozbaloval **147 s** — Illustrator mezitím nereagoval. S výstupem v blocích po
4 096 znacích a oknem zpětných odkazů jako řetězcem totéž trvá 0,75 s. V cyklech
přes tisíce prvků drž pole do ~4 096 položek a výsledek skládej po blocích.

### `charAt` vrací pro znak NUL prázdný řetězec

```
var s = "a" + String.fromCharCode(0) + "b";
s.length             → 3
s.charCodeAt(1)      → 0
s.charAt(1).length   → 0      ← "" místo znaku NUL
```

Spojování řetězců, `join`, `substring` i `String.fromCharCode` NUL zachovají.
Binární data z `File.read()` (kódování `BINARY`) nuly obsahují — bajty z nich
ber přes `charCodeAt` a tabulku jednoznakových řetězců, nikdy přes `charAt`.
Dekodér, který bral bajty přes `charAt`, ztratil přesně nulové bajty: z 20 000
náhodných bajtů vrátil 19 925.

## Paleta a klávesnice během běhu skriptu (naměřeno 2026-09-28, AI 30.8.2)

Zdroj: ruční test batch-relink-export — tlačítko Zastavit v paletě průběhu
nereagovalo. Sonda: `Window("palette")` s tlačítkem, smyčka 4 × 9 s
s prací po 200 ms, člověk během každé fáze opakovaně klikal.

| co smyčka dělala mezi kroky | kliknutí na tlačítko |
|---|---|
| `win.update()` | nedošlo |
| `win.update()` + `$.sleep(30)` | nedošlo |
| `win.update()` + `app.redraw()` | nedošlo |

Illustrator paletě během běhu skriptu kliknutí nepředá; `update()` okno jen
překreslí. Tlačítko „Storno/Zastavit" v paletě průběhu tak nemůže fungovat,
dokud zpracování běží synchronně v jednom skriptu.

**Klávesnice jde číst.** Ve čtvrté fázi smyčka četla
`ScriptUI.environment.keyboardState` a zachytila podržený Esc
(`keyName === "Escape"`) i Shift (`shiftKey`). Zastavení dávky se dá postavit na
podržené klávese kontrolované mezi kroky (batch-relink-export to tak dělá).
Jestli Esc stisknutý během `saveAs` přeruší i samotné ukládání, neměřeno.

### Illustrator 2027: `keyName` drženou klávesu nepojmenuje (naměřeno 2026-11-15, AI 31.0.0, macOS 27.2)

Zastavení dávky podrženým Esc (výš, měřeno v AI 30.8.2) v Illustratoru 31.0.0 na
macOS 27.2 nefunguje. Čtyři sondy spuštěné uživatelem přes Soubor › Skripty, paleta
jako v `shared/lib/progress.js`, čtení po 100 ms se `w.update()` a `$.sleep(100)`:

| co obsluha držela | `keyboardState.keyName` | modifikátory |
|---|---|---|
| nic | `"A"` (řetězec, kód 65), pokaždé | vše `false` |
| Esc, Return, Backspace, šipky, mezerník | `undefined`, pokaždé (30 z 30) | vše `false` |
| Shift / Option / Control | `"A"` | `shiftKey` / `altKey` / `ctrlKey` `true` (30 z 30) |

- Stejné s českým rozložením i s ABC — rozložení klávesnice příčinou není.
- Že je dole běžná klávesa, skript pozná (`undefined` místo `"A"`), ale ne kterou.
  `"A"` v klidu odpovídá kódu klávesy 0 na Macu (klávesa A). Vypadá to na rozbitý
  převod kódu klávesy na jméno; jestli v Illustratoru 2027, nebo v macOS 27.2,
  rozlišit nešlo (Illustrator 2026 byl odinstalovaný, macOS 27.2 přišel 2026-10-29,
  Illustrator 2027 2026-11-07).
- Posluchač `keydown` na paletě během běhu skriptu nedostal ani jednu událost
  (15 kláves). Krátký stisk ani dvojstisk zachytit nejde, jen stav klávesy
  v okamžiku čtení.
- Po `app.open()` dokumentu je `palette.active` `false`; čtení stavu to neovlivnilo.
- **Záleží na tom, která aplikace je vpředu** (tři běhy sondy
  `sonda-esc-overeni.jsx`, 2026-11-15). Když je vpředu jiná aplikace a obsluha
  drží Esc v ní, `keyName` je správně `"Escape"` (59 z 60, 60 z 60). Když je
  vpředu Illustrator, drženou klávesu nepojmenuje. V klidu s otevíraným
  dokumentem dal jednou `"A"` (24 z 24) a jednou `undefined` (24 z 24) —
  `undefined` tedy neznamená spolehlivě „klávesa dole“ a jako náhradu Esc ho
  použít nejde. Control je čitelný i z jiné aplikace (`ctrlKey` 58 z 60).

## Text: zápis, zámky, přetečení, výběr (naměřeno 2026-10-28 a 2026-10-29, AI 30.8.2)

Zdroj: rešerše [`reports/2026-10-28-text-chain-research.md`](reports/2026-10-28-text-chain-research.md) (sondy P1 až P6, 2026-10-28) a sonda `batch-text-edit/tests/probes/probe_dom.jsx` (Batch Text Edit, Task 8, 2026-10-29). Vše přes `tools/ai-eval.sh` ve vlastních dokumentech, **běh přes Soubor › Skripty neměřen**. „Znovu 2026-10-29“ znamená přeměřeno sondou Task 8.

### Zápis do textu: úsek, ne `contents =` (rešerše T1 až T9)

Text „SNB CZ 001“, „SNB“ červeně 20 pt, zbytek černě 12 pt.

| operace | výsledek |
|---|---|
| `tf.contents = "SNB SK 002"` | **celý text červeně 20 pt**, tedy formát prvního znaku |
| `r = tf.characters[4]; r.length = 2; r.contents = "SK"` | SK černě 12 pt, zbytek beze změny |
| úsek „001“ → „0123“ (delší) | nové znaky převezmou formát úseku |
| úsek přes hranici formátů → nový text | celá náhrada ve formátu **prvního** znaku úseku |
| `tf.insertionPoints[7].characters.add("#")` | formát znaku **před** místem, na pozici 0 formát znaku za ním |
| `range.remove()` i `range.contents = ""` | smaže, okolí beze změny |
| text vyprázdněný na `""`, pak `contents = "ABC"` | formát bývalého prvního znaku |
| `range.changeCaseTo(CaseChangeType.UPPERCASE \| LOWERCASE \| TITLECASE \| SENTENCECASE)` | formát zůstane |

Kdo mění obsah, píše přes úsek. `tf.contents =` smí jen tam, kde se přepisuje celý text a formát prvního znaku vyhovuje. `changeCaseTo` dělá plné mapování Unicode (`straße` → `STRASSE`, mění délku) a úsek bere jako samostatný text; vlastní `toUpperCase`/`toLowerCase` enginu dělají jen jednoduché mapování (`ß` zůstane `ß`). Podrobně `batch-text-edit/docs/findings.md`, oddíl changeCaseTo.

### `characterOffset` čte od 1, zapisuje od 0 (rešerše T2b)

`characters[4].characterOffset` vrátí 5. Zápis `characterOffset = 7` ukázal na znak s indexem 7 od nuly. Nepoužívat.

### Konec odstavce, měkký zlom, speciální znaky (rešerše T7, M4)

Konec odstavce je `\r`. Zapsané `\n` i `\r\n` se uloží jako jediné `\r`. Měkký zlom (Shift+Enter) je znak U+0003 a `paragraphs` ho počítá jako nový odstavec (jedno `\r` a jedno U+0003 dávají 3 odstavce). Tabulátor, pomlčka, NBSP, tenká mezera a měkké dělení projdou zápisem i čtením beze změny. `words` dělí jen podle mezer. Index v řetězci `contents` odpovídá indexu v `characters`, `\r` i U+0003 jsou znaky. Mimo BMP (emoji) neověřeno.

### Zámky a skrytí: zápis projde, `editable` ne (rešerše S1, S2; znovu 2026-10-29)

Zápis `contents`, náhrada úseku i `changeCaseTo` **projdou** do textu zamčeného, skrytého, v zamčené nebo skryté skupině a na zamčené nebo skryté vrstvě. DOM zámky nehlídá. `editable` je jediný test, který stav zahrnuje:

| text | `editable` |
|---|---|
| volný, v ořezové skupině, ve vnořené skupině | true |
| zamčený sám, skrytý sám | false |
| v zamčené skupině, ve skryté skupině | false |
| na zamčené vrstvě, na skryté vrstvě | false |
| na zamčené podvrstvě (rodič odemčený), na skryté podvrstvě | false |
| na odemčené podvrstvě zamčené vrstvy | false |

`tf.locked` a `tf.hidden` odrážejí jen vlastní příznak objektu. U zděděného stavu jsou obě `false`, takže zděděný zámek ukáže jen `editable`. To není rozpor s oddílem „Skrytá vrstva je pro zápis zamčená“: tam selhává **vytvoření** a **přesun** objektu, změna obsahu existujícího textu zámky ignoruje.

### Přetečení textu: součet řádků nestačí, `lines` neobsahují konec řádku (znovu 2026-10-29)

Vlastnost pro přetečení není. Odstavcový text drží v `contents` a v `characters` celý text včetně skryté části, `lines` jsou jen viditelné řádky (0 řádků, když se nevejde žádný). **`lines[i].characters.length` nezahrnuje zakončení řádku, tedy `\r` ani U+0003.** Pravidlo „součet délek řádků < `characters.length`“ (rešerše §7.2) proto hlásí přetečení u každého textu s koncem odstavce nebo měkkým zlomem, i když se vejde (`ab\rcd`: součet 4, celkem 5; `ab\r`: 2 / 3; `\r`: 0 / 1; zalomený text + `\r`: 79 / 80). Zalomení mezerou nic neztrácí (mezera zůstane v řádku). Přesné pravidlo:

```
p = 0
pro každý řádek: p += lines[i].characters.length
                 když contents.charAt(p) je "\r" nebo U+0003: p += 1
přetečení  =  p < characters.length
```

Na 18 textech, které se vejdou, 0 falešných poplachů, 7 ze 7 přetečení zachyceno. Přesné vejití (výška rámečku po 1 pt): verdikt se překlopí jednou (1 řádek od 9 pt, 2 od 23, 3 od 38, 4 od 52, 5 od 67) a zůstane, bez posunu o jedna. Bodový text nikdy nepřetéká (6 případů). Text na cestě: stejné pravidlo funguje (18 viditelných ze 240).

### Navázané rámečky (rešerše T13; znovu 2026-10-29)

`contents`, `characters.length` a `textRange.length` vrací u rámečku ve vláknu jen jeho část. Rámeček vlákna se pozná `tf.story.textFrames.length > 1`: nenavázaný area text 1, bodový text 1, text na cestě 1, dvojice 2 a 2, trojice 3, 3, 3 (i když je druhý rámeček prázdný). **`nextFrame` u area textu není nikdy `null`**: u nenavázaného a u posledního rámečku vrací rámeček samotný (`nextFrame === tf`). `previousFrame` je `null` u prvního a u nenavázaného. U bodového textu obě vlastnosti hází „The requested property is not available for this type of text frame.“ `story` nemá `uuid` a `a.story === b.story` je `false` (různé wrappery), vlákno se seskupí podle `tf.story.textFrames[0].uuid`. Vlákno vytvoří `layer.textFrames.areaText(path, TextOrientation.HORIZONTAL, baseFrame, true)`. Po navázání měl příběh méně znaků, než se přiřadilo (62 a 124 místo 144), proč, neměřeno.

### `uuid` na objektech a textu (znovu 2026-10-29)

`uuid` je `string` na GroupItem, PathItem, CompoundPathItem, TextFrame i na podcestách compound path. Hodnoty jsou malá desítková čísla v pořadí vzniku (`"473"`, `"474"`, …). Dvě čtení se rovnají a hodnota se nezmění po `app.redraw()`, `translate()`, zápisu úseku ani `tf.contents =`. Znovu vzatý wrapper (`layer.groupItems[0]`, `child.parent`, `doc.textFrames[k]`) má stejný `uuid` a `===` vrací `true`. Duplikát (`duplicate()`) i jeho děti dostanou nové `uuid`. V jednom dokumentu se žádné neopakuje (12 objektů). Číslování není globální: ve dvou dokumentech v samostatných bězích začínalo u 473, takže `uuid` platí jen v jednom dokumentu a jednom běhu. Přes uložení a znovuotevření neměřeno. Čtení 400× pod 1 ms (rešerše).

### Meze maskované skupiny (znovu 2026-10-29)

`group.geometricBounds` i `visibleBounds` ořezové skupiny jsou meze **obsahu**, ne masky (obsah 500×500, maska 200×200: `[50,700,550,200]`). Masku nese dítě s `clipping === true`:

- Maska z cesty: `PathItem` s `clipping === true`, v testu `pageItems[0]`. Meze masky jsou jeho `geometricBounds`.
- Maska z compound path (DOM ji nevytvoří, jen `executeMenuCommand("makeMask")`): dítě je `CompoundPathItem`, jehož vlastní `clipping` je `undefined`, a příznak nesou podcesty. **`pathItems[0]` nemusí být vnější obrys, v testu to byla díra** (`[550,550,650,450]` proti vnějšku `[500,600,700,400]`). Meze masky jsou `geometricBounds` samotné compound path, rovnají se sjednocení podcest. Detekce: `pathItems.length > 0 && pathItems[0].clipping === true`.

Navazuje na oddíl „Maska z compound path“ výš.

### Meze prázdného textu (znovu 2026-10-29)

Bodový text bez viditelného znaku je svislá štěrbina s nulovou šířkou: `""` má šířku 0 a výšku 13,04 pt, `"\r"` i samotný U+0003 šířku 0 a výšku 27,44 pt, s platnou pozicí (ne NaN). Mezera dá šířku 2,54 pt, tři mezery 7,63 pt, „a“ 5,78 pt. Area text má vždy meze rámečku, i prázdný. Prázdné texty zůstávají v `doc.textFrames`.

### `doc.textFrames`, pořadí a výběr (rešerše S1 až S7, M1)

- `doc.textFrames` je seřazený odpředu dozadu (nejvyšší vrstva první), `absoluteZOrderPosition` roste dopředu. `layer.textFrames` vrací jen přímé potomky. Text v symbolu v `doc.textFrames` není, dostupný je až po `symbolItem.breakLink()`.
- `doc.textFrames` se **nezpožďuje** do `app.redraw()` (3 nové texty hned vidět), na rozdíl od `doc.pathItems` výš. Proč se liší, neměřeno.
- `selection` je seřazený odpředu dozadu. Vybraná celá skupina se hlásí jako `GroupItem`. **Když je ve skupině vybrané všechno, hlásí se skupina:** vybraný jediný text ve vnořené skupině G2 › G3 se v `selection` objevil jako `G2`. Text vybraný přímo je `TextFrame`.
- `doc.selectObjectsOnActiveArtboard()` vybere objekty nejvyšší úrovně (skupinu jako skupinu), i ty jen napůl na artboardu, a vynechá zamčené a skryté. Mění výběr uživatele.
- Skriptem vybraný úsek textu se v `selection` hlásí jako `[TextFrame]` (M2). **Když je uživatel v textu (editační režim), `selection` není pole, ale jediný objekt `TextRange`** (naměřeno 2026-10-29 s uživatelem, `batch-text-edit/tests/probes/probe_cursor_selection.jsx`): kurzor bez označení `length` 0 a `contents` „“, označené 3 znaky `length` 3, Cmd+A celý text; `parent` je `Story`, čtení nehází. Text vybraný jako objekt je pole `[TextFrame]`. Editační režim tedy pozná `selection.typename === "TextRange"`. Spuštění přes Soubor › Skripty, které může editační režim ukončit, neměřeno.

### Regulární výrazy a řetězce v enginu (rešerše §7.4, P1; Batch Text Edit Task 5)

- Příznaky `g`, `i`, `m` ano, `y`, `u`, `s` = chyba syntaxe. Lookahead funguje. **Lookbehind `(?<=)` a pojmenovaná skupina `(?<n>)` projdou bez chyby a nic nenajdou.** Vzor s `(?<` odmítnout.
- **`.` chytá `\r`** (specifikace ne), takže `.+` přeteče přes odstavce. `^` s `m` na `\r` funguje. `\s` chytá NBSP, U+0003 ne.
- **`\w` a `\b` češtinu neznají:** `č` není `\w`, `\bau\b` najde „au“ uvnitř „čau“. Celá slova jen vlastní hranicí. `/č/i` najde Č.
- `$1`, `$&`, `` $` ``, `$'`, `$$` a funkce jako náhrada fungují. Callback `replace` dostane `arguments` podle ES3 (shoda, skupiny, pozice, celý řetězec). Nezúčastněná skupina je `undefined`, ne `""`. Neplatný vzor hodí `SyntaxError` s lokalizovanou zprávou, testovat `e.name`.
- `toUpperCase` a `toLowerCase` zvládnou českou abecedu, `ß` zůstane `ß`. `sort` i `localeCompare` řadí po kódech (c, d, h, č). `normalize` neexistuje.
- `(2.5).toFixed(0)` je „2“ (specifikace „3“), čísla formátovat celočíselně. `/a/g.test` dvakrát dá true, true (specifikace true, false), nespoléhat na `lastIndex`. `"ab".replace(/x*/g, "-")` dá „-a-b“.

### ScriptUI: `ListItem.checked`, `stack` (rešerše P5)

`ListItem.checked` jde nastavit i číst, před nastavením je `undefined`, ne `false`. Jak zaškrtnutí vypadá a zda ho klik přepne, neověřeno (ruční test). Skupina s `orientation = "stack"` má výšku nejvyššího editoru, přepnutí `visible` výšku okna nezmění. Programový výběr v `listbox` (`lb.selection = 1`) spustí `onChange`.
