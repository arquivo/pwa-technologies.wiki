The ImageSearch API allows full-text search and access preserved web content and related metadata.
<br>API returns a **JSON** object.
<br>**EndPoint**: [http://arquivo.pt/imagesearch](http://arquivo.pt/imagesearch)

# Request Parameters

### Search for terms

| **Parameter Name** | **Description** | **Examples** |
|:------|:-------------|:----------|
| q | Query search terms. <br>The query can contain advanced search operators. Advanced search operators can be:  <ul><li> " " : search for items containing expression composed by search terms (e.g. phrase or named entity).</li><li> - : excludes items that contains the given terms. </li></ul> | q=James Davis &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<br>q="Antonio Costa"<br>q=Albert -Einstein|
| from | Set an initial date for the time span of the search. <br>Format: YYYYMMDDHHMMSS, also accepts a shorter date fotmat, e.g. (YYYY). <br>Default: 1996 | from=19960101000000 | 
| to | Set a end date fot the time span of the search.<br>Format: YYYYMMDDHHMMSS, also accepts a shorter the date format, for example (YYYY).<br>Default: Current Year-1 | to=20151022163016 |
| type | Specify accepted formats for the response items. <br>Subtype of the image MIME types e.g. png, jpeg, gif, tiff, etc| type=png | 
| offset | The position of the text indices where the search begins.<br>Default:**0** | offset=0 |
| siteSearch | Limit search within a given site. | siteSearch=http&#58;//www.publico.pt |
| maxItems |  Maximum number of items on the response. <br>Default: **50**.<br> Max: **2000** | maxItems=50 |
| fields | Selector specifying a subset of fields to include in the response. Separated by ",". <br>Possible fields: _versionID, title, originalURL, linkToArchive, tstamp, contentLength, digest, mimeType, linkToScreenshot, date, encoding, linkToNoFrame, collection, snippet, linkToExtractedText_ | fields=versionID, title, originalURL, linkToArchive, tstamp |
| callback | Callback function. <ul><li>For more information, see the partial request section in the [REST from JavaScript](#rest-from-javascript). </li><li>Use for better performance.</li></ul> | callback=hndlr |
| prettyPrint | Returns response with indentations and line breaks. <ul><li>Returns the response in a human-readable format if true. </li><li>Default value: true.</li><li>When this is false, it can reduce the response payload size, which might lead to better performance in some environments. </li></ul> | prettyPrint=true |

# Response fields

 **Field Name** | **Description** | **Examples** |
|:------|:-----------------------------|:--------|
| serviceName &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;| Service Name. &nbsp; &nbsp;| "serviceName": "Arquivo.pt - the Portuguese web-archive"|
| linkToService | URL for the service, in the case arquivo.pt | "linkToService": "http://arquivo.pt" |
| request_parameters | field with all request parameters.| `"request_parameters": {"q": "Albert Einstein", "offset": 10, "limit": 5, "itemsPerSite": 2, "type": "", "siteSearch": "", "prettyPrint": "true" }` |
| next_page | URL for the next N items. <br> N = offset + limit.<br> Default=50 (offset=0 and limit=50). | "next_page":"http&#58;//arquivo.pt/textsearch?q=hello%20world&offset=50" |
| previous_page | URL for previous N items.<br>N = offset - limit.<br> Default=0 (offset=0 and limit=50).| "previous_page":"http&#58;//arquivo.pt/textsearch?q=hello%20world&offset=0" |
| total_items | Total number of items for the search, without paging. | "total_items": "8654051" | 
| title* | Attribute of the HTML \<title\> tag of the original version. | "title": "Antonio Costa" | 
| originalURL* | Version URL of the preserved version content. | "originalURL": "http&#58;//zeca.uminho.pt/~costa/" |
| linkToArchive* | URL to the at Arquivo.pt version. | "linkToArchive": "http&#58;//arquivo.pt/wayback/19961013191640/http&#58;//zeca.uminho.pt/~costa/" |
| tstamp* | timestamp of the content version (YYYYMMDDHHMMSS). | "tstamp": "19961013191640" |
| contentLength* | Version size preserved. | "contentLength": "1023" |
| digest* | Version hash preserved.<br>Algorithm: MD5. | "digest": "5e8de36a1d6a76677a262e3e71d5c53d" |
| mimeType* | MIME type of the character set. | "mimeType": "text" |
| encoding* | Encoding of the content. <br> This field can return **empty**.  | "encoding": "windows-1252" |
| date* | Date of crawl of the version.<br> Format: epoch | "date": "0845224210" | 
| linkToScreenshot* | URL to download in image format.| "linkToScreenshot": "http&#58;//arquivo.pt/screenshot/?url=http%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F19961013191640%2Fhttp%3A%2F%2Fzeca.uminho.pt%2F%7Ecosta%2F"|
| linkToNoFrame* | Link to the reproduction of the item, without the identifying sidebars of the [Arquivo.pt](http://www.arquivo.pt). | "linkToNoFrame": "http://arquivo.pt/noFrame/replay/20010919060531/http://www.expresso.pt/" |
| linkToExtractedText* | URL for file download with filtered text extracted from preserved version. <br> This field can return **empty**.  | "linkToExtractedText": "http://arquivo.pt/textextracted?m=http%3A%2F%2Fwww.expresso.pt%2F%2F20010628221949"|
| linkToMetadata* | Link to web document metadata. | "linkToMetadata": "http://arquivo.pt/textsearch?metadata=http%3A%2F%2Fsapo.pt%2Fhomepages%2Fm%2Fmarcelo%2Findex.html%2F19991023104844" | 
| snippet* | Snippet is a block of text extracted from preserved web content that contains matches with search terms. HTML format, same as snippet displayed on [Arquivo.pt](http://www.arquivo.pt) search page. | "snippet": "\<em\>Antonio\</em\> \<em\>Costa\</em\> Ant&oacute;nio \<em\>Costa\</em\> Personal Information Position: Lecturer, Computer Communications Group\<span class=\"ellipsis\"\> ... \</span\> Address: \<em\>costa\</em\>@uminho.pt X.500 Information Entry . Curriculum vitae Ant&oacute;nio \<em\>Costa\</em\> , Page last modified: Fri Jun 16 19:16:13 MET DST 1995 Internet URL- http&#58;/zeca.uminho.pt:80/~\<em\>costa\</em\>/\<span class=\"ellipsis\"\> ... \</span\>" |

*Response fields are repeated N times. Where N is the number of response docs.
