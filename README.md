# MojeFaktúry.sk plugin for Claude

[![CI](https://github.com/donnaldik/mojefaktury-claude-plugin/actions/workflows/ci.yml/badge.svg)](https://github.com/donnaldik/mojefaktury-claude-plugin/actions/workflows/ci.yml)
![License MIT](https://img.shields.io/badge/license-MIT-blue)

A Claude plugin that does Slovak invoicing in conversation. It connects Claude (claude.ai, Claude Desktop, Cowork and Claude Code) to [MojeFaktúry.sk](https://mojefaktury.sk), an invoicing app for Slovak freelancers and companies, through its remote MCP server, and ships a skill that teaches Claude how Slovak invoicing actually works.

With it, you can say "invoice Acme for 8 hours of consulting at 50 euros" and Claude finds the client in the business registry, builds a draft, shows a summary with VAT, and issues and sends the invoice only after you confirm.

## What is inside

```
.claude-plugin/marketplace.json            marketplace with one plugin
mojefaktury/
  .claude-plugin/plugin.json               plugin manifest
  .mcp.json                                remote MCP server https://mojefaktury.sk/api/mcp (OAuth, no keys in the plugin)
  skills/mojefaktury/SKILL.md              the workflow rules
  skills/mojefaktury/references/dph.md     Slovak VAT rules (23, 19, 5 and 0 % since 1.1.2025, reverse charge)
  skills/mojefaktury/references/jednotky.md  units of measure
```

## Why the skill matters

An MCP server alone gives the model dozens of tools and no judgement. The skill adds the rules that keep real tax documents safe:

- **Draft first, then confirm.** An invoice with a number is a tax document and an email goes to a real client, so Claude creates a draft, shows a summary and waits for approval before `publish_invoice` or `send_invoice_email`.
- **Right organization.** With several companies, Claude checks the active one and stops if a write tool returns a different `organization`.
- **No invented data.** Slovak companies are looked up by IČO in the business registry; address and tax IDs are never guessed.
- **Correct corrections.** An issued invoice is never edited; Claude issues a credit note and a new invoice, the way Slovak law expects. Cancel only for invoices that were never sent or booked.
- **Reverse charge.** Foreign clients always get a country code and VAT ID, because reverse charge depends on them.
- **Full item lists on update.** `update_invoice` replaces items, so Claude reads the invoice first and sends the complete list.
- **Irreversible actions need consent**: deleting, cancelling, emails and payment reminders to clients.

It covers invoices, proforma invoices, credit notes, quotes, recurring invoices, expenses, payment matching with the bank, overdue invoices and the VAT summary.

## Install

Requires a MojeFaktúry.sk account with a plan that includes MCP access. On first use you sign in to MojeFaktúry.sk and grant Claude access.

**Claude Code**

```bash
claude plugin marketplace add donnaldik/mojefaktury-claude-plugin
claude plugin install mojefaktury@mojefaktury
```

**claude.ai / Claude Desktop**: Customize > Plugins > Add > Add marketplace, and use this repository's URL.

The skill and the replies are in Slovak, because the product is for Slovak businesses.

## CI

Every push validates the marketplace and plugin manifests with `claude plugin validate` and checks that every reference linked from `SKILL.md` exists.

## Author

Lukáš Davidovič ([@donnaldik](https://github.com/donnaldik)) - developer of MojeFaktúry.sk, Košice, Slovakia.

## License

MIT, see [LICENSE](LICENSE).
