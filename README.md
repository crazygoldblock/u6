# Knihovna – prototyp TO-BE procesu

Jednostránková demonstrační aplikace pro Ú6. Je vytvořená v čistém HTML, CSS a JavaScriptu bez instalace závislostí.

## Spuštění
Otevřete soubor index.html v moderním webovém prohlížeči. Pro publikaci zapněte v GitHubu **Settings → Pages → Deploy from a branch → main / (root)**.

## Co prototyp pokrývá
- Validovaná žádost čtenáře (jméno, e-mail, titul).
- Rozhodnutí o dostupnosti: lokální fond / MVS / nedostupné.
- Příprava a výzva k vyzvednutí, simulované přijetí knihy z MVS.
- Potvrzení vyzvednutí, vrácení a zaevidování.
- Zamítnutí žádosti při nedostupnosti.
- Přehled stavů a uložení dat v localStorage.

## Omezení
Jde o front-endový prototyp. Nepracuje se skutečným katalogem, účty, e-mailovou službou ani externí MVS. Akce pracovníka jsou simulované tlačítky. Vrácení knihy z externí knihovny a její opětovné zařazení do fondu nejsou samostatně modelovány.

Podrobný protokol ověření je v souboru [PROTOKOL.md](PROTOKOL.md).
