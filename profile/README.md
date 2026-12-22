# DashDiv-Dev

Open-source **Stellar** tools for real-world commerce, built by
[Naajih Siraj](https://github.com/Naajih09) in Kaduna, Nigeria.

We build small, zero-dependency, well-tested libraries that solve concrete
problems for Stellar users and sellers — starting with rotating savings
groups (ajo/esusu) and shareable payment links.

## Repositories

| Repo | What it does | Status |
| --- | --- | --- |
| [ajo-ledger](https://github.com/DashDiv-Dev/ajo-ledger) | Transparent ajo/esusu rotating savings ledger; cycle state hash anchored on Stellar via `MEMO_HASH`. No custody, no money moves. | Early, tested |
| [stellar-paylink](https://github.com/DashDiv-Dev/stellar-paylink) | SEP-0007 payment URI builder/parser with full StrKey checksum validation — payment links sellers can share on WhatsApp or print as QR. | Early, tested |

## Principles

- **No custody, ever.** Our tools record and link; they never hold funds or keys.
- **Zero dependencies**, Node.js 20+, tests with `node:test`.
- **Honest limitations** documented in every README.
- Mobile-first thinking: if it doesn't work for a seller on a phone in
  Kaduna, it isn't done.

## Contributing

Issues labeled `good first issue` in each repo are scoped with acceptance
criteria. See each repo's CONTRIBUTING.md. Security reports:
biznaajih@gmail.com (see each repo's SECURITY.md).
