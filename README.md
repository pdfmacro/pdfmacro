<p align="center">
  <img src="media/logo.png" width="72" alt="PDFMacro logo">
</p>

<h1 align="center">PDFMacro</h1>

<p align="center">
  <b>Every PDF tool, on your computer. Your files never leave your browser.</b><br>
  Edit, sign, redact, OCR, convert and automate PDFs locally, with AI that runs on your own machine.
</p>

<p align="center">
  <a href="https://pdfmacro.com/workspace"><b>Try it free</b></a> ·
  <a href="https://pdfmacro.com/pricing">$79 once, no subscription</a> ·
  <a href="https://pdfmacro.com/verify-privacy">Check that nothing is uploaded</a> ·
  <a href="https://github.com/pdfmacro/pdfmacro/issues/new/choose">Report a bug</a>
</p>

<p align="center">
  <a href="https://pdfmacro.com/film/pdfmacro-story.mp4"><img src="media/film-poster.jpg" width="800" alt="Watch the 75-second PDFMacro film"></a><br>
  <sub>▶ Watch the 75-second film</sub>
</p>

---

**This repository is PDFMacro's public tracker: bug reports, feature requests, questions and release
notes.** The app itself isn't open source; see [About this repository](#about-this-repository).

## Why local

Most PDF websites upload your file to their servers to work on it. PDFMacro does the work inside your
browser tab, on your computer.

- **Nothing is uploaded.** Contracts, HR files, medical records and bank statements stay on your
  machine. Watch your browser's Network panel while you work and see for yourself.
- **AI without sending your document away.** See [Local AI](#local-ai) below.
- **Whole folders, not one file at a time.** Workflows run the same steps on every file in a folder:
  OCR, redact, compress, Bates-stamp, save.
- **Works offline** with Pro, once the page has loaded.

<p align="center">
  <img src="media/edit.gif" width="800" alt="Editing the text of a PDF invoice in place in PDFMacro">
</p>

## Local AI

Ask a document questions, summarise it, translate it or draft from a template, with **a model running
on your own computer**.

<p align="center">
  <img src="media/ai.gif" width="800" alt="Asking a lease a question in PDFMacro, answered by a model in LM Studio on the same computer, with the page it came from">
</p>

- **Your model, on your machine.** Connect [Ollama](https://ollama.com) or
  [LM Studio](https://lmstudio.ai) running on your computer, and document excerpts go only to that
  local server. Nothing reaches PDFMacro or an AI company.
- **Or your own key.** Prefer a hosted model? Use your own OpenAI, Claude or Gemini key; the text goes
  from your browser straight to that provider, under your account.
- **Small models in the browser.** Finding names and personal details to redact, and searching by
  meaning, use small models that run in your browser tab.
- **Answers you can check.** Every answer names the page it came from; tap it to read the passage.
- **No AI subscription.** PDFMacro sells no AI credits. A local model costs nothing per question.

Set-up guide: [pdfmacro.com/local-ai](https://pdfmacro.com/local-ai).

## What it does

| Area | What you can do |
| --- | --- |
| **Edit** | Change a PDF's own text in its own fonts, add text, images, links and shapes |
| **Sign and fill** | Fill forms on the page, sign, tick and date; turn a flat form into fillable fields |
| **Redact** | Find names, numbers and contact details, remove the text from the file (not just cover it), and check the result before you save |
| **Organize** | Merge, split, reorder, rotate, crop, remove duplicate pages, add page numbers and headers |
| **Convert** | OCR scans into searchable PDFs; PDF to Word, Excel and text; Word, JPG, PNG, HEIC and TIFF to PDF; compress |
| **Legal** | Bates numbering, privilege review, redaction certificates, compare two versions |
| **Workflows** | Build the steps once, run them on a whole folder |
| **AI** | Ask a document questions with the page each answer came from, summarise, translate with the layout kept, draft from a template |

<details>
<summary><b>See it work</b>: redaction, workflows, forms</summary>

<br>

**Redaction:** the text is removed from the file and checked before you save.

<img src="media/redact.gif" width="800" alt="Redacting names and numbers in PDFMacro">

**Workflows:** one set of steps, a whole folder of files.

<img src="media/workflows.gif" width="800" alt="Running a workflow on a folder of PDFs">

**Forms:** fill and sign on the page.

<img src="media/forms.gif" width="800" alt="Filling a PDF form in PDFMacro">

</details>

## Don't trust us, check

- **Watch the network.** Open your browser's developer tools at the Network tab and run any tool. Your
  file never appears in a request. Step by step:
  [pdfmacro.com/verify-privacy](https://pdfmacro.com/verify-privacy).
- **Test the redaction.** The [PDF redaction test kit](https://github.com/pdfmacro/pdf-redaction-test-kit)
  checks whether any tool really removed redacted text or only covered it. PDFMacro's own result:
  12 of 12.
- **Read the extension's code.** [Open with PDFMacro](https://github.com/pdfmacro/open-with-pdfmacro),
  with every permission explained.
- **How it's built**, for IT and compliance reviewers:
  [pdfmacro.com/security-architecture](https://pdfmacro.com/security-architecture).

## Pricing

- **Free account:** up to 3 downloads a day, each with a small PDFMacro line on its pages, and 3 trial
  runs of the Pro tools (AI not included).
- **Lifetime licence, $79 once:** every tool and every future update, no daily limit, no line on your
  pages. No subscription. 30-day refund.
- **Teams, once:** 3 people for $149, 10 people for $399.

[See pricing](https://pdfmacro.com/pricing) · How it compares:
[Adobe Acrobat](https://pdfmacro.com/adobe-acrobat-alternative) ·
[iLovePDF](https://pdfmacro.com/ilovepdf-alternative) ·
[Smallpdf](https://pdfmacro.com/smallpdf-alternative) ·
[UPDF](https://pdfmacro.com/updf-alternative)

## Who it's for

[Law firms](https://pdfmacro.com/for-law-firms) · [HR](https://pdfmacro.com/for-hr) ·
[Accountants](https://pdfmacro.com/for-accountants) · [Healthcare offices](https://pdfmacro.com/for-healthcare) ·
[Real estate](https://pdfmacro.com/for-real-estate)

## About this repository

There's no app code here. PDFMacro's tools, including the paid ones, run in your browser, so publishing
the app would publish the licence check with it. What people need to verify is open: the
[redaction test kit](https://github.com/pdfmacro/pdf-redaction-test-kit) and the
[extension](https://github.com/pdfmacro/open-with-pdfmacro).

| You want to | Go to |
|---|---|
| Report something that doesn't work | [New issue → Bug report](https://github.com/pdfmacro/pdfmacro/issues/new/choose) |
| Ask for a feature | [New issue → Feature request](https://github.com/pdfmacro/pdfmacro/issues/new/choose) |
| Ask how to do something, or share an idea | [Discussions](https://github.com/pdfmacro/pdfmacro/discussions) |
| Billing, a refund or your account | [pdfmacro.com/contact](https://pdfmacro.com/contact) (private) |
| Report a security issue | [SECURITY.md](https://github.com/pdfmacro/.github/blob/main/SECURITY.md) (private) |

**Never attach a real document**, even a redacted one. Describe it, or attach a made-up file that shows
the same problem.

What's next: [ROADMAP.md](ROADMAP.md) · What's changed: [CHANGELOG.md](CHANGELOG.md)

<p align="center"><a href="https://pdfmacro.com"><b>pdfmacro.com</b></a></p>
