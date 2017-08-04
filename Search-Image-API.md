API Rest that returns resources (image) collected and accessible by [OpenSearch](https://github.com/arquivo/pywb-opensearch-cdx). All images are taken from each returned site. Then, a selection of images containing at least one search term is made. Delete the duplicates based on the digest returned by the [CDX Server](https://github.com/ikreymer/pywb/wiki/CDX-Server-API) , we developed a ranking based on the quantity/position of each term in the research.


# Request Parameters
**Input attributes**
* ``query``: query is searching (search text with/without search operators)
* ``start``: start index to search in openSearch (default:0)
* ``stamp``: time interval to search, format: startDate-endDate (default:"19960101000000-20151022163016") 

# Response Elements

**Output attributes**
* ``url``: link to resource
* ``width``: image width
* ``height``: image height
* ``alt``: image alt
* ``title``: image title
* ``urlOriginal``: original url where resource is available
* ``digest``: resource hash
* ``score``: number for the ranking (the higher the more relevant) 
* ``timestamp``: image timestamp
* ``mime``: image mimetype

## Output example (json)

     {"totalResults":1,"content":[{"url":"http://arquivo.pt/noFrame/replay/20110520204656im_/http://www.jornaldenegocios.pt/images/2010_05/rtp_not_pe.jpg","width":"","height":"","alt":"","title":"","urlOriginal":"http://topicos.jornaldenegocios.pt/RTP","digest":"ab1af682c12ff47f365732bc1cdc5b99","score":{"score":3.0,"rank":0},"timestamp":"20110520204656","mime":"image/jpeg"}]}

# Advanced Search

## Search Operators (query terms)
| **Search Service** | **Description** | **Example** |
|:------|:-----------------------|:----------|
| site: | site-only search | site:sapo.pt 
| sort: | returns results ordered by  <ul><li>ranking (default)</li><li>New</li><li>Old</li></ul>  | sort:new (sort images descending  timestamp ) | 
| type: | returns only images of the type  | type:png |
| size: | returns only images with specified size  | size:small |
| " "     | search images with a expression | "Antonio Costa" (search images containing a expression "Antonio Costa") | 

