# MuseAI SEO & GEO Toolkit

Open templates, RFC 9309 AI crawler checklists, and `llms.txt` reference files for optimizing websites for Google Search and AI answer engines (GEO).

Built alongside **[MuseAI SEO Tools](https://museaiseotools.com/)** (76 free, client-side browser utilities across 8 languages) and the **[MuseAI SEO Analyzer Chrome Extension](https://chromewebstore.google.com/detail/museai-seo-analyzer/ibpbpbdjnpdeggkjegahpcbiafikfood)** (`30.8 KiB`, zero data collection).

---

## Included Templates

- [`templates/llms.txt`](./templates/llms.txt) — Spec-compliant `/llms.txt` starter structure (H1, blockquote summary, curated H2 documentation sections, under 2,000–4,000 tokens).
- [`templates/robots-ai-search-friendly.txt`](./templates/robots-ai-search-friendly.txt) — Sample `robots.txt` separating AI Search citation bots (`OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `Claude-SearchBot`) from model-training scrapers (`GPTBot`, `Google-Extended`, `CCBot`, `Bytespider`).

---

## Live Browser Tools (Zero Signup, Client-Side)

### AI Search (GEO) & Technical SEO
- **[LLMs.txt Generator & Validator](https://museaiseotools.com/tool/llms-txt-generator)** — Build and validate `/llms.txt` files with live H1/H2 spec checks and token budget tracking.
- **[AI Bot Robots.txt Checker](https://museaiseotools.com/tool/ai-bot-robots-checker)** — Evaluate RFC 9309 longest-match precedence across 10 AI crawlers (`GPTBot`, `OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended`, `Applebot-Extended`, `CCBot`, etc.) for any path (`/`, `/blog/`, `/docs/`).
- **[JSON-LD Schema Markup Generator](https://museaiseotools.com/tool/schema-markup-generator)** — Generate formatted `Article`, `FAQPage`, `Product`, `SoftwareApplication`, `LocalBusiness`, and `Organization` JSON-LD blocks.

### Chrome Extension: MuseAI SEO Analyzer
- **Install:** [Chrome Web Store](https://chromewebstore.google.com/detail/museai-seo-analyzer/ibpbpbdjnpdeggkjegahpcbiafikfood)
- **Privacy Policy:** [museaiseotools.com/chrome-extension-privacy](https://museaiseotools.com/chrome-extension-privacy)
- **What it audits locally inside the popup:**
  - On-page SEO & AI Search (GEO) scores, title/meta lengths, canonical URLs, HTTPS, viewport, and word count
  - `robots.txt` AI crawler access and `/llms.txt` index detection on the active domain
  - Page token length estimate + one-click clean Markdown copy
  - Indented H1–H6 heading outline with on-page highlighter
  - Internal, external, and `nofollow` link filters + missing image `alt`/dimension checks
  - Open Graph & Twitter search/social preview cards
  - JSON-LD structured data inspector + plain-text or JSON export

### Additional Browser Suites (76 Tools, 8 Languages)
Available in English (`en`), French (`fr`), German (`de`), Spanish (`es`), Portuguese (`pt`), Arabic (`ar`), Japanese (`ja`), and Korean (`ko`) at **[museaiseotools.com](https://museaiseotools.com/)**:
- **Local PDF Studio:** Merge, split, compress, and convert PDFs in browser memory.
- **Image Optimization:** Client-side HEIC, AVIF, WebP, SVG, JPG, and PNG conversion and compression.
- **Student & Developer Helpers:** [College Essay & Readability Grader](https://museaiseotools.com/tool/essay-readability-grader), OCR text extraction, case converters, and JSON formatters.
- **Technical Guides:** 20 engineering & SEO guides covering HTTP status codes, JSON-LD, AI crawler policies, and `llms.txt`.

---

## Quick Usage

1. Copy [`templates/llms.txt`](./templates/llms.txt) or generate yours visually via [LLMs.txt Generator & Validator](https://museaiseotools.com/tool/llms-txt-generator), then upload to `https://yourdomain.com/llms.txt`.
2. Test your existing `robots.txt` against 10 AI crawlers using the [AI Bot Robots.txt Checker](https://museaiseotools.com/tool/ai-bot-robots-checker) before deploying [`templates/robots-ai-search-friendly.txt`](./templates/robots-ai-search-friendly.txt).
3. Inspect any live page with [MuseAI SEO Analyzer](https://chromewebstore.google.com/detail/museai-seo-analyzer/ibpbpbdjnpdeggkjegahpcbiafikfood).

---

## Verified Public Listings & Articles

- **Product Hunt:** [MuseAI SEO Tools on Product Hunt](https://www.producthunt.com/products/museai-seo-tools)
- **Dev.to Technical Breakdown:** [How We Built a 30.8 KiB Client-Side SEO & AI Search (GEO) Chrome Extension + 76 Browser Tools](https://dev.to/raxawaleed/how-we-built-a-308-kib-client-side-seo-ai-search-geo-chrome-extension-76-browser-tools-1mjk)
- **F6S Startup Profile:** [MuseAI SEO Tools on F6S](https://www.f6s.com/museai-seo-tools)
- **AI Agents Info:** [MuseAI SEO Tools Directory Page](https://www.aiagentsinfo.com/directory/museai-seo-tools)
- **SaaSHub:** [MuseAI SEO Tools on SaaSHub](https://www.saashub.com/museai-seo-tools)
- **Chrome-Stats:** [MuseAI SEO Analyzer Stats & Safety](https://chrome-stats.com/d/ibpbpbdjnpdeggkjegahpcbiafikfood)
- **Live `/llms.txt`:** [https://museaiseotools.com/llms.txt](https://museaiseotools.com/llms.txt)
