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
| next_page | URL for the next N items. <br> N = offset + limit.<br> Default=50 (offset=0 and limit=50). | "next_page":"http&#58;//arquivo.pt/imagesearch?q=hello%20world&offset=50" |
| previous_page | URL for previous N items.<br>N = offset - limit.<br> Default=0 (offset=0 and limit=50).| "previous_page":"http&#58;//arquivo.pt/imagesearch?q=hello%20world&offset=0" |
| total_items | Total number of items for the search, without paging. | "total_items": "8654051" | 
| imgSrcBase64 | A thumbnail of the preserved image in Base64 | "imgSrcBase64": "/9j/4AAQSkZJRgABAgAAAQABAAD/2wBDAAgGBgcGB..." |
| imgSrc | The src attribute of the preserved image | "imgSrc": "http://www.hardwareboard.eu/cms/files/samsung_galaxy_s3_teaser.jpg"
| imgWidth | The width of the preserved image in pixels | "imgWidth": 150 |
| imgHeight | The height of the preserved image in pixels | "imgHeight": 132 |
| imgTitle | The title attribute of the preserved image | "imgTitle": "Cristiano Ronaldo"
| imgAlt | The alt attribute of the preserved image | "imgAlt": "Photo of Cristiano Ronaldo in Manchester United" | 
| imgTstamp | The timestamp of the preserved image version (YYYYMMDDHHMMSS). | "imgTstamp": [20141122045204] | 
| imgDigest | Digest of the bytes of the preserved image.<br>Algorithm: MD5. |  "imgDigest":"fa142b6ac1d23ba262e43bd35b0e63bdf0072f23532375afde077fabd2da421a" |
| pageURL | The URL of the Web page that contained the preserved image |  "pageURL":"fa142b6ac1d23ba262e43bd35b0e63bdf0072f23532375afde077fabd2da421a" | http://www.hardwareboard.eu/page/4/ | 
| pageTitle | The title text of the Web page that contained the preserved image | "pageTitle": "Hardwareboard.eu | Aktuelle News, Community und mehr | Page 4"
| originalURL* | Version URL of the preserved version content. | "originalURL": "http&#58;//zeca.uminho.pt/~costa/" |
| linkToArchive* | URL to the at Arquivo.pt version. | "linkToArchive": "http&#58;//arquivo.pt/wayback/19961013191640/http&#58;//zeca.uminho.pt/~costa/" |
| tstamp* | timestamp of the content version (YYYYMMDDHHMMSS). | "tstamp": "19961013191640" |
| contentLength* | Version size preserved. | "contentLength": "1023" |
| digest* | Version hash preserved.<br>Algorithm: MD5. | "digest": "5e8de36a1d6a76677a262e3e71d5c53d" |
| mimeType* | MIME type of the character set. | "mimeType": "text" |
| encoding* | Encoding of the content. <br> This field can return **empty**.  | "encoding": "windows-1252" |
| date* | Date of crawl of the version.<br> Format: epoch | "date": "0845224210" | 

*Response fields are repeated N times. Where N is the number of response docs.
