---
name: mojefaktury
description: Fakturácia v MojeFaktúry.sk cez konektor MojeFaktúry.sk - vystavenie, úprava a odoslanie faktúry, zálohovej faktúry alebo dobropisu, cenové ponuky, opakované faktúry, výdavky, párovanie platieb a súhrn DPH podľa slovenskej legislatívy. Použi, keď chce používateľ niekomu vyfakturovať prácu alebo tovar, opraviť alebo stornovať faktúru, poslať faktúru či upomienku klientovi, pripraviť cenovú ponuku, nastaviť pravidelnú faktúru, zaevidovať prijatú faktúru alebo bloček, zistiť, kto nezaplatil, alebo pripraviť podklady k DPH.
---

# MojeFaktúry.sk

Konektor pracuje s reálnymi dokladmi firmy používateľa. Faktúra s číslom je daňový doklad a email ide skutočnému klientovi. Preto platí: najprv koncept, potom súhrn pre používateľa, až po jeho súhlase vystavenie a odoslanie.

## Predtým, než začneš

1. Ak používateľ spomína konkrétnu firmu alebo má viac firiem, zavolaj `list_my_organizations` a skontroluj aktívnu. Zmenu urob cez `set_active_organization` - platí pre celé prepojenie, aj v ďalších konverzáciách. Zapisujúce nástroje vracajú pole `organization`; ak nesedí, zastav sa.
2. `get_organization_info` povie, či je firma platiteľ DPH (`vatStatus`), jej splatnosť a bankové účty.

## Vystavenie faktúry

1. **Klient:** `search_clients`. Ak neexistuje, opýtaj sa a založ ho cez `create_client`.
   - Slovenskú firmu dohľadáš podľa IČO alebo názvu cez `lookup_company_registry` (údaje z obchodného registra) - nevymýšľaj adresu ani DIČ.
   - Zahraničnému klientovi vždy vyplň `country` (ISO kód, napr. CZ, DE) a `icDph`. Od nich závisí prenesenie daňovej povinnosti.
2. **Položky:** pre každú `description`, `quantity`, `unit`, `unitPrice` (BEZ DPH) a sadzbu DPH.
   - Jednotky: `get_units` (napr. "8 hodín" = `quantity: 8, unit: "hod"`). Bez jednotky sa na faktúre zobrazí "ks".
   - Sadzba: `vatRatePercent` 23, 19, 5 alebo 0. Bez sadzby platí predvolená sadzba firmy (spravidla 23 %). Pri nejasnej sadzbe sa opýtaj - pravidlá sú v [references/dph.md](references/dph.md).
   - Opakujúce sa produkty a služby: `get_predefined_items`, potom `predefinedItemId` (doplní jednotku aj sadzbu).
   - Zľava na položke: `discountPercent`.
3. **Koncept:** `create_invoice` (predvolene koncept bez čísla). Dátum vystavenia je dnes a splatnosť sa dopočíta (klient, firma, inak 14 dní) - meň ich len na žiadosť.
4. **Súhrn pre používateľa:** tabuľka položiek, základ, DPH podľa sadzieb, suma s DPH, splatnosť, mena. Ak odpoveď obsahuje `reverseCharge: true`, povedz, že faktúra je bez DPH (prenesenie daňovej povinnosti).
5. **Úpravy:** `update_invoice` na koncepte. `items` je vždy KOMPLETNÝ nový zoznam - najprv `get_invoice_detail`, uprav zoznam a pošli celý.
6. **Vystavenie:** po súhlase `publish_invoice` (pridelí číslo, dátum vystavenia dnes).
7. **Odoslanie:** opýtaj sa, či poslať. Ak áno, `send_invoice_email`. Príjemca je email klienta a kontakty označené na príjem faktúr.

Zálohová faktúra: `create_invoice` s `invoiceType: "proforma"`. Nie je to daňový doklad (nemá dátum dodania). Po zaplatení `convert_proforma_to_invoice` vytvorí ostrú faktúru.

## Oprava a storno

- **Koncept** sa dá upraviť celý (`update_invoice`) alebo zrušiť (`cancel_invoice`).
- **Vystavená faktúra** sa obsahovo nemení. Zlá suma, položka alebo klient = dobropis `create_credit_note` (celá suma, záporné množstvá) a potom nová správna faktúra (`duplicate_invoice` vytvorí kópiu ako koncept, tú uprav a vystav).
- Na vystavenej faktúre sa dá zmeniť len splatnosť, poznámka a VS (VS nie pri uhradenej - rozbilo by to párovanie platieb).
- `cancel_invoice` iba pri faktúre, ktorá sa nikam neposlala a neúčtovala. Inak dobropis.

## Cenová ponuka

`create_quote` -> súhrn -> úpravy `update_quote` (items opäť celý zoznam) -> `send_quote_email` po súhlase. Keď klient potvrdí, `convert_quote_to_invoice` vytvorí vystavenú faktúru. Omylom vytvorenú ponuku zmaže `delete_quote`.

## Opakovaná faktúra

`create_recurring_invoice` (klient, položky, `frequency`, `startDate`, voliteľne `endDate`, `paymentDueDays`). Ak je `startDate` dnes alebo v minulosti, prvá faktúra sa vygeneruje hneď - povedz to používateľovi vopred. `autoSend: true` posiela každú faktúru klientovi automaticky; nastav ho len na výslovnú žiadosť. Zmeny cez `update_recurring_invoice` platia len pre ďalšie faktúry.

## Výdavky

`create_expense`: dodávateľ, suma S DPH (`totalAmount`), DPH (`vatAmount` alebo `vatRate`), dátum, číslo dokladu, kategória. Výdavok sa zobrazí vo Výdavkoch a v súhrne DPH na vstupe (ak má nárok na odpočet). `delete_expense` je nezvratné.

## Platby a pohľadávky

- Neuhradené: `get_overdue_invoices`, `get_invoice_aging`.
- Párovanie s bankou: `auto_match_transactions`, potom `get_matching_suggestions`. Návrhy potvrdzuj (`confirm_payment_match`) až po kontrole sumy a VS s používateľom.
- Ručná úhrada: `mark_invoice_paid`; omyl vráti `mark_invoice_unpaid`.
- Upomienka: `send_payment_reminder` - posiela email klientovi, len po súhlase.

## DPH

`get_vat_summary` s `year` a `month` (mesačný platiteľ) alebo `quarter` (štvrťročný). Výsledok je podklad na kontrolu, nie podané priznanie - pri nezrovnalostiach odporuč účtovníka. Pravidlá a sadzby: [references/dph.md](references/dph.md).

## Ako odpovedať

- Sumy píš po slovensky: 1 234,56 €. Dátumy DD.MM.YYYY (nástroje berú YYYY-MM-DD).
- Pri doklade uveď číslo (koncept nemá číslo) a odkaz `https://mojefaktury.sk` + `editUrl`.
- Chybová odpoveď nástroja hovorí, čo je zle (napr. neaktívna sadzba, neznáma jednotka, klient z inej firmy). Oprav vstup podľa nej; ak chýba údaj, opýtaj sa. Nič si nedomýšľaj.
- Mazanie, storno a emaily klientom sú nevratné - vždy si vyžiadaj potvrdenie.

Podrobnosti o jednotkách: [references/jednotky.md](references/jednotky.md).
