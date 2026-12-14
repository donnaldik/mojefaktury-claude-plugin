# DPH v MojeFaktúry.sk

Aplikácia uplatňuje tieto pravidlá automaticky (server ich vynúti aj pri volaní cez konektor). Text slúži na vysvetlenie používateľovi a na rozhodnutie, ktorú sadzbu zadať.

## Sadzby od 1.1.2025

| Sadzba | Použitie |
|---|---|
| 23 % | základná sadzba |
| 19 % | prvá znížená sadzba (vybrané tovary a služby podľa zákona č. 222/2004 Z. z. o DPH) |
| 5 % | druhá znížená sadzba (vybrané tovary a služby podľa zákona) |
| 0 % | oslobodené plnenia |

Sadzba 10 % bola od 1.1.2025 zrušená (Finančná správa SR, informácia 5/DPH/2024/I). Na nové doklady ju aplikácia nepovolí; staré doklady s 10 % zostávajú bez zmeny. Ak má koncept alebo ponuka položku s 10 %, pred vystavením ju treba zmeniť.

Ktorá znížená sadzba patrí ku konkrétnemu tovaru alebo službe, určuje zákon. Ak si nie si istý, opýtaj sa používateľa alebo ho odkáž na účtovníka - sadzbu nehádaj.

## Kto účtuje DPH

- **Platiteľ DPH** účtuje DPH podľa sadzby položky.
- **Neplatiteľ DPH** fakturuje bez DPH.
- **Osoba registrovaná podľa § 7a** nie je platiteľ - fakturuje bez DPH; pri službách pre podnikateľa z EÚ platí prenesenie daňovej povinnosti.

Stav firmy vráti `get_organization_info` (`vatStatus`).

## Prenesenie daňovej povinnosti (reverse charge)

Aplikácia ho uplatní, keď:

- dodávateľ je platiteľ DPH alebo osoba podľa § 7a,
- klient je zo zahraničia (krajina iná ako SK) a
- klient má IČ DPH (je podnikateľ).

Pri § 7a len pre klientov z EÚ. Faktúra je potom bez DPH s poznámkou "Prenesenie daňovej povinnosti" (v angličtine "Reverse charge").

Zahraničný súkromník bez IČ DPH platí slovenskú DPH.

Preto pri zahraničnom klientovi vždy vyplň krajinu (ISO kód) a IČ DPH. Bez krajiny sa klient považuje za slovenského; pri `create_client` sa krajina odvodí z predpony IČ DPH (napr. DE123456789 = Nemecko).

## Súhrn DPH

`get_vat_summary` počíta:

- **Výstup:** faktúry a dobropisy (dobropis znižuje základ aj daň) podľa dňa dodania, základ po zľavách, podľa sadzby. Prenesenie daňovej povinnosti je osobitne. Koncepty, zrušené, zálohové a preddavkové faktúry sa nepočítajú.
- **Vstup:** výdavky s nárokom na odpočet.
- **Cudzia mena:** doklady v cudzej mene sú osobitne (nie sú prepočítané na EUR).

Súhrn je podklad na kontrolu, nie podané daňové priznanie.
