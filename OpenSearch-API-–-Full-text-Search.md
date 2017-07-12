The OpenSearch full-text search must contain the query parameter:   **http://arquivo.pt/opensearch?query=**

# Request Parameters:  

## query (required)  
Main parameter, which contains the whole full-text query

### Format  

**query**=words to search "expressions to search" -wordToExcludeFromSearchResults

#### Search Operators (query terms)
| **Search Service** | **Description** | **Example** |
|:------|:-----------------------|:----------|
| terms | Full text search, accepts multiple terms | [Albert Einstein](http://arquivo.pt/opensearch?query=Albert+Einstein) 
| " "     | search pages with a expression | ["Marie Curie"](http://arquivo.pt/opensearch?query=%22Marie%20Curie%22) (search pages containing a expression "Marie Curie") | 
| site: | Allows you to restrict searches to a particular preserved site (site-only search) | [sports site:www.nytimes.com ](http://arquivo.pt/opensearch?query=sports%20site:www.nytimes.com) 
| not: | returns results without any of these words | [Albert -Einstein](http://arquivo.pt/opensearch?query=Albert%20-Einstein) | 
| type: | returns only docs of the mime-type. Examples: <ul><li>type:png</li><li>type:image/png</li><li>type:jpeg</li><li>type:pdf</li></ul> | [books type:image/jpeg](http://arquivo.pt/opensearch?query=books%20type:image/jpeg)|


### Example  
http://arquivo.pt/opensearch?query=test  
In this example we are searching for all the results for the search with the word *test*

[http://arquivo.pt/opensearch?query=test "Products, Companies"](http://arquivo.pt/opensearch?query=test%20%22Products,%20Companies%22)  
In the previous example we are searching for all the results for the search with the word *test* and the expression *Products, Companies*  

[http://arquivo.pt/opensearch?query=products -companies](http://arquivo.pt/opensearch?query=products%20-companies)  
In the previous example we are searching for results with the word *products*, but without the word *companies*.  
  
## dtstart&dtend (optional)
Start and end dates to restrict search. It follows the [RFC-3339 - Date and Time on the Internet: Timestamps](http://www.ietf.org/rfc/rfc3339.txt).  
Both dates must be set.  

### Format
**dtstart=** beginDate& **dtend=** endDate

### Example
**dtstart** =2000-01-01T16:39:57-00:00&**dtend**=2003-01-03T23:39:57-00:00  
In the previous example we are searching for results between 1 January 2000 at 16 hours, 39 minutes and 57 seconds, and 3 January 2003 at 23 hours, 39 minutes and 57 seconds.

## date (**optional**)
Search results between 2 dates. The dates are represented in 14 digit format.  

### Format
**date:** beginTimestamp-endTimestamp  
 
### Example
**date** :19960101000000-20151022163016    
In the previous example we are requiring that results captured between 01 January 1996 at 00 hours 00 minutes and 00 seconds; and 22 October 2015 at 16 hours 30 minutes and 16 seconds.

## sort & reverse (**optional**)		
Parameter to sort, and sort order.
   
### Format  
**sort**=parameterToSort&**reverse**=boolean  


### Example  
**sort**=date&**reverse**=true  
In the previous example the results are sorted by date, from the newest result, to the oldest one

## hitsPerPage (**optional**)  
Maximum number of results to display, the **default** is **10**
### Format
**hitsPerPage**: numberofResults  
### Example  
**hitsPerPage:**10

## start (**optional**)  
Position of the first result to display, the **default** is **0**  
### Format
**start:**startIndex  
### Example
**start:0**

## dedupField & hitsPerDup (**optional**)
### Format  
**type** :mimeType  
  
### Examples  
* type:png
* type:image/jpeg
* type:jpeg
* type:pdf

## sort & reverse (**optional**)
Parameter to sort, and sort order.  

The **dedupField** is the parameter that will be limited to a maximum number of repeated results equal to the specified **hitsPerDup**. The default **dedupField** is the **site**, and the **default** **hitsPerDup** is **2**.

### Format
**dedupField**=fieldtoDedup&**hitsPerDup**=numberofDuplicateHits  

### Example  
**dedupField**=site&**hitsPerDup**=2  
In the previous example there is a request for the results to have a maximum of 2 versions of the same URL.

## hitsPerSite (optional) 
Maximum number of requests for each site. This parameter is similar to   **dedupField**=site&**hitsPerDup**=numberOfHits

### Format  
**hitsPerSite**=numberOfHits### Format  
**type** :mimeType  
  
### Examples  
* type:png
* type:image/jpeg
* type:jpeg
* type:pdf

## sort & reverse (**optional**)
Parameter to sort, and sort order.  
### Format  
**type** :mimeType  
  
### Examples  
* type:png
* type:image/jpeg
* type:jpeg
* type:pdf

## sort & reverse (**optional**)
Parameter to sort, and sort order.  


### Example  
**hitsPerSite**=2


# Examples of Requests: 
[http://arquivo.pt/opensearch?query=publico -sapo+date:19960101000000-20001022163016&hitsPerPage=100&start=0&dedupField=site&hitsPerDup=3](http://arquivo.pt/opensearch?query=publico%20-sapo+date:19960101000000-20001022163016&hitsPerPage=100&start=0&dedupField=site&hitsPerDup=3)

In the previous example, we are searching for results with the word *publico*, without the word *sapo*, between 01 January 1996, and 22 October 2000. We are expecting a maximum of 100 results, starting from the 1st result, and a maximum of 3 results from the same site.

http://arquivo.pt/opensearch?query=literaturalusocanadiana+type:pdf  
  
In the previous example we are searching for the file *literaturalusocanadiana* whose type is in pdf format.

# Response Parameters

**&lt;opensearch:totalResults&gt;** Total number of results that exist for the URL  
**&lt;opensearch:startIndex&gt;** Number of the index of the first hit result that is presented  
**&lt;opensearch:itemsPerPage&gt;** Maximum number of results to present  

**&lt;item&gt;** - Each item is an entire Hit result and contains the following parameters:
 * **&lt;title&gt;** Title of the Document
 * **&lt;source url=originalURL&gt;** Url attribute contains original URL and tag (**&lt;source&gt;**) content contains document title
 * **&lt;link&gt;** Wayback URL to access the archived Web page
 * **&lt;pwa:id&gt;** Document Id
 * **&lt;pwa:index&gt;** Collection Id
 * **&lt;pwa:arcname&gt;** Name of the arc file
 * **&lt;pwa:arcoffset&gt;** Offset of the arc file
 * **&lt;pwa:digest&gt;** Digest of the Document
 * **&lt;pwa:tstamp&gt;** Timestamp of the Document in the 14 digit format
 * **&lt;pwa:date&gt;** Digest of the Document
 * **&lt;pwa:contentLength&gt;** Length of the Content of the Document
 * **&lt;pwa:primaryType&gt;** Primary Type of the Mime Type of the Document
 * **&lt;pwa:subType&gt;** Sub Type of the Mime Type of the Document

# Example of a Detailed Response
    <?xml version="1.0" encoding="UTF-8" standalone="no"?>
    <rss xmlns:opensearch="http://a9.com/-/spec/opensearch/1.1/" xmlns:pwa="http://arquivo.pt/opensearchrss/1.0/" xmlns:time="http://a9.com/-/opensearch/extensions/time/1.0/" version="2.0">
    <channel>
    <title>PWA Search Engine</title>
    <description>PWA search results for query: closestdate:20141121162807 exacturl:NWWD5YIRDRQE65XZNWCTA6KXNA exacturl:75UKKR6LAREDSZ4NBKDXATCKAU</description>
    <link>http://archive.pt</link>
    <opensearch:totalResults>33</opensearch:totalResults>
    <opensearch:startIndex>5</opensearch:startIndex>
    <opensearch:itemsPerPage>3</opensearch:itemsPerPage>
    <opensearch:Query role="request" searchTerms="closestdate:20141121162807 exacturl:NWWD5YIRDRQE65XZNWCTA6KXNA exacturl:75UKKR6LAREDSZ4NBKDXATCKAU" startPage="1"/>
    <item>
    <title>Google</title>
    <source url="http://www.google.pt/">Original URL of Google</source>
    <link>http://arquivo.pt/wayback/20120122183820/http://www.google.pt/</link>
    <pwa:id>785</pwa:id>
    <pwa:index>9</pwa:index>
    <pwa:arcname>IAH-20120122115551-03657-p13.arquivo.pt</pwa:arcname>
    <pwa:arcoffset>90721970</pwa:arcoffset>
    <pwa:segment>20121102194309-AWP12</pwa:segment>
    <pwa:digest>9886a6fd4f9c2a47e9ea9e3eeb9df969</pwa:digest>
    <pwa:tstamp>20120122121523000</pwa:tstamp>
    <pwa:date>1327234523</pwa:date>
    <pwa:encoding>windows-1252</pwa:encoding>
    <pwa:collection>AWP12</pwa:collection>
    <pwa:arcname>IAH-20120122115551-03657-p13.arquivo.pt</pwa:arcname>
    <pwa:arcoffset>90721970</pwa:arcoffset>
    <pwa:contentLength>10817</pwa:contentLength>
    <pwa:primaryType>text</pwa:primaryType>
    <pwa:subType>html</pwa:subType>
    </item>
    <item>
    <title>Google</title>
    <source url="http://www.google.pt/">Original URL of Google</source>
    <link>http://arquivo.pt/wayback/20110622063800/http://www.google.pt/</link>
    <pwa:id>1234</pwa:id>
    <pwa:index>10</pwa:index>
    <pwa:arcname>IAH-20110621183318-00060-p13.arquivo.pt</pwa:arcname>
    <pwa:arcoffset>64653758</pwa:arcoffset>
    <pwa:segment>20120822134819-EAWP2</pwa:segment>
    <pwa:digest>b9c88c44e8aae15f8acb6aa0a65551fd</pwa:digest>
    <pwa:tstamp>20110621185842000</pwa:tstamp>
    <pwa:date>1308682722</pwa:date>
    <pwa:encoding>windows-1252</pwa:encoding>
    <pwa:collection>EAWP2</pwa:collection>
    <pwa:arcname>IAH-20110621183318-00060-p13.arquivo.pt</pwa:arcname>
    <pwa:arcoffset>64653758</pwa:arcoffset>
    <pwa:contentLength>10244</pwa:contentLength>
    <pwa:primaryType>text</pwa:primaryType>
    <pwa:subType>html</pwa:subType>
    </item>
    <item>
    <title>Google</title>
    <source url="http://www.google.pt/">Original URL of Google</source>
    <link>http://arquivo.pt/wayback/20110401022220/http://www.google.pt/</link>
    <pwa:id>20381</pwa:id>
    <pwa:index>11</pwa:index>
    <pwa:arcname>IAH-20110331221911-00050-p12.arquivo.pt</pwa:arcname>
    <pwa:arcoffset>4215736</pwa:arcoffset>
    <pwa:segment>20120102152838-FAWP4</pwa:segment>
    <pwa:digest>21b237a09e2972257bb20db10370e0a5</pwa:digest>
    <pwa:tstamp>20110331222914000</pwa:tstamp>
    <pwa:date>1301610554</pwa:date>
    <pwa:encoding>windows-1252</pwa:encoding>
    <pwa:collection>FAWP420110331</pwa:collection>
    <pwa:arcname>IAH-20110331221911-00050-p12.arquivo.pt</pwa:arcname>
    <pwa:arcoffset>4215736</pwa:arcoffset>
    <pwa:contentLength>9507</pwa:contentLength>
    <pwa:primaryType>text</pwa:primaryType>
    <pwa:subType>html</pwa:subType>
    </item>
    </channel>
    </rss>