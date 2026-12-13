# Steuerbox Belegbuch

![Status: alpha](https://img.shields.io/badge/status-alpha-205782)

Turn a year of receipts into reviewed gross-expense workpapers for German tax preparation.

![Local receipt review showing an invented training invoice and its detected total](docs/demo.png)

**Not tax advice.** This does not submit to ELSTER, calculate your tax liability, determine eligibility or equate gross expenditure with a deductible amount.

## The problem

The invoice total, VAT and deductible share are different numbers. Steuerbox looks for a labelled gross total, proposes a category and leaves ambiguous records out of the totals until you review them.

## Features

Multi-file PDF/image upload, local OCR, editable keyword rules, optional model fallback for ambiguous categories, persistent local ledger with file-hash deduplication, corrections and evidence checks. Download CSV totals, a two-sheet Excel workbook and Markdown grouped by Anlage and category. Undated pending entries appear in the checklist, not as zero-euro expenses.

## Quickstart

With Git and [uv](https://docs.astral.sh/uv/):

```sh
git clone https://github.com/bhav1212/steuerbox.git
cd steuerbox
uv run --locked streamlit run app.py
```

Open <http://127.0.0.1:8501>, click **Run example**, inspect the invented `119,00 EUR` invoice and click **Confirm receipt**. Download the workbook. Running the example again does not double-count it. Text PDFs require no system OCR installation; photographs and scans require Tesseract and the `deu` language pack.

## Configuration and privacy

**Local by default.** Amount, date, category, evidence status and a content hash persist in `.work/receipts.sqlite3`; raw documents and OCR text are not archived. Keep originals separately, restrict OS access and use disk encryption. Do not expose the app as a shared upload server. Re-encoded scans may have different hashes.

Edit or copy [`config/2026.json`](config/2026.json) for the applicable year; set `RULES_FILE` and `WORK_HOME` in `.env` if needed. The home-office allowance is an annotated reference, not a deduction automatically inferred from receipts. Verify the current rules and forms: [work expenses](https://www.gesetze-im-internet.de/estg/__9.html), [daily allowance](https://www.gesetze-im-internet.de/estg/__4.html), [household services](https://www.gesetze-im-internet.de/estg/__35a.html), [donations](https://www.gesetze-im-internet.de/estg/__10b.html).

Optional: run `uv run --extra model streamlit run app.py` with local Ollama and `llama3.2`. Model suggestions are constrained to configured categories. Hosted LiteLLM providers require a configured `TAX_MODEL`, provider key, `TAX_ALLOW_HOSTED=true` and explicit UI consent; text leaves the machine and costs may apply. No model can confirm a receipt.

## Architecture

```mermaid
flowchart LR
  Files --> OCR[Local text extraction]
  OCR --> Rules[Year rules / optional classifier]
  Rules --> Review[Human correction]
  Review --> Ledger[(SQLite)]
  Ledger --> Exports[CSV / XLSX / Markdown]
```

## Roadmap

Workday log, split invoices across categories, and evidence attachments. Keep supplementary documents outside the repo.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Use invented receipts only.

## License

[MIT](LICENSE).
