# Fullbleed

Generate PDFs from HTML and CSS in **Python, Go, Rust, Node.js, PHP, C# or the browser**.
[Fullbleed](https://github.com/fullbleed-engine/fullbleed-official) is an MIT-licensed
Rust engine for print documents. It lays out the page and embeds your fonts.

**[Make an invoice](https://docs.fullbleed.dev/invoice-generator/)** ·
**[Design a thermal receipt](https://docs.fullbleed.dev/receipt-generator/)** ·
**[Turn Markdown into a PDF](https://fullbleed-engine.github.io/fullbleed-node/)**

Each editor runs in your browser without an account. Start with the sample, change
a line and download the PDF. The invoice editor also exports a Python or Node.js
project. The receipt editor exports a Python project and a 384- or 576-dot PNG.

<a href="https://docs.fullbleed.dev/assets/showcase/invoice.pdf"><img src="https://docs.fullbleed.dev/assets/showcase/invoice-1.png" width="48%" alt="Northstar Studio invoice with expressive typography, an itemized table, and a forest-green total panel."></a>
<a href="https://docs.fullbleed.dev/assets/showcase/report.pdf"><img src="https://docs.fullbleed.dev/assets/showcase/report-1.png" width="48%" alt="Common Ground community report with large typography and an illustrated landscape."></a>

Open either PDF above or edit its HTML and CSS in your browser.

[Edit the Northstar invoice](https://docs.fullbleed.dev/playground/#invoice) ·
[Edit the Common Ground report](https://docs.fullbleed.dev/playground/#report) ·
[Compare HTML and Python components](https://docs.fullbleed.dev/guides/showcase-authoring/)

## Make an invoice from the terminal

[Install Fullbleed Print](https://docs.fullbleed.dev/guides/html-to-pdf-cli/#install-fullbleed-print)
on Windows, macOS or Linux. In an empty folder, run

```sh
fullbleed-print demo
```

Open `fullbleed-demo/invoice.pdf`. Change `Maple` to `Pine` in
`fullbleed-demo/invoice.html`, save it and print a second copy.

```sh
fullbleed-print fullbleed-demo/invoice.html revised.pdf --css fullbleed-demo/invoice.css
```

Look for **Pine & Finch** in `revised.pdf`. The original PDF stays in the demo folder.

<details>
<summary>Try the same edit with Node.js 22 or newer</summary>

Start in a fresh folder.

```sh
npx fullbleed@0.19.0 demo
```

Change `Maple` to `Pine` in `fullbleed-demo/invoice.html` and save it. Then run

```sh
cd fullbleed-demo
npx fullbleed@0.19.0 render invoice.html --css invoice.css -o revised.pdf
```

Open `revised.pdf` in the demo folder.
[Continue with Node.js](https://docs.fullbleed.dev/getting-started/node/#try-the-invoice).

</details>

## Start with your stack

Browse the [documentation](https://docs.fullbleed.dev/) or [find a PDF guide](https://docs.fullbleed.dev/guides/) by language, framework or task.
Try [React examples](https://docs.fullbleed.dev/guides/#q=React)
or [Jupyter notebooks](https://docs.fullbleed.dev/guides/#q=Jupyter).

| Stack | Guides and runnable starters | Source |
| --- | --- | --- |
| Command line | [Print HTML](https://docs.fullbleed.dev/guides/html-to-pdf-cli/) · [Markdown, Word and ODT](https://docs.fullbleed.dev/guides/pandoc-pdf/) | [Fullbleed Print](https://github.com/fullbleed-engine/fullbleed-official/tree/master/packages/fullbleed-print) |
| Docker | [Pipe HTML to PDF](https://docs.fullbleed.dev/guides/docker-html-to-pdf/) · [Print a ride card](https://docs.fullbleed.dev/guides/docker-html-to-pdf/#try-the-included-itinerary) | [Dockerfile](https://github.com/fullbleed-engine/fullbleed-official/blob/master/packages/fullbleed-print/Dockerfile) |
| GitHub Actions | [Print a README on pull requests](https://github.com/fullbleed-engine/pdf-action/tree/v1.0.0#print-your-readme) | [PDF action](https://github.com/fullbleed-engine/pdf-action) |
| Python | [Quickstart](https://docs.fullbleed.dev/getting-started/quickstart/) · [CLI](https://docs.fullbleed.dev/cli/commands/#render-the-northstar-invoice) · [FastAPI, Flask, and Django](https://docs.fullbleed.dev/guides/web-frameworks/) | [Engine and Python package](https://github.com/fullbleed-engine/fullbleed-official) |
| Go | [Edit the Northstar invoice](https://docs.fullbleed.dev/getting-started/go/#edit-the-northstar-invoice) · [Batch letters](https://docs.fullbleed.dev/getting-started/go/#print-a-batch-of-letters) | [Go package](https://github.com/fullbleed-engine/fullbleed-go) |
| Rust | [Rust quickstart](https://docs.fullbleed.dev/getting-started/rust/) | [Rust engine](https://github.com/fullbleed-engine/fullbleed-official) |
| Node.js | [Quickstart](https://docs.fullbleed.dev/getting-started/node/) · [Next.js](https://docs.fullbleed.dev/guides/nextjs-pdf/) | [JavaScript package](https://github.com/fullbleed-engine/fullbleed-node) |
| Browser | [Browser SDK](https://docs.fullbleed.dev/guides/browser-pdf/) · [Add a PDF button](https://docs.fullbleed.dev/guides/browser-pdf/#add-a-pdf-download-button-to-an-html-page) · [Demo](https://fullbleed-engine.github.io/fullbleed-node/button/) | [Browser examples](https://github.com/fullbleed-engine/fullbleed-node/tree/main/examples) |
| React | [Edit a ticket](https://fullbleed-engine.github.io/fullbleed-node/react/) · [Print a component](https://docs.fullbleed.dev/guides/react-pdf/#print-an-existing-react-component) · [TypeScript invoice](https://docs.fullbleed.dev/guides/react-pdf/#build-an-invoice-with-document-components) | [Ticket JSX and print CSS](https://github.com/fullbleed-engine/fullbleed-node/tree/v0.19.0/examples/react-print) |
| PHP and Laravel | [Edit a repair ticket](https://docs.fullbleed.dev/guides/php-pdf/) · [Queue a Blade view](https://docs.fullbleed.dev/guides/php-pdf/#queue-a-blade-view) | [Composer package](https://github.com/fullbleed-engine/fullbleed-php) |
| C# / .NET | [.NET quickstart](https://docs.fullbleed.dev/getting-started/dotnet/) | [.NET bindings](https://github.com/fullbleed-engine/fullbleed-dotnet) |

Component authoring guides cover [Python](https://docs.fullbleed.dev/guides/python-components/),
[JavaScript and JSX](https://docs.fullbleed.dev/guides/javascript-components/), and
[C# (alpha)](https://docs.fullbleed.dev/guides/csharp-components/).

Fullbleed lays out static print documents using its own HTML/CSS engine. Check
the guide for your stack for supported features and deployment requirements.

## More examples

<a href="https://docs.fullbleed.dev/assets/matplotlib-report/report.pdf"><img src="https://docs.fullbleed.dev/assets/matplotlib-report/report-1.png" width="48%" alt="Fieldnote logistics report with a large navy headline, three summary metrics, a teal Matplotlib line chart, and a lime annotation panel."></a>
<a href="https://docs.fullbleed.dev/assets/arabic-invoice/invoice.pdf"><img src="https://docs.fullbleed.dev/assets/arabic-invoice/invoice.png" width="48%" alt="Nawa Studio invoice with Arabic and English text, a dark green title panel, coral accents, and an itemized service table."></a>

[Build the Matplotlib chart report](https://docs.fullbleed.dev/guides/matplotlib-pdf/)
· [Create an Arabic and English invoice](https://docs.fullbleed.dev/guides/arabic-pdf/)
· [Export a pandas DataFrame](https://docs.fullbleed.dev/guides/pandas-to-pdf/)

[Explore the templates and PDFs](https://docs.fullbleed.dev/examples/), or
[edit a React app with automatic previews](https://docs.fullbleed.dev/guides/react-pdf/).

The Rust quickstart was included in
[This Week in Rust #672](https://this-week-in-rust.org/blog/2026/10/07/this-week-in-rust-672/#projecttooling-updates)
on 7 October 2026.

## Help improve Fullbleed

For setup, styling, or integration questions,
[ask in Q&A](https://github.com/fullbleed-engine/fullbleed-official/discussions/new?category=q-a).
Include your language or framework and a small fictional example.

[Report a rendering issue](https://github.com/fullbleed-engine/fullbleed-official/issues/new?template=bug_report.yml)
with a small HTML/CSS reproduction, improve a guide, or contribute an example.
The [contributing guide](https://github.com/fullbleed-engine/fullbleed-official/blob/master/CONTRIBUTING.md)
explains how to get started.

To help fund maintenance, release testing and documentation,
[support Fullbleed](https://docs.fullbleed.dev/support/) with a monthly sponsorship
or a one-time contribution.
