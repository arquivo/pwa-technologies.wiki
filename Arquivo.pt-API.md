The Arquivo.pt API allows full-text search over the web pages and documents preserved by Arquivo.pt, from 1996 onwards, and access to their content and metadata. It can also list every preserved version of a URL.
The API returns **JSON** and can be called directly from a browser, as it allows cross-origin requests (CORS).

**Endpoint**: [https://arquivo.pt/textsearch](https://arquivo.pt/textsearch)

**OpenAPI specification**: [https://arquivo.pt/textsearch/api-docs/v3](https://arquivo.pt/textsearch/api-docs/v3)

**Try it out**: the [Swagger playground](https://arquivo.pt/api-docs/?urls.primaryName=Page+Search+API) lists every parameter and lets you send requests to the API from the browser.

**Note:** a full-text search returns a **maximum of 500 results** per request (`maxItems`); use `offset` to page through more.

The API can be used in three ways, each with its own parameters:

* [Search for terms](#search-for-terms) (full-text search), with `q`.
* [Search for URL](#search-for-url), with `versionHistory`, to list the preserved versions of a URL.
* [Search for metadata](#search-for-metadata), with `metadata`, to get the details of one preserved version.

The [extracted text](#extracted-text) of a preserved version is available on a separate endpoint.

# Request Parameters

### Search for terms

| **Parameter Name** | **Description** | **Examples** |
|:------|:-------------|:----------|
| q | Query search terms. Every term must match, so adding terms narrows the results. <br>The query can contain advanced search operators: <ul><li> " " : search for items containing the exact expression between quotes (e.g. a phrase or a named entity).</li><li> - : excludes the items that contain the given term. </li></ul> Do not input URLs in parameter **q** because it will return an HTTP 400 Bad Request error. Use the **versionHistory** parameter to search for URLs, or alternative APIs that support URL search: [CDX-server API](https://github.com/arquivo/pwa-technologies/wiki/URL-search:-CDX-server-API), [Memento API](https://github.com/arquivo/pwa-technologies/wiki/Memento--API).| [q=James Davis](https://arquivo.pt/textsearch?q=James%20Davis&prettyPrint=true) &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<br>[q="António Costa"](https://arquivo.pt/textsearch?q="António%20Costa"&prettyPrint=true)<br>[q=Albert -Einstein](https://arquivo.pt/textsearch?q=Albert%20-Einstein&prettyPrint=true)|
| from | Only return pages captured on or after this date. <br>Format: YYYYMMDDHHMMSS, also accepts a shorter date (e.g. YYYY or YYYYMMDD), which is completed with the start of that period: from=2005 means from 1 January 2005. <br>Default: no lower limit. <br>A page is matched by its most recent capture, so a page first captured before this date can still be returned if it was captured again on or after it. | [from=2005](https://arquivo.pt/textsearch?q=soccer&from=2005&prettyPrint=true) |
| to | Only return pages captured on or before this date. <br>Format: YYYYMMDDHHMMSS, also accepts a shorter date, which is completed with the **start** of that period: to=2006 means until 1 January 2006, 00:00:00, so it leaves out 2006. To include a whole year or day, give the full timestamp, e.g. to=20061231235959. <br>Default: no upper limit. <br>A page is matched by its oldest capture, so a page also captured after this date can still be returned if it was first captured on or before it. | [to=20061231235959](https://arquivo.pt/textsearch?q=soccer&to=20061231235959&prettyPrint=true) |
| type | Only return documents of these types, as a comma-separated list (a document of any of them is returned). Case-insensitive. <ul><li>pdf, doc/docx, xls/xlsx, ppt/pptx, ps/ai/eps, htm/html and rtf match the MIME types of those formats, e.g. doc matches both Word formats.</li><li>A value with a / is matched as an exact MIME type, e.g. application/pdf.</li><li>Any other value matches every MIME type containing it, e.g. opendocument.</li></ul> | [type=pdf](https://arquivo.pt/textsearch?q=euro&type=pdf&prettyPrint=true)<br>[type=doc,xls](https://arquivo.pt/textsearch?q=relatorio&type=doc,xls&prettyPrint=true)<br>[type=application/pdf](https://arquivo.pt/textsearch?q=euro&type=application/pdf&prettyPrint=true) |
| siteSearch | Only return pages from these sites, as a comma-separated list (a page from any of them is returned). <ul><li>A host matches that host only, not its subdomains: sapo.pt returns pages from sapo.pt but not from blogs.sapo.pt.</li><li>Prefix a host with \*. to also match all of its subdomains: \*.sapo.pt returns pages from sapo.pt and from any subdomain of it. The \* wildcard is only supported as a \*. prefix of a host.</li><li>A URL with a path matches every page whose URL starts with it, e.g. sapo.pt/noticias.</li><li>The protocol and a leading www. are ignored, so http://www.publico.pt, https://publico.pt and publico.pt are the same site.</li></ul> When searching within a site, results are deduplicated by URL instead of by title (see dedupField). | [siteSearch=publico.pt](https://arquivo.pt/textsearch?q=Obama&siteSearch=publico.pt&prettyPrint=true)<br>[siteSearch=\*.sapo.pt](https://arquivo.pt/textsearch?q=blog&siteSearch=*.sapo.pt&prettyPrint=true)<br>[siteSearch=publico.pt,expresso.pt](https://arquivo.pt/textsearch?q=Obama&siteSearch=publico.pt,expresso.pt&prettyPrint=true) |
| collection | Only return results from these collections, as a comma-separated list. A trailing \* matches every collection sharing a prefix, e.g. FAWP\* matches FAWP1, FAWP2, ..., FAWP34. [A list of all the collections preserved by Arquivo.pt is publicly available](https://docs.google.com/spreadsheets/u/2/d/e/2PACX-1vSwVV3LqlmS7Ia4cFEO85cWr8Ip16TxMXCWFGPxVBCJhlpfkdqT45ykjDx3zLiYXsL3mC6OZuVyqwYS/pubhtml?gid=0&single=true) | [collection=EAWP13,EAWP21](https://arquivo.pt/textsearch?q=war&collection=EAWP21,EAWP13&prettyPrint=true)<br>[collection=FAWP\*](https://arquivo.pt/textsearch?q=war&collection=FAWP*&prettyPrint=true) |
| titleSearch | Only return pages whose title is exactly this text. The match is case-sensitive: Expresso and EXPRESSO are different titles. | [titleSearch=Expresso](https://arquivo.pt/textsearch?q=expresso&titleSearch=Expresso&prettyPrint=true) |
| language | Only return pages detected as being written in this language, as a two-letter code (ISO 639-1). | [language=pt](https://arquivo.pt/textsearch?q=futebol&language=pt&prettyPrint=true) |
| minLanguageConfidence | Lowest language detection confidence the results may have: HIGH, MEDIUM or LOW. The levels are cumulative: MEDIUM also includes the HIGH results and LOW includes every result. <br>Default: HIGH, when filtering by language. | [language=en&minLanguageConfidence=MEDIUM](https://arquivo.pt/textsearch?q=futebol&language=en&minLanguageConfidence=MEDIUM&prettyPrint=true) |
| offset | Number of results to skip, to page through them. <br>Default: **0** | [offset=50](https://arquivo.pt/textsearch?q=soccer&offset=50&prettyPrint=true) |
| maxItems | Maximum number of results per page. <br>Default: **50**<br>Max: **500** | [maxItems=10](https://arquivo.pt/textsearch?q=soccer&maxItems=10&prettyPrint=true) |
| dedupField | ⚠️ **Warning:** do not rely on this parameter. Its behaviour will change in upcoming releases, and support for custom dedup fields will be removed in the near future. <br>Field the results are deduplicated by: for each distinct value, only the newest dedupValue results are returned. <ul><li>title: pages with exactly the same title.</li><li>url: captures of exactly the same URL.</li><li>collection: results of the same collection.</li><li>type: results with the same MIME type.</li><li>site: currently behaves exactly like url (see [#1619](https://github.com/arquivo/pwa-technologies/issues/1619)).</li></ul> Default: **title**, or **url** when searching with siteSearch. | [dedupField=url](https://arquivo.pt/textsearch?q=soccer&dedupField=url&prettyPrint=true) |
| dedupValue | Maximum number of results per distinct dedupField value. 0 and 1 both return one result per value. -1 turns deduplication off. <br>Default: **2** | [dedupValue=1](https://arquivo.pt/textsearch?q=soccer&dedupValue=1&prettyPrint=true)<br>[dedupValue=-1](https://arquivo.pt/textsearch?q=soccer&dedupValue=-1&prettyPrint=true) |
| fields | Only include these fields in each result, as a comma-separated list. <br>Possible fields: title, originalURL, linkToArchive, tstamp, digest, mimeType, linkToScreenshot, linkToNoFrame, linkToExtractedText, linkToMetadata, linkToOriginalFile, snippet, collection, language, languageConfidence. <br>By default every field above is returned except language and languageConfidence. <br>**spellcheck** isn't a result field: it asks for a spelling correction of the query, returned in suggested_query. On its own, fields=spellcheck keeps the default result fields. | [fields=title,originalURL,linkToArchive,tstamp](https://arquivo.pt/textsearch?q=soccer&fields=title,originalURL,linkToArchive,tstamp&prettyPrint=true)<br>[fields=title,spellcheck](https://arquivo.pt/textsearch?q=fotebol&fields=title,spellcheck&prettyPrint=true) |
| titleMaxLength | Maximum number of characters of the title field. Longer titles are cut short and end with an ellipsis (…). 0 disables truncation. <br>Default: **300** | [titleMaxLength=30](https://arquivo.pt/textsearch?q=soccer&titleMaxLength=30&prettyPrint=true) |
| snippetMaxLength | Maximum number of characters of the snippet field. Longer snippets are cut short. 0 disables truncation. <br>Default: **300** | [snippetMaxLength=100](https://arquivo.pt/textsearch?q=soccer&snippetMaxLength=100&prettyPrint=true) |
| timeline | When true, also returns a timeline with the number of matching pages per year. See [Timeline](#timeline). <br>Default: **false** | [timeline=true](https://arquivo.pt/textsearch?q=troika&timeline=true&maxItems=1&prettyPrint=true) |
| yearBalance | Lifts the ranking of pages from the years the archive holds the fewest pages from, which would otherwise be outranked by pages from the better-covered years. Takes true (default strength, 0.5), false (no effect) or a strength between 0.0 and 1.0. <br>Default: **false** | [yearBalance=true](https://arquivo.pt/textsearch?q=futebol&yearBalance=true&prettyPrint=true)<br>[yearBalance=0.8](https://arquivo.pt/textsearch?q=futebol&yearBalance=0.8&prettyPrint=true) |
| prettyPrint | When true, the response is indented with line breaks, to be human-readable. <br>Default: **false** | [prettyPrint=true](https://arquivo.pt/textsearch?q=soccer&prettyPrint=true) |


### Search for URL

Search by URL lists the preserved versions of a URL, from the most recent to the oldest.

| **Parameter name** | **Description** | **Examples** |
|:------|:--------------------------------------------|:--------|
| versionHistory | URL whose preserved versions should be listed. The protocol (http or https) is ignored. You must encode the URL with percent-encoding (URL encoding). | [versionHistory=publico.pt](https://arquivo.pt/textsearch?versionHistory=publico.pt&prettyPrint=true) <br>OR<br>[versionHistory=http%3A%2F%2Fwww.imooty.pt/<br/>%2FOpiniao.php%3Fsort/<br/>%3Dlanguage%26action%3Dsort](https://arquivo.pt/textsearch?versionHistory=http%3A%2F%2Fwww.imooty.pt%2FOpiniao.php%3Fsort%3Dlanguage%26action%3Dsort&prettyPrint=true)|
| from | Only list versions captured on or after this date. Format: YYYYMMDDHHMMSS, also accepts a shorter date, e.g. YYYY. | [from=2005](https://arquivo.pt/textsearch?versionHistory=expresso.pt&from=2005&prettyPrint=true) |
| to | Only list versions captured on or before this date. Format: YYYYMMDDHHMMSS, also accepts a shorter date, e.g. YYYY. | [to=2006](https://arquivo.pt/textsearch?versionHistory=expresso.pt&to=2006&prettyPrint=true) |
| offset | Number of versions to skip, to page through them. <br>Default: **0** | [offset=50](https://arquivo.pt/textsearch?versionHistory=expresso.pt&offset=50&prettyPrint=true) |
| maxItems | Maximum number of versions per page. <br>Default: **50** | [maxItems=5](https://arquivo.pt/textsearch?versionHistory=expresso.pt&maxItems=5&prettyPrint=true) |
| prettyPrint | When true, the response is indented with line breaks, to be human-readable. <br>Default: **false** | [prettyPrint=true](https://arquivo.pt/textsearch?versionHistory=expresso.pt&prettyPrint=true) |

The other full-text search parameters, like fields, don't apply to the search for URL.

### Search for metadata

Returns the metadata of a single preserved version. The links to it are returned in the linkToMetadata field of the other searches.

| **Parameter name** | **Description** | **Examples** |
|:------|:--------------------------------------------|:--------|
| metadata | Preserved version, as `<URL>/<timestamp>`, percent-encoded. | [metadata=http%3A%2F%2Fwww.expresso.pt%3A80%2F%2F20000302151731](https://arquivo.pt/textsearch?metadata=http%3A%2F%2Fwww.expresso.pt%3A80%2F%2F20000302151731&prettyPrint=true) |

### Extracted text

The text extracted from a preserved version is returned as plain text by a separate endpoint, [https://arquivo.pt/textextracted](https://arquivo.pt/textextracted). The links to it are returned in the linkToExtractedText field of the full-text search. It returns HTTP 404 Not Found when there is no text for that version.

| **Parameter name** | **Description** | **Examples** |
|:------|:--------------------------------------------|:--------|
| m | Preserved version, as `<URL>/<timestamp>`, percent-encoded. | [m=https%3A%2F%2Fsaldanhasanches.pt%2F<br>conteudos%2Foutros.html%2F20091218144830](https://arquivo.pt/textextracted?m=https%3A%2F%2Fsaldanhasanches.pt%2Fconteudos%2Foutros.html%2F20091218144830) |

# Response fields

| **Type of Search** | **Field Name** | **Description** | **Examples** |
|:------|:------|:-----------------------------|:--------|
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | serviceName &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;| Service name. &nbsp; &nbsp;| "serviceName": "Arquivo.pt - the Portuguese web-archive"|
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | linkToService | URL of the service. | "linkToService": "https://arquivo.pt" |
| [Full-text](#search-for-terms) | request_parameters | The parameters the search was run with, including the defaults that were applied. | "request_parameters": <br>{<br>&nbsp;&nbsp;"offset": 0,<br>&nbsp;&nbsp;"titleMaxLength": 300,<br>&nbsp;&nbsp;"snippetMaxLength": 300,<br>&nbsp;&nbsp;"dedupValue": 2,<br>&nbsp;&nbsp;"dedupField": "title",<br>&nbsp;&nbsp;"q": "Albert Einstein",<br>&nbsp;&nbsp;"maxItems": 50<br> } |
| [Full-text](#search-for-terms), [URL](#search-for-url) | next_page | URL of the next page of results. Not returned on the last page. | "next_page": "[https&#58;//arquivo.pt/textsearch?q=hello%20world&offset=50](https://arquivo.pt/textsearch?q=hello%20world&offset=50)" |
| [Full-text](#search-for-terms), [URL](#search-for-url) | previous_page | URL of the previous page of results. Not returned on the first page. | "previous_page": "[https&#58;//arquivo.pt/textsearch?q=hello%20world&offset=0](https://arquivo.pt/textsearch?q=hello%20world&offset=0)" |
| [Full-text](#search-for-terms), [URL](#search-for-url) | estimated_nr_results | Estimated total number of results of the search, across every page. | "estimated_nr_results": 8654051 |
| [Full-text](#search-for-terms) | suggested_query | Spelling correction of the query, only returned when fields includes spellcheck. Empty when the query looks well spelled. | "suggested_query": "futebol" |
| [Full-text](#search-for-terms) | timeline | Number of matching pages per year, only returned when timeline=true. See [Timeline](#timeline). | "timeline": {<br>&nbsp;&nbsp;"counts": { "2010": 3111, ... },<br>&nbsp;&nbsp;"impact": { "2010": 0.0000348, ... }<br>} |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | response_items | List of results, each with the fields below. | |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | title* | Content of the HTML \<title\> tag of the preserved version. For the search for URL and metadata, it's the URL. | "title": "Albert Einstein" |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | originalURL* | URL of the preserved version. | "originalURL": "[https&#58;//if.ufrgs.br/einstein](https://if.ufrgs.br/einstein)" |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | linkToArchive* | URL of the preserved version in Arquivo.pt. | "linkToArchive": "[https&#58;//arquivo.pt/wayback<br>/20090709033948/https&#58;//if.ufrgs.br<br>/einstein](https://arquivo.pt/wayback/20090709033948/https://if.ufrgs.br/einstein)" |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | tstamp* | UTC timestamp of when the page was crawled, **NOT of when it was published**. <br>Format: YYYYMMDDHHMMSS | "tstamp": "20090709033948" |
| [URL](#search-for-url), [Metadata](#search-for-metadata) | contentLength* | Size in bytes of the preserved version. | "contentLength": 8856 |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | digest* | Hash of the content of the preserved version. | "digest": "C5A8703B9990ADCBC81120B98F402327" |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | mimeType* | MIME type of the preserved version. | "mimeType": "text/html" |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | linkToScreenshot* | URL of a screenshot of the preserved version. | "linkToScreenshot": "[https&#58;//arquivo.pt/screenshot?<br>url=https%3A%2F%2Farquivo.pt%2Fno<br>Frame%2Freplay%2F20090709033948<br>%2Fhttps%3A%2F%2Fif.ufrgs.br%2F<br>einstein](https://arquivo.pt/screenshot?url=https%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F20090709033948%2Fhttps%3A%2F%2Fif.ufrgs.br%2Feinstein)" |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | linkToNoFrame* | URL of the preserved version, without the Arquivo.pt replay bar. | "linkToNoFrame": "[https&#58;//arquivo.pt/noFrame/rep<br>lay/20090709033948/https&#58;//if.ufrgs<br>.br/einstein](https://arquivo.pt/noFrame/replay/20090709033948/https://if.ufrgs.br/einstein)" |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | linkToOriginalFile* | URL of the original file of the preserved version, as it was crawled. | "linkToOriginalFile": "[https&#58;//arquivo.pt/noFrame/rep<br>lay/20090709033948id_/https&#58;//if.uf<br>rgs.br/einstein](https://arquivo.pt/noFrame/replay/20090709033948id_/https://if.ufrgs.br/einstein)" |
| [Full-text](#search-for-terms) | linkToExtractedText* | URL of the text extracted from the preserved version. See [Extracted text](#extracted-text). Some versions have no extracted text, and their link returns HTTP 404 Not Found. | "linkToExtractedText": "[https&#58;//arquivo.pt/texte<br>xtracted?m=https%3A%2F%2Fsaldanha<br>sanches.pt%2Fconteudos%2Foutros.html<br>%2F20091218144830](https://arquivo.pt/textextracted?m=https%3A%2F%2Fsaldanhasanches.pt%2Fconteudos%2Foutros.html%2F20091218144830)" |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | linkToMetadata* | URL of the metadata of the preserved version. See [Search for metadata](#search-for-metadata). | "linkToMetadata": "[https&#58;//arquivo.pt/textse<br>arch?metadata=https%3A%2F%2Fif.ufr<br>gs.br%2Feinstein%2F20090709033948](https://arquivo.pt/textsearch?metadata=https%3A%2F%2Fif.ufrgs.br%2Feinstein%2F20090709033948)" |
| [Full-text](#search-for-terms) | snippet* | Block of text of the preserved version containing the search terms, in HTML, with the terms within \<em\> tags. The same snippet shown on the [Arquivo.pt](https://arquivo.pt) search page. | "snippet": "... Links interessantes sobre \<em\>Albert\</em\> \<em\>Einstein\</em\> ..." |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | collection* | Identifier of the collection the preserved version belongs to. The crawls of the web preserved by Arquivo.pt are divided into collections. | "collection": "AWP4" |
| [Full-text](#search-for-terms) | language* | Language the page was detected as being written in, as a two-letter code (ISO 639-1). Only returned when listed in fields. | "language": "pt" |
| [Full-text](#search-for-terms) | languageConfidence* | Confidence of the language detection: HIGH, MEDIUM or LOW. Only returned when listed in fields. | "languageConfidence": "HIGH" |
| [URL](#search-for-url), [Metadata](#search-for-metadata) | statusCode* | HTTP status code the server replied with when the version was crawled. | "statusCode": 200 |
| [URL](#search-for-url), [Metadata](#search-for-metadata) | fileName* | Name of the (W)ARC file holding the preserved version. | "fileName": "PT-HISTORICAL-2000-GROUP-ALV-20100830000000-00000.arc.gz" |
| [URL](#search-for-url), [Metadata](#search-for-metadata) | offset* | Position of the preserved version in its (W)ARC file. | "offset": 7340016 |

\*Fields of each result, repeated for every item of response_items.

### Timeline

With timeline=true, the response includes the number of matching pages per year:

* **counts**: number of matching pages per year. Years without matches are kept with a count of 0.
* **impact**: share of the pages archived in that year that match the query. The counts alone say little, since the archive holds many more pages from some years than from others; impact makes the years comparable.

When the search is bounded by from or to, the years outside that range are always 0.

### Errors

Errors are returned with an HTTP error status code and a JSON body describing the error:

```
{"message":"Invalid API Request","httpStatus":400,"timestamp":"2026-10-12T14:16:19.358Z"}
```

* **400 Bad Request**: the request is invalid, e.g. it has neither q, versionHistory nor metadata, q holds a URL, or minLanguageConfidence has an unknown value.
* **404 Not Found**: the requested version doesn't exist, e.g. on textextracted.

# Examples Requests

## Example Request - Full-text Search
Full-text search for the terms Albert and Einstein, with 1 result per title, limited to 1 result, with formatting.

https://arquivo.pt/textsearch?q=Albert%20Einstein&maxItems=1&dedupValue=1&prettyPrint=true

## Example Response - Full-text Search

```
{
  "serviceName" : "Arquivo.pt - the Portuguese web-archive",
  "linkToService" : "https://arquivo.pt",
  "next_page" : "https://arquivo.pt/textsearch?q=Albert%20Einstein&maxItems=1&dedupValue=1&prettyPrint=true&offset=1",
  "estimated_nr_results" : 15641175,
  "request_parameters" : {
    "offset" : 0,
    "titleMaxLength" : 300,
    "snippetMaxLength" : 300,
    "dedupValue" : 1,
    "dedupField" : "title",
    "q" : "Albert Einstein",
    "maxItems" : 1
  },
  "response_items" : [ {
    "title" : "Albert Einstein",
    "originalURL" : "https://if.ufrgs.br/einstein",
    "linkToArchive" : "https://arquivo.pt/wayback/20090709033948/https://if.ufrgs.br/einstein",
    "tstamp" : "20090709033948",
    "digest" : "C5A8703B9990ADCBC81120B98F402327",
    "mimeType" : "text/html",
    "linkToScreenshot" : "https://arquivo.pt/screenshot?url=https%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F20090709033948%2Fhttps%3A%2F%2Fif.ufrgs.br%2Feinstein",
    "linkToNoFrame" : "https://arquivo.pt/noFrame/replay/20090709033948/https://if.ufrgs.br/einstein",
    "linkToExtractedText" : "https://arquivo.pt/textextracted?m=https%3A%2F%2Fif.ufrgs.br%2Feinstein%2F20090709033948",
    "linkToMetadata" : "https://arquivo.pt/textsearch?metadata=https%3A%2F%2Fif.ufrgs.br%2Feinstein%2F20090709033948",
    "linkToOriginalFile" : "https://arquivo.pt/noFrame/replay/20090709033948id_/https://if.ufrgs.br/einstein",
    "snippet" : "dos Santos Cinquentenário do IF-UFRGS Sitio comemorativo Programa do Jô Links interessantes sobre <em>Albert</em> <em>Einstein</em> <em>Albert</em> <em>Einstein</em> <em>Einstein</em>-Image and Impact. AIP History Center exhibit. <em>Einstein</em> Papers Project <em>Albert</em> <em>Einstein</em> Arc<span class=\"ellipsis\"> ... </span>",
    "collection" : "AWP4"
  } ]
}
```

## Example Request - Spelling correction, language and timeline

Full-text search for the misspelled term *fotebol*, in Portuguese pages, asking for a spelling correction and the timeline, limited to 1 result.

https://arquivo.pt/textsearch?q=fotebol&language=pt&fields=title,language,languageConfidence,spellcheck&timeline=true&maxItems=1&dedupValue=1&prettyPrint=true

## Example Response - Spelling correction, language and timeline

```
{
  "serviceName" : "Arquivo.pt - the Portuguese web-archive",
  "linkToService" : "https://arquivo.pt",
  "next_page" : "https://arquivo.pt/textsearch?q=fotebol&language=pt&fields=title,language,languageConfidence,spellcheck&timeline=true&maxItems=1&dedupValue=1&prettyPrint=true&offset=1",
  "estimated_nr_results" : 58300,
  "request_parameters" : {
    "offset" : 0,
    "titleMaxLength" : 300,
    "snippetMaxLength" : 300,
    "dedupValue" : 1,
    "fields" : [ "title", "language", "languageConfidence", "spellcheck" ],
    "dedupField" : "title",
    "language" : "pt",
    "minLanguageConfidence" : "HIGH",
    "q" : "fotebol",
    "maxItems" : 1,
    "timeline" : true
  },
  "suggested_query" : "futebol",
  "response_items" : [ {
    "title" : "Fotebol",
    "language" : "pt",
    "languageConfidence" : "HIGH"
  } ],
  "timeline" : {
    "counts" : {
      "1996" : 0,
      "1997" : 1,
      ...
      "2010" : 3111,
      ...
      "2026" : 0
    },
    "impact" : {
      "1996" : 0.0,
      "1997" : 4.5697e-06,
      ...
      "2026" : 0.0
    }
  }
}
```

## Example Request - URL Search

URL search for the versions of *expresso.pt*, limited to 2 results, with formatting.

https://arquivo.pt/textsearch?versionHistory=expresso.pt&maxItems=2&prettyPrint=true

## Example Response - URL Search

```
{
  "serviceName" : "Arquivo.pt - the Portuguese web-archive",
  "linkToService" : "https://arquivo.pt",
  "next_page" : "https://arquivo.pt/textsearch?versionHistory=expresso.pt&maxItems=2&prettyPrint=true&offset=2",
  "estimated_nr_results" : 5130,
  "response_items" : [ {
    "title" : "http://expresso.pt/",
    "originalURL" : "http://expresso.pt/",
    "linkToArchive" : "https://arquivo.pt/wayback/20260623042044/http://expresso.pt/",
    "tstamp" : "20260623042044",
    "contentLength" : 608,
    "digest" : "WMCR2F5G5SGJ4FTL6CNGFNECMGVYNFL3",
    "mimeType" : "text/html",
    "linkToScreenshot" : "https://arquivo.pt/screenshot?url=https%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F20260623042044%2Fhttp%3A%2F%2Fexpresso.pt%2F",
    "linkToNoFrame" : "https://arquivo.pt/noFrame/replay/20260623042044/http://expresso.pt/",
    "linkToMetadata" : "https://arquivo.pt/textsearch?metadata=http%3A%2F%2Fexpresso.pt%2F%2F20260623042044",
    "linkToOriginalFile" : "https://arquivo.pt/noFrame/replay/20260623042044id_/http://expresso.pt/",
    "fileName" : "WEB-20260623041841427-p49.arquivo.pt.warc.gz",
    "collection" : "EAWP54",
    "offset" : 22555416,
    "statusCode" : 301
  }, {
    "title" : "https://expresso.pt/",
    "originalURL" : "https://expresso.pt/",
    "linkToArchive" : "https://arquivo.pt/wayback/20260623041201/https://expresso.pt/",
    "tstamp" : "20260623041201",
    "contentLength" : 1370,
    "digest" : "J2GTGYFXVCKYZSYVLAAIXOWFHBGFG4T5",
    "mimeType" : "text/html",
    "linkToScreenshot" : "https://arquivo.pt/screenshot?url=https%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F20260623041201%2Fhttps%3A%2F%2Fexpresso.pt%2F",
    "linkToNoFrame" : "https://arquivo.pt/noFrame/replay/20260623041201/https://expresso.pt/",
    "linkToMetadata" : "https://arquivo.pt/textsearch?metadata=https%3A%2F%2Fexpresso.pt%2F%2F20260623041201",
    "linkToOriginalFile" : "https://arquivo.pt/noFrame/replay/20260623041201id_/https://expresso.pt/",
    "fileName" : "WEB-20260623040611210-p49.arquivo.pt.warc.gz",
    "collection" : "EAWP54",
    "offset" : 93543994,
    "statusCode" : 403
  } ]
}
```

## Example Request - Metadata Search

Metadata of the *expresso.pt* version with the *20000302151731* timestamp, with formatting.

https://arquivo.pt/textsearch?metadata=http%3A%2F%2Fwww.expresso.pt%3A80%2F%2F20000302151731&prettyPrint=true

## Example Response - Metadata Search

```
{
  "serviceName" : "Arquivo.pt - the Portuguese web-archive",
  "linkToService" : "https://arquivo.pt",
  "response_items" : [ {
    "title" : "http://www.expresso.pt:80/",
    "originalURL" : "http://www.expresso.pt:80/",
    "linkToArchive" : "https://arquivo.pt/wayback/20000302151731/http://www.expresso.pt:80/",
    "tstamp" : "20000302151731",
    "contentLength" : 8856,
    "digest" : "IGLEXSO4SFEQJD5NGIZZTQVLXHEPM5GS",
    "mimeType" : "text/html",
    "linkToScreenshot" : "https://arquivo.pt/screenshot?url=https%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F20000302151731%2Fhttp%3A%2F%2Fwww.expresso.pt%3A80%2F",
    "linkToNoFrame" : "https://arquivo.pt/noFrame/replay/20000302151731/http://www.expresso.pt:80/",
    "linkToMetadata" : "https://arquivo.pt/textsearch?metadata=http%3A%2F%2Fwww.expresso.pt%3A80%2F%2F20000302151731",
    "linkToOriginalFile" : "https://arquivo.pt/noFrame/replay/20000302151731id_/http://www.expresso.pt:80/",
    "fileName" : "PT-HISTORICAL-2000-GROUP-ALV-20100830000000-00000.arc.gz",
    "collection" : "IA",
    "offset" : 7340016,
    "statusCode" : 200
  } ]
}
```

## REST from JavaScript

The API allows cross-origin requests (CORS), so it can be called with `fetch()` from any web page, to build applications that show Arquivo.pt search results without any server-side code. A complete example is available at [https://github.com/arquivo/example-api](https://github.com/arquivo/example-api).

The following example displays the first page of search results for the query _Simone de Beauvoir_:

```
<html>
  <head>
    <title>Arquivo.pt API Example</title>
  </head>
  <body>
    <div id="content"></div>
    <script>
    fetch("https://arquivo.pt/textsearch?q=simone%20de%20beauvoir&from=1996&to=20001231235959&maxItems=10")
      .then(response => response.json())
      .then(data => {
        const content = document.getElementById("content");
        for (const item of data.response_items) {
          const link = document.createElement("a");
          link.href = item.linkToArchive;
          link.textContent = item.title;
          content.append(link, document.createElement("br"));
        }
      });
    </script>
  </body>
</html>
```

The `callback` parameter (JSONP) is no longer supported, see [#1477](https://github.com/arquivo/pwa-technologies/issues/1477).


## Client API JAVA

[https://github.com/arquivo/client-java-api](https://github.com/arquivo/client-java-api)
