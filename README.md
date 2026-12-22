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
| `/privacy` | `privacy.html` |

Zonity and Zoneon links on this site go directly to `zonity.in` and `zoneon.net`.

Cloudflare Pages serves `privacy.html` at `/privacy`.

## Deploy with Cloudflare Pages

1. Push this repository to GitHub.
2. In Cloudflare, create a Pages project from that repository.
3. Leave the build command empty and use `/` as the output directory.
4. Attach `zonited.com` in the Pages custom-domain settings.

## Local preview

```bash
make serve
```

`make serve` uses a plain file server, so open `privacy.html` directly. On Cloudflare, that page is also available as `/privacy`.

## Search and sharing metadata

Canonical URL: `https://zonited.com/`. The share image is `assets/brand/og-share.jpg`.
