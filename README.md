# Structured Paper Search

A Biorouter extension for scholarly paper search.

Final release. Scholarly paper search, now part of Literature, which replaces this extension. It keeps working until you switch, and gets no further updates.

Current version: **0.2.0**

> **Sunset.** Structured Paper Search is now part of Literature (BAAM id literatureagent). This extension gets no further updates. Why: Its searches (OpenAlex, Crossref, PubMed, Semantic Scholar, bioRxiv) are now part of Literature, which also adds Unpaywall. Use instead: Install Literature from BAAM and use literature_get in place of this extension's call tool.

This is a Biorouter extension (a `.brxt` bundle) built on the BRXT adapter kit
1.0.0. Install it from BAAM in Biorouter, or from a file:

```bash
biorouter extension install dist/structuredpapersearchagent.brxt
```

## Tools

- `papersearch_status`: shows which targets are configured, their routes and which settings are present. It never shows a value and makes no network call.
- `papersearch_get`: reads from a target. It sends `GET`, or `POST` on routes declared as reads, and is marked read only, so Biorouter's Smart approval runs it without asking.

## Targets

| Target | Base URL | Credential | Reads | Writes |
| --- | --- | --- | --- | --- |
| `openalex` | `https://api.openalex.org` | none | GET `/**` | none |
| `crossref` | `https://api.crossref.org` | none | GET `/**` | none |
| `pubmed` | `https://eutils.ncbi.nlm.nih.gov/entrez/eutils` | none | GET `/*.fcgi` | none |
| `semantic_scholar` | `https://api.semanticscholar.org/graph/v1` | `SEMANTIC_SCHOLAR_API_KEY` (header, optional) | GET `/**` | none |
| `biorxiv` | `https://api.biorxiv.org` | none | GET `/**` | none |

## Settings

| Variable | Required | Secret | Purpose |
| --- | --- | --- | --- |
| `SEMANTIC_SCHOLAR_API_KEY` | no | yes | Optional Semantic Scholar API key, sent only to api.semanticscholar.org |
| `PAPER_SEARCH_CONTACT_EMAIL` | no | no | Contact email for scholarly APIs that ask callers to identify themselves |
| `STRUCTURED_PAPER_SEARCH_LOG_LEVEL` | no | no | Logging level |

## How it protects your credentials

- Each credential is attached only to requests for its own target's host. A full URL
  that names another host, a path starting with `//`, plain `http` and a redirect to
  another host are all refused, so a prompt that names a URL cannot move a key off
  the service it belongs to.
- Reads use `GET`, or `POST` on the routes declared as reads. Writes go through a
  separate tool that Biorouter asks you to approve every time, and only to declared
  routes.
- The extension never runs a local command. Use Biorouter's Developer shell for that.
- Credential values never appear in tool results, error messages or logs.

## Develop and release

```bash
uv sync
uv run python -m unittest discover -s tests -v   # contract tests and leak suite
uv run python scripts/build_brxt.py               # writes dist/structuredpapersearchagent.brxt and SHA256SUMS
uv run python scripts/version.py X.Y.Z            # moves every version string together
```

Push a tag `vX.Y.Z` equal to the manifest version to publish a release. The release
workflow refuses any other tag. Do not edit `src/structuredpapersearchagent/_kit/` or `tests/kit_testing/`:
they are vendored from the kit in the Biorouter repository
(`scripts/brxt-adapter-kit/`, documented in `docs/extensions/brxt-adapter-kit.md`).

## Provenance and credits

Made by the Baranzini Lab (Wanjun Gu, UCSF).

Original work of the Baranzini Lab.

Version 0.2.0 was the final release under the historical ID `structuredpapersearchagent`. Its successor has the approved catalog ID [`literature`](https://github.com/BaranziniLab/biorouter-literature).

The extension and the Biorouter BRXT adapter kit 1.0.0 used for this release are licensed under Apache-2.0.

### Data and services

The catalog credits the following services for version 0.1.0.

- **bioRxiv and medRxiv API** was provided by Cold Spring Harbor Laboratory. The archived policy record found no API-wide terms on the service page. Each preprint’s metadata identifies its own license.
- **Crossref REST API** was provided by Crossref. The catalog records broad reuse rights for almost all metadata. Publishers or authors may hold copyright in abstracts. Crossref requests a contact email for its polite pool. [Crossref API documentation](https://www.crossref.org/documentation/retrieve-metadata/rest-api/)
- **OpenAlex API** was provided by OurResearch. OpenAlex releases its records under the CC0 public-domain dedication. The catalog separately records service pricing and request limits as of November 28, 2026. [OpenAlex pricing](https://help.openalex.org/access/pricing.md) · [OpenAlex authentication](https://help.openalex.org/api/authentication.md)
- **Semantic Scholar Graph API v1** was provided by Allen Institute for AI. The recorded agreement grants limited, non-exclusive, terminable access. Individual datasets and third-party content retain their own licenses. The agreement restricts redistribution or sublicensing of the API and sets rate limits. It calls for attribution to Semantic Scholar and for research publications to cite The Semantic Scholar Open Data Platform. [Semantic Scholar API license](https://www.semanticscholar.org/product/api/license)
- **NCBI E-utilities** was provided by the National Center for Biotechnology Information, US National Library of Medicine. NLM claims no copyright in PubMed abstracts. Publishers or authors may hold those rights. NCBI places no restrictions on the molecular data it holds, and submitters may claim rights in their data. NCBI’s policy asks scripts to identify the tool and contact email, respect rate and scheduling limits, and show its disclaimer and copyright notice to users. [NCBI policies](https://www.ncbi.nlm.nih.gov/home/about/policies/)

### Contributors

- Wanjun Gu, Baranzini Lab, UCSF: author

This extension's copyright line and licence are in `LICENSE` and `NOTICE`.

Curated and organized by Wanjun Gu, Baranzini Lab, UCSF.

## License

Apache-2.0. See `LICENSE` and `NOTICE`.
