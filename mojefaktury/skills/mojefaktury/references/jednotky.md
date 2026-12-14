# Merné jednotky

Každá firma má vlastný zoznam jednotiek - aktuálny vráti `get_units`. Predvolené jednotky novej firmy:

| Kód | Názov |
|---|---|
| ks | kus |
| hod | hodina |
| deň | deň |
| mes | mesiac |
| rok | rok |
| kg | kilogram |
| m | meter |
| m2 | meter štvorcový |
| m3 | meter kubický |
| l | liter |

V položke stačí `unit` s kódom alebo názvom. Aplikácia rozpozná tvary s diakritikou aj bez nej, jednotné aj množné číslo a bežné anglické skratky, napríklad:

- "hodiny", "hodín", "h" a "hours" = `hod`;
- "dni" a "den" = `deň`;
- "mesiace" = `mes`;
- "kusy" a "pcs" = `ks`;
- "m²" = `m2`.

Neznámu jednotku aplikácia odmietne a vypíše dostupné. Vtedy použi niektorú z nich alebo sa opýtaj používateľa; novú jednotku si používateľ pridá v aplikácii (Preddefinované > Jednotky).

Príklady:

- "8 hodín programovania po 40 €" = `quantity: 8, unit: "hod", unitPrice: 40`;
- "hosting na 3 mesiace po 10 €" = `quantity: 3, unit: "mes", unitPrice: 10`.
