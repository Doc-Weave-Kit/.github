<h1 align="center">Doc Weave Kit</h1>

<p align="center"><strong>Documents, engineered better.</strong></p>

<p align="center">Open-source tools for document generation, streaming data and browser-based document preview.</p>

<p align="center"><a href="https://doc-weave-kit.github.io/">Website</a> · <a href="https://github.com/Doc-Weave-Kit/.github/blob/main/profile/README.zh-CN.md">简体中文</a></p>

Doc Weave Kit is a collection of focused projects built for real engineering workflows. Read large datasets, generate spreadsheets and PDF reports, and preview documents in the browser. Use each project independently or combine them into a complete document-processing workflow.

## The toolkit

| Project | Purpose | Technology |
| --- | --- | --- |
| [RowBind](https://github.com/Doc-Weave-Kit/RowBind) | Stream CSV, XLSX and XLSB into Java objects, with batch processing, field mapping and optional SQL Server Bulk Copy integration. | Java 8+ |
| [SheetWeave](https://github.com/Doc-Weave-Kit/SheetWeave) | Generate XLSX and XLSB reports with composable Java APIs, streaming writers, reusable styles and column profiles. | Java 8+ |
| [PdfWeave](https://github.com/Doc-Weave-Kit/PDFWeave) | Compose PDF 1.7 documents with reusable Java components, flexible layouts, tables, pagination and vector drawing. | Java 8+ |
| [DocMonocle](https://github.com/Doc-Weave-Kit/DocMonocle) | Preview spreadsheets, text, Markdown, PDF, Word and PowerPoint documents in a read-only browser viewer. | React / TypeScript |

[Try the DocMonocle live demo](https://doc-weave-kit.github.io/DocMonocle/)

## Engineering principles

- **Focused and composable** — practical APIs, reusable components and layouts defined in code.
- **Streaming first** — favor streaming, bounded memory use and on-demand rendering wherever appropriate.
- **Minimal dependencies** — RowBind core, SheetWeave and PdfWeave rely on the JDK alone; integrations introduce dependencies only as needed.
- **Correctness and maintainability** — prioritize format correctness, clear architecture, testing and documented limitations.
- **Open by design** — source code, documentation, examples and roadmaps are available for inspection. See each repository for licensing and compatibility details.

## Related projects

General-purpose developer utilities and everyday tools are maintained under [Everyday Kit](https://github.com/Everyday-Kit).

Issues, suggestions and contributions are welcome.

---

<p align="center"><a href="https://doc-weave-kit.github.io/">Website</a> · <a href="https://github.com/orgs/Doc-Weave-Kit/repositories">All repositories</a></p>
