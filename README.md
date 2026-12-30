# Bank Statement Accounting Specs (QuickBooks .QBO, QBO CSV, Xero CSV & $0.01 Reconciliation)

Open reference specifications, sample import files, and deterministic reconciliation rules for importing bank and credit card statements into **QuickBooks Online**, **QuickBooks Desktop**, **Xero**, and **Excel** across **Canada, the United States, the United Kingdom, the European Union, and Australia**.

Maintained by **[ReconcilePDF (`getreconcilepdf.com`)](https://getreconcilepdf.com/)** — browser-based bank & credit card statement PDF converter with deterministic $0.01 math verification.

---

## Live Tools & Guides

- **PDF Statement Converter (Bank & Credit Card PDF → QBO, CSV, Xero, Excel):** [https://getreconcilepdf.com/](https://getreconcilepdf.com/)
- **PDF to QuickBooks Web Connect (`.qbo`) Guide:** [https://getreconcilepdf.com/convert/pdf-to-qbo](https://getreconcilepdf.com/convert/pdf-to-qbo)
- **Free Local Browser Balance Checker (Zero Upload):** [https://getreconcilepdf.com/tools/bank-statement-balance-checker](https://getreconcilepdf.com/tools/bank-statement-balance-checker)
- **Free Local QuickBooks Online CSV Validator (Zero Upload):** [https://getreconcilepdf.com/tools/qbo-csv-validator](https://getreconcilepdf.com/tools/qbo-csv-validator)
- **2026 Bank Statement Converter Comparison:** [https://getreconcilepdf.com/compare](https://getreconcilepdf.com/compare)
- **Supported Global Banks (CA, US, UK, EU, AU):** [https://getreconcilepdf.com/banks](https://getreconcilepdf.com/banks)
- **Chrome Extension:** [ReconcilePDF on Chrome Web Store](https://chromewebstore.google.com/detail/reconcilepdf-%E2%80%94-bank-state/oihaonbbdogckcimiifldjnjgmljjoim)

---

## 1. Deterministic Reconciliation Math Specification

Never trust raw OCR or LLM extraction output without running exact integer-cent verification in code:

### Checking / Savings Accounts
```text
Opening Balance + SUM(Credits) - SUM(Debits) == Closing Balance  (within ±0.01)
RunningBalance[i] == RunningBalance[i - 1] + Credit[i] - Debit[i]
```

### Credit Card Statements
```text
Previous Balance + SUM(Purchases & Fees) - SUM(Payments & Credits) == New Balance  (within ±0.01)
```

### 12-Month Catch-Up Batch Continuity
```text
Month[N].ClosingBalance == Month[N + 1].OpeningBalance  (within ±0.01)
```

---

## 2. QuickBooks Online 3-Column CSV Specification

| Column | Format | Rules |
| :--- | :--- | :--- |
| `Date` | `MM/DD/YYYY` | Every row must carry an explicit date (carry forward blank same-day dates). |
| `Description` | Single-line UTF-8 | Merge multi-line memos; strict RFC-4180 quoting; no raw newlines. |
| `Amount` | Signed decimal (`1250.00` / `-42.50`) | Positive for deposits, negative for withdrawals; zero `$`, `£`, `€`, commas, or trailing minus signs. |

- **Encoding:** Clean UTF-8 **without BOM** (Excel UTF-8 BOM prepends `ï»¿Date` and breaks QBO header mapping).
- **Sample file:** [`samples/quickbooks-online-3col.csv`](./samples/quickbooks-online-3col.csv)
- **Full guide:** [How to Import a Bank Statement PDF into QuickBooks](https://getreconcilepdf.com/guides/how-to-import-bank-statement-pdf-into-quickbooks)

---

## 3. QuickBooks Web Connect (`.qbo` — OFX/SGML) Specification

- **Currencies:** `CAD` (`INTU.BID=3000`) and `USD` (`INTU.BID=2430`).
- **Bank Accounts:** Wrap transactions in `BANKMSGSRSV1` / `STMTTRNRS` / `STMTRS` / `BANKACCTFROM`.
- **Credit Card Accounts:** Wrap transactions in `CREDITCARDMSGSRSV1` / `CCSTMTTRNRS` / `CCSTMTRS` / `CCACCTFROM`, with `LEDGERBAL/BALAMT` signed negative when a balance is owed.
- **Duplicate-Proof `FITID`:** Derive `FITID` deterministically from `DTPOSTED | TRNAMT | RunningBalance` plus same-day occurrence index — never from row index or raw OCR description — so re-importing or merging 12 months never duplicates entries in QuickBooks.

---

## 4. Xero 5-Column CSV Specification

| Column | Format | Rules |
| :--- | :--- | :--- |
| `Date` | ISO `YYYY-MM-DD` | Eliminates UK/AU/CA (`DD/MM`) vs. US (`MM/DD`) date swaps globally. |
| `Amount` | Signed decimal | Positive money in, negative money out, no currency symbols. |
| `Payee` | Clean merchant name | Enables Xero Bank Rules matching. |
| `Description` | Full cleaned memo | RFC-4180 quoted single-line description. |
| `Reference` | Reference / Invoice ID | Extracted `REF#`, Interac ID, ACH trace, or SEPA reference. |

- **Sample file:** [`samples/xero-5col.csv`](./samples/xero-5col.csv)
- **Full guide:** [How to Import a Bank Statement PDF into Xero](https://getreconcilepdf.com/guides/how-to-import-bank-statement-pdf-into-xero)

---

## 5. Common Global Bank Statement Formatting Quirks

| Region | Banks | Common PDF Extraction Traps |
| :--- | :--- | :--- |
| **Canada** | RBC, TD, BMO, Scotiabank, CIBC, Desjardins, National Bank | Blank same-day dates (RBC/CIBC), compact `NOV04` dates (TD), French comma decimals `1 250,00 $` (Desjardins), wrapped Interac e-Transfer refs |
| **United States** | Chase, Bank of America, Wells Fargo, Citi, Capital One, Amex, Mercury | Separate Deposits/Checks/Withdrawals tables (Chase/BofA), 24-month native CSV cutoff, multi-employee cardholder sections (Amex/Spark) |
| **United Kingdom** | Barclays, HSBC UK, Lloyds, NatWest, Monzo, Starling | `Brought Forward` / `Carried Forward` page subtotals, blank same-day dates (HSBC/NatWest), `DD/MM` vs. `MM/DD` date swaps |
| **Australia** | CommBank, ANZ, Westpac, NAB | `CR`/`DR` running balance suffixes, `DD MMM` dates without year, multi-line BPAY/OSKO memos |
| **European Union** | Revolut Business, Wise Business, ING, Deutsche Bank | Comma-decimal amounts (`1.250,00`), `Übertrag` carry-forwards, multi-line SEPA IBAN/BIC references |

---

## License

MIT License — free to reference and reuse in accounting, bookkeeping, and fintech tooling.
