# MojeFaktúry.sk pre Claude

Plugin spája Claude s aplikáciou [MojeFaktúry.sk](https://mojefaktury.sk) - slovenskou fakturáciou pre živnostníkov a firmy. Obsahuje konektor (MCP server `https://mojefaktury.sk/api/mcp`) a návod (skill), podľa ktorého Claude vystavuje a opravuje faktúry, zálohové faktúry, dobropisy a cenové ponuky, nastavuje opakované faktúry, eviduje výdavky, páruje platby a pripravuje súhrn DPH podľa slovenskej legislatívy (sadzby 23 %, 19 %, 5 % a 0 % od 1.1.2025, prenesenie daňovej povinnosti, merné jednotky).

## Čo potrebujete

- účet v MojeFaktúry.sk s plánom, ktorý zahŕňa prístup cez MCP;
- Claude s podporou pluginov (claude.ai, Claude Desktop, Cowork alebo Claude Code).

Pri prvom použití sa prihlásite do MojeFaktúry.sk a povolíte Claudu prístup. Prístup platí pre všetky vaše firmy; s ktorou firmou má Claude pracovať, poviete v konverzácii. Podrobný návod: https://mojefaktury.sk/help/mcp

## Inštalácia

**claude.ai:** zbaľte obsah tohto priečinka do zipu (`cd integrations/claude-plugin/mojefaktury && zip -r ../mojefaktury.zip .`) a nahrajte ho cez Customize > Plugins > Add > Upload plugin. Alebo Customize > Plugins > Add > Add marketplace s URL repozitára s týmto marketplace.

**Claude Code:**

```bash
claude plugin marketplace add <cesta-alebo-url-k-integrations/claude-plugin>
claude plugin install mojefaktury@mojefaktury
```

## Bezpečnosť

Plugin neobsahuje žiadne kľúče ani heslá. Claude pred vystavením faktúry ukáže koncept a pred odoslaním emailu klientovi, mazaním či stornom si vyžiada potvrdenie.
