# Web Tooling Reference

An open reference for the four things that decide how machines read a web page: the tags in your `<head>`, your structured data, your redirect chain, and `/llms.txt`.

**Live site: [anupampathak509-hash.github.io](https://anupampathak509-hash.github.io/)**

Four pages, each a flat reference table plus the minimum explanation needed to use it:

| Page | Covers |
|---|---|
| [HTML meta tags](https://anupampathak509-hash.github.io/meta-tags.html) | Core tags, robots directives, Open Graph, Twitter Cards, icons, and a table of tags no search engine uses |
| [JSON-LD structured data](https://anupampathak509-hash.github.io/schema-markup.html) | Minimum valid markup for the 8 types that produce rich results, plus 3 silent failure modes |
| [llms.txt](https://anupampathak509-hash.github.io/llms-txt.html) | The format and spec, with the published adoption and usage data rather than the hype |
| [HTTP redirects](https://anupampathak509-hash.github.io/http-redirects.html) | 301 vs 302 vs 307 vs 308, chain limits, Nginx / Apache / Cloudflare configs |

## Why this exists

Most references for this material are either vendor documentation spread across a dozen pages, or blog posts that confidently repeat things that stopped being true years ago. `meta name="keywords"` has done nothing since 2009 and still appears in generated boilerplate. This site states what is documented, cites the primary source, and marks clearly where the evidence is genuinely contested — `llms.txt` being the obvious case.

## Principles

- **Testable only.** Nothing on this site is unverifiable by inspecting a response header or a rendered DOM. No ranking tactics, no algorithm speculation.
- **Primary sources cited.** Every page ends with links to the specification or the official documentation it is derived from.
- **No tracking.** Static HTML and one stylesheet. No analytics, no fonts loaded from a third party, no JavaScript.
- **Honest about uncertainty.** Where measurements contradict the common claim, the page shows the measurements.

## Running locally

No build step. It is HTML and one CSS file.

```bash
git clone https://github.com/anupampathak509-hash/anupampathak509-hash.github.io
cd anupampathak509-hash.github.io
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Contributing

Corrections are very welcome, especially:

- Specification links that have moved or died
- Fields or directives that changed behaviour
- Measurements that supersede the studies cited on the `llms.txt` page

Open an issue, or send a pull request with a source. Factual corrections get merged quickly. New reference topics are welcome if they meet the same bar: documented, stable, and testable from the wire.

## Related

- [llms-txt-cli](https://github.com/anupampathak509-hash/llms-txt-cli) — CLI that builds an `llms.txt` from a sitemap
- [seo-meta-tags-cheatsheet](https://github.com/anupampathak509-hash/seo-meta-tags-cheatsheet) — the meta tags page as a single copy-paste markdown file
- [Click Tool Suite](https://clicktoolsuite.com/) — browser-based implementations of several of the checks described here

## License

MIT. Reuse the reference text freely with attribution.
