The OpenSearch URL must contain the query parameter:   **http://arquivo.pt/opensearch?query=**

# Request Parameters:

## date (**optional**)
Search versions of a URL between 2 dates. The dates are represented in 14 digit format.  

### Format
**date:**beginTimestamp-endTimestamp  
 

### Example
**date**:19960101000000-20151022163016    
In the previous example we are requiring that the URL was captured between 01 January 1996 at 00 hours 00 minutes and 00 seconds; and 22 October 2015 at 16 hours 30 minutes and 16 seconds.

## closestdate (**optional**)
For each collection, lists the version of an URL whose date is closest to the requested date (in 14 digit format).

###Format
**closestdate:**timestamp

###Example   
**closestdate:**20151022163016

To make an **URL OpenSearch** search it is required the use of **exacturl** or **exacturlexpand**:

## exacturl  

Search for the versions of a URL with and without a **/** at the end, and with and without **www**

###Format
**exacturl**: URL  

###Example  
**exacturl:**[publico.pt](http://publico.pt)  
In this example there is a search for all the versions of the following urls:
* http://publico.pt
* http://publico.pt/
* http://www.publico.pt
* http://www.publico.pt/

## exacturlexpand   

Search for the versions of a URL with and without a **/** at the end, and with and without **www**, and expands the URL to search for **/index.html** , **/index.htm** , **/index.shtml** , **/default.html**, **/default.htm**, **/index.php**, **/index.asp**, **/index.aspx** and **/index.jsp**  

###Format
**exacturlexpand**: URL  

###Example
**exacturlexpand**:[publico.pt](http://publico.pt)  
In this example there is a search for all the versions of the following urls:
* http://www.publico.pt
* http://publico.pt
* http://publico.pt/
* http://publico.pt/index.html
* http://publico.pt/index.htm
* http://publico.pt/index.shtml
* http://publico.pt/default.html
* http://publico.pt/default.htm
* http://publico.pt/index.php
* http://publico.pt/index.asp
* http://publico.pt/index.aspx
* http://publico.pt/index.jsp
* http://www.publico.pt/index.html
* http://www.publico.pt/index.htm
* http://www.publico.pt/index.shtml
* http://www.publico.pt/default.html
* http://www.publico.pt/default.htm
* http://www.publico.pt/index.php
* http://www.publico.pt/index.asp
* http://www.publico.pt/index.aspx
* http://www.publico.pt/index.jsp  

##hitsPerPage (**optional**)  
Maximum number of results to display, the **default** is **10**
###Format
**hitsPerPage**: numberofResults  
###Example  
**hitsPerPage:**10

##start (**optional**)  
Position of the first result to display, the **default** is **0**  
###Format
**start:**startIndex  
###Example
**start:0**

##dedupField & hitsPerDup (**optional**)

The **dedupField** is the parameter that will be limited to a maximum number of repeated results equal to the specified **hitsPerDup**. The default **dedupField** is the **site**, and the **default** **hitsPerDup** is **2**.

###Format
**dedupField**=fieldtoDedup&**hitsPerDup**=numberofDuplicateHits  

###Example  
**dedupField**=site&**hitsPerDup**=10000  
In the previous example there is a request for a maximum of 10000 versions of the same URL.

##WaybackQuery (optional)  
Boolean parameter, that if equals to **true**, a more detailed output will be given which will include the following extra response paremeters:
 * **pwa:segment**
 * **pwa:date** (in epoch date format)
 * **pwa:encoding** 
 * **pwa:collection**
waybackQuery=true**, a more detailed response will be given which will include the following extra response parameters: **pwa:segment** ; **pwa:date** (in epoch date format) ; **pwa:encoding;** **pwa:collection**)

#Examples of Requests: 
http://arquivo.pt/opensearch?query=date:19960101000000-20151022163016+exacturlexpand:http://publico.pt/&hitsPerPage=10000&start=0&dedupField=site&hitsPerDup=10000&hitsPerSite=10000&waybackQuery=true

In the previous URL, we are searching for the expanded and detailed list of all the versions of the URL http://publico.pt/, with a maximum of 10 000 results, starting from the first result, with a maximum of 10 000 duplicated sites.

http://arquivo.pt/opensearch?query=closestdate:20141121162807+exacturlexpand:http://europa.eu&hitsPerPage=10&start=5&dedupField=site&hitsPerDup=10000&hitsPerSite=10000


In the previous URL, we are searching the expanded closest version of the URL http://europa.eu starting from the 5th result, with a maximum of 10 results, and maximum of 10 000 duplicated sites.

#Response Parameters
**&lt;opensearch:totalResults&gt;** Total number of results that exist for the URL  
**&lt;opensearch:startIndex&gt;** Number of the index of the first hit result that is presented  
**&lt;opensearch:itemsPerPage&gt;** Maximum number of results to present  

**&lt;item&gt;** - Each item is an entire Hit result and contains the following parameters:
 * **&lt;title&gt;** Title of the Document
 * **&lt;source&gt;** ?
 * **&lt;link&gt;** Wayback URL to access the archived Web page
 * **&lt;pwa:id&gt;** Document Id
 * **&lt;pwa:index&gt;** Collection Id
 * **&lt;pwa:arcname&gt;** Name of the arc file
 * **&lt;pwa:arcoffset&gt;** Offset of the arc file
 * **&lt;pwa:segment&gt;** ?
 * **&lt;pwa:digest&gt;** Digest of the Document
 * **&lt;pwa:tstamp&gt;** Timestamp of the Document in the 14 digit format
 * **&lt;pwa:date&gt;** Date in Epoch format
 * **&lt;pwa:encoding&gt;** Encoding of the Document
 * **&lt;pwa:collection&gt;** Name of the Collection
 * **&lt;pwa:contentLength&gt;** Length of the Content of the Document
 * **&lt;pwa:primaryType&gt;** Primary Type of the Mime Type of the Document
 * **&lt;pwa:subType&gt;** Sub Type of the Mime Type of the Document

#Example of a Detailed Response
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