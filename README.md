# NewMoon Importers

Node.js scripts for importing structured content into Directus[^directus] of NewMoon.

**Compatible with NewMoon `2.*.*` and later.** The article importer targets the NewMoon 2.x Directus schema (multi-site articles, `articles_sites`, current block types, and related collections). Older NewMoon 1.x instances are not supported.

This repository currently contains a working importer for **articles** (`example-articles/`).

## ETL methodology

Importers here follow a classic **ETL** split: **Extract**, **Transform**, and **Load**.

- **Extract** — Pulling data from your sources (CMS exports, APIs, files, databases, scrapers, and so on).
- **Transform** — Cleaning, normalizing, and mapping that data into the payload shapes Directus expects (fields, relations, blocks, locales).

Those two steps are **not** provided by this repository. You implement extract and transform in your own pipelines, jobs, or scripts according to your sources and rules.

- **Load** — Creating or updating records in Directus from already-prepared payloads. The examples and helpers in this repo (for example `importArticle` and the article demo scripts) cover **this** part: they take structured input and perform the Directus writes, uploads, and relations.

In short: this project is a **Load** toolkit and reference; **Extract** and **Transform** stay with you as the user of the repo.

### Example: ETL with `importArticle`

Below, **extract** and **transform** are sketched as plain functions; **load** is `importArticle` from this repo. The payload shape matches `example-articles/import-article-basic.js`. Adjust UUIDs, paths, and text to your Directus project (full field reference: [example-articles/README.md](./example-articles/README.md)).

```javascript
// Run from repo root with Node 18+ (same ESM setup as this project).
import { readFile } from 'node:fs/promises';
import path from 'node:path';
import { importArticle } from './example-articles/lib/helpers.js';
import { writeImportLog } from './utils/write-log.js';

// --- Extract: replace with fetch(), DB driver, CMS SDK, etc. ---
async function extract() {
  const json = await readFile('./data/source-articles.json', 'utf8');
  return JSON.parse(json); // e.g. [{ title, slug, bodyHtml, ... }, ...]
}

// --- Transform: map into the importer’s payload shape (basic layout) ---
function transform(row) {
  return {
    content_type: 'YOUR_ARTICLES_CONTENT_TYPE_UUID',
    status: 'published',
    layout: 'basic',
    date_created: row.dateCreated, // optional; applied in a follow-up update
    published_date: row.publishDate, // maps to Directus publish_date
    featured_image_path: row.coverImagePath, // optional; path relative to cwd
    sites: ['YOUR_SITE_UUID'], // required when articles_sites exists
    categories: ['YOUR_CATEGORY_UUID'], // optional
    translations: [
      {
        languages_code: 'en',
        title: row.titleEn,
        slug: row.slugEn, // ignored on write if slug is read-only in Directus
        short_description: `<p>${row.teaserEn}</p>`,
      },
      {
        languages_code: 'hy',
        title: row.titleHy,
        slug: row.slugHy,
        short_description: `<p>${row.teaserHy}</p>`,
      },
    ],
    content_blocks: [
      {
        type: 'block_title',
        data: { font_size: 'h3', column_size: '1/1' },
        translations: [
          { languages_code: 'en', title: row.sectionTitleEn },
          { languages_code: 'hy', title: row.sectionTitleHy },
        ],
      },
      {
        type: 'block_richtext',
        data: { font_size: 'base', column_size: '1/1' },
        translations: [
          { languages_code: 'en', content: row.bodyHtmlEn },
          { languages_code: 'hy', content: row.bodyHtmlHy },
        ],
      },
      {
        type: 'block_alert',
        data: { variant: 'info' },
        translations: [
          { languages_code: 'en', title: 'Note (EN)', content: row.alertHtmlEn },
          { languages_code: 'hy', title: 'Նշում (HY)', content: row.alertHtmlHy },
        ],
      },
      {
        type: 'block_image',
        data: { image_size: '1/1', alignment: 'left' },
        translations: [
          {
            languages_code: 'en',
            image_path: row.imagePath,
            image_alt_text: row.imageAltEn,
          },
          {
            languages_code: 'hy',
            image_path: row.imagePath,
            image_alt_text: row.imageAltHy,
          },
        ],
      },
      {
        type: 'block_video',
        data: { type: 'url', video_size: '1/1' },
        // NewMoon requires video_url on translations (at least one language)
        translations: [
          { languages_code: 'en', video_url: row.videoUrl },
          { languages_code: 'hy', video_url: row.videoUrl },
        ],
      },
      {
        type: 'block_gallery',
        upload_files_paths: row.galleryUploadPaths,
        gallery_items: (row.galleryItems ?? []).map((item, i) => ({
          order: i + 1,
          image_path: item.path,
          translations: [
            { languages_code: 'en', image_alt_text: item.altEn },
            { languages_code: 'hy', image_alt_text: item.altHy },
          ],
        })),
      },
      {
        type: 'block_accordions',
        data: { column_size: '1/1' },
        accordions: row.accordions ?? [],
      },
      {
        type: 'block_embed',
        data: { mode: 'code', code: row.embedHtml },
      },
    ],
  };
}

// --- Load: provided by this repository ---
const rows = await extract(); // EXTRACT
const imported = [];
const importLogsDir = path.resolve(process.cwd(), 'example-articles/import-logs');

for (const row of rows) {
  const payload = transform(row); // TRANSFORM
  const result = await importArticle(payload); // LOAD
  imported.push(result);
  console.log('Created article', result.id);
}

const logPath = await writeImportLog(importLogsDir, 'articles.imported', imported);
console.log('Snapshot for remove.articles.js:', logPath);
```

Runnable copy of this payload: `example-articles/import-article-basic.js`. For attachments (Word/Excel/PDF/ZIP) use `layout: 'advanced'` — see `example-articles/import-article-advanced.js`.

## Requirements

- **NewMoon `2.*.*`** (Directus backend with NewMoon 2.x collections and validation hooks)
- Node.js 18+
- Access to a Directus instance
- A static API token with required collection permissions

## Setup

1. Install dependencies:

```bash
npm install
```

1. Configure environment in project root `.env`:

```env
DIRECTUS_URL=your.cms.url.here
DIRECTUS_IMPORTER_TOKEN=your_static_token_here
```

   Create a **static token** in Directus for an administrative account with the permissions needed for your import. See [how to generate a token](https://youtu.be/FR_cDNCzRa8?si=kNZmPx2TDjX5RdWH&t=350) (video).

> ⚠️ **Important — revoke the token after import**  
> When imports are finished, **revoke or rotate** that token in Directus (delete it or issue a new one) so the credential is not left active longer than necessary. Remove or update `DIRECTUS_IMPORTER_TOKEN` in `.env` if you no longer need it.

## Project structure

- `example-articles/`
  - `import-article-basic.js` — basic layout demo
  - `import-article-advanced.js` — advanced layout (attachments, info cards) demo
  - `lib/helpers.js` — `importArticle(payload)`
  - `remove.articles.js` — delete articles from a snapshot file
  - `attachments/` — sample images for demos
  - `files/` — sample document attachments (e.g. `.docx`, `.xlsx`) for advanced demo
  - `README.md` — payload shapes, blocks, env, usage
- `utils/` — `write-log.js` (`writeImportLog`), `timestamp.js` (log filename timestamps)

## Importer Scripts

### Articles importer

Creates articles with translations, featured image upload, site links, advanced extras when using `layout: 'advanced'`, and content blocks. Payload options and optional fields are documented in:

- **Docs:** [example-articles/README.md](./example-articles/README.md)

#### Run demos (from repo root)

```bash
node example-articles/import-article-basic.js
node example-articles/import-article-advanced.js
```

Replace demo UUIDs (`content_type`, `sites`, `categories`) with ids from **your** Directus instance before running.

#### Uploads

Supported local file extensions:

- **Images:** `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`, `.svg`, `.avif`
- **Documents / archives:** `.pdf`, `.doc`, `.docx`, `.xls`, `.xlsx`, `.zip`

#### Advanced attachments (`layout: 'advanced'`)

Use `attachment_paths` or `attachments` to upload files into `file_attachments`.

NewMoon stores a downloadable file **per language** on `file_attachments_translations`. The importer sets both `file_name` and `file` (Directus file id) for each locale. If NewMoon auto-creates empty translation rows on create, those rows are **updated** (so `file` is set) instead of duplicated.

```js
layout: 'advanced',
attachment_paths: ['files/article_p.docx', 'files/article_e.xlsx'],
```

#### `block_video`

NewMoon validates a video URL on create via translations. Put `video_url` on `translations[]` (at least one language), not only on `data`. Nested translations are sent on create. Legacy `data.video_url` is still accepted and copied to `en` / `hy` when `translations` is omitted.

## Notes

- `import-logs/` outputs are typically ignored by git.
- `date_created` in Directus is set on create; the article importer can apply a custom value in a follow-up update—see `example-articles/README.md`.
- After import, revoke or rotate `DIRECTUS_IMPORTER_TOKEN` (see Setup above).

---

[^directus]: Directus is a backend CMS of NewMoon project: [https://directus.io/docs/](https://directus.io/docs/)

