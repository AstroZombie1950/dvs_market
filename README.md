# DVS Market — engine store with a Google Sheets–driven catalog

A website for a Moscow-based store selling new car engines, built from scratch in February–April 2026. The store manages its stock in a Google Sheet. The site turns each row into a catalog entry and a full product page. No database, no admin panel to learn, no build step.

**Stack:** PHP 8, vanilla JavaScript, hand-written CSS, Google Sheets API v4, Apache `mod_rewrite`

## What it does

- **Google Sheets as the CMS.** A manager adds or edits an engine in the spreadsheet, and within 30 minutes it appears on the site with its own page, specs, photos, price and SEO tags.
- **Four-level catalog:** make → model → generation → engine, built automatically from flat spreadsheet rows. URLs are readable (`/catalog/kia/rio/iii/`), breadcrumbs follow the path, and engines without a page yet are shown as "coming soon".
- **Generated product pages** (`/product/dvigatel-g4fc`): one template filled from the sheet, with around 20 specification fields, a 4-photo gallery with a lightbox, FAQ answers for each engine, and a canonical URL, title, description and Open Graph tags for each page.
- **Lead capture:** three request forms (hero, footer, modal) share one AJAX handler. A phone mask and live validation run in the browser. The server sanitises the input, normalises Russian numbers (`+7` / `8`) and sends the request to the store by email.
- **14 sections:** home, catalog, product, engine selection, how to buy, delivery, partners, FAQ, about, contacts, company details, public offer, privacy policy and cookie policy.

## How it works

```
Google Sheet ("stock")
        │  Sheets API v4
        ▼
catalog/inc/fetch-catalog.php   → rows → JSON cache (30 min TTL)
        │
        ├─ catalog/inc/build-catalog.php → make / model / generation / engine tree
        │        └─ catalog/index.php     → /catalog/{make}/{model}/{generation}/
        │
        └─ product/inc/fetch-product.php → lookup by SLUG → INSERT_* replacements
                 └─ product/index.php     → /product/{slug}
```

- **Caching:** the spreadsheet is fetched at most once every 30 minutes. The catalog and product pages share the same cache. If the API can't be reached, the site serves the last cached copy, so the catalog never goes blank.
- **Routing:** two small `.htaccess` rules map clean URLs to `catalog/index.php?path=…` and `product/index.php?slug=…`. Slugs are resolved back to the original spreadsheet names, so the table stays the only source of truth.
- **Templating:** the product page is rendered into an output buffer and filled by replacing `INSERT_*` placeholders. The layout stays plain HTML that a front-end developer can edit without touching PHP logic.
- **Safety:** every value from the spreadsheet is escaped before it is output. A missing slug returns a proper 404 page.

## Front end

- No frameworks and no bundler: about 600 lines of vanilla JS in total
- Scroll reveal and number counters on `IntersectionObserver`, header state on `requestAnimationFrame`
- Product slider, FAQ accordion, mobile menu, modal with Esc and backdrop close
- Responsive layout with BEM-style class names; fonts Oswald and Noto Sans

## SEO

- Title, description and Open Graph tags on every page, generated for products
- `sitemap.xml` with ~200 URLs, `robots.txt` that closes service folders
- Canonical URLs on product pages, breadcrumb navigation throughout
- Yandex Metrika analytics

## Spreadsheet format

The first row holds the column names, and each following row is one engine. Main columns:

| Column | Used for |
|---|---|
| Марка авто / Модель авто / Поколение авто | catalog tree and breadcrumbs |
| Номер ДВС, SLUG | engine name and product URL |
| Заголовок, МЕТА-описание, OG-описание | page SEO |
| Цена, Объем, Мощность, Крутящий момент, … | specification table |
| Изображения (список) | gallery, comma-separated paths |
| Вопрос 1–3 | FAQ block on the product page |

## Running locally

Requirements: PHP 8.0+ and Apache with `mod_rewrite` (or any shared hosting).

1. Copy the files to the web root.
2. In `catalog/inc/fetch-catalog.php`, set `SHEETS_ID` and `SHEETS_API_KEY` to your spreadsheet and Google API key.
3. In `php/form_*.php`, set the email address that receives requests.
4. Make `catalog/cache/` writable.

That's all: no database, no migrations, no build.

---

Русская версия: [README.ru.md](README.ru.md)
