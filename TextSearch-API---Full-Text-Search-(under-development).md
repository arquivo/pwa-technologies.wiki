
API provides attributes of the web documents preserved by the [arquivo.pt](http://www.arquivo.pt) behind full-text search.

## Request Parameters
| **Parameter Name** | **Description** | **Example** |
|:------|:-------------|:----------|
| q | Search terms. These terms can be successful in terms of OpenSearch text Full text. | q=James Davis &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;|
| from | Sets a search start date. <br>Format: YYYYMMDDHHMMSS, also accepts a shorter date version, for example (YYYY). <br>Default: 1996 | from=19960101000000 | 
| to | Sets a search end date.<br>Format: YYYYMMDDHHMMSS, we also accept a shorter version of the date, for example (YYYY).<br>Default: Current Year-1 | to=20151022163016 |
| type | Specify response item formats (pdf, ps, htm, html, xls, ppt, doc, rtf) | type=pdf | 
| offset | Start index for pagination | offset=0 |
| siteSearch | Limit search by term to a single site. | site=http&#58;//www.publico.pt |
| limit | Definition of items in the answer.<br>Default: **100**.<br> Can not be higher **2000** | limit=50 |
| limitPerSite | Maximum number of items in each site.<br>Default: limitPerSite = 2 | limitPerSite=5 |
| sort | returns results ordered by  <ul><li>relevance (default):Sorted based on internal ranking algorithm.</li><li>New: from the most recent to the oldest item. Based on timestamp.</li><li>Old: from the oldest item to the most recent. Based on timestamp.</li></ul>  | sort=new (sort items descending timestamp ) | 
| fields | Selector specifying a subset of fields to include in the response. Separated by ",". <br>Possible fields: _ID, htmlTitle, source, link, tstamp, contentLength, digest, primaryType, subType, screenShotLink, date, encoding_ | fields=ID,htmlTitle,source,link,tstamp |
| callback | Callback function. <ul><li>For more information, see the partial request section in the _REST from JavaScript_. </li><li>Use for better performance.</li></ul> | callback=hndlr |
| prettyPrint | Returns response with indentations and line breaks. <ul><li>Returns the response in a human-readable format if true. </li><li>Default value: true.</li><li>When this is false, it can reduce the response payload size, which might lead to better performance in some environments. </li></ul> | prettyPrint=true |


### Advanced Search Operators (query terms)

The text search contains advanced operators that can be used in the q parameter. <br>Here is a table with all possible options:

| **Search Service** | **Description** | **Example** |
|:------|:-----------------------|:----------|
| " "     | search items with a expression | "Antonio Costa" (search items containing a expression "Antonio Costa") | 
| - | returns results without any of these words | Albert -Einstein


## Response fields

| **Field Name** | **Description** | **Example** |
|:------|:-----------------------|:----------|
| Service Name &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;| Service Name. &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;| "serviceName": "Arquivo.pt - the Portuguese web-archive"|
|Link to the Service | URL for the service, in the case arquivo.pt | "linkToService": "http://arquivo.pt" |
| queryTerms | Value of the input parameter "q". | "queryTerms": "Antonio Costa" |
| offset | Value of the input parameter "offset". | “offset”:”0” |
| limit | Value of the input parameter "limit". | "limit":"50" |
| limitPerSite | Value of the input parameter "limitPerSite" | "limitPerSite":"4"|
| sort | Value of the input parameter "sort". | “sort”:"relevance" |
| next_page | URL for the next N results. <br> N = offset.<br> Default = 50. | "next_page":"http&#58;//arquivo.pt/textsearch?q=hello%20world&offset=50" |
| previous_page | URL for previous N results.<br>N = offset.<br> Default = 50.| "previous_page":"http&#58;//arquivo.pt/textsearch?q=hello%20world&offset=0" |
| ID* | Single key generated based on url and tstamp: (url + timestamp). | "ID": "quiz.musicbox.sapo.pt/20131108200920" | 
| htmlTitle* | Attribute of the html title tag of the collapsed version. | "htmlTitle": "Antonio Costa" | 
| source* | Version URL of the preserved web document. | "source": "http&#58;//zeca.uminho.pt/~costa/" |
| link* | URL to the arquivo.pt of the preserved version. | "link": "http&#58;//arquivo.pt/wayback/19961013191640/http&#58;//zeca.uminho.pt/~costa/" |
| tstamp* | timestamp of the preserved web document (YYYYMMDDHHMMSS). | "tstamp": "19961013191640" |
| contentLength* | Item size preserved. | "contentLength": "1023" |
| digest* | Item hash preserved. | "digest": "5e8de36a1d6a76677a262e3e71d5c53d" |
| primaryType* | It is the primary mime type of the version. | "primaryType": "text" |
| subType* | SubType is the sub type of the version. | "subType": "html" |
| encoding* | Encoding of the preserved version. | "encoding": "windows-1252" |
| date* | Date of collection of the web document.<br> Format: epoch | "date": "0845224210" | 
| screenShotLink* | URL to the preserved version screenshot. | "screenShotLink": "http&#58;//arquivo.pt/screenshot/?url=http%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F19961013191640%2Fhttp%3A%2F%2Fzeca.uminho.pt%2F%7Ecosta%2F"|



*Response fields are repeated N times. Where N is the number of response items.


## Example Request
Search for the terms Albert and Einstein, with a limit of 5 resultods, with the offset to 10. Finally, returns the results with formatting.

`http://arquivo.pt/textsearch?q=Albert%20Einstein&limit=5&offset=10&prettyPrint=true
`
## Example Response

```{
  "serviceName": "Arquivo.pt - the Portuguese web-archive",
  "linkToService": "http://arquivo.pt",
  "next_page": "http://p18.arquivo.pt/textsearch?q=Albert%20Einstein&limit=5&offset=15&prettyPrint=true",
  "previous_page": "http://p18.arquivo.pt/textsearch?q=Albert%20Einstein&limit=5&offset=5&prettyPrint=true",
  "request_parameters": {
    "q": "Albert Einstein",
    "offset": 10,
    "limit": 5,
    "limitPerSite": 2,
    "sort": "relevance",
    "type": "",
    "siteSearch": "",
    "prettyPrint": "true"
  },
  "response_items": [
    {
      "ID": "www.pensador.info/20090627183340",
      "htmlTitle": "Albert Einstein - Pensador",
      "source": "http://www.pensador.info/autor/Albert_Einstein/",
      "link": "http://p18.arquivo.pt/wayback/20090627183340/http://www.pensador.info/autor/Albert_Einstein/",
      "tstamp": "20090627183340",
      "contentLength": "25728",
      "digest": "17e83d7bbbbd460e5471b581606b61ca",
      "primaryType": "text",
      "subType": "html",
      "screenShotLink": "http://arquivo.pt/screenshot/?url=http%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F20090627183340%2Fhttp%3A%2F%2Fwww.pensador.info%2Fautor%2FAlbert_Einstein%2F",
      "itemText": "NOT IMPLEMENTED",
      "date": "1246126621",
      "encoding": "windows-1252"
    },
    {
      "ID": "en.wikipedia.org/20100805111500",
      "htmlTitle": "Albert Einstein - Wikipedia, the free encyclopedia",
      "source": "http://en.wikipedia.org/wiki/Albert_Einstein",
      "link": "http://p18.arquivo.pt/wayback/20100805111500/http://en.wikipedia.org/wiki/Albert_Einstein",
      "tstamp": "20100805111500",
      "contentLength": "414606",
      "digest": "4fbe9b29720a16a4f648aed4e6c8f720",
      "primaryType": "text",
      "subType": "html",
      "screenShotLink": "http://arquivo.pt/screenshot/?url=http%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F20100805111500%2Fhttp%3A%2F%2Fen.wikipedia.org%2Fwiki%2FAlbert_Einstein",
      "itemText": "NOT IMPLEMENTED",
      "date": "1280967939",
      "encoding": "UTF-8"
    },
    {
      "ID": "www.westegg.com/20081025223240",
      "htmlTitle": "Albert Einstein Online",
      "source": "http://www.westegg.com/einstein/",
      "link": "http://p18.arquivo.pt/wayback/20081025223240/http://www.westegg.com/einstein/",
      "tstamp": "20081025223240",
      "contentLength": "17447",
      "digest": "6a6378ae90fe70a685a85a4b293c260c",
      "primaryType": "text",
      "subType": "html",
      "screenShotLink": "http://arquivo.pt/screenshot/?url=http%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F20081025223240%2Fhttp%3A%2F%2Fwww.westegg.com%2Feinstein%2F",
      "itemText": "NOT IMPLEMENTED",
      "date": "1224969964",
      "encoding": "windows-1252"
    },
    {
      "ID": "www.brainyquote.com/20091008022400",
      "htmlTitle": "Albert Einstein Quotes",
      "source": "http://www.brainyquote.com/quotes/authors/a/albert_einstein.html",
      "link": "http://p18.arquivo.pt/wayback/20091008022400/http://www.brainyquote.com/quotes/authors/a/albert_einstein.html",
      "tstamp": "20091008022400",
      "contentLength": "17109",
      "digest": "9870bbfd88c56b94503dde5c9cd6b8d0",
      "primaryType": "text",
      "subType": "html",
      "screenShotLink": "http://arquivo.pt/screenshot/?url=http%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F20091008022400%2Fhttp%3A%2F%2Fwww.brainyquote.com%2Fquotes%2Fauthors%2Fa%2Falbert_einstein.html",
      "itemText": "NOT IMPLEMENTED",
      "date": "1254956652",
      "encoding": "UTF-8"
    },
    {
      "ID": "nobelprize.org/20090930210340",
      "htmlTitle": "Albert Einstein - Biography",
      "source": "http://nobelprize.org/nobel_prizes/physics/laureates/1921/einstein-bio.html",
      "link": "http://p18.arquivo.pt/wayback/20090930210340/http://nobelprize.org/nobel_prizes/physics/laureates/1921/einstein-bio.html",
      "tstamp": "20090930210340",
      "contentLength": "18684",
      "digest": "2e03447dc4f607f81f9b7a31e2202fd2",
      "primaryType": "text",
      "subType": "html",
      "screenShotLink": "http://arquivo.pt/screenshot/?url=http%3A%2F%2Farquivo.pt%2FnoFrame%2Freplay%2F20090930210340%2Fhttp%3A%2F%2Fnobelprize.org%2Fnobel_prizes%2Fphysics%2Flaureates%2F1921%2Feinstein-bio.html",
      "itemText": "NOT IMPLEMENTED",
      "date": "1254340624",
      "encoding": "windows-1252"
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
        	document.getElementById("content").innerHTML += "<br>" + item.htmlTitle;
      	}
    }
    </script>
    <script src="http://p18.arquivo.pt/textsearch?q=simone%20de%20beauvoir&from=19960101000000&to=20001022163016&limit=10&offset=0&limitPerSite=2&callback=hndlr">
    </script>
  </body>
</html>
```



## Client API JAVA

[https://github.com/arquivo/client-java-api](https://github.com/arquivo/client-java-api)