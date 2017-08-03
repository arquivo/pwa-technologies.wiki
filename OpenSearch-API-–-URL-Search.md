The OpenSearch URL must contain the query parameter:   **http://arquivo.pt/opensearch?query=**

# Request Parameters:

## date (**optional**)
Search versions of a URL between 2 dates. The dates are represented in 14 digit format.  

### Format
**date:** beginTimestamp-endTimestamp  
 

### Example
**date**: 19960101000000-20151022163016    
In the previous example we are requiring that the URL was captured between 01 January 1996 at 00 hours 00 minutes and 00 seconds; and 22 October 2015 at 16 hours 30 minutes and 16 seconds.

## closestdate (**optional**)
For each collection, lists the version of an URL whose date is closest to the requested date (in 14 digit format).

### Format
**closestdate:** timestamp

### Example   
**closestdate:** 20151022163016

To make an **URL OpenSearch** search it is required the use of **exacturl** or **exacturlexpand**:

## exacturl  

Search for the versions of a URL with and without a **/** at the end, and with and without **www**

### Format
**exacturl**: URL  

### Example  
**exacturl:** [publico.pt](http://publico.pt)  
In this example there is a search for all the versions of the following urls:
* http://publico.pt
* http://publico.pt/
* http://www.publico.pt
* http://www.publico.pt/

## exacturlexpand   

Search for the versions of a URL with and without a **/** at the end, and with and without **www**, and expands the URL to search for **/index.html** , **/index.htm** , **/index.shtml** , **/default.html**, **/default.htm**, **/index.php**, **/index.asp**, **/index.aspx** and **/index.jsp**  

### Format
**exacturlexpand**: URL  

### Example
**exacturlexpand** :[publico.pt](http://publico.pt)  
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

## hitsPerPage (**optional**)  
Maximum number of results to display, the **default** is **10** , the **maximum** possible is **2001**
### Format
**hitsPerPage**: numberofResults  
### Example  
**hitsPerPage:** 10

## start (**optional**)  
Position of the first result to display, the **default** is **0**  
### Format
**start:** startIndex  
### Example
**start:0**

## dedupField & hitsPerDup (**optional**)

The **dedupField** is the parameter that will be limited to a maximum number of repeated results equal to the specified **hitsPerDup**. The default **dedupField** is the **site**, and the **default** **hitsPerDup** is **2**.

### Format
**dedupField**=fieldtoDedup&**hitsPerDup**=numberofDuplicateHits  

### Example  
**dedupField**=site&**hitsPerDup**=10000  
In the previous example there is a request for a maximum of 10000 versions of the same URL.

## hitsPerSite (optional) 
Maximum number of requests for each site. This parameter is similar to   **dedupField**=site&**hitsPerDup**=numberOfHits

### Format  
**hitsPerSite**=numberOfHits

### Example  
**hitsPerSite**=2  

## waybackQuery (optional)  
Boolean parameter, that if equals to **true**, a more detailed output will be given which will include the following extra response elements:
 * **pwa:segment**
 * **pwa:date** (in epoch date format)
 * **pwa:encoding** 
 * **pwa:collection**  
  
The **default** value for this parameter is **false**  

### Format
**waybackQuery**=true  

### Example
**waybackQuery**=true

# Examples of Requests: 
http://arquivo.pt/opensearch?query=date:19960101000000-20151022163016+exacturlexpand:http://publico.pt/&hitsPerPage=2001&start=0&dedupField=site&hitsPerDup=10000&hitsPerSite=10000&waybackQuery=true

In the previous URL, we are searching for the expanded and detailed list of all the versions of the URL http://publico.pt/, with a maximum of 10 000 results, starting from the first result, with a maximum of 10 000 duplicated sites.

http://arquivo.pt/opensearch?query=closestdate:20141121162807+exacturlexpand:http://europa.eu&hitsPerPage=10&start=5&dedupField=site&hitsPerDup=10000&hitsPerSite=10000


In the previous URL, we are searching the expanded closest version of the URL http://europa.eu starting from the 5th result, with a maximum of 10 results, and maximum of 10 000 duplicated sites.

# Response Parameters
**&lt;opensearch:totalResults&gt;** Total number of results that exist for the URL  
**&lt;opensearch:startIndex&gt;** Number of the index of the first hit result that is presented  
**&lt;opensearch:itemsPerPage&gt;** Maximum number of results to present  

# Response Elements
**&lt;item&gt;** - Each item is an entire Hit result and contains the following elements:
 * **&lt;title&gt;** Title of the Document
 * **&lt;source url=originalURL&gt;** Original URL of + Title of the Document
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

# Example of a Detailed Response
        <?xml version="1.0" encoding="UTF-8" standalone="no"?>
	<rss xmlns:opensearch="http://a9.com/-/spec/opensearch/1.1/" xmlns:pwa="http://arquivo.pt/opensearchrss/1.0/" xmlns:time="http://a9.com/-/opensearch/extensions/time/1.0/" version="2.0">
	<channel>
	<title>PWA Search Engine</title>
	<description>PWA search results for query: publico -sapo date:19960101000000-20001022163016</description>
	<link>http://archive.pt</link>
	<opensearch:totalResults>26229</opensearch:totalResults>
	<opensearch:startIndex>0</opensearch:startIndex>
	<opensearch:itemsPerPage>100</opensearch:itemsPerPage>
	<opensearch:Query role="request" searchTerms="publico -sapo date:19960101000000-20001022163016" startPage="1"/>
	<item>
	<title>@publico.pt</title>
	<source url="http://www.publico.pt/">Original URL of @publico.pt</source>
	<link>http://arquivo.pt/wayback/20000511053400/http://www.publico.pt/</link>
	<pwa:id>31480</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>PT-HISTORICAL-EMBEDS-2000-GROUP-BAW-20100830000000-00000</pwa:arcname>
	<pwa:arcoffset>7243282</pwa:arcoffset>
	<pwa:digest>d28565d6be25ada612199cd0e57ef0b9</pwa:digest>
	<pwa:tstamp>20000511012415000</pwa:tstamp>
	<pwa:contentLength>45149</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>PUBLICO</title>
	<source url="http://www.publico.pt/">Original URL of PUBLICO</source>
	<link>http://arquivo.pt/wayback/19961013214700/http://www.publico.pt/</link>
	<pwa:id>94</pwa:id>
	<pwa:index>1</pwa:index>
	<pwa:arcname>AWP-Roteiro-20090510220155-00000</pwa:arcname>
	<pwa:arcoffset>14049529</pwa:arcoffset>
	<pwa:digest>b3a7c368761624c1f9c13c533d402edb</pwa:digest>
	<pwa:tstamp>19961013182712000</pwa:tstamp>
	<pwa:contentLength>1838</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>PUBLICO</title>
	<source url="http://www.publico.com/">Original URL of PUBLICO</source>
	<link>http://arquivo.pt/wayback/19961013214920/http://www.publico.com/</link>
	<pwa:id>668</pwa:id>
	<pwa:index>1</pwa:index>
	<pwa:arcname>AWP-Roteiro-20090510220155-00000</pwa:arcname>
	<pwa:arcoffset>11798050</pwa:arcoffset>
	<pwa:digest>47dae33a2d654e4aef92156bbbfd1409</pwa:digest>
	<pwa:tstamp>19961013175614000</pwa:tstamp>
	<pwa:contentLength>442</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>Seccoes do PUBLICO</title>
	<source url="http://www.publico.pt/publico/hoje/">Original URL of Seccoes do PUBLICO</source>
	<link>http://arquivo.pt/wayback/19961013222020/http://www.publico.pt/publico/hoje/</link>
	<pwa:id>669</pwa:id>
	<pwa:index>1</pwa:index>
	<pwa:arcname>AWP-Roteiro-20090510220155-00000</pwa:arcname>
	<pwa:arcoffset>14013371</pwa:arcoffset>
	<pwa:digest>c6981bee2ac59d035105a9a8b4dbd9d7</pwa:digest>
	<pwa:tstamp>19961013182714000</pwa:tstamp>
	<pwa:contentLength>3982</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>HTImage error</title>
	<source url="http://publico.publico.pt/htbin/htimage/ar95/map">Original URL of HTImage error</source>
	<link>http://arquivo.pt/wayback/19961014100020/http://publico.publico.pt/htbin/htimage/ar95/map</link>
	<pwa:id>12230</pwa:id>
	<pwa:index>1</pwa:index>
	<pwa:arcname>AWP-Roteiro-20090510220155-00000</pwa:arcname>
	<pwa:arcoffset>14308112</pwa:arcoffset>
	<pwa:digest>5d2f883f9283e43dcf6f881ae58bbbc0</pwa:digest>
	<pwa:tstamp>19961013182756000</pwa:tstamp>
	<pwa:contentLength>315</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>@publico.pt</title>
	<source url="http://publico.pt/">Original URL of @publico.pt</source>
	<link>http://arquivo.pt/wayback/19990125200500/http://publico.pt/</link>
	<pwa:id>16313449</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>PT-HISTORICAL-EMBEDS-1999-GROUP-AAD-20100830000000-00000</pwa:arcname>
	<pwa:arcoffset>39435806</pwa:arcoffset>
	<pwa:digest>0962de2c2c8017fa25ac8c83d04508fd</pwa:digest>
	<pwa:tstamp>19990125091539000</pwa:tstamp>
	<pwa:contentLength>24400</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>@publico.pt</title>
	<source url="http://publico.pt/">Original URL of @publico.pt</source>
	<link>http://arquivo.pt/wayback/19991111103100/http://publico.pt/</link>
	<pwa:id>16417108</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>PT-HISTORICAL-1999-GROUP-AED-20100830000000-00000</pwa:arcname>
	<pwa:arcoffset>18406135</pwa:arcoffset>
	<pwa:digest>5aee2156cfaab1e4d652d09f2581e94f</pwa:digest>
	<pwa:tstamp>19991111035124000</pwa:tstamp>
	<pwa:contentLength>30392</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	</channel>
	</rss>