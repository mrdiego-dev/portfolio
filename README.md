# Diego M. Rivera — Portfolio

A bilingual personal portfolio and resume for Diego M. Rivera, built with Nuxt 4, Vue, Tailwind CSS, and Nuxt i18n.

## Requirements

- Node.js 22.12+, 24.11+, or 26+
- [pnpm](https://pnpm.io/) 12

## Setup

Install the project dependencies:

```bash
pnpm install
```

## Development

Start the development server at `http://localhost:3000`:

```bash
pnpm dev
```

## Production

Build the application for production:

```bash
pnpm build
```

Generate a static version of the application:

```bash
pnpm generate
```

Preview the production build locally:

```bash
pnpm preview
```

## Resume

Resume content is maintained separately for each supported language:

- `resume-en.json` — English
- `resume-es.json` — Spanish

From a fresh checkout, run `pnpm install` and then `pnpm export` to generate both PDFs. After updating either file, use the corresponding export command:

```bash
# English: exported/resume-en.pdf
pnpm export:en

# Spanish: exported/resume-es.pdf
pnpm export:es

# Both languages
pnpm export
```

Generated PDFs are written to `exported/`. This directory is generated locally and excluded from Git.

HackMyResume generates the HTML with the Compact theme. Puppeteer downloads the matching Chrome for Testing browser during dependency installation, caches it for reuse, and downloads it again on export if it is missing. The initial download and any recovery require network access.

PDF export requires a platform supported by [Chrome for Testing](https://pptr.dev/guides/system-requirements). Minimal Linux environments may lack native libraries such as NSS or require a host policy that allows Chromium's sandbox. See [Puppeteer's troubleshooting guide](https://pptr.dev/troubleshooting) for the library and sandbox requirements. Font availability may vary by platform because the theme uses system fonts.
