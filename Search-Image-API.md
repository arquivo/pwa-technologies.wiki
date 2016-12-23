API Rest that returns resources (image) collected and accessible by [OpenSearch](https://github.com/arquivo/pywb-opensearch-cdx). All images are taken from each returned site. Next, a selection of images containing at least one search term is made. Delete the duplicates based on the digest returned by the [CDX Server](https://github.com/ikreymer/pywb/wiki/CDX-Server-API) , we also developed a ranking based on the quantity/position of each term in the research.

#Request
**Input attributes**
* ``query``: query is searching (search text with/without search operators)
* ``start``: start index to search in openSearch (default:0)
* ``stamp``: time interval to search, format: startDate-endDate (default:"19960101000000-20151022163016") 

#Response



#Advanced Search

##Search Operators (query terms)
| **Search Service** | **Description** | **Example** |
|:------|:----------|:----------|
| site: | site-only search | site:sapo.pt 
| sort: | returns results ordered by  <ul><li>Ranking (default)</li><li>New</li><li>Old</li></ul>  | sort:new (sort images descending  timestamp ) | 
| type: | returns only images of the type  | type:png |
| ""     | search images with a expression | "Antonio Costa" (search images containing a expression "Antonio Costa") | 

