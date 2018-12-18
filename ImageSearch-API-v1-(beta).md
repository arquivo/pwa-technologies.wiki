The ImageSearch API allows keyword to image search and access to preserved web content and related metadata.
<br>API returns a **JSON** object.
<br>**EndPoint**: [http://arquivo.pt/imagesearch](http://arquivo.pt/imagesearch)

# Request Parameters

### Search for terms

| **Parameter Name** | **Description** | **Examples** |
|:------|:-------------|:----------|
| q | Query search terms. <br>The query can contain advanced search operators. Advanced search operators can be:  <ul><li> " " : search for items containing expression composed by search terms (e.g. phrase or named entity).</li><li> - : excludes items that contains the given terms. </li></ul> | q=James Davis &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<br>q="Antonio Costa"<br>q=Albert -Einstein|
| from | Set an initial date for the time span of the search. <br>Format: YYYYMMDDHHMMSS, also accepts a shorter date fotmat, e.g. (YYYY). <br>Default: 1996 | from=19960101000000 | 
| to | Set a end date fot the time span of the search.<br>Format: YYYYMMDDHHMMSS, also accepts a shorter the date format, for example (YYYY).<br>Default: Current Year-1 | to=20151022163016 |
| type | Specify accepted formats for the response items. <br>Subtype of the image MIME types e.g. png, jpeg, gif, tiff, etc| type=png |
| size | Size of the images on the response. <br>Default: **size=all**.<br> **size=sm** - images up to 65536pixels² of area <br> **size=md** - images between 65537pixels² of area , up to  810000px² of area <br> **size=lg** - images bigger than 810000px² of area | size=md | 
| offset | The position of the text indices where the search begins.<br>Default:**0** | offset=0 |
| siteSearch | Limit search within a given site. | siteSearch=http&#58;//www.publico.pt |
| safeSearch | Request only images that were automatically classified as Safe for Work. Default: **safeSearch=on** | safeSearch=off
| maxItems |  Maximum number of items on the response. <br>Default: **50**.<br> Max: **200** | maxItems=50 |
| fields | Selector specifying a subset of fields to include in the response. Separated by ",". <br>Possible fields: imgSrc, imgMimeType, imgHeight, imgWidth, imgTstamp, imgTitle, imgAlt, pageURL, pageTstamp, pageTitle, collection, imgThumbnailBase64, imgSrcURLDigest, imgDigest, pageProtocol, pageHost, pageImages, safe | fields=collection, imgSrc, pageURLTokens, imgMimeType, imgTstamp |
| callback | Callback function. <ul><li>For more information, see the partial request section in the [REST from JavaScript](#rest-from-javascript). </li><li>Use for better performance.</li></ul> | callback=hndlr |
| prettyPrint | Returns response with indentations and line breaks. <ul><li>Returns the response in a human-readable format if true. </li><li>Default value: false.</li><li>When this is false, it can reduce the response payload size, which might lead to better performance in some environments. </li></ul> | prettyPrint=true |

# Response fields
## Response Header
 **Field Name** | **Description** | **Examples** |
|:------|:-----------------------------|:--------|
| serviceName &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;| Service Name. &nbsp; &nbsp;| "serviceName": "Arquivo.pt - image search service."|
| linkToService | URL for the service, in the case arquivo.pt image search| "linkToService": "https://arquivo.pt/images.jsp" |
| nextPage | URL for the next N items. <br> N = offset + limit.<br> Default=50 (offset=0 and limit=50). | "nextPage":"http://arquivo.pt/imagesearch/?q=test&maxItems=5&prettyPrint=true&offset=55" |
| previousPage | URL for previous N items.<br>N = offset - limit.<br> Default=0 (offset=0 and limit=50).| "previousPage":"http://arquivo.pt/imagesearch/?q=sapo&maxItems=5&prettyPrint=true&offset=45" |
| totalItems | Total number of items for the search, without paging. | "totalItems": "554005" |
| offset | The position of the text indices where the search begins. | "offset": "100" |
| numberOfResponseItems | Total number of response items  | "responseItems": "50" |


## Response Items 
List of response results.

**Field Name:** responseItems

## Response Item - default fields
 **Field Name** | **Description** | **Examples** |
|:------|:-----------------------------|:--------|
| imgSrc | The src attribute of the preserved image | "imgSrc": "www.hardwareboard.eu<br>/samsung_galaxy_s3_teaser.jpg" |
| imgWidth | The width of the preserved image in pixels | "imgWidth": 150 |
| imgHeight | The height of the preserved image in pixels | "imgHeight": 132 |
| imgTitle | The title attribute of the preserved image | "imgTitle": "Cristiano Ronaldo"
| imgAlt | The alt attribute of the preserved image | "imgAlt": "Photo of Cristiano Ronaldo in Manchester United"
| imgTstamp | The timestamp of the preserved image | "imgTstamp": 20141122045204
| imgMimeType | The  MIME type of the preserved image | "imgMimeType": "image/jpeg" |
| imgLinkToArchive | Link to archived image | "imgLinkToArchive":<br/>"https://arquivo.pt/wayback/20<br/>141122045033/http://www.hardwareboard<br/>.eu/cms/files/sandy_bridge_extreme_teaser.jpg"
| pageURL | The URL of the Web page that contained the preserved image |  "pageURL": "http://sapo.pt" | http://www.hardwareboard.eu/page/4/ |
| pageTstamp | The timestamp of the preserved Web page that contained the preserved image |  "pageTstamp": 20141122045204" | http://www.hardwareboard.eu/page/4/ |  
| pageTitle | The title text of the Web page that contained the preserved image | "pageTitle": "Desporto — SAPO" | pageLinkToArchive | Link to archived page | "pageLinkToArchive": "https://arquivo.pt/wayback/20141122053505/http://www.hardwareboard.eu/page/4/" 
| collection | The name of the collection where the image and the archived page were retrieved | "collection": "AWP11" |

## Response Item - hidden fields
* Use the **more** parameter, to add hidden fields in the response 
e.g. [https://arquivo.pt/imagesearch?q=europe&more=safe,imgThumbnailBase64](https://arquivo.pt/imagesearch?q=europe&more=safe,imgThumbnailBase64&prettyPrint=true)

**OR**

* Use the **fields** parameter, to specify the fields you would like in the response
e.g. [https://arquivo.pt/imagesearch?q=europe&fields=imgSrc,imgTstamp,safe,imgThumbnailBase64](https://arquivo.pt/imagesearch?q=europe&fields=imgSrc,imgTstamp,safe,imgThumbnailBase64&prettyPrint=true)

 **Field Name** | **Description** | **Examples** |
|:------|:-----------------------------|:--------|
| imgThumbnailBase64 | A thumbnail of the preserved image in Base64 | "imgThumbnailBase64": "/9j/4AAQAQD/2wBDAAgGBgcGB..." 
| imgDigest | Digest of the bytes of the preserved image.<br>Algorithm: MD5. | "imgDigest":"fa142b6ac1d...da421a" |
| pageProtocol | The protocol of the preserved page that contains the image | "pageProtocol":"http" |
| pageHost | The host of the preserved page that contains the image | "pageHost":"www.sapo.pt" |
| pageImages | The number of images found in the Web page that contained the preserved image | "PageImages": 105 |
| safe | Automatic classification score of the image. Number between 0 and 1 If the score is less than 0.5 the image is considered Not Safe for Work | "safe":":0.925" |


## Example Request - Image Search

Search for images related with the keyword _sapo_. Start in result 50, and show only 5 results.

http://arquivo.pt/imagesearch?q=sapo&offset=50&maxItems=5&prettyPrint=true


## Example Response - Image Search
```
{
  "serviceName": "Arquivo.pt - image search service.",
  "linkToService": "https://arquivo.pt/images.jsp",
  "linkToMoreFields": "https://arquivo.pt/imagesearch/?q=sapo&offset=50&maxItems=5&prettyPrint=true&more=imgThumbnailBase64,imgSrcURLDigest,imgDigest,pageProtocol,pageHost,pageImages,safe",
  "nextPage": "https://arquivo.pt/imagesearch/?q=sapo&maxItems=5&prettyPrint=true&offset=55",
  "previousPage": "https://arquivo.pt/imagesearch/?q=sapo&maxItems=5&prettyPrint=true&offset=45",
  "totalItems": 554005,
  "numberOfResponseItems": 5,
  "offset": 50,
  "responseItems": [
    {
      "imgTstamp": 20090926201333,
      "imgHeight": 76.0,
      "imgAlt": "Sapo Astral",
      "imgWidth": 184.0,
      "imgTitle": "Sapo Astral",
      "imgMimeType": "image/jpeg",
      "pageTstamp": 20090924232833,
      "pageURL": "http://astrologia.sapo.pt/astrologia/astrologia-avancada/o-centro-galactico-plutao-e-ju-901939-4.html",
      "collection": "AWP5",
      "imgSrc": "http://imgs.sapo.pt/images/astrologia2008/comum/logo_sapoastral.jpg",
      "pageTitle": "O Centro Galáctico, Plutão e Júpiter conjuntos ? grandes mudanças para a humanidade<br> - Sapo Astrologia",
      "imgLinkToArchive": "https://arquivo.pt/wayback/20090926201333/http://imgs.sapo.pt/images/astrologia2008/comum/logo_sapoastral.jpg",
      "pageLinkToArchive": "https://arquivo.pt/wayback/20090924232833/http://astrologia.sapo.pt/astrologia/astrologia-avancada/o-centro-galactico-plutao-e-ju-901939-4.html"
    },
    {
      "imgTstamp": 20091224062034,
      "imgHeight": 65.0,
      "imgAlt": "Sapo Loures",
      "imgWidth": 156.0,
      "imgTitle": "Sapo Loures",
      "imgMimeType": "image/png",
      "pageTstamp": 20091224061823,
      "pageURL": "http://aec.malha.eu/moodle/",
      "collection": "AWP6",
      "imgSrc": "http://aec.malha.eu/moodle/file.php/1/Imagens/Sapo_Local.png",
      "pageTitle": "AGRUPAMENTO DE ESCOLAS DE CAMARATE - D. NUNO ÁLVARES PEREIRA",
      "imgLinkToArchive": "https://arquivo.pt/wayback/20091224062034/http://aec.malha.eu/moodle/file.php/1/Imagens/Sapo_Local.png",
      "pageLinkToArchive": "https://arquivo.pt/wayback/20091224061823/http://aec.malha.eu/moodle/"
    },
    {
      "imgTstamp": 20110521091144,
      "imgHeight": 198.0,
      "imgWidth": 300.0,
      "imgTitle": "olhos sapo",
      "imgMimeType": "image/jpeg",
      "pageTstamp": 20120124031348,
      "pageURL": "http://acupuntura.blogas-pt.com/eu-vejo-a-energia/?replytocom=8830",
      "collection": "AWP12",
      "imgSrc": "http://acupuntura.blogas-pt.com/wp-content/uploads/2011/03/eyes-3.jpg",
      "pageTitle": "Eu vejo a energia",
      "imgLinkToArchive": "https://arquivo.pt/wayback/20110521091144/http://acupuntura.blogas-pt.com/wp-content/uploads/2011/03/eyes-3.jpg",
      "pageLinkToArchive": "https://arquivo.pt/wayback/20120124031348/http://acupuntura.blogas-pt.com/eu-vejo-a-energia/?replytocom=8830"
    },
    {
      "imgHeight": 76.0,
      "pageURL": "http://astral.sapo.ao/artigo/compatibilidades/140869",
      "imgAlt": "Sapo Astral",
      "pageTstamp": 20131107041843,
      "imgWidth": 301.0,
      "imgMimeType": "image/jpeg",
      "collection": "AWP15",
      "imgSrc": "http://imgs.sapo.pt/astrologia_ao/images/comum/head_logo.jpg",
      "imgTstamp": 20090520133231,
      "imgTitle": "Sapo Astral",
      "pageTitle": "Relacionamentos do Signo de Touro - Sapo Astral - Angola",
      "imgLinkToArchive": "https://arquivo.pt/wayback/20090520133231/http://imgs.sapo.pt/astrologia_ao/images/comum/head_logo.jpg",
      "pageLinkToArchive": "https://arquivo.pt/wayback/20131107041843/http://astral.sapo.ao/artigo/compatibilidades/140869"
    },
    {
      "imgHeight": 128.0,
      "pageURL": "https://codebits.eu/balazar",
      "pageTstamp": 20131107193732,
      "imgWidth": 128.0,
      "imgMimeType": "image/png",
      "collection": "AWP15",
      "imgSrc": "https://codebits.eu/imgs/b/36_normal.png",
      "imgTstamp": 20131107154759,
      "imgTitle": "Eu vi um SAPO",
      "pageTitle": "SAPO Codebits 2013",
      "imgLinkToArchive": "https://arquivo.pt/wayback/20131107154759/https://codebits.eu/imgs/b/36_normal.png",
      "pageLinkToArchive": "https://arquivo.pt/wayback/20131107193732/https://codebits.eu/balazar"
    }
  ]
```

## Example Advanced Request - Image Search
Search for images related with the keyword _Obama_ from the website nytimes.com. Return all response fields

https://arquivo.pt/imagesearch/?q=Obama&siteSearch=nytimes.com&offset=0&maxItems=50&safeSearch=on&more=imgThumbnailBase64,imgSrcURLDigest,imgDigest,pageProtocol,pageHost,pageImages,safe&size=all&prettyPrint=true
