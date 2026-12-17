# benthompsondev.github.io

The personal site for [Ben Thompson (@benthompsondev)](https://github.com/benthompsondev),
live at <https://benthompsondev.github.io/>.

The homepage and case studies are static HTML and CSS. No build step, no framework, no dependencies. GitHub
Pages serves the repo root as-is, so editing `index.html` and pushing to `main`
is the whole deploy process.

## Why it exists

Searching "Ben Thompson dev" turns up a lot of people. This site is the one
page that ties the name, the `benthompsondev` handle, the location, and the
actual projects together, so search engines have something unambiguous to point
at. It is also the parent page for the project sites already hosted on this
domain.

## Files

| File | What it does |
| --- | --- |
| `index.html` | The front page. Content, CSS, and the ProfilePage/Person structured data |
| `powershell-user-onboarding/index.html` | Interactive walkthrough of four fictional learners, linked to the PowerShell source and CSV reports |
| `images/access-flow.svg` and `flow.css` | Source rows, identity plans and responses on the homepage and onboarding page |
| `shared-mailbox-migration-readiness/index.html` | Case study: checking delegate readiness before migrating a shared mailbox during a phased Exchange hybrid migration. Self-contained like `index.html`, with its own TechArticle structured data pointing back at the Person `@id` |
| `robots.txt` | Allows crawling and points at the sitemap |
| `sitemap.xml` | The site root and indexable project pages on the same domain |
| `.nojekyll` | Skips Jekyll processing so Pages just serves the files |

## Search and sharing

- **Keep the Google Search Console verification file.**
  `google0de73824cd6c6e23.html` sits in the repo root and serves at
  <https://benthompsondev.github.io/google0de73824cd6c6e23.html>. **Never delete
  it.** Search Console re-checks it and removing it drops ownership of the
  property. The verified property is the URL-prefix
  `https://benthompsondev.github.io/`, which also covers the project sites.
  Bing Webmaster Tools also has a verified property for this hostname. Check
  the current webmaster reports before submitting anything; a submission
  receipt is not proof of indexing.
  Do not repeatedly submit unchanged sitemaps or URLs.
- The homepage introduces me and links to the apps. Setup instructions,
  download details and usage guides live on each project's own site.
  Keep the root sitemap in step with the public guides in UsageLoop's
  sitemap. Leave the closed draw out while its page requests no indexing.
- The riverfront illustration is in `images/grand-river.svg`. The social
  previews are separate PNGs. Check the name and article title at small sizes.
- The UsageLoop dashboard and weekly routine are from the 1.7.1 gallery.
  Replace them together when the interface changes. The CloakScan example
  uses synthetic text and the SignalSpace Finance screen is from its demo.
- Keep social links visible to readers. Only put verified personal identity
  links in `sameAs`.

## Editing notes

- The four learner views are static HTML with native radio controls. If the
  sample changes, compare each view with the linked input, directory, plan
  and response files. Check the diagram against the counts for each person.
- The small mark lives in `images/mark.svg`. Keep the ICO (16, 32 and 48 px)
  and Apple touch icon (180 px) in sync with it.

- The host-root file with a 32-character hexadecimal name and `.txt` extension
  is the IndexNow ownership file. Its contents must match its filename. Keep
  it published while using IndexNow; it is not a tracking script. One root
  key covers this hostname and its project directories, not other `github.io`
  hosts. Submit only genuinely new, changed or deleted URLs. An accepted
  request confirms receipt, not indexing. See the
  [IndexNow protocol](https://www.indexnow.org/documentation).

- `index.html` has three places that repeat the same description text: the
  `<meta name="description">`, the Open Graph tags, and the Twitter tags. Change
  one, change all three.
- Update `<lastmod>` in `sitemap.xml` and `dateModified` in the JSON-LD when the
  content meaningfully changes. Base dates on the page's content revision,
  including the owning project repo for project pages. A Pages rebuild or an
  HTTP `Last-Modified` timestamp alone does not prove that the content changed.
  Leave `<lastmod>` out when the content date cannot be established.

  Google ignores `<changefreq>` and `<priority>`, so this sitemap does not carry
  them. Do not add them back.
- The canonical URL is `https://benthompsondev.github.io/` with the trailing
  slash. Keep it that way.
- `robots.txt` here covers the whole `benthompsondev.github.io` origin, so it
  also applies to the project sites like `/cloakscan/` and `/wedding-50-50/`.
  Do not add a `Disallow` without checking what else it would block.
- Only add a `sameAs` entry to the structured data for a public URL that has
  actually been checked and clearly belongs to Ben.
