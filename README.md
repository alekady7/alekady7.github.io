# Aditya Uniyal — portfolio

A small, static portfolio for `https://alekady7.github.io/`, with `adityauniyal.io` as a future custom domain. The publishable site is in `docs/`.

## Architecture

| URL | File | Purpose |
| --- | --- | --- |
| `/` | `docs/index.html` | Intro, selected work, and about |
| `/#work` and `/#about` | `docs/index.html` | In-page navigation |
| `/projects/nether/` | `docs/projects/nether/index.html` | Nether project page and DuckDNS link |
| `/projects/nether-chat/` | `docs/projects/nether-chat/index.html` | Nether Chat project page and Vercel link |
| Unmatched paths | `docs/404.html` | GitHub Pages fallback with a link home |

Each project URL maps to a directory with an `index.html`. A direct request or refresh uses that document. The portfolio has no router, build step, or backend. Each app remains on its own deployment and controls its own routes. Shared styles and original project illustrations live in `docs/assets/`. The typography uses Gloock, Chivo, and IBM Plex Mono via Google Fonts, with local named fallbacks. Canonical URLs point to `https://alekady7.github.io/`. Update them when the custom domain is live.

## Preview

From the repository folder, run:

```powershell
python -m http.server 8000 --bind 127.0.0.1 --directory docs
```

Open [the local preview](http://127.0.0.1:8000/). Python’s server has its own missing-route response. Preview the custom page at [`/404.html`](http://127.0.0.1:8000/404.html).

## Publish with GitHub Pages

1. Use the root user-site repository `alekady7/alekady7.github.io` and push this project to its `main` branch. A public repository works with GitHub Free. The custom 404 assumes the portfolio is deployed at the root of its host.
2. In **Settings → Pages**, select **Deploy from a branch**, then **main** and **/docs**. Check the site at `https://alekady7.github.io/` before switching the domain.
3. Register `adityauniyal.io` with a registrar if you do not already own it. Verify the domain using the TXT record provided in your personal GitHub Pages settings, then set `adityauniyal.io` as the repository’s custom domain. GitHub adds the `CNAME` file to the publishing source. Pull that commit before making further changes.
4. In the registrar’s DNS settings, configure the apex with GitHub’s current Pages records. If you use `www`, point its CNAME to `alekady7.github.io`. Enable **Enforce HTTPS** when GitHub’s checks finish.
5. Open the homepage, both project URLs directly, and a missing URL on the custom domain. Confirm the outbound links open the expected deployments. Once the custom domain is live, update the canonical URLs in the three HTML pages.

[GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) · [Domain verification](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages) · [Custom domain DNS records](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
