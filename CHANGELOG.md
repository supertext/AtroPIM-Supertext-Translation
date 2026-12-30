# Changelog

All notable changes to Supertext Translation for AtroPIM.

## Unreleased

### Changed

- Version reports and the ping answer name the plugin by its slug, `atropim-supertext-translation`: the GitHub repository name in lower case, the identifier Supertext uses for it everywhere (admin plane, platform-api, Plugin Health). It sent `AtroPIM-Supertext-Translation` before; Plugin Health maps the old name, so the installation keeps its history. Requests to the Supertext API keep their User-Agent.
- The demo and CI install AtroCore 2.7.15 instead of 2.7.7 (with AtroPIM 1.17.1 instead of 1.17.0), and the demo runs on PHP 8.5 instead of 8.4 (the imagick extension builds there; PHP 8.6 still waits for imagick and AtroCore).
- Supertext SDK 0.7.0 → 0.8.3. *Import translation* (HTML) now accepts a link or image address that is exactly the same as in the current source instead of refusing the segment as invalid markup. The copy also carries the SDK's API v2 classes, which the module doesn't use.
- The security scan uses Semgrep 1.190.0 (was 1.189.0); the docs screenshots and the end-to-end test use Playwright 1.66.1.

### Security

- The Supertext connection's *API URL* and *Review service URL* must use `https://` (`http://` only for `localhost` and `127.0.0.1`), so the API key is never sent unencrypted. New message in all four interface languages.

## 1.1.0 — 2026-11-26

- Added: Indonesian, Romanian, Thai and Vietnamese (`id`, `ro`, `th`, `vi`) can be chosen as Supertext languages, all with formal and informal address (Supertext SDK 0.7.0).
- Added: **Send configuration to Supertext**, a new action type (a button on the Supertext connection; the demo has it) and the console command `supertext send-configuration`: sends Supertext the installed modules (name, version) and the Supertext language of each language, so Supertext support can help better. Nothing is sent while version information is off. All four interface languages. Supertext Plugin Health 0.4.0.
- Added: support for AtroCore 2.7 and AtroPIM 1.17: the demo and CI install AtroCore 2.7.7 and AtroPIM 1.17.0 instead of AtroCore 2.6.7 and AtroPIM 1.16.11. AtroCore 2.4 and AtroPIM 1.16 stay supported.
- Changed: the screenshots in the guides show real Supertext translations (the E2E workflow takes them with the live API; version reports still go to the stand-in).

## 1.0.0 — 2026-11-09

First stable release. Every plugin release is now tested end to end against the live Supertext API (`.github/workflows/e2e.yml`).

### Added
- **Translation review** on/off per language on the Supertext connection (a checkbox next to each language's *Supertext language for …*): translations into a language with *Translation review* ticked go through Supertext's review service (Supertext Localization Review), where customers and Supertext linguists correct them on the website with a Chrome extension; corrections come back into AtroPIM with the next translation (with *Overwrite existing translations*), and texts translated before keep their (reviewed) wording. Same API key, billing, languages and messages; other languages keep going directly to Supertext. New connection setting *Review service URL* (`supertextReviewUrl`, defaults to Supertext's review service; empty turns review off everywhere; `SUPERTEXT_REVIEW_URL` overrides it). The **Languages** field and `supertext check` mark review languages. Off for existing connections. All four interface languages.
- Requests to Supertext name the module's version in the User-Agent (`AtroPIM-Supertext-Translation/<version>`).
- Export for translation (XLIFF 1.2 or HTML) and import of translated files; Supertext SDK 0.5.0. Two new action types, *Export for translation* (downloads the record's texts as `atropim-product-<id>-<language>.xlf` or `.html`) and *Import translation* (opens an upload page with a summary per record and language: imported, skipped because the source changed, not translated, formatting changed, not in the file, kept), the REST endpoints `GET /api/supertext/export` and `GET`/`POST /api/supertext/import`, and the console commands `supertext export` and `supertext import`. Files up to 10 MB, read in memory and never stored; imports need edit permission on each record.
- Support: the Supertext support form is linked in the README, the user guide and GitHub's "New issue" page.
- Docs: a demo movie at the top of the README (`docs/images/demo.gif`), recorded with a voice by `tests/docs/movie.mjs`, and an install and configuration movie (`tests/docs/movie-install.mjs`, MP4 only, not committed).

### Changed
- Tested with AtroCore 2.6.7 and AtroPIM 1.16.11 (and AtroCore 2.5.4 with AtroPIM 1.16.10); the demo and CI now install AtroCore 2.6.7 and AtroPIM 1.16.11 instead of AtroCore 2.4.7 and AtroPIM 1.16.10. AtroCore 2.4 stays supported.
- **Language mapping with combo boxes.** The Supertext connection has one combo box per AtroPIM language, *Supertext language for …*, with Supertext's languages as "Name (code)" (names in the interface language), preselected with the obvious code (`de_CH` → `de-CH`, `de` → `de-DE`, `es_ES` → `es`); languages without one (`de_LI`, `en_IE`, `fr_BE`) show *— choose —*. It replaces the text field *Language mapping* ("de_DE = de-CH" per line): its lines are moved into the combo boxes when the connection is opened or saved, nothing is lost; lines for other languages or with codes Supertext doesn't list stay and still count. Only Supertext's codes can be saved (new message `"…" is not a Supertext language`). The messages for a language without a Supertext language now say where to choose it. In English, German, French and Italian.
- Supertext SDK 0.5.0. Since 0.4.0, a target language without a mapping or an exact Supertext code uses its obvious default instead of failing: a bare `de`/`en`/`fr`/`it`/`pt` → `de-DE`/`en-US`/`fr-FR`/`it-IT`/`pt-PT`, `zh_CN` → `zh-Hans`, `es_ES` → `es`, `nl_NL` → `nl`. Languages without a default (`de_LI`, `en_IE`, `fr_BE`, `sr_RS`) still need a choice in the language mapping.
- **Language codes: no guessing.** Supertext accepts only its own codes: German, English, French, Italian and Portuguese with a region (`de-CH`, `en-US`, `pt-BR`), `zh-Hans`/`zh-Hant`, `sr-Latn`/`sr-Cyrl`, Swiss German dialects, and every other language **without** a region (`es`, `nl`, `sl`, …). The module no longer adds default regions (`es-ES`, `sl-SI`, `zh-CN` were rejected by Supertext). A language is sent with the code in the connection's **Language mapping** (formerly *Language codes*, same field), else with the Supertext code it equals apart from case and `_`/`-` (`de_CH` → `de-CH`); any other language fails with "The language … has no Supertext language yet" and nothing is sent. Sites with languages such as `es_ES`, `nl_NL`, `zh_CN` or a bare `de` need a line in the mapping (`es_ES = es`).
- The bundled Supertext SDK is now version 0.3.0 (its `V1` namespace and the API's language list).
- Version reports, the API key check result and the reachability ping now use Supertext Plugin Health 0.1.0 (bundled in `lib/supertext-plugin-health/`); Supertext SDK updated to 0.3.0. No change for sites: settings and stored state stay as they are.

### Added
- Support for PHP 8.5 (AtroCore 2.4.7 runs on PHP 8.4 and 8.5); lint and unit tests run on both.
- Read-only field **Languages** on the Supertext connection: each AtroPIM language with the Supertext code it is sent as, or *not mapped*.
- Formal/informal address is sent only for languages where Supertext offers it; for others (e.g. English) the result says "Supertext offers no formal or informal tone for … : translated with the default tone."
- New messages "The language … has no Supertext language yet …" and "Supertext offers no formal or informal tone for this language …", in English, German, French and Italian.
- Automatic API key check: when the connection is saved, on *Test connection*, on `supertext check` and when Supertext rejects the key; the latest result and its time are shown in the connection's new read-only field **API key check** (with the account and API key links for a rejected or missing key). *Test connection* now shows the check's message.
- Setting **Send version information to Supertext** (on by default; `SUPERTEXT_VERSION_REPORTS=0` turns it off for the whole installation): sends the site URL, the module, AtroPIM, PHP and SDK versions, whether a key is set and the key check's result to the Supertext Commando Center when the connection is saved, after an update and when the key check's result changes. No content, no API key and no personal data. `supertext check` sends a `check` report.
- Public ping endpoint `GET /api/supertext/ping` for the Commando Center (answers only while version reports are on).
- French and Italian interface (and German where it was missing): labels, tooltips and options, plus the action results and error messages, in the user's interface language.
- First version for AtroCore 2.4 and AtroPIM 1.16 (tested with AtroCore 2.4.7 and AtroPIM 1.16.10). All Supertext API calls go through the official Supertext PHP SDK, shipped inside the module (nothing extra to install).
- Its own message for an unsupported language pair, naming the codes ("Supertext does not support this language pair (en → xx-YY)"), in English, German, French and Italian.
- Action type *Translate with Supertext*: a button on the record (or in its *More* menu) and a mass action in the list, for products or any other entity; runs in the background with *Execute in background*; every run is logged under the action's *Executions*.
- Translates multilingual text, Markdown and rich text fields and attribute values, rich text with its formatting; fields that already have text in a target language are kept unless *Overwrite existing translations* is set.
- Action options: Supertext connection, source language, target languages, overwrite, form of address.
- Connection type *Supertext*: API key (encrypted by AtroCore, with or without the `Supertext-Auth-Key` prefix; the tooltip links to the Supertext signup and the API key page, *supertext.com → Integrations → API*, Admin role required), Live/Staging/Testing API or a custom URL, timeout, language mapping, *Test connection*. `SUPERTEXT_API_KEY` is used when the connection has no key; `SUPERTEXT_API_URL` overrides the URL.
- Saves through the entity's record service: AtroCore's permissions (*Execute as: Same user*), validation and history apply.
- The message after a run lists the result per language ("de_CH, fr_CH: translated (4 fields)").
- Console commands `supertext translate` and `supertext check` (with the installed version, linked to its GitHub release).
- Retries when the Supertext API answers HTTP 429 (rate limit).
- English and German labels.
- Demo for Railway (`demo/`) with demo accounts, four languages, a multilingual attribute, two sample products, the connection and the action created on every start.
