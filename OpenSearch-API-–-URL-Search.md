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
	<description>PWA search results for query: date:19960101000000-20151022163016 exacturlexpand:KTGPVFNF6DRYFCP5H6QDIF377Q exacturlexpand:N3SLWDGCY6EA2E4FOVFS3ASQCQ exacturlexpand:FZJJJKRGVW64BIWUZ5D3KX3UNE exacturlexpand:CYLQBD67UDSIVSUMX6DSOLE73Y exacturlexpand:VBPTNQF75LJ2BMZVMEHOBL4AOE exacturlexpand:BW5HGGI63N4GM67ML4JCTFFOMQ exacturlexpand:FJDVO2RIFGW4SG3SOENA2JOD2I exacturlexpand:G22SJSJV2HZZJMVV5KXXWJSFEE exacturlexpand:D2L5Y3EV5KETXEP5T4FH6AXYKA exacturlexpand:7UW6OUZ4EU7PXG4PV74CRKRBBI exacturlexpand:W2CPPJIQJSDZNAM4IXPKLHWPBU exacturlexpand:W77YAQPTBGJP5SCF2JX2CM2T44 exacturlexpand:OPMBDE2T7SF3QRNJUMHP2MP6KU exacturlexpand:XOL2N36U6TKHKC2XWKC52GR6NI exacturlexpand:JIHOAGGSYQQYPN4XB7LJV6EC4E exacturlexpand:OHS5E6A6L4QU3LJCUSLUAOYMRI exacturlexpand:BPS2ZTJE3NGSEKZEHYSQ5MOTY4 exacturlexpand:6LKHH73XKS6MCJWZNTNGMYDPWU exacturlexpand:QCFDVBUROWAT7IQZV5CZ7FNH7I exacturlexpand:DPUIVNHVTIVMM4ACSC352DQ7PI exacturlexpand:PBFGNVOZF2QGE32VYAJCMNMCX4 exacturlexpand:TGYTJMAAYW7EPIAGWK5SK44ZQA</description>
	<link>http://archive.pt</link>
	<opensearch:totalResults>2287</opensearch:totalResults>
	<opensearch:startIndex>0</opensearch:startIndex>
	<opensearch:itemsPerPage>2001</opensearch:itemsPerPage>
	<opensearch:Query role="request" searchTerms="date:19960101000000-20151022163016 exacturlexpand:KTGPVFNF6DRYFCP5H6QDIF377Q exacturlexpand:N3SLWDGCY6EA2E4FOVFS3ASQCQ exacturlexpand:FZJJJKRGVW64BIWUZ5D3KX3UNE exacturlexpand:CYLQBD67UDSIVSUMX6DSOLE73Y exacturlexpand:VBPTNQF75LJ2BMZVMEHOBL4AOE exacturlexpand:BW5HGGI63N4GM67ML4JCTFFOMQ exacturlexpand:FJDVO2RIFGW4SG3SOENA2JOD2I exacturlexpand:G22SJSJV2HZZJMVV5KXXWJSFEE exacturlexpand:D2L5Y3EV5KETXEP5T4FH6AXYKA exacturlexpand:7UW6OUZ4EU7PXG4PV74CRKRBBI exacturlexpand:W2CPPJIQJSDZNAM4IXPKLHWPBU exacturlexpand:W77YAQPTBGJP5SCF2JX2CM2T44 exacturlexpand:OPMBDE2T7SF3QRNJUMHP2MP6KU exacturlexpand:XOL2N36U6TKHKC2XWKC52GR6NI exacturlexpand:JIHOAGGSYQQYPN4XB7LJV6EC4E exacturlexpand:OHS5E6A6L4QU3LJCUSLUAOYMRI exacturlexpand:BPS2ZTJE3NGSEKZEHYSQ5MOTY4 exacturlexpand:6LKHH73XKS6MCJWZNTNGMYDPWU exacturlexpand:QCFDVBUROWAT7IQZV5CZ7FNH7I exacturlexpand:DPUIVNHVTIVMM4ACSC352DQ7PI exacturlexpand:PBFGNVOZF2QGE32VYAJCMNMCX4 exacturlexpand:TGYTJMAAYW7EPIAGWK5SK44ZQA" startPage="1"/>
	<item>
	<title>PUBLICO.PT</title>
	<source url="http://www.publico.pt/">Original URL of PUBLICO.PT</source>
	<link>http://arquivo.pt/wayback/20040814183620/http://www.publico.pt/</link>
	<pwa:id>14</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400328.20090107122141</pwa:arcname>
	<pwa:arcoffset>9350175</pwa:arcoffset>
	<pwa:segment>20140424115104-IA</pwa:segment>
	<pwa:digest>22d1b2db8a40c3d457dbb5ed20c88597</pwa:digest>
	<pwa:tstamp>20040814080338000</pwa:tstamp>
	<pwa:date>1092470618</pwa:date>
	<pwa:encoding>windows-1252</pwa:encoding>
	<pwa:collection>IA20040814</pwa:collection>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400328.20090107122141</pwa:arcname>
	<pwa:arcoffset>9350175</pwa:arcoffset>
	<pwa:contentLength>42604</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>PUBLICO.PT</title>
	<source url="http://www.publico.pt/">Original URL of PUBLICO.PT</source>
	<link>http://arquivo.pt/wayback/20041211120500/http://www.publico.pt/</link>
	<pwa:id>32</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400328.20090107213906</pwa:arcname>
	<pwa:arcoffset>48602881</pwa:arcoffset>
	<pwa:segment>20140424115104-IA</pwa:segment>
	<pwa:digest>fe599acf2044a6f0e35840de2527f024</pwa:digest>
	<pwa:tstamp>20041211093509000</pwa:tstamp>
	<pwa:date>1102757709</pwa:date>
	<pwa:encoding>windows-1252</pwa:encoding>
	<pwa:collection>IA20041211</pwa:collection>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400328.20090107213906</pwa:arcname>
	<pwa:arcoffset>48602881</pwa:arcoffset>
	<pwa:contentLength>44822</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>PUBLICO.PT</title>
	<source url="http://www.publico.pt/">Original URL of PUBLICO.PT</source>
	<link>http://arquivo.pt/wayback/20041214112820/http://www.publico.pt/</link>
	<pwa:id>39</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400328.20090107214427</pwa:arcname>
	<pwa:arcoffset>85894426</pwa:arcoffset>
	<pwa:segment>20140424115104-IA</pwa:segment>
	<pwa:digest>f65ff5c75d8bb03a7ea6af267d55884b</pwa:digest>
	<pwa:tstamp>20041214091508000</pwa:tstamp>
	<pwa:date>1103015708</pwa:date>
	<pwa:encoding>windows-1252</pwa:encoding>
	<pwa:collection>IA20041214</pwa:collection>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400328.20090107214427</pwa:arcname>
	<pwa:arcoffset>85894426</pwa:arcoffset>
	<pwa:contentLength>44423</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>PUBLICO.PT</title>
	<source url="http://www.publico.pt/">Original URL of PUBLICO.PT</source>
	<link>http://arquivo.pt/wayback/20040925112240/http://www.publico.pt/</link>
	<pwa:id>58</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400328.20090107115153</pwa:arcname>
	<pwa:arcoffset>99591497</pwa:arcoffset>
	<pwa:segment>20140424115104-IA</pwa:segment>
	<pwa:digest>2dd569ca9b9dea7893a75b65c0ddc7df</pwa:digest>
	<pwa:tstamp>20040925074613000</pwa:tstamp>
	<pwa:date>1096098373</pwa:date>
	<pwa:encoding>windows-1252</pwa:encoding>
	<pwa:collection>IA20040925</pwa:collection>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400328.20090107115153</pwa:arcname>
	<pwa:arcoffset>99591497</pwa:arcoffset>
	<pwa:contentLength>44075</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>Document Moved</title>
	<source url="http://www.publico.pt/">Original URL of Document Moved</source>
	<link>http://arquivo.pt/wayback/20070607153340/http://www.publico.pt/</link>
	<pwa:id>64</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400136.20080826021629</pwa:arcname>
	<pwa:arcoffset>29775786</pwa:arcoffset>
	<pwa:segment>20140424115104-IA</pwa:segment>
	<pwa:digest>8c0381d8f8aef4972d03621ddd5be31c</pwa:digest>
	<pwa:tstamp>20070607033743000</pwa:tstamp>
	<pwa:date>1181187463</pwa:date>
	<pwa:encoding>iso-8859-1</pwa:encoding>
	<pwa:collection>IA20070607</pwa:collection>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400136.20080826021629</pwa:arcname>
	<pwa:arcoffset>29775786</pwa:arcoffset>
	<pwa:contentLength>150</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>PUBLICO.PT</title>
	<source url="http://www.publico.pt/">Original URL of PUBLICO.PT</source>
	<link>http://arquivo.pt/wayback/20041026105540/http://www.publico.pt/</link>
	<pwa:id>74</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400328.20090107094009</pwa:arcname>
	<pwa:arcoffset>78935213</pwa:arcoffset>
	<pwa:segment>20140424115104-IA</pwa:segment>
	<pwa:digest>b4edb73097cd081fc67930f15057f18a</pwa:digest>
	<pwa:tstamp>20041026080910000</pwa:tstamp>
	<pwa:date>1098778150</pwa:date>
	<pwa:encoding>windows-1252</pwa:encoding>
	<pwa:collection>IA20041026</pwa:collection>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400328.20090107094009</pwa:arcname>
	<pwa:arcoffset>78935213</pwa:arcoffset>
	<pwa:contentLength>44299</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>PUBLICO.PT</title>
	<source url="http://www.publico.pt/">Original URL of PUBLICO.PT</source>
	<link>http://arquivo.pt/wayback/20040820223420/http://www.publico.pt/</link>
	<pwa:id>91</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400328.20090107181756</pwa:arcname>
	<pwa:arcoffset>63260790</pwa:arcoffset>
	<pwa:segment>20140424115104-IA</pwa:segment>
	<pwa:digest>ca4e7af0ec309e3c77e5f8af35d0bbbd</pwa:digest>
	<pwa:tstamp>20040820084150000</pwa:tstamp>
	<pwa:date>1092991310</pwa:date>
	<pwa:encoding>windows-1252</pwa:encoding>
	<pwa:collection>IA20040820</pwa:collection>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400328.20090107181756</pwa:arcname>
	<pwa:arcoffset>63260790</pwa:arcoffset>
	<pwa:contentLength>43035</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>PUBLICO.PT</title>
	<source url="http://www.publico.pt/">Original URL of PUBLICO.PT</source>
	<link>http://arquivo.pt/wayback/20040813132540/http://www.publico.pt/</link>
	<pwa:id>98</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400328.20090107120825</pwa:arcname>
	<pwa:arcoffset>1944624</pwa:arcoffset>
	<pwa:segment>20140424115104-IA</pwa:segment>
	<pwa:digest>1b606d32b677068125e7dce92ea74964</pwa:digest>
	<pwa:tstamp>20040813085916000</pwa:tstamp>
	<pwa:date>1092387556</pwa:date>
	<pwa:encoding>windows-1252</pwa:encoding>
	<pwa:collection>IA20040813</pwa:collection>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400328.20090107120825</pwa:arcname>
	<pwa:arcoffset>1944624</pwa:arcoffset>
	<pwa:contentLength>42507</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>Publico.pt</title>
	<source url="http://www.publico.pt/">Original URL of Publico.pt</source>
	<link>http://arquivo.pt/wayback/20010419001040/http://www.publico.pt/</link>
	<pwa:id>134</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400328.20090107234242</pwa:arcname>
	<pwa:arcoffset>49964076</pwa:arcoffset>
	<pwa:segment>20140424115104-IA</pwa:segment>
	<pwa:digest>069b5e72bb0b7b8ac513868b4b624a81</pwa:digest>
	<pwa:tstamp>20010418153431000</pwa:tstamp>
	<pwa:date>0987608071</pwa:date>
	<pwa:encoding>windows-1252</pwa:encoding>
	<pwa:collection>IA20010418</pwa:collection>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400328.20090107234242</pwa:arcname>
	<pwa:arcoffset>49964076</pwa:arcoffset>
	<pwa:contentLength>86739</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	</channel>
	</rss>
