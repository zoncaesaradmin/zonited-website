# Zonited Solutions website

Static company site for Zonited Solutions (`zonited.com`), deployed on Cloudflare Pages.

Zonited Solutions owns and operates two brands:

| Brand | Site |
|---|---|
| Zonity | [zonity.in](https://zonity.in/) |
| Zoneon | [zoneon.net](https://zoneon.net/) |

This site introduces the company and those brands. Product pages, WhatsApp interest links, and language switching live on the brand sites.

## Pages

| Path | File |
|---|---|
| `/` | `index.html` |
| `/zonity` | `zonity.html` |
| `/zoneon` | `zoneon.html` |
| `/privacy` | `privacy.html` |

Cloudflare Pages serves the `.html` files at the extensionless paths.

## Deploy with Cloudflare Pages

1. Push this repository to GitHub.
2. In Cloudflare, create a Pages project from that repository.
3. Leave the build command empty and use `/` as the output directory.
4. Attach `zonited.com` in the Pages custom-domain settings.

## Local preview

```bash
make serve
```

`make serve` uses a plain file server, so open `zonity.html`, `zoneon.html`, and `privacy.html` directly. On Cloudflare, those pages are also available as `/zonity`, `/zoneon`, and `/privacy`.

## Search and sharing metadata

Canonical URL: `https://zonited.com/`. The share image is `assets/brand/og-share.jpg`.
