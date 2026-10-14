Arquivo.pt releases are published on the [Releases page](https://github.com/arquivo/pwa-technologies/releases) of this repository. This page explains how they are organized and summarizes the release history.

## How releases work

* Work is planned in [milestones](https://github.com/arquivo/pwa-technologies/milestones). Each release normally corresponds to a milestone with the same name and closes the issues assigned to it.
* Releases have code names, mostly taken from mythology (eg. Janus, Zeus, Baco). The next planned release is the open milestone [Gaia](https://github.com/arquivo/pwa-technologies/milestone/31).
* The release notes list the **main changes** and the **closed issues** (`arquivo/pwa-technologies#<number>`), sometimes grouped by component.
* Arquivo.pt is made of several repositories (see the [GitHub organization](https://github.com/arquivo?tab=repositories)). A release on this repository covers the whole service; component repositories may also tag the deployed code with the release name (eg. [image-search-api `Dionisius-release`](https://github.com/arquivo/image-search-api/releases/tag/Dionisius-release)).

## Release history

Release | Date | Highlights
--------|------|-----------
[PageSearchSolr](https://github.com/arquivo/pwa-technologies/releases/tag/pagesearchsolr) | 2026-10-14 | New Page Search based on Apache Solr, replacing NutchWax/Lucene; new Page Search API features
[Baco](https://github.com/arquivo/pwa-technologies/releases/tag/baco) | 2025-11-06 | pywb upgrade; new Wayback 404 page; Hadoop upgrade
[Isis](https://github.com/arquivo/pwa-technologies/releases/tag/Isis-release) | 2025-01-22 | Web app fixes; SavePageNow renamed to ArchivePageNow
[Godhelpus](https://github.com/arquivo/pwa-technologies/releases/tag/Godhelpus-release) | 2022-12-19 | CitationSaver service (beta); Google Analytics 4
[Fortuna](https://github.com/arquivo/pwa-technologies/releases/tag/Fortuna-release) | 2022-09-28 | New CDXJ indexes without the revisit records that crashed pywb; new broker servers
[Francisco](https://github.com/arquivo/pwa-technologies/releases/tag/Francisco-release) | 2022-01-21 | Back to two separate pywb instances (framed, unframed); Arquivo404 fixes
[Eros](https://github.com/arquivo/pwa-technologies/releases/tag/Eros-release) | 2022-01-21 | New front end fixes; harmonized logs
[Dionisius](https://github.com/arquivo/pwa-technologies/releases/tag/Dionisius-release) | 2022-01-21 | Image Search improvements (base64 images, spam filter)
[Caronte](https://github.com/arquivo/pwa-technologies/releases/tag/Caronte-release) | 2021-01-19 | Search UI fixes (quoted queries, highlighting); CSS/HTML refactoring
[Basileus](https://github.com/arquivo/pwa-technologies/releases/tag/basileus-release) | 2020-11-11 | Full-text search query parsing fixes
[Webapp](https://github.com/arquivo/pwa-technologies/releases/tag/webapp-release) | 2020-04-15 | Arquivo.pt API and advanced search fixes
Winterfell ([desktop](https://github.com/arquivo/pwa-technologies/releases/tag/winterfell-release-desktop), [mobile](https://github.com/arquivo/pwa-technologies/releases/tag/winterfell-release-mobile)) | 2020-01-09 | UI and URL search fixes
Hermes QuickFix ([desktop/backend](https://github.com/arquivo/pwa-technologies/releases/tag/hermes-quick-fix-release-desktop), [mobile](https://github.com/arquivo/pwa-technologies/releases/tag/hermes-quick-fix-release-mobile)) | 2019-12-09 | Image search and replay UI fixes
Image Service ([desktop/backend](https://github.com/arquivo/pwa-technologies/releases/tag/image-service-release-desktop), [mobile](https://github.com/arquivo/pwa-technologies/releases/tag/image-service-release-mobile)) | 2019-11-12 | Mobile image search; pywb 2.3.5 with on-demand page patching; spam domain filter
[Warc Release 2](https://github.com/arquivo/pwa-technologies/releases/tag/WarcRelease2) | 2019-03-12 | WARC full-text indexing fixes
[Image Search](https://github.com/arquivo/pwa-technologies/releases/tag/ImageSearch) | 2019-01-23 | Image search and Image Search API (beta)
[Warc Release](https://github.com/arquivo/pwa-technologies/releases/tag/WarcRelease) | 2018-10-17 | Full-text indexing of WARC files; HTTPS; new logo
[Zeus](https://github.com/arquivo/pwa-technologies/releases/tag/Zeus) | 2018-02-26 | New mobile version
[Afrodite](https://github.com/arquivo/pwa-technologies/releases/tag/Afrodite) | 2017-11-28 | Responsive mobile version; full-text search API (alpha)
[Venus](https://github.com/arquivo/pwa-technologies/releases/tag/Venus) | 2017-06-21 | Search and version list fixes
[Improved Replay Quality of Archived Pages](https://github.com/arquivo/pwa-technologies/releases/tag/PyWbCDX) | 2017-01-26 | Replay with pywb and CDX indexes
[Hercules](https://github.com/arquivo/pwa-technologies/releases/tag/Hercules) | 2016-11-07 | Replay page redesign
[Janus Minor Fixes](https://github.com/arquivo/pwa-technologies/releases/tag/janus_v1.1) | 2016-07-18 | Replay and search fixes
[Janus-stable](https://github.com/arquivo/pwa-technologies/releases/tag/stable) | 2016-06-07 | Minor fixes
[Janus](https://github.com/arquivo/pwa-technologies/releases/tag/Janus) | 2016-05-24 | pywb integration; Memento protocol support; new replay interface
[Fénix](https://github.com/arquivo/pwa-technologies/releases/tag/Fenix) | 2016-05-20 | Search service improvements; URL search links to Wayback URLs
[2015.8.3](https://github.com/arquivo/pwa-technologies/releases/tag/2015.8.3) | 2015-09-30 | See [ReleaseNotes (old)](ReleaseNotes-(old))

Earlier releases, from the time the project was hosted on Google Code, are listed on [ReleaseNotes (old)](ReleaseNotes-(old)).
