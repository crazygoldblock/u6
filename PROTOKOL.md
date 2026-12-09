# Protokol ověření prototypu – Knihovna

**Účel:** Ověřit jednoduchý prototyp aplikace podle TO-BE BPMN procesu výpůjčky knih.

## 1. Pokryté kroky procesu
Prototyp pokrývá vyplnění a odeslání validované žádosti čtenáře, kontrolu dostupnosti knihy v lokálním fondu nebo přes MVS, zamítnutí při nedostupnosti, přípravu knihy a výzvu k vyzvednutí, převzetí knihy čtenářem, vrácení a zaevidování vrácené knihy. U MVS je simulováno odeslání žádanky a potvrzení příjmu knihy. Rozhraní rozlišuje stavy: čeká na dodání z MVS, připraveno k vyzvednutí, vypůjčeno, vráceno a zamítnuto.

## 2. Testovací scénáře
### Happy path – kniha dostupná lokálně
1. Otevřít index.html.
2. Vyplnit jméno „Testovací Čtenář“, platný e-mail a zvolit knihu.
3. V dostupnosti zvolit „Dostupná v naší knihovně“ a odeslat žádost.
4. Ověřit stav „Připraveno k vyzvednutí“.
5. Kliknout na „Potvrdit vyzvednutí“ a ověřit stav „Vypůjčeno — čeká na vrácení“.
6. Kliknout na „Zaevidovat vrácení“ a ověřit stav „Vráceno a zaevidováno“.

**Očekávaný výsledek:** žádost je přijata, kniha připravena, následně vydána a vrácena; počitadla se aktualizují.

### Výjimka – kniha není dostupná ani přes MVS
1. Vyplnit povinná pole formuláře.
2. V dostupnosti zvolit „Nedostupná ani přes MVS“.
3. Odeslat žádost.

**Očekávaný výsledek:** žádost přejde do stavu „Žádost zamítnuta“ a zobrazí se informace o nedostupnosti. Nelze potvrdit vyzvednutí ani vrácení.

### Doplňková větev – kniha dostupná přes MVS
1. Odeslat žádost s volbou „Dostupná přes MVS“.
2. Ověřit stav „Čeká na dodání z MVS“.
3. Kliknout na „Potvrdit příjem z MVS“.
4. Dokončit vyzvednutí a vrácení jako v happy path.

**Očekávaný výsledek:** po simulovaném příjmu z MVS je kniha připravena k vyzvednutí.

## 3. Použité AI nástroje a prompty
Použitý nástroj: ChatGPT (OpenAI), jako podpora návrhu struktury aplikace, implementace HTML/CSS/JavaScript a přípravy testovacích scénářů.

Hlavní prompt (shrnutí): „Vytvoř jednoduchou spustitelnou webovou aplikaci podle přiloženého TO-BE BPMN procesu výpůjčky knih. Pokryj validovanou žádost, lokální dostupnost, MVS, zamítnutí, přípravu a notifikaci, vyzvednutí a vrácení. Připrav happy path a výjimku.“

## 4. Kontrola výstupu AI
Byly zkontrolovány názvy a pořadí hlavních kroků vůči BPMN, návaznosti stavů žádosti, povinná pole formuláře a dostupné akce podle stavu. Prototyp používá tři explicitní větve dostupnosti (lokálně, MVS, nedostupné). Před odevzdáním proveďte testy v cílovém prohlížeči a doplňte případné zjištěné chyby.

## 5. Nesoulady a omezení
- BPMN zahrnuje role čtenáře, žádající knihovny a pracovníka externí knihovny; prototyp zobrazuje pouze jedno rozhraní a akce pracovníků simuluje.
- Skutečný katalog MVS, elektronická žádanka a fyzické předání mezi knihovnami nejsou napojeny.
- Notifikace čtenáře je pouze textová zpráva v aplikaci, nikoli skutečný e-mail.
- BPMN detailně popisuje kontrolu a odeslání knihy zpět externí knihovně a její zařazení do fondu; tato část není v prototypu implementována.
- Prototyp neřeší autentizaci, rezervace více exemplářů, souběžné uživatele ani serverové ukládání dat.

**Závěr:** Prototyp demonstruje hlavní uživatelskou cestu a větve dostupnosti, nikoli kompletní provozní informační systém.
