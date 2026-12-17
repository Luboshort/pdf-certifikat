# PDF certifikát

**Čeština** | [English](README.en.md)

Kontrola a převod tiskových PDF do **PDF/X-1a, X-3 a X-4** pro tiskové podmínky FOGRA (výchozí FOGRA39)
a Euroscale Coated v2.
Hlídá krytí barvy, rozlišení obrázků, písma, linky, přetisk, spadávku, čistý formát podle názvu souboru,
přímé barvy a strukturu PDF/X. Ke každému souboru vytvoří certifikát tiskové kontroly – volitelně ověřený
v Adobe Acrobat Pro a elektronicky podepsaný.

---

## Požadavky

- Mac s procesorem **Apple Silicon** (M1 a novější)
- **macOS 14** nebo novější
- Volitelně **Adobe Acrobat Pro** – pro závěrečné ověření v Preflightu
- Nic dalšího (Python, Ghostscript ani Homebrew) instalovat nemusíte, vše je součástí aplikace

## Instalace

Otevřete **Terminál** (Aplikace › Utility › Terminál), vložte tento příkaz a stiskněte Enter:

```
curl -fsSL https://raw.githubusercontent.com/Luboshort/pdf-certifikat/main/install.sh | bash
```

Příkaz stáhne nejnovější celou aplikaci (asi 160 MB), nainstaluje ji a spustí. Instaluje do složky
**Aplikace**; když do ní nemáte práva (např. firemní počítač), tak do **Aplikací uživatele**
(`~/Applications`). Stejným příkazem lze aplikaci kdykoli přeinstalovat.

<details>
<summary>Ruční instalace bez Terminálu (alternativa)</summary>

1. Stáhněte **[PDFCertifikat-macOS.zip](https://github.com/Luboshort/pdf-certifikat/releases/download/aplikace/PDFCertifikat-macOS.zip)**
   (soubory `PDFCertifikat-update-…` u jednotlivých verzí nestahujte, slouží jen pro aktualizace).
2. Rozbalte jej a aplikaci **PDF certifikát** přetáhněte do **Aplikací** nebo **Aplikací uživatele**.
3. V Terminálu jednou zrušte karanténu – podle toho, kam jste aplikaci dali:

   ```
   xattr -dr com.apple.quarantine "/Applications/PDF certifikát.app"
   xattr -dr com.apple.quarantine ~/Applications/"PDF certifikát.app"
   ```

   Aplikace není podepsaná certifikátem Apple; bez tohoto kroku ji macOS nespustí nebo se při prvním
   spuštění dlouho kontroluje (ikona jen skáče v Docku).
4. Spusťte **PDF certifikát**.

</details>

> Pokud macOS přesto spuštění zablokuje: **Nastavení systému › Soukromí a zabezpečení**, dole
> u hlášení o PDF certifikátu klikněte **Přesto otevřít**.

## Aktualizace

Aplikace po každém spuštění sama zkontroluje, zda je k dispozici nová verze. Pokud ano, nabídne ji
s popisem změn – stačí kliknout **Aktualizovat**. Aplikace novou verzi stáhne, zavře se a za několik
sekund se sama otevře v nové verzi. Nastavení, předvolby a heslo podpisu zůstanou.

Ruční kontrola: menu **PDF certifikát › Zkontrolovat aktualizace…**

## Použití v kostce

1. Vlevo nahoře zvolte **předvolbu** (např. *Default X-1a FOGRA39* nebo *GWG Archový ofset CMYK*).
2. **Přetáhněte PDF** (nebo celou složku) do okna.
3. Po kontrole uvidíte výsledek **Vyhovuje / Vyhovuje s varováním / Nevyhovuje**, seznam nálezů
   a náhled místa nálezu – kompozit, jednotlivé separace, mapu krytí a žlutě vyznačená místa s přetiskem.
4. Do složky **`<název souboru>_certification`** vedle originálu se uloží výsledné **PDF/X**
   a **certifikát** v jazyce aplikace. Protokol a náhledy jsou k dispozici jen během práce s aplikací.

Podrobné nastavení (limity kontroly, převod barev, ukládání, podpis, Acrobat) otevřete tlačítkem
**Upravit…** v levém panelu nebo v menu **PDF certifikát › Nastavení…** (⌘,).

Jazyk aplikace přepnete v horní liště okna vlevo, vedle názvu aplikace (**CZ | EN**).

### Fronta a předvolby podle názvu souboru

Nad seznamem PDF je ovládání fronty:

- **Spustit ihned** – zapnuto: každé přidané PDF se hned zpracuje s aktuální předvolbou.
  Vypnuto: nic se nespouští samo – ke každému PDF se předvybere předvolba podle názvu souboru
  a soubor čeká na spuštění.
- **▶ u souboru** (vedle předvolby) – spustí jen tento soubor; běží-li jiný, přijde na řadu hned po něm.
  Funguje i u už zpracovaného souboru – změňte předvolbu a ▶ jej zpracuje znovu.
- **Spustit vše** (velké tlačítko ▶) – zpracuje všechny čekající soubory, i zrušené. Když je vše hotové,
  zpracuje znovu všechny soubory (např. po změně nastavení nebo jazyka).
- **Pauza** – pozastaví zpracovávaný soubor a další nezačne; dalším stiskem pokračuje.
- **Stop** – ukončí zpracovávaný soubor a zruší zbytek fronty.

Vedle názvu každého PDF je **předvolba**, se kterou se soubor zpracuje. Kliknutím ji změníte (soubor se tím
nespouští). Barva ukazuje shodu názvu předvolby s názvem souboru – podíl shodných znaků z delšího
z obou názvů:

| Barva | Shoda | Příklad pro předvolbu *test* |
|---|---|---|
| 🟢 zelená | 95 % a víc | *test.pdf* |
| 🟠 oranžová | 50–95 % | *test 96.pdf* (67 %) |
| 🔴 červená | 30–50 % | *test 96x36.pdf* (44 %) |
| ⚪ šedá | pod 30 % – bez shody, použije se aktuální předvolba | *obal.pdf* |
| 🔵 modrá | vybráno ručně | |

Velikost písmen, diakritika a oddělovače (mezery, `_`, `-`) se při porovnání nerozlišují, na pořadí slov
nezáleží. Nabídka předvoleb u souboru ukazuje u každé předvolby procento shody.

**Upravit předvolbu…** (pravým tlačítkem na souboru nebo v nabídce předvolby u souboru) otevře nastavení
předvolby v levém panelu (i okno **Upravit…** pak upravuje totéž):

- **Hotovo – jen pro tato PDF** – úprava platí jen pro vybraná PDF; u předvolby se objeví *upraveno* a tužka.
  Předvolba zůstane beze změny. Výběrem jiné předvolby u souboru se úprava zruší.
- **Uložit do „…“** – předvolba se uloží a změní se pro všechna PDF, která ji mají zvolenou
  (PDF s vlastní úpravou si ji ponechají).
- **Uložit jako novou…** – vznikne nová předvolba a vybraná PDF ji dostanou.
- **Zrušit** – úpravy se zahodí.

**Výběr a mazání:** ⌘-klik přidá soubor do výběru, ⇧-klik vybere rozsah. Koš v liště (nebo ⌫) smaže
z fronty vybrané soubory, bez výběru celou frontu – vždy s potvrzením. Soubory na disku ani výsledky
se nemažou. Hranici mezi panely posunete tažením úchytu mezi nimi (dvojklik vrátí výchozí šířky); celý
název souboru se ukáže i po najetí myší.

### Načtení a export předvoleb

Předvolby lze přenášet mezi počítači jako soubory **`.pdfcpreset`**:

- **Export** – menu **⋯** u předvolby nebo **Soubor › Exportovat předvolbu…** (⇧⌘E). Název souboru je
  názvem předvolby. Lze exportovat i všechny vlastní předvolby najednou.
- **Načtení** – **Soubor › Načíst předvolbu…** (⇧⌘I), nebo soubor **přetáhněte kamkoli do okna** aplikace
  (i na ikonu v Docku). Předvolba se uloží mezi ostatní; stejnojmenná vlastní předvolba se nahradí.
- **Zobrazit předvolby** – menu **⋯** nebo **Soubor › Zobrazit předvolby** (⇧⌘P) otevře ve Finderu složku
  `~/Library/Application Support/PDFXCert/Předvolby`. Každá vlastní předvolba je v ní jeden soubor `.pdfcpreset`
  a **název souboru je název předvolby**. Ve Finderu můžete předvolby **mazat** (smazat soubor), **přidávat**
  (přetáhnout soubor do složky) i **přejmenovávat** – aplikace změny hned načte. Soubor s více předvolbami
  (export všech) se po vložení do složky rozdělí na samostatné soubory. Vestavěné předvolby ve složce nejsou.
  Předvolba smazaná v aplikaci jde do Koše.
- Digitální ID a heslo podpisu se nikdy neexportují. Cesty, které na jiném Macu neexistují (vlastní ICC profil,
  výstupní složka), se při načtení nahradí výchozími.

### Předvolby z tabulky (i s pomocí Claude)

Menu **⋯ › Exportovat podklady pro tabulku předvoleb…** vytvoří složku se třemi soubory:
`podklady.json` (popis všech položek předvolby **této verze** aplikace – klíče, typy, rozsahy, povolené
hodnoty, tiskové podmínky), skript `make_presets.py` a návod `NAVOD.md`.

- **S Claude:** do nové konverzace přiložte tabulku (např. tiskárny s odkazy na jejich specifikace PDF)
  a tyto tři soubory. Claude podle návodu projde odkazy, připraví kontrolní tabulku se zdroji a po
  odsouhlasení vytvoří předvolby.
- **Bez AI:** `python3 make_presets.py tabulka.xlsx --schema podklady.json` (prázdnou šablonu vytvoří
  `--template sablona.xlsx`).
- Výsledný `_vsechny_predvolby.pdfcpreset` přetáhněte do okna aplikace – načtou se všechny předvolby.
- **Po aktualizaci aplikace** podklady exportujte znovu – budou obsahovat i nové položky. Dříve
  vytvořené předvolby zůstávají platné (chybějící položky dostanou výchozí hodnotu).

### Výstupní záměr a kontrola ICC profilu

V levém panelu je karta **Výstupní záměr** s nabídkou **ICC profil**:

- **Tiskové podmínky** (FOGRA39, FOGRA51…) – kontroluje se podmínka: projde PDF s jakýmkoli profilem
  téže podmínky (např. ISO Coated v2 i Coated FOGRA39).
- **Profily v tomto Macu** – všechny CMYK profily nainstalované v ColorSync a ve složkách Adobe
  (`/Library/Application Support/Adobe/Color/Profiles` i `Recommended`), nebo **Vybrat soubor…**.
  U konkrétního profilu se **kontroluje přesná shoda profilu v PDF**: výstupní záměr musí obsahovat tentýž
  profil (stejné ID podle ICC), nebo profil se stejným popisem. Jiný profil = chyba *jiný ICC profil*
  (se zapnutým převodem CMYK se data převedou), shoda se zapíše jako informace. PDF bez výstupního záměru
  dostane zvolený profil.
- Profil odpovídající známé podmínce (např. *Coated FOGRA39*) dostane její registrované popisky, jiný profil
  se do PDF/X zapíše pod svým popisem a vloží se. Výstup má v názvu popis profilu
  (např. `_PDFX4_ISOCoatedv2300ECI`).
- V předvolbě se ukládá cesta k profilu; na jiném Macu se najde profil stejného názvu.

### Euroscale Coated v2

Tisková podmínka **Euroscale Coated v2** používá profil Adobe *EuroscaleCoated.icc* (celkové krytí 350 %,
jasně bílý natíraný papír). Profil se s aplikací nedodává – instaluje se s aplikacemi Adobe (InDesign,
Photoshop, Illustrator) a aplikace jej najde sama. Pokud jej na Macu nemáte, vložte soubor do
`~/Library/ColorSync/Profiles`, nebo jej v Nastavení vyberte jako vlastní ICC profil. Podmínka není
v registru ICC, proto se profil do PDF/X vždy vkládá.

### Kdy se výstupní PDF nevytvoří

Při **chybějící nebo menší spadávce**, než je požadovaná (grafika nepokračuje za ořez dost daleko, nebo
je v PDF nastavená menší spadávka), nebo při **nevložených písmech** se výstupní PDF nevytvoří nikdy – vznikne jen certifikát s popisem chyby. Ostatní chyby
výstup blokují, jen když je zapnuto *Při chybách PDF nevytvářet*.

### Verze PDF/X

Běžné PDF aplikace převede do zvoleného standardu. Soubor, který už je PDF/X jiné verze (např. PDF/X-4
při zvoleném PDF/X-1a), se **nepřevádí** – aplikace ohlásí chybu a vytvoří jen certifikát. Zvolte
standard odpovídající souboru, nebo soubor exportujte z DTP v požadované verzi.

### Tolerance celkového krytí (TAC)

Krytí těsně nad limitem není chyba: v toleranci (výchozí **+5 %**, např. do 335 % při limitu 330 %)
se zapíše jen jako informace, i na velké ploše. Měření z rastru má na hranách, v přechodech a po převodu
barev výkyvy o jednotky procent a v tisku je takový rozdíl zanedbatelný. Nad limitem + tolerancí rozhoduje
velikost plochy v **procentech měřené plochy stránky** (nastavení *Chyba TAC nad … % plochy*,
výchozí **0,01 %**): větší plocha = chyba, menší = varování. Procento platí stejně pro A4 (0,01 % ≈ 6 mm²)
i billboard 3 × 4 m (≈ 1 200 mm²). Rozumné rozpětí 0,00–1,00 %: 0 = chyba při jakékoli ploše, 0,01 % běžný tisk,
0,05–0,1 % velkoformát. Toleranci nastavíte u TAC v levém panelu (0 = přesný limit).
Limit + tolerance nikdy nepřekročí 400 % (při limitu 398 % je tolerance nejvýš 2 %).

Když krytí nic nehlásí (ani chybu, ani toleranci), je v informacích souhrn, např. *Max. krytí 371 % (strana 1)
· limit 330 % + tolerance 5 % = 335 %*; limit s tolerancí ukazuje i náhled stránky. Mapa krytí vyznačí purpurově plochy nad limitem + tolerancí.

Kolik procent plochy je nad limitem, se vypíše všude, kde krytí limit překročí: v nálezu (chyba, varování
i informace o toleranci, např. *Krytí až 333 % – nad limitem 330 % na 0,1465 % plochy (91,4 mm²), ale
v toleranci +5 %*), v seznamu stránek ve výsledku (červeně chyba, oranžově varování, šedě v toleranci; stránky se řídí filtrem
Vše / Chyby / Varování / Info stejně jako nálezy),
v záhlaví náhledu stránky, v protokolu a u náhledů stránek v certifikátu.

### Volitelné kontroly a opravy

V Nastavení lze zapnout další funkce (ve výchozím stavu jsou vypnuté):

- **Kontrola:** technické barvy (výsek, lak, bílá…) – nepočítají se do krytí a nepřevádějí se;
  nejmenší tiskový bod; kontrola černé u velkých ploch; texty v křivkách (živý text v čistém formátu
  je chyba a PDF se nevytvoří, informace mimo formát se nekontrolují); bezpečná zóna u ořezu; bílý
  (negativní) text a linky; skrytý obsah (neviditelný text, objekty mimo stránku, skryté vrstvy);
  prázdné stránky, počet stran a orientace.
- **Převod:** šedé tóny z CMY na jen K; sloučení přímých barev se stejným názvem (PANTONE 185 C =
  Pantone 185C); opravy přetisku (bílá, černý text a linky, barevné objekty); dopočet chybějícího
  TrimBoxu z ořezových značek nebo z názvu souboru; zmenšení obrázků s vysokým rozlišením; **zvětšení
  obrázků pod minimum** – obrázky pod hranicí chyby rozlišení se převzorkují přesně na ni (nepřidá to
  detaily, jen splní požadavek tiskárny; v protokolu a certifikátu je to uvedeno). Fotografie bikubicky;
  indexované, 1bitové, masky a přímé barvy nejbližším sousedem (paleta a hodnoty zůstanou); vložené
  obrázky se převedou na běžné. Kontrola i zvětšení mají toleranci 0,5 ppi (299,6 ppi = 300 ppi).
- **Výstupní podmínka:** popisky výstupní podmínky PDF/X se sjednotí podle registru ICC (např. „FOGRA39“
  místo „Coated FOGRA39 (ISO 12647-2:2004)“ z InDesignu) – ve výchozím stavu zapnuto, profil se nemění.

## Rychlost

Kontrola využívá všechna jádra Macu: stránky se rastrují a měří souběžně, mapa přetisku se počítá jen
pro stránky s přetiskem a porovnání s originálem běží zároveň s měřením krytí. Výsledek kontroly,
náhledy i certifikát jsou stejné jako dřív – mění se jen rychlost. Počet souběžných stránek se řídí
pamětí Macu (velkoformát zabere až několik GB na stránku), takže jednostránkový billboard se zrychlí
méně než vícestránková brožura. Samotný převod do PDF/X běží na jednom jádře.

## Ověření v Adobe Acrobat Pro (volitelné)

Zapněte **Ověřit v Acrobatu** (nebo tlačítko u zpracovaného souboru) – proběhne kontrola v Preflightu
Acrobatu a výsledek se doplní do certifikátu. Při prvním použití se macOS zeptá, zda smí PDF certifikát
ovládat Acrobat – potvrďte **OK** (případně Nastavení systému › Soukromí a zabezpečení › Automatizace).

## Elektronický podpis (volitelné)

Zapněte **Elektronicky podepsat** a v Nastavení na záložce **Podpis** vyberte své digitální ID z Acrobatu
(soubor .p12/.pfx), zadejte heslo a klikněte **Ověřit heslo**. Heslo lze uložit do Klíčenky macOS.
Při prvním použití (a po aktualizaci) se macOS může zeptat na přístup ke Klíčence – potvrďte
**Vždy povolit**. Na každém Macu se použije digitální ID přihlášeného uživatele.

## Odinstalace

Přetáhněte **PDF certifikát** z Aplikací do Koše. Nastavení případně odstraníte smazáním složky
`~/Library/Application Support/PDFXCert`.
