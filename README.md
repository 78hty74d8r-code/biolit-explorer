# BioLit Explorer

A lightweight biomedical literature workspace designed for biology students and early-stage researchers. It connects to the public PubMed database through NCBI E-utilities and provides an interface for exploring and organizing literature.

## Features
- Live PubMed keyword and Boolean search (up to 25 records per query)
- Publication-year filtering and relevance/date sorting
- Published abstracts, citation metadata and direct PubMed links
- Publication-year distribution for the displayed results (not a corpus-wide analysis)
- Browser-local reading list and CSV export
- Offline demo with clearly labeled synthetic records
- Responsive layout, keyboard-accessible controls, and no required API key or server

## Run locally
Open `index.html` in a modern browser, or serve the folder with `python -m http.server 8000` and visit `http://localhost:8000`. Live search requires internet access and a reachable NCBI API. Use the offline demo to explore the interface without network access.

## Deploy on GitHub Pages
Create a public repository called `biolit-explorer`, upload `index.html` and this README to its root, and commit. In Settings → Pages, choose Deploy from a branch, `main`, `/ (root)`, then Save. After a successful deployment, use the URL shown in Settings → Pages.

## Architecture
Vanilla HTML, CSS and JavaScript. ESearch retrieves PubMed IDs; EFetch retrieves XML citation records and abstracts. Requests are sequential and spaced by at least 500 ms per page. Records are rendered as text rather than injected HTML. Reading-list metadata is stored using localStorage, with a session fallback; CSV export escapes cells. No account or API key is collected.

## Limitations and responsible use
The tool retrieves existing records; it does not generate AI summaries, validate research claims, assess study quality, or offer medical advice. Abstracts may be missing. The chart describes only the displayed records. Books and unusual XML record types may be omitted. Live availability depends on NCBI and browser networking; NCBI's unauthenticated rate limits apply. Search terms are sent to NCBI; do not enter private patient information. For a public production deployment, review NCBI's tool registration/contact guidance and usage policies. Abstracts are attributed to their original authors and publishers and are not covered by any license on this application's code.

## Development and roadmap
This initial prototype was developed with AI assistance. Future plans include DOI-aware export, MeSH-based exploration, and an optional Grok-powered, citation-grounded explanation layer. These are planned features, not implemented capabilities.

## References
- [PubMed](https://pubmed.ncbi.nlm.nih.gov/)
- [NCBI E-utilities Quick Start](https://www.ncbi.nlm.nih.gov/books/NBK25500/)
- [NCBI E-utilities usage guidance](https://eutilities.github.io/site/API_Key/usageandkey/)
- [GitHub Pages publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

Not affiliated with NCBI or xAI.
