The **Wayback** is the Arquivo.pt service that replays archived web pages: given a URL and a date, it shows the page as it was captured at that time, so users can browse the past web as if it were live.

Arquivo.pt uses [pywb](https://github.com/webrecorder/pywb) (Python Wayback), an open-source web archive replay toolkit developed by [Webrecorder](https://webrecorder.net/), originally written by Ilya Kreymer.

## What the service does

When a user opens an archived page, for example [`https://arquivo.pt/wayback/20200101000000/https://www.publico.pt/`](https://arquivo.pt/wayback/20200101000000/https://www.publico.pt/), the Wayback:

1. looks up the captures of the URL in the CDXJ indexes and picks the one closest to the requested date;
2. reads the capture's record from the WARC/ARC file where it is stored;
3. rewrites the page, so that its links, images, scripts and stylesheets also point to archived versions instead of the live web;
4. shows it inside the Arquivo.pt replay interface, which lets the user navigate across the other versions of the page.

The same service also provides the URL search APIs:

* [CDX server API](URL-search:-CDX-server-API) (`/wayback/cdx`) to list, sort and filter the captures of a URL;
* [Memento API](Memento-API---URL-Search-in-Arquivo.pt) (`/wayback/timemap/...`) for the [Memento protocol](https://www.rfc-editor.org/rfc/rfc7089).

### Replay URLs

URL                                                       | Description
----------------------------------------------------------|---------------------------------------
`https://arquivo.pt/wayback/<timestamp>/<url>`            | archived page with the Arquivo.pt replay interface
`https://arquivo.pt/noFrame/replay/<timestamp>/<url>`     | archived page without the Arquivo.pt replay interface
`https://arquivo.pt/wayback/<timestamp>id_/<url>`         | original archived content, without any rewriting
`https://arquivo.pt/wayback/timemap/link/<url>`           | list of all the archived versions of a URL (Memento TimeMap)

`<timestamp>` is a date in the format `YYYYMMDDhhmmss` and may be shortened (eg. `2020`); the Wayback shows the capture closest to it.

## Instances

Arquivo.pt runs several pywb instances, each with its own configuration:

pywb instance      | Description
-------------------|---------------------------------------
framed             | the normal Wayback, with the Arquivo.pt replay interface
unframed / noframe | the Wayback without the Arquivo.pt branding
patching           | Wayback that tries to fill missing resources of an archived page by fetching them from other sources
save               | Wayback that archives a live page on demand ([ArchivePageNow](https://arquivo.pt/services/archivepagenow))

## Repositories

Repository                                                                | Description
--------------------------------------------------------------------------|---------------------------------------
[arquivo/pywb-arquivo](https://github.com/arquivo/pywb-arquivo)           | Arquivo.pt's pywb instances: configuration, branding and customizations (templates, static files, security filters), Docker images and documentation on how to run them. **Start here.**
[webrecorder/pywb](https://github.com/webrecorder/pywb)                   | upstream pywb. `pywb-arquivo` installs pywb directly from a pinned upstream commit, so production runs upstream pywb code.
[arquivo/pywb](https://github.com/arquivo/pywb)                           | Arquivo.pt's fork of pywb, used to develop fixes and features that are then contributed upstream as pull requests to `webrecorder/pywb` (eg. the `live_url_filter` option, the `Refresh` header rewriting). It is not deployed directly.

To change the Arquivo.pt replay (look and feel, configuration, deployment), work on `pywb-arquivo`. To fix a bug in pywb itself, open a pull request from the `arquivo/pywb` fork to `webrecorder/pywb`, and then update the pinned pywb commit in `pywb-arquivo`.

Documentation:
* [pywb documentation](https://pywb.readthedocs.io/)
* [pywb-arquivo README](https://github.com/arquivo/pywb-arquivo#readme)
