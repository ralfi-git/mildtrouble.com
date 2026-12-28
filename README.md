# mildtrouble.com

The holding page for Mild Trouble. Hosted on GitHub Pages from this folder (branch `main`).

Main address since 2026-12-27: https://www.mildtrouble.com (HTTPS forced). `mildtrouble.com` redirects to it. The `CNAME` file holds the main address; GitHub rewrites it when the custom domain is changed in the Pages settings.

To change the page: edit `index.html` (or swap `hero.jpg` / `wordmark-scratch.png`), commit, push. The site updates in about a minute.

## DNS, at Squarespace Domains

Records the site needs (custom records):

| Type | Name | Data |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | ralfi-git.github.io |

Records that were there before (the "Squarespace Defaults" preset, the parking page). To go back, delete the custom records above and add this preset again from DNS Settings, Add preset:

| Type | Name | Data |
|---|---|---|
| A | @ | 198.185.159.144 |
| A | @ | 198.185.159.145 |
| A | @ | 198.49.23.144 |
| A | @ | 198.49.23.145 |
| CNAME | www | ext-sq.squarespace.com |
| HTTPS | @ | 1 . alpn="h2,http/1.1" ipv4hint="198.185.159.144,198.185.159.145,198.49.23.144,198.49.23.145" |
