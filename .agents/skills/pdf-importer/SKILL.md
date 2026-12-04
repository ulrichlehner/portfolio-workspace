---
name: pdf-importer
description: PP PDF importer knowledge and how to anonymize a PDF test sample. Use when changing or testing a PDF extractor or adding a test sample.
---

# PDF importers

- Extractors: `portfolio/name.abuchen.portfolio/src/name/abuchen/portfolio/datatransfer/pdf/`,
  tests and samples in `portfolio/name.abuchen.portfolio.tests/src/name/abuchen/portfolio/datatransfer/pdf/<bank>/`.
  Follow `portfolio/.claude/rules/pdfextractors.md` (formatting, regex conventions, test format) and keep the style
  of the surrounding code, consistency matters more than nicer code.
- Layout variants of the same booking get their own section inside `oneOf(...)`, each with the verbatim document lines above it.
- Silent fallback: `PDFImportAssistant.run()` first converts with PDFBox 3. If no extractor returns any booking
  (for example because one block throws), it retries with the legacy PDFBox 1.8 conversion and only reports errors
  if that also finds nothing. So in the app an extractor error can show up as silently missing bookings.
  Sign of the fallback in the PP log (`~/Library/Application Support/name.abuchen.portfolio.product/workspace/.metadata/.log` on macOS):
  `PDF successfully imported with PDFBox 1.8.x <file>`. Unit tests call the extractor directly and show the real error.
- Account statements: PP only reads bookings that are not available from other documents (transfers, debits, interest,
  fees, taxes). Buys, sells and dividends come from their dedicated PDFs.
- flatex: the extractor is `FinTechGroupBankPDFExtractor` (flatex, flatexDEGIRO, biw). Documents since 2026 say
  "flatexDEGIRO Bank SE", older ones "flatexDEGIRO Bank AG". Keep the name as the document prints it.

## Anonymizing a PDF test sample

1. Start from PP's debug export (File > Import > Debug: Create text from PDF), or `scripts/dev.sh pdftext`.
   Keep the header, every line, the line order, page breaks and trailing spaces exactly.
2. Personal data: replace with PP's anonymize algorithm (`PDFAnonymizeMouseListener` in the UI bundle):
   each letter becomes a random letter of random case, each digit a random digit, other characters stay.
   This applies to names, addresses, account numbers, IBANs, mandate and payment references, order numbers and document IDs.
3. Amounts: replace with plausible values of the same order of magnitude (roughly 0.75 to 1.25 times the real value,
   round amounts stay round). Keep related amounts consistent (purchase and matching debit, opening balance plus
   bookings equals closing balance). No value may equal a real one.
4. ISINs: replace with other real ISINs that do not appear in the user's documents or portfolio.
5. Dates and bank texts stay unchanged.
6. Check the result: same line count and structure as the real export, no real value left, the test fails without the fix.
