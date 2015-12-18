The OpenSearch URL must contain the query parameter:   http://arquivo.pt/opensearch?query=

#Request Parameters:
**date**: beginTimestamp-endTimestamp (**optional** parameter, contains 2 timestamps in this 14 digit format)  
e.g. **date**:19960101000000-20151022163016 .  
In the previous example we are requiring that the URL was captured between 01 January 1996 at 00 hours 00 minutes and 00 seconds; and 22 October 2015 at 16 hours 30 minutes and 16 seconds.

**closestdate**: Timestamp (**optional** parameter, Timestamp in 14 digit format.)  
Use this parameter if you want to list the version whose date is closest to the requested timestamp of an URL, for each of the collections.  
e.g. **closestdate:**20151022163016

To make an **URL OpenSearch** search it is required the use of **one** of the following **2** parameters:

* **exacturl**: URL (searches for the URL with and without a / at the end, and with and without www)  
e.g.  **exacturl:**[publico.pt](http://publico.pt) → search for all the versions of:
    *  http://publico.pt  
    * http://publico.pt/  
    * http://www.publico.pt  
    * http://www.publico.pt/  

* **exacturlexpand**: URL (searches for the url with and without a / at the end; with, without www; and expands the URL to search for /index.html , /index.htm , /index.shtml , /default.html, /default.htm, /index.php, /index.asp, /index.aspx and /index.jsp)  
e.g.  **exacturlexpand**:[publico.pt](http://publico.pt) → search for all the versions of:  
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
  
**hitsPerPage**: numberofResults (**optional** parameter, maximum number of results to display, the **default** is **10**)  
e.g. **hitsPerPage:**10

**start:**startIndex (**optional** parameter,position of the first result to display, the **default** is **0**)  
e.g. **start:0**

**dedupField=**fieldtoDedup (**optional** parameter, choose the parameter which you want to limit the maximum number of results, the **default** is **site**).  
e.g.  **dedupField=**site

**hitsPerDup=**numberofDuplicateHits (**optional** parameter, maximum number of duplicates of dedupField, the **default** is **2** ).  
e.g. **hitsPerDup**=2

**waybackQuery=**true (optional parameter, if **waybackQuery=true**, a more detailed response will be given which will include the following extra response parameters: **pwa:segment** ; **pwa:date** (in epoch date format) ; **pwa:encoding;** **pwa:collection**)

#Examples of Complete Requests : 
http://arquivo.pt/opensearch?query=date:19960101000000-20151022163016+exacturlexpand:http://publico.pt/&hitsPerPage=10000&start=0&dedupField=site&hitsPerDup=10000&hitsPerSite=10000&waybackQuery=true

In the previous URL, we are searching for the expanded and detailed list of all the versions of the URL http://publico.pt/, with a maximum of 10 000 results, starting from the first result, with a maximum of 10 000 duplicated sites.

http://arquivo.pt/opensearch?query=closestdate:20141121162807+exacturlexpand:http://europa.eu&hitsPerPage=10&start=5&dedupField=site&hitsPerDup=10000&hitsPerSite=10000


In the previous URL, we are searching the expanded closest version of the URL http://europa.eu starting from the 5th result, with a maximum of 10 results, and maximum of 10 000 duplicated sites.

#Response Parameters
**&lt;opensearch:totalResults&gt;** Total number of results that exist for the URL  
**&lt;opensearch:startIndex&gt;** Number of the index of the first hit result that is presented  
**&lt;opensearch:itemsPerPage&gt;** Maximum number of results to present  

**&lt;item&gt;** - Each itHITis an entire Hit result and contains the following parameters:
 * **&lt;title&gt;** Original title of the archived Web page
 * **&lt;source&gt;** ?
 * **&lt;link&gt;** Wayback URL to access the archived Web page
 * **&lt;pwa:id&gt;** Document Id
 * **&lt;pwa:index&gt;** Collection Id
 * **&lt;pwa:arcname&gt;** Name of the arc file
 * **&lt;pwa:arcoffset&gt;** Offset of the arc file
 * **&lt;pwa:segment&gt;** ?
 * **&lt;pwa:digest&gt; Digest of the Document**
 * **&lt;pwa:tstamp&gt;** Timestamp of the Document in the 14 digit format
 * **&lt;pwa:date&gt;** Date in Epoch format
 * **&lt;pwa:encoding&gt;** Encoding of the Document
 * **&lt;pwa:collection&gt;** Name of the Collection
 * **&lt;pwa:contentLength&gt;** Length of the Content of the Document
 * **&lt;pwa:primaryType&gt;** Primary Type of the Mime Type of the Document
 * **&lt;pwa:subType&gt;** Sub Type of the Mime Type of the Document
