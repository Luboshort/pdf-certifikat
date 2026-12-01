# PDF certifikát

**Čeština** | [English](README.en.md)

Kontrola a převod tiskových PDF do **PDF/X-1a, X-3 a X-4** pro tiskové podmínky FOGRA (výchozí FOGRA39).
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

### Kdy se výstupní PDF nevytvoří

Při **chybějící nebo menší spadávce**, než je požadovaná (grafika nepokračuje za ořez dost daleko, nebo
je v PDF nastavená menší spadávka), nebo při **nevložených písmech** se výstupní PDF nevytvoří nikdy – vznikne jen certifikát s popisem chyby. Ostatní chyby
výstup blokují, jen když je zapnuto *Při chybách PDF nevytvářet*.

### Verze PDF/X

Běžné PDF aplikace převede do zvoleného standardu. Soubor, který už je PDF/X jiné verze (např. PDF/X-4
při zvoleném PDF/X-1a), se **nepřevádí** – aplikace ohlásí chybu a vytvoří jen certifikát. Zvolte
standard odpovídající souboru, nebo soubor exportujte z DTP v požadované verzi.

### Volitelné kontroly a opravy

V Nastavení lze zapnout další funkce (ve výchozím stavu jsou vypnuté):

- **Kontrola:** technické barvy (výsek, lak, bílá…) – nepočítají se do krytí a nepřevádějí se;
  nejmenší tiskový bod; kontrola černé u velkých ploch; texty v křivkách (živý text v čistém formátu
  je chyba a PDF se nevytvoří, informace mimo formát se nekontrolují); bezpečná zóna u ořezu; bílý
  (negativní) text a linky; skrytý obsah (neviditelný text, objekty mimo stránku, skryté vrstvy);
  prázdné stránky, počet stran a orientace.
- **Převod:** šedé tóny z CMY na jen K; sloučení přímých barev se stejným názvem (PANTONE 185 C =
  Pantone 185C); opravy přetisku (bílá, černý text a linky, barevné objekty); dopočet chybějícího
  TrimBoxu z ořezových značek nebo z názvu souboru; zmenšení obrázků s vysokým rozlišením.
- **Výstupní podmínka:** popisky výstupní podmínky PDF/X se sjednotí podle registru ICC (např. „FOGRA39“
  místo „Coated FOGRA39 (ISO 12647-2:2004)“ z InDesignu) – ve výchozím stavu zapnuto, profil se nemění.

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
