Arquivo.pt have removed the OpenSearch API.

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
| - | returns results without any of these words | [Albert -Einstein](http://arquivo.pt/opensearch?query=Albert%20-Einstein) | 
| type: | returns only docs of the mime-type. Examples: <ul><li>type:png</li><li>type:jpeg</li><li>type:pdf</li></ul> | [books type:image/jpeg](http://arquivo.pt/opensearch?query=books%20type:image/jpeg)|


### Example  
http://arquivo.pt/opensearch?query=test  
In this example we are searching for all the results for the search with the word *test*

[http://arquivo.pt/opensearch?query=test "Products, Companies"](http://arquivo.pt/opensearch?query=test%20%22Products,%20Companies%22)  
In the previous example we are searching for all the results for the search with the word *test* and the expression *Products, Companies*  

[http://arquivo.pt/opensearch?query=products -companies](http://arquivo.pt/opensearch?query=products%20-companies)  
In the previous example we are searching for results with the word *products*, but without the word *companies*.  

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
**dedupField**=site&**hitsPerDup**=2  
In the previous example there is a request for the results to have a maximum of 2 versions of the same URL.

## hitsPerSite (optional) 
Maximum number of requests for each site. This parameter is similar to   **dedupField**=site&**hitsPerDup**=numberOfHits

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
	<item>
	<title>@publico.pt</title>
	<source url="http://publico.pt/">Original URL of @publico.pt</source>
	<link>http://arquivo.pt/wayback/19991012191740/http://publico.pt/</link>
	<pwa:id>31340718</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>PT-HISTORICAL-EMBEDS-1999-GROUP-AAA-20100830000000-00000</pwa:arcname>
	<pwa:arcoffset>2066524</pwa:arcoffset>
	<pwa:digest>50d5d79d2e18f7e0dfee5ec6b488dbca</pwa:digest>
	<pwa:tstamp>19991012081140000</pwa:tstamp>
	<pwa:contentLength>30890</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>@publico.pt</title>
	<source url="http://calvin.publico.pt/">Original URL of @publico.pt</source>
	<link>http://arquivo.pt/wayback/19990125094000/http://calvin.publico.pt/</link>
	<pwa:id>1365832</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>PT-HISTORICAL-1999-GROUP-AEO-20100830000000-00000</pwa:arcname>
	<pwa:arcoffset>902481</pwa:arcoffset>
	<pwa:digest>0962de2c2c8017fa25ac8c83d04508fd</pwa:digest>
	<pwa:tstamp>19990125085003000</pwa:tstamp>
	<pwa:contentLength>24400</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>@publico.pt</title>
	<source url="http://hobbes.publico.pt/">Original URL of @publico.pt</source>
	<link>http://arquivo.pt/wayback/19990125095100/http://hobbes.publico.pt/</link>
	<pwa:id>76099319</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>PT-HISTORICAL-1999-GROUP-AEO-20100830000000-00000</pwa:arcname>
	<pwa:arcoffset>1190543</pwa:arcoffset>
	<pwa:digest>3f5ae40833eb2ff537134487b0251fb2</pwa:digest>
	<pwa:tstamp>19990125090103000</pwa:tstamp>
	<pwa:contentLength>20095</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>PÚBLICO ON-LINE</title>
	<source url="http://publico.publico.pt/">Original URL of PÚBLICO ON-LINE</source>
	<link>http://arquivo.pt/wayback/19961221173600/http://publico.publico.pt/</link>
	<pwa:id>1257150</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>PT-HISTORICAL-1996-GROUP-AAD-20100830000000-00001</pwa:arcname>
	<pwa:arcoffset>74399522</pwa:arcoffset>
	<pwa:digest>fb7d3e20a29f70d96e8dcf73215dc904</pwa:digest>
	<pwa:tstamp>19961221055642000</pwa:tstamp>
	<pwa:contentLength>3873</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>Index of /publico</title>
	<source url="http://calvin.publico.pt/publico/">Original URL of Index of /publico</source>
	<link>http://arquivo.pt/wayback/19981202160000/http://calvin.publico.pt/publico/</link>
	<pwa:id>46202449</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>PT-HISTORICAL-1998-GROUP-ABZ-20100830000000-00000</pwa:arcname>
	<pwa:arcoffset>5746287</pwa:arcoffset>
	<pwa:digest>86e87cd9671fd7ed73f2c14e6419c288</pwa:digest>
	<pwa:tstamp>19981202151003000</pwa:tstamp>
	<pwa:contentLength>773</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>Serviço Publico</title>
	<source url="http://bill.publico.pt/servico/index.html">Original URL of Serviço Publico</source>
	<link>http://arquivo.pt/wayback/20000610144200/http://bill.publico.pt/servico/index.html</link>
	<pwa:id>1607777</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>PT-HISTORICAL-2000-GROUP-AQD-20100830000000-00000</pwa:arcname>
	<pwa:arcoffset>21973882</pwa:arcoffset>
	<pwa:digest>9a99c82ed6068a91a7b7f78e113cbeeb</pwa:digest>
	<pwa:tstamp>20000610030242000</pwa:tstamp>
	<pwa:contentLength>17524</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>Serviço Publico</title>
	<source url="http://bill.publico.pt/servico/index.html">Original URL of Serviço Publico</source>
	<link>http://arquivo.pt/wayback/20001002103840/http://bill.publico.pt/servico/index.html</link>
	<pwa:id>1668414</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>PT-HISTORICAL-2000-GROUP-AAJ-20100830000000-00000</pwa:arcname>
	<pwa:arcoffset>22560831</pwa:arcoffset>
	<pwa:digest>c9829a9f3c3cd82c5bc25fc7b1395f48</pwa:digest>
	<pwa:tstamp>20001001210249000</pwa:tstamp>
	<pwa:contentLength>17781</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>Serviço Publico</title>
	<source url="http://bill.publico.pt/servico/index.html">Original URL of Serviço Publico</source>
	<link>http://arquivo.pt/wayback/20000308070400/http://bill.publico.pt/servico/index.html</link>
	<pwa:id>16473668</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400107.20080826104048</pwa:arcname>
	<pwa:arcoffset>76215508</pwa:arcoffset>
	<pwa:digest>128c7c1c7aae1ad63aa0e0d367857035</pwa:digest>
	<pwa:tstamp>20000307165451000</pwa:tstamp>
	<pwa:contentLength>16424</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>Publico.pt - Ultima Hora</title>
	<source url="http://ultimahora.publico.pt/">Original URL of Publico.pt - Ultima Hora</source>
	<link>http://arquivo.pt/wayback/20001019135240/http://ultimahora.publico.pt/</link>
	<pwa:id>27927</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400114.20090107181906</pwa:arcname>
	<pwa:arcoffset>54775559</pwa:arcoffset>
	<pwa:digest>38a97bcedc5bd49a6139cc0b570ff400</pwa:digest>
	<pwa:tstamp>20001018223655000</pwa:tstamp>
	<pwa:contentLength>1403</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>Publico.pt - Ultima Hora</title>
	<source url="http://ultimahora.publico.pt/">Original URL of Publico.pt - Ultima Hora</source>
	<link>http://arquivo.pt/wayback/20000824134640/http://ultimahora.publico.pt/</link>
	<pwa:id>46498780</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400114.20090107170454</pwa:arcname>
	<pwa:arcoffset>52649186</pwa:arcoffset>
	<pwa:digest>38a97bcedc5bd49a6139cc0b570ff400</pwa:digest>
	<pwa:tstamp>20000824101013000</pwa:tstamp>
	<pwa:contentLength>1403</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>publico</title>
	<source url="http://www.oacaso.pt/dancas/n5-i.html">Original URL of publico</source>
	<link>http://arquivo.pt/wayback/19980613214700/http://www.oacaso.pt/dancas/n5-i.html</link>
	<pwa:id>46192946</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>PT-HISTORICAL-1998-GROUP-AAP-20100830000000-00000</pwa:arcname>
	<pwa:arcoffset>62501595</pwa:arcoffset>
	<pwa:digest>32769c9d83cb3ec43f0569c0441489fe</pwa:digest>
	<pwa:tstamp>19980613200706000</pwa:tstamp>
	<pwa:contentLength>1591</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>publico</title>
	<source url="http://www.oacaso.pt/dancas/n5-p.html">Original URL of publico</source>
	<link>http://arquivo.pt/wayback/19980614044040/http://www.oacaso.pt/dancas/n5-p.html</link>
	<pwa:id>46192947</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>PT-HISTORICAL-1998-GROUP-AAP-20100830000000-00000</pwa:arcname>
	<pwa:arcoffset>62456174</pwa:arcoffset>
	<pwa:digest>e574a5ee1da5da495c218282c04192ec</pwa:digest>
	<pwa:tstamp>19980613200431000</pwa:tstamp>
	<pwa:contentLength>1654</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>publico</title>
	<source url="http://www.argus.pt/asstinsp/publico.htm">Original URL of publico</source>
	<link>http://arquivo.pt/wayback/19980113181240/http://www.argus.pt/asstinsp/publico.htm</link>
	<pwa:id>1310659</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>PT-HISTORICAL-1998-GROUP-AAZ-20100830000000-00000</pwa:arcname>
	<pwa:arcoffset>7239961</pwa:arcoffset>
	<pwa:digest>8d6d356b9a75c155c28581d1b24be092</pwa:digest>
	<pwa:tstamp>19980113125619000</pwa:tstamp>
	<pwa:contentLength>1229</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>publico</title>
	<source url="http://www.terravista.pt/IlhadoMel/4892/publico.htm">Original URL of publico</source>
	<link>http://arquivo.pt/wayback/20001019110640/http://www.terravista.pt/IlhadoMel/4892/publico.htm</link>
	<pwa:id>76449484</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400332.20090107191358</pwa:arcname>
	<pwa:arcoffset>34655846</pwa:arcoffset>
	<pwa:digest>30970df2df5eb22a21d5492303cc5608</pwa:digest>
	<pwa:tstamp>20001019041025000</pwa:tstamp>
	<pwa:contentLength>4831</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>PUBLICO</title>
	<source url="http://www.eb23-pataias.rcts.pt/jorjunho/PUBLICO.html">Original URL of PUBLICO</source>
	<link>http://arquivo.pt/wayback/20000707124900/http://www.eb23-pataias.rcts.pt/jorjunho/PUBLICO.html</link>
	<pwa:id>16589074</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>FCCN-PT-HISTORICAL-ia400119.20090107084339</pwa:arcname>
	<pwa:arcoffset>613511</pwa:arcoffset>
	<pwa:digest>208d102a7705917890ff718df9ebf44c</pwa:digest>
	<pwa:tstamp>20000707015939000</pwa:tstamp>
	<pwa:contentLength>3064</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
	<item>
	<title>PUBLICO</title>
	<source url="http://www.eb23-pataias.rcts.pt/jorjunho/PUBLICO.html">Original URL of PUBLICO</source>
	<link>http://arquivo.pt/wayback/20001006010400/http://www.eb23-pataias.rcts.pt/jorjunho/PUBLICO.html</link>
	<pwa:id>31575574</pwa:id>
	<pwa:index>0</pwa:index>
	<pwa:arcname>PT-HISTORICAL-2000-GROUP-AAP-20100830000000-00000</pwa:arcname>
	<pwa:arcoffset>25394523</pwa:arcoffset>
	<pwa:digest>208d102a7705917890ff718df9ebf44c</pwa:digest>
	<pwa:tstamp>20001005150436000</pwa:tstamp>
	<pwa:contentLength>3064</pwa:contentLength>
	<pwa:primaryType>text</pwa:primaryType>
	<pwa:subType>html</pwa:subType>
	</item>
    </channel>
    </rss>