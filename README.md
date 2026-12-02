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

## License

Apache-2.0. See `LICENSE` and `NOTICE`.
