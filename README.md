# lgsilvaesilva.com

Personal site of Luís G. Silva e Silva, built with [Quarto](https://quarto.org).

## Edit

| To change | Edit |
|---|---|
| Home page | `index.qmd` |
| A project | `work/<project>.qmd` (copy an existing one to add a new project, then add a row to `work/index.qmd` and, if it should be featured, to `index.qmd`) |
| Papers | `publications.qmd` |
| Talks and teaching | `talks.qmd` |
| About / CV | `about.qmd` |
| Menu and footer | `_quarto.yml` |
| Colours, type, layout | `assets/bench.scss` |
| Scope animation | `assets/scope.js` (traces are synthetic, generated once) |

Preview locally:

```sh
quarto preview
```

## Publish

The workflow in `.github/workflows/publish.yml` renders the site and pushes it to the `gh-pages` branch on every push to `main`.

One-time setup:

1. Push this folder to the `main` branch of `github.com/lgsilvaesilva/lgsilvaesilva.github.io`.
2. Run `quarto publish gh-pages` once locally (creates the `gh-pages` branch).
3. In the repository: **Settings → Pages → Source: Deploy from a branch → `gh-pages` / root**.
4. **Settings → Pages → Custom domain:** `lgsilvaesilva.com`, then tick **Enforce HTTPS** once the certificate is issued. The `CNAME` file is already in the site.

DNS at Cloudflare (set records to **DNS only**, grey cloud, so GitHub can issue the certificate):

| Type | Name | Value |
|---|---|---|
| A | `@` | 185.199.108.153 |
| A | `@` | 185.199.109.153 |
| A | `@` | 185.199.110.153 |
| A | `@` | 185.199.111.153 |
| CNAME | `www` | `lgsilvaesilva.github.io` |

Email: **Cloudflare → Email → Email Routing**, add `hello@lgsilvaesilva.com` forwarding to your personal inbox.
