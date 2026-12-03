Welcome to the technical documentation of [Arquivo.pt](https://arquivo.pt/?l=en).

Arquivo.pt is a public web archive whose main goal is to preserve and provide access to web content that is no longer available online on its original websites. It was formerly known as the Portuguese Web Archive (PWA), hence the name "pwa-technologies" for this repository.

The services provided by Arquivo.pt include full-text and image search, version history listing, the replay of archived pages, and application programming interfaces (APIs) that facilitate the development of added-value applications by third parties. We are a public service funded by public grants and all the output is publicly available in open-access.

* **New to Arquivo.pt?** Read the [overview of services and activities](Arquivo.pt-in-a-nutshell:-overview-of-services-and-activities) and the [System Architecture](https://docs.google.com/document/d/e/2PACX-1vTQdD42wM8OuE4wNob7nKY_SQxjX793lN8u1X394haFp76HC9EVEhJ6Ix2DkLSleGiWG6bsJGYXMQT9/pub) of our Petabyte-scale web archive.
* **Want to use our data?** Start with the [APIs](APIs) and try them in the [Swagger playground](https://arquivo.pt/api-docs/).
* **Found a bug or have a suggestion?** Open an [issue](https://github.com/arquivo/pwa-technologies/issues).

## APIs

Overview of all the APIs: [APIs](APIs). To analyse or download large amounts of data: [Bulk download and analysis](Bulk-download-and-analysis).

API | Description
----|------------
[Page Search API](Arquivo.pt-API) | full-text search over the archived pages and documents, and the list of versions of a URL
[Image Search API](ImageSearch-API-v1.1) | search the archived images
[CDX server API](URL-search:-CDX-server-API) | list, sort and filter the captures of a URL
[Bulk CDXJ API](Bulk-CDXJ-API) | list all the captures of a website or of all its subdomains, at large scale, from the published CDXJ index files
[Memento API](Memento--API) | access archived versions using the [Memento protocol](https://www.rfc-editor.org/rfc/rfc7089) (see also [URL search with Memento](Memento-API---URL-Search-in-Arquivo.pt))

## Services and source code

* [Wayback - PyWb](Wayback---PyWb): replay of archived pages
* [Page search repositories](Arquivo.pt-page-search-repositories) and [main features of the full-text search engine](MainFeatures-of-the-Arquivo.pt-full-text-search-engine)
* [Image search repositories](Arquivo.pt-image-search-repositories)
* [Arquivo404](Arquivo404:-broken-link-fixer): broken link fixer for "404 - Page not found" pages
* [Related projects](RelatedProjects): other software developed by or relevant to Arquivo.pt
* [All our open-source projects](https://github.com/arquivo?tab=repositories)

## Releases

* [Releases](Releases): how releases are organized, and the release history
* [Releases page](https://github.com/arquivo/pwa-technologies/releases) and [milestones](https://github.com/arquivo/pwa-technologies/milestones)

## Research and datasets

* [PWA9609 test collection](TestCollection) for web archive information retrieval
* [L2R4WAIR](L2R4WAIR): learning to rank dataset for web archive information retrieval
* [Link graph dataset](Link-graph-dataset-definition): schema of the Arquivo.pt links dataset
* [Guia de anotação de resultados de pesquisa (pt)](Guia-de-anotação-de-resultados-de-pesquisa-(pt)): how to annotate search results
* [Open datasets](https://arquivo.pt/dadosabertos) and [publications](https://arquivo.pt/publications)

## Contributing

This repository is the central place to register issues for all the Arquivo.pt components.

* [Issues](https://github.com/arquivo/pwa-technologies/issues)
* [Components and labels](https://github.com/arquivo/pwa-technologies/blob/master/docs/component-labels.md): how issues are organized across repositories
* [Conventional Commits at Arquivo.pt](https://github.com/arquivo/pwa-technologies/blob/master/docs/conventional-commits.md): commit message convention

## Learn more

* [Search pages from the past](https://arquivo.pt/?l=en)
* [About Arquivo.pt](https://sobre.arquivo.pt/en/): general documentation about the service
* [Help](https://sobre.arquivo.pt/en/help/search-2/) and [contact](https://sobre.arquivo.pt/en/contact/)
