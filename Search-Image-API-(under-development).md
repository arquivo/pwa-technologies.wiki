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
| type | Specify accepted formats for the response items. <br>Subtype of the MIME types e.g. pdf, ps, html, xls, ppt, doc, rtf, etc. | type=pdf | 
| offset | The position of the text indices where the search begins.<br>Default:**0** | offset=0 |
| siteSearch | Limit search within a given site. | siteSearch=http&#58;//www.publico.pt |
| maxItems |  Maximum number of items on the response. <br>Default: **50**.<br> Max: **2000** | maxItems=50 |
| itemsPerSite | Maximum number of items per each site. (hostname)<br>Default: itemsPerSite = 2 | itemsPerSite=5 |
| fields | Selector specifying a subset of fields to include in the response. Separated by ",". <br>Possible fields: _versionID, title, originalURL, linkToArchive, tstamp, contentLength, digest, mimeType, linkToScreenshot, date, encoding, linkToNoFrame, collection, snippet, linkToExtractedText_ | fields=versionID, title, originalURL, linkToArchive, tstamp |
| callback | Callback function. <ul><li>For more information, see the partial request section in the [REST from JavaScript](#rest-from-javascript). </li><li>Use for better performance.</li></ul> | callback=hndlr |
| prettyPrint | Returns response with indentations and line breaks. <ul><li>Returns the response in a human-readable format if true. </li><li>Default value: true.</li><li>When this is false, it can reduce the response payload size, which might lead to better performance in some environments. </li></ul> | prettyPrint=true |

