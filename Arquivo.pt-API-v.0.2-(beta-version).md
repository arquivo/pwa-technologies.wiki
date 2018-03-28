The TextSearch API allows full-text search and access preserved web content and related metadata. It is also possible to search by URL, accessing all versions of preserved web content.
<br>API returns a **JSON** object.
<br>**EndPoint**: [http://arquivo.pt/textsearch](http://arquivo.pt/textsearch)

# Request Parameters

### Search for terms

| **Parameter Name** | **Description** | **Examples** |
|:------|:-------------|:----------|
| q | Query search terms. <br>The query can contain advanced search operators. Advanced search operators can be:  <ul><li> " " : search for items containing expression composed by search terms (e.g. phrase or named entity).</li><li> - : excludes items that contains the given terms. </li></ul> | q=James Davis &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<br>q="Antonio Costa"<br>q=Albert -Einstein|
| from | Set an initial date for the time span of the search. <br>Format: YYYYMMDDHHMMSS, also accepts a shorter date fotmat, e.g. (YYYY). <br>Default: 1996 | from=19960101000000 | 
| to | Set a end date fot the time span of the search.<br>Format: YYYYMMDDHHMMSS, also accepts a shorter the date format, for example (YYYY).<br>Default: Current Year-1 | to=20151022163016 |
| type | Specify accepted formats for the response items. <br>Subtype of the MIME types e.g. pdf, ps, html, xls, ppt, doc, rtf, etc. | type=pdf | 
| offset | The position of the text indices where the search begins.<br>Default:**0** | offset=0 |
| siteSearch | Limit search within a given site. | siteSearch=http&#58;//www.publico.pt |
| maxItems |  Maximum number of items on the response. <br>Default: **50**.<br> Max: **2000** | maxItems=50 |
| itemsPerSite | Maximum number of items per each site. (hostname)<br>Default: itemsPerSite = 2 | itemsPerSite=5 |
| fields | Selector specifying a subset of fields to include in the response. Separated by ",". <br>Possible fields: _versionID, title, originalURL, linkToArchive, tstamp, contentLength, digest, mimeType, linkToScreenshot, date, encoding, linkToNoFrame, collection, snippet, linkToExtractedText_ | fields=versionID, title, originalURL, linkToArchive, tstamp |
| callback | Callback function. <ul><li>For more information, see the partial request section in the [REST from JavaScript](#rest-from-javascript). </li><li>Use for better performance.</li></ul> | callback=hndlr |
| prettyPrint | Returns response with indentations and line breaks. <ul><li>Returns the response in a human-readable format if true. </li><li>Default value: true.</li><li>When this is false, it can reduce the response payload size, which might lead to better performance in some environments. </li></ul> | prettyPrint=true |


### Search for URL

Search by URL, allows automatic access to all preserved versions of a respective preserved URL. The items are returned from the most recent to the old one.

| **Field Name** | **Description** | **Examples** |
|:------|:--------------------------------------------|:--------|
| versionHistory |  The only parameter required for URL search.<br> It's the URL that we want to see all versions.<br> It will return a list of versions.<br> The URL may or may not contain the protocol, eg. http. Being strongly advised to define the url with the respective protocol. You must encode the originalURL with the percent-encoding (URL encoding).| versionHistory=[publico.pt](http://arquivo.pt/textsearch?prettyPrint=true&versionHistory=publico.pt) <br>OR<br>versionHistory=[http%3A%2F%2Fwww.imooty.pt/<br/>%2FOpiniao.php%3Fsort/<br/>%3Dlanguage%26action%3Dsort](http://arquivo.pt/textsearch?versionHistory=http%3A%2F%2Fwww.imooty.pt%2FOpiniao.php%3Fsort%3Dlanguage%26action%3Dsort&prettyPrint=true)|
 
### Search for Metadata
Search by metadata allows to obtain all information related to the *versionID* provided. 

| **Field Name** | **Description** | **Examples** |
|:------|:-----------------------------------------|:--------|
| metadata | *VersionID* of the item.<br> The versionID is composed of URL + tstamp, it is necessary to make the *versionID* encode for url.|  metadata=http%3A%2F%2Fwww.expresso.pt%2F%2F20000302151731 |

# Response fields

| **Type of Search** | **Field Name** | **Description** | **Examples** |
|:------|:------|:-----------------------------|:--------|
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | serviceName &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;| Service Name. &nbsp; &nbsp;| "serviceName": "Arquivo.pt - the Portuguese web-archive"|
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | linkToService | URL for the service, in the case arquivo.pt | "linkToService": "http://arquivo.pt" |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | request_parameters | field with all request parameters.| `"request_parameters": {"q": "Albert Einstein", "offset": 10, "limit": 5, "itemsPerSite": 2, "type": "", "siteSearch": "", "prettyPrint": "true" }` |
| [Full-text](#search-for-terms), [URL](#search-for-url)| next_page | URL for the next N items. <br> N = offset + limit.<br> Default=50 (offset=0 and limit=50). | "next_page":"http&#58;//arquivo.pt/textsearch?q=hello%20world&offset=50" |
| [Full-text](#search-for-terms), [URL](#search-for-url) | previous_page | URL for previous N items.<br>N = offset - limit.<br> Default=0 (offset=0 and limit=50).| "previous_page":"http&#58;//arquivo.pt/textsearch?q=hello%20world&offset=0" |
| [Full-text](#search-for-terms), [URL](#search-for-url) | total_items | Total number of items for the search, without paging. | "total_items": "8654051" |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | versionID* | Single key generated based on URL and tstamp: (URL + timestamp of crawl). | "versionID": "quiz.musicbox.sapo.pt/20131108200920" | 
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | title* | Attribute of the HTML \<title\> tag of the original version. | "title": "Antonio Costa" | 
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | originalURL* | Version URL of the preserved version content. | "originalURL": "http&#58;//zeca.uminho.pt/~costa/" |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | linkToArchive* | URL to the at Arquivo.pt version. | "linkToArchive": "http&#58;//arquivo.pt/wayback/19961013191640/http&#58;//zeca.uminho.pt/~costa/" |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | tstamp* | timestamp of the content version (YYYYMMDDHHMMSS). | "tstamp": "19961013191640" |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | contentLength* | Version size preserved. | "contentLength": "1023" |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | digest* | Version hash preserved.<br>Algorithm: MD5. | "digest": "5e8de36a1d6a76677a262e3e71d5c53d" |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | mimeType* | MIME type of the character set. | "mimeType": "text" |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | encoding* | Encoding of the content. <br> This field can return **empty**.  | "encoding": "windows-1252" |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | date* | Date of crawl of the version.<br> Format: epoch | "date": "0845224210" | 
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | linkToScreenshot* | URL to download in image format.| "linkToScreenshot": "http&#58;//arquivo.pt/screenshot/?url=http%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F19961013191640%2Fhttp%3A%2F%2Fzeca.uminho.pt%2F%7Ecosta%2F"|
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | linkToNoFrame* | Link to the reproduction of the item, without the identifying sidebars of the [Arquivo.pt](http://www.arquivo.pt). | "linkToNoFrame": "http://arquivo.pt/noFrame/replay/20010919060531/http://www.expresso.pt/" |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | linkToExtractedText* | URL for file download with filtered text extracted from preserved version. <br> This field can return **empty**.  | "linkToExtractedText": "http://arquivo.pt/textextracted?m=http%3A%2F%2Fwww.expresso.pt%2F%2F20010628221949"|
| [Full-text](#search-for-terms) | snippet* | Snippet is a block of text extracted from preserved web content that contains matches with search terms. HTML format, same as snippet displayed on [Arquivo.pt](http://www.arquivo.pt) search page. | "snippet": "\<em\>Antonio\</em\> \<em\>Costa\</em\> Ant&oacute;nio \<em\>Costa\</em\> Personal Information Position: Lecturer, Computer Communications Group\<span class=\"ellipsis\"\> ... \</span\> Address: \<em\>costa\</em\>@uminho.pt X.500 Information Entry . Curriculum vitae Ant&oacute;nio \<em\>Costa\</em\> , Page last modified: Fri Jun 16 19:16:13 MET DST 1995 Internet URL- http&#58;/zeca.uminho.pt:80/~\<em\>costa\</em\>/\<span class=\"ellipsis\"\> ... \</span\>" |
| [URL](#search-for-url), [Metadata](#search-for-metadata) | status* | Crawl request HTTP status-code to the preserved version. | "status": "200" | The HTTP request status code of the crawl for the preserved URL. |
| [Full-text](#search-for-terms), [URL](#search-for-url), [Metadata](#search-for-metadata) | collection* | The crawling of the [Arquivo.pt](http://www.arquivo.pt) are divided by collections. This field returns the collection identifier of the preserved version.<br> This field can return **empty**. | "collection": "IA20010919" |
| [Metadata](#search-for-metadata) | filename | Name of the ARC file where the item was extracted. <br> This field can return **empty**.| "filename": "IAH-20110425150147-00016-p12.arquivo.pt.arc.gz" |
| [Metadata](#search-for-metadata) | offset | The position of the CDX indices where the item is.<br> This field can return **empty**.| "offset": "9537529" |


*Response fields are repeated N times. Where N is the number of response items.

# Examples Requests

## Example Request - Full-text Search
Full-text Search for the terms Albert and Einstein, with a limit of 5 results, with the offset to 10. Finally, returns the results with formatting.

`http://arquivo.pt/textsearch?q=Albert%20Einstein&maxItems=5&prettyPrint=true
`
## Example Response - Full-text Search

```{
  "serviceName": "Arquivo.pt - the Portuguese web-archive",
  "linkToService": "http://arquivo.pt",
  "next_page": "http://arquivo.pt/textsearch?q=Albert%20Einstein&maxItems=5&prettyPrint=true&offset=5",
  "previous_page": "http://arquivo.pt/textsearch?q=Albert%20Einstein&maxItems=5&prettyPrint=true&offset=0",
  "total_items": "1865942",
  "request_parameters": {
    "q": "Albert Einstein",
    "offset": 0,
    "maxItems": 5,
    "itemsPerSite": 2,
    "prettyPrint": "true"
  },
  "response_items": [
    {
      "versionId": "http://www.citaty.emamut.eu/autor/einstein,-albert/20141125161326",
      "title": "Citáty a výroky Albert Einstein | citaty.emamut.eu",
      "originalURL": "http://www.citaty.emamut.eu/autor/einstein,-albert",
      "linkToArchive": "http://arquivo.pt/wayback/20141125161326/http://www.citaty.emamut.eu/autor/einstein,-albert",
      "tstamp": "20141125161326",
      "contentLength": "39528",
      "digest": "7d51bf049205f852aeec4e5b8554ca43",
      "mimeType": "text/html",
      "linkToScreenshot": "http://arquivo.pt/screenshot/?url=http%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F20141125161326%2Fhttp%3A%2F%2Fwww.citaty.emamut.eu%2Fautor%2Feinstein%2C-albert",
      "date": "1416932006",
      "encoding": "UTF-8",
      "noFrameLink": "http://arquivo.pt/noFrame/replay/20141125161326/http://www.citaty.emamut.eu/autor/einstein,-albert",
      "snippet": "Cit&aacute;ty a v&yacute;roky <em>Albert</em> <em>Einstein</em> | citaty.emamut.eu Poh&#318;adnice Cit&aacute;ty Vtipy Texty Medzin&aacute;rodn&eacute; dni<span class=\"ellipsis\"> ... </span> - <em>Albert</em> <em>Einstein</em> &#8250; cit&aacute;ty &#8250; autori &#8250; e &#8250; <em>Albert</em> <em>Einstein</em> Fyzik, teoretik, vedec <em>Albert</em> <em>Einstein</em> - <em>Albert</em> <em>Einstein</em> &#382;idovsko-nemecko-&#353;vaj&#269;iarsko-americk&yacute; teoretick&yacute; fyzik, ktor&yacute; je pova&#382;ovan&yacute; za<span class=\"ellipsis\"> ... </span>",
      "collection": "EAWP6",
      "linkToExtractedText": "http://arquivo.pt/textextracted?m=http%3A%2F%2Fwww.citaty.emamut.eu%2Fautor%2Feinstein%2C-albert%2F20141125161326"
    },
    {
      "versionId": "http://en.wikipedia.org/wiki/Albert_Einstein/20141129073423",
      "title": "Albert Einstein - Wikipedia, the free encyclopedia",
      "originalURL": "http://en.wikipedia.org/wiki/Albert_Einstein",
      "linkToArchive": "http://arquivo.pt/wayback/20141129073423/http://en.wikipedia.org/wiki/Albert_Einstein",
      "tstamp": "20141129073423",
      "contentLength": "453909",
      "digest": "f3cb735b981332a883aad01bed6edf00",
      "mimeType": "text/html",
      "linkToScreenshot": "http://arquivo.pt/screenshot/?url=http%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F20141129073423%2Fhttp%3A%2F%2Fen.wikipedia.org%2Fwiki%2FAlbert_Einstein",
      "date": "1417246463",
      "encoding": "UTF-8",
      "noFrameLink": "http://arquivo.pt/noFrame/replay/20141129073423/http://en.wikipedia.org/wiki/Albert_Einstein",
      "snippet": "<em>Albert</em> <em>Einstein</em> - Wikipedia, the free encyclopedia <em>Albert</em> <em>Einstein</em> From Wikipedia, the free encyclopedia Jump to: navigation , search &quot;<em>Einstein</em>&quot; redirects here. For other uses, see <em>Albert</em> <em>Einstein</em> (disambiguation) and <em>Einstein</em> (disambiguation) . <em>Albert</em> <em>Einstein</em> <em>Albert</em> <em>Einstein</em> in 1921 Born ( 1879<span class=\"ellipsis\"> ... </span>",
      "collection": "EAWP6",
      "linkToExtractedText": "http://arquivo.pt/textextracted?m=http%3A%2F%2Fen.wikipedia.org%2Fwiki%2FAlbert_Einstein%2F20141129073423"
    },
    {
      "versionId": "http://alberteinstein.ro//20130810055030",
      "title": "Albert Einstein",
      "originalURL": "http://alberteinstein.ro/",
      "linkToArchive": "http://arquivo.pt/wayback/20130810055030/http://alberteinstein.ro/",
      "tstamp": "20130810055030",
      "contentLength": "30470",
      "digest": "aff49b81739c381536745d22b14db70d",
      "mimeType": "text/html",
      "linkToScreenshot": "http://arquivo.pt/screenshot/?url=http%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F20130810055030%2Fhttp%3A%2F%2Falberteinstein.ro%2F",
      "date": "1376113830",
      "encoding": "UTF-8",
      "noFrameLink": "http://arquivo.pt/noFrame/replay/20130810055030/http://alberteinstein.ro/",
      "snippet": "<em>Albert</em> <em>Einstein</em> Acasa <em>Albert</em> <em>Einstein</em> Fenomene fizice si experimente Introducere in forta a 5-a<span class=\"ellipsis\"> ... </span> 13, 2010 <em>Albert</em> <em>Einstein</em> &#8211; Structurarea magnetica, structurarea biologica, campul biostructural&#8230; In<span class=\"ellipsis\"> ... </span> <em>Albert</em> <em>Einstein</em> &#8211; Modalitatile de structurare Afectarile odata transmise prin reteaua fundamentala se<span class=\"ellipsis\"> ... </span>",
      "collection": "FAWP1420130810",
      "linkToExtractedText": "http://arquivo.pt/textextracted?m=http%3A%2F%2Falberteinstein.ro%2F%2F20130810055030"
    },
    {
      "versionId": "http://alberteinstein.ro//20130813073403",
      "title": "Albert Einstein",
      "originalURL": "http://alberteinstein.ro/",
      "linkToArchive": "http://arquivo.pt/wayback/20130813073403/http://alberteinstein.ro/",
      "tstamp": "20130813073403",
      "contentLength": "30470",
      "digest": "2f560fc2b62dc8371ca8833148de099d",
      "mimeType": "text/html",
      "linkToScreenshot": "http://arquivo.pt/screenshot/?url=http%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F20130813073403%2Fhttp%3A%2F%2Falberteinstein.ro%2F",
      "date": "1376379243",
      "encoding": "UTF-8",
      "noFrameLink": "http://arquivo.pt/noFrame/replay/20130813073403/http://alberteinstein.ro/",
      "snippet": "<em>Albert</em> <em>Einstein</em> Acasa <em>Albert</em> <em>Einstein</em> Fenomene fizice si experimente Introducere in forta a 5-a<span class=\"ellipsis\"> ... </span> 13, 2010 <em>Albert</em> <em>Einstein</em> &#8211; Structurarea magnetica, structurarea biologica, campul biostructural&#8230; In<span class=\"ellipsis\"> ... </span> <em>Albert</em> <em>Einstein</em> &#8211; Modalitatile de structurare Afectarile odata transmise prin reteaua fundamentala se<span class=\"ellipsis\"> ... </span>",
      "collection": "FAWP1420130813",
      "linkToExtractedText": "http://arquivo.pt/textextracted?m=http%3A%2F%2Falberteinstein.ro%2F%2F20130813073403"
    },
    {
      "versionId": "http://brasil.terravista.pt/albufeira/3379/albert.htm/20030319235502",
      "title": "Albert Einstein",
      "originalURL": "http://brasil.terravista.pt/albufeira/3379/albert.htm",
      "linkToArchive": "http://arquivo.pt/wayback/20030319235502/http://brasil.terravista.pt/albufeira/3379/albert.htm",
      "tstamp": "20030319235502",
      "contentLength": "3040",
      "digest": "aef4b0f03c20de3f2c7fb37079cb6119",
      "mimeType": "text/html",
      "linkToScreenshot": "http://arquivo.pt/screenshot/?url=http%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F20030319235502%2Fhttp%3A%2F%2Fbrasil.terravista.pt%2Falbufeira%2F3379%2Falbert.htm",
      "date": "1048118102",
      "encoding": "windows-1252",
      "noFrameLink": "http://arquivo.pt/noFrame/replay/20030319235502/http://brasil.terravista.pt/albufeira/3379/albert.htm",
      "snippet": "<em>Albert</em> <em>Einstein</em> <em>Albert</em> <em>Einstein</em> &quot;A maioria de n&oacute;s prefere olhar para fora e n&atilde;o para dentro de si mesmos. &quot; &quot;A sabedoria sempre tem ascend&ecirc;ncia sobre a ignor&acirc;ncia&quot; &quot;O ser humano viv&ecirc;ncia a si mesmo, seus pensamentos, como algo separado do resto do universo - numa esp&eacute;cie de ilus&atilde;o de &oacute;tica de sua<span class=\"ellipsis\"> ... </span>",
      "collection": "IA20030319",
      "linkToExtractedText": "http://arquivo.pt/textextracted?m=http%3A%2F%2Fbrasil.terravista.pt%2Falbufeira%2F3379%2Falbert.htm%2F20030319235502"
    }
  ]
}
```

## Example Request - URL Search

URL Search for the *expresso.pt* versions, with a limit of 5 results. Finally, returns the results with formatting.

`http://arquivo.pt/textsearch?prettyPrint=true&versionHistory=expresso.pt&maxItems=5
`

## Example Response - URL Search
```
{
  "serviceName": "Arquivo.pt - the Portuguese web-archive",
  "linkToService": "http://arquivo.pt",
  "next_page": "http://arquivo.pt/textsearch?prettyPrint=true&versionHistory=expresso.pt&maxItems=5&offset=5",
  "previous_page": "http://arquivo.pt/textsearch?prettyPrint=true&versionHistory=expresso.pt&maxItems=5&offset=0",
  "total_items": "6",
  "request_parameters": {
    "offset": 0,
    "maxItems": 5,
    "itemsPerSite": 2,
    "prettyPrint": "true"
  },
  "response_items": [
    {
      "versionId": "http://www.expresso.pt//19980110124958",
      "title": "EXPRESSO -",
      "originalURL": "http://www.expresso.pt/",
      "linkToArchive": "http://arquivo.pt/wayback/19980110124958/http://www.expresso.pt/",
      "tstamp": "19980110124958",
      "contentLength": "18095",
      "digest": "S2ZGKH5LVQVNC5KYRX2XXJJ3ABHYKVXZ",
      "mimeType": "text/html",
      "linkToScreenshot": "http://arquivo.pt/screenshot/?url=http%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F19980110124958%2Fhttp%3A%2F%2Fwww.expresso.pt%2F",
      "date": "0884436598",
      "encoding": "windows-1252",
      "noFrameLink": "http://arquivo.pt/noFrame/replay/19980110124958/http://www.expresso.pt/",
      "status": "200",
      "collection": "IA19980110",
      "linkToExtractedText": "http://arquivo.pt/textextracted?m=http%3A%2F%2Fwww.expresso.pt%2F%2F19980110124958"
    },
    {
      "versionId": "http://www.expresso.pt//19981212024831",
      "title": "EXPRESSO -",
      "originalURL": "http://www.expresso.pt/",
      "linkToArchive": "http://arquivo.pt/wayback/19981212024831/http://www.expresso.pt/",
      "tstamp": "19981212024831",
      "contentLength": "24685",
      "digest": "NZEKZSBPXSWL7T27CMWRFWCDUJ4S7HG6",
      "mimeType": "text/html",
      "linkToScreenshot": "http://arquivo.pt/screenshot/?url=http%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F19981212024831%2Fhttp%3A%2F%2Fwww.expresso.pt%2F",
      "date": "0913430911",
      "encoding": "windows-1252",
      "noFrameLink": "http://arquivo.pt/noFrame/replay/19981212024831/http://www.expresso.pt/",
      "status": "200",
      "collection": "IA19981212",
      "linkToExtractedText": "http://arquivo.pt/textextracted?m=http%3A%2F%2Fwww.expresso.pt%2F%2F19981212024831"
    },
    {
      "versionId": "http://www.expresso.pt//19990421135501",
      "title": "EXPRESSO -",
      "originalURL": "http://www.expresso.pt/",
      "linkToArchive": "http://arquivo.pt/wayback/19990421135501/http://www.expresso.pt/",
      "tstamp": "19990421135501",
      "contentLength": "28476",
      "digest": "CKOACF7N3FTYSGI6EWTV2OHTLYPDN6L6",
      "mimeType": "text/html",
      "linkToScreenshot": "http://arquivo.pt/screenshot/?url=http%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F19990421135501%2Fhttp%3A%2F%2Fwww.expresso.pt%2F",
      "date": "0924702901",
      "encoding": "windows-1252",
      "noFrameLink": "http://arquivo.pt/noFrame/replay/19990421135501/http://www.expresso.pt/",
      "status": "200",
      "collection": "IA19990421",
      "linkToExtractedText": "http://arquivo.pt/textextracted?m=http%3A%2F%2Fwww.expresso.pt%2F%2F19990421135501"
    },
    {
      "versionId": "http://www.expresso.pt//20000302151731",
      "title": "EXPRESSO",
      "originalURL": "http://www.expresso.pt/",
      "linkToArchive": "http://arquivo.pt/wayback/20000302151731/http://www.expresso.pt/",
      "tstamp": "20000302151731",
      "contentLength": "33905",
      "digest": "IGLEXSO4SFEQJD5NGIZZTQVLXHEPM5GS",
      "mimeType": "text/html",
      "linkToScreenshot": "http://arquivo.pt/screenshot/?url=http%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F20000302151731%2Fhttp%3A%2F%2Fwww.expresso.pt%2F",
      "date": "0952010251",
      "encoding": "windows-1252",
      "noFrameLink": "http://arquivo.pt/noFrame/replay/20000302151731/http://www.expresso.pt/",
      "status": "200",
      "collection": "IA20000302",
      "linkToExtractedText": "http://arquivo.pt/textextracted?m=http%3A%2F%2Fwww.expresso.pt%2F%2F20000302151731"
    },
    {
      "versionId": "http://www.expresso.pt//20000303215339",
      "title": "EXPRESSO",
      "originalURL": "http://www.expresso.pt/",
      "linkToArchive": "http://arquivo.pt/wayback/20000303215339/http://www.expresso.pt/",
      "tstamp": "20000303215339",
      "contentLength": "34126",
      "digest": "6K6KVXOUTFXOLQ7XMVFPV66HYXL2GMT2",
      "mimeType": "text/html",
      "linkToScreenshot": "http://arquivo.pt/screenshot/?url=http%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F20000303215339%2Fhttp%3A%2F%2Fwww.expresso.pt%2F",
      "date": "0952120419",
      "encoding": "windows-1252",
      "noFrameLink": "http://arquivo.pt/noFrame/replay/20000303215339/http://www.expresso.pt/",
      "status": "200",
      "collection": "IA20000303",
      "linkToExtractedText": "http://arquivo.pt/textextracted?m=http%3A%2F%2Fwww.expresso.pt%2F%2F20000303215339"
    },
    {
      "versionId": "http://www.expresso.pt//20000304003451",
      "title": "EXPRESSO",
      "originalURL": "http://www.expresso.pt/",
      "linkToArchive": "http://arquivo.pt/wayback/20000304003451/http://www.expresso.pt/",
      "tstamp": "20000304003451",
      "contentLength": "34089",
      "digest": "KT6A4CRVVH4STNKLBB3NVXBMVY5LSEGY",
      "mimeType": "text/html",
      "linkToScreenshot": "http://arquivo.pt/screenshot/?url=http%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F20000304003451%2Fhttp%3A%2F%2Fwww.expresso.pt%2F",
      "date": "0952130091",
      "encoding": "windows-1252",
      "noFrameLink": "http://arquivo.pt/noFrame/replay/20000304003451/http://www.expresso.pt/",
      "status": "200",
      "collection": "IA20000304",
      "linkToExtractedText": "http://arquivo.pt/textextracted?m=http%3A%2F%2Fwww.expresso.pt%2F%2F20000304003451"
    }
  ]
}
```


## Example Request - Metadata Search

Metadata search for the *expresso.pt* versions, with a limit of 5 results. Finally, returns the results with formatting.

`http://arquivo.pt/textsearch?metadata=http%3A%2F%2Fwww.expresso.pt%2F%2F20000302151731&prettyPrint=true
`


## Example Response -Metadata Search
```
{
  "serviceName": "Arquivo.pt - the Portuguese web-archive",
  "linkToService": "http://arquivo.pt",
  "request_parameters": {
    "offset": 0,
    "maxItems": 50,
    "itemsPerSite": 2,
    "prettyPrint": "true"
  },
  "response_items": [
    {
      "versionId": "http://www.expresso.pt//20000302151731",
      "title": "EXPRESSO",
      "originalURL": "http://www.expresso.pt/",
      "linkToArchive": "http://arquivo.pt/wayback/20000302151731/http://www.expresso.pt/",
      "tstamp": "20000302151731",
      "contentLength": "33905",
      "digest": "IGLEXSO4SFEQJD5NGIZZTQVLXHEPM5GS",
      "mimeType": "text/html",
      "linkToScreenshot": "http://arquivo.pt/screenshot/?url=http%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F20000302151731%2Fhttp%3A%2F%2Fwww.expresso.pt%2F",
      "date": "0952010251",
      "encoding": "windows-1252",
      "noFrameLink": "http://arquivo.pt/noFrame/replay/20000302151731/http://www.expresso.pt/",
      "status": "200",
      "collection": "IA20000302",
      "linkToExtractedText": "http://arquivo.pt/textextracted?m=http%3A%2F%2Fwww.expresso.pt%2F%2F20000302151731",
      "filename": "FCCN-PT-HISTORICAL-ia400125.20090107113335.arc.gz",
      "offset": "11319239"
    }
  ]
}
```

## REST from JavaScript
You can invoke the JSON TextSearch API using REST from JavaScript, using the callback query parameter and a callback function. This allows you to write rich applications that display Custom Search data without writing any server side code.

The following example uses this approach to display the first page of search results for the query _Simone de Beauvoir_:

```
<html>
  <head>
    <title>JSON TextSearch API Example</title>
  </head>
  <body>
    <div id="content"></div>
    <script>
    function hndlr(response) {

      	for (var i = 0; i < response.response_items.length; i++) {
        	var item = response.response_items[i];
        	// in production code, item.htmlTitle should have the HTML entities escaped.
        	document.getElementById("content").innerHTML += "<br>" + "<strong>Page Title</strong>: " + item.title + " <strong>URL</strong>: " + item.linkToArchive;
      	}
    }
    </script>
    <script src="http://arquivo.pt/textsearch?q=simone%20de%20beauvoir&from=19960101000000&to=20001022163016&maxItems=10&offset=0&callback=hndlr">
    </script>
  </body>
</html>
```


## Client API JAVA

[https://github.com/arquivo/client-java-api](https://github.com/arquivo/client-java-api)