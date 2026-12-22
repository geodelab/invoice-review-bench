# Invoice Review Bench

**Would your invoice pipeline accept the wrong document ID even when the totals balance?**

[Try the editable simulation](https://geodelab.github.io/invoice-review-bench/) · [View the synthetic source invoice](sample-002.svg)

## An offline OCR experiment

In [sample 002](sample-002.svg), the printed invoice ID was `IO1-O0I-0048`. Apple Vision read the line as `Invoice no. 101-001-0048`. The difference matters if that ID is part of a duplicate check or a reconciliation key.

Across 60 synthetic Indian invoice layouts and variations, the exact ID appeared in OCR output for 48 documents. All 12 misses used the same intentionally difficult prefix. This is one repeated failure pattern, not an estimate of error rates in real invoices.

Method: 3 layouts × 5 scenarios × 4 repetitions. SVG rendered at 960 × 900 with rsvg-convert. Apple Vision accurate text recognition with language correction off. We searched each OCR line for the reference ID bounded by non-word characters or line boundaries. This measures text presence, not assignment to a field. The interactive demo uses separate simulated mistakes. No tax identifiers are valid, and no compliance checks are performed.

## Looking for design partners

Do you build invoice capture, accounts payable automation or accounting imports? We are testing a local evaluation of two extraction pipelines on the same reviewed sample. Compare proposed automatic postings, incorrect postings, errors that survive totals checks, and the manual review queue. No live accounting writes.

[Start a public pilot discussion](https://github.com/geodelab/invoice-review-bench/issues/new). Share only your workflow category and a failure pattern. Do not post invoices, contact details, credentials, identifiers or customer information. No data transfer is required for a first conversation.

Prototype developed with Codex assistance. No affiliation with OCR or accounting vendors.
