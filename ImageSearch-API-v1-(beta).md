The ImageSearch API allows keyword to image search and access to preserved web content and related metadata.
<br>API returns a **JSON** object.
<br>**EndPoint**: [https://arquivo.pt/imagesearch](https://arquivo.pt/imagesearch)

# Request Parameters

### Search for terms

| **Parameter Name** | **Description** | **Examples** |
|:------|:-------------|:----------|
| q | Query search terms. <br>The query can contain advanced search operators. Advanced search operators can be:  <ul><li> " " : search for items containing expression composed by search terms (e.g. phrase or named entity).</li><li> - : excludes items that contains the given terms. </li></ul> | [q=Cristiano Ronaldo](https://arquivo.pt/imagesearch?q=Cristiano%20Ronaldo&prettyPrint=true) &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<br>[q="Antonio Costa"](https://arquivo.pt/imagesearch?q=%22Ant%C3%B3nio%20Costa%22&prettyPrint=true)|
| from | Set an initial date for the time span of the search. <br>Format: YYYYMMDDHHMMSS, also accepts a shorter date fotmat, e.g. (YYYY). <br>Default: 1996 | [from=19960101000000](https://arquivo.pt/imagesearch?q=soccer&from=19960101000000&prettyPrint=true) | 
| to | Set a end date for the time span of the search.<br>Format: YYYYMMDDHHMMSS, also accepts a shorter date format, for example (YYYY).<br>Default: Current Year-1 | [to=20151022163016](https://arquivo.pt/imagesearch?q=soccer&to=20151022163016&prettyPrint=true) |
| type | Specify accepted formats for the response items. <br>Subtype of the image MIME types e.g. png, jpeg, gif, tiff, etc| [type=png](https://arquivo.pt/imagesearch?q=soccer&type=png&prettyPrint=true) |
| size | Size of the images on the response. <br>Default: **size=all**.<br> **size=sm** - small size, images up to 65536px²  <br> **size=md** - medium size, images between 65537px² and  810000px².<br> **size=lg** - large size, images bigger than 810000px² | [size=md](https://arquivo.pt/imagesearch?q=soccer&size=md&prettyPrint=true) | 
| offset | The position of the text indices where the search begins.<br>Default:**0** | [offset=0](https://arquivo.pt/imagesearch?q=soccer&offset=0&prettyPrint=true) |
| siteSearch | Limit search within a given site. | [siteSearch=www.publico.pt](https://arquivo.pt/imagesearch?q=Obama&siteSearch=www.publico.pt&prettyPrint=true) |
| safeSearch | Request only images that were automatically classified as Safe for Work. Default: **safeSearch=on** | [safeSearch=on](https://arquivo.pt/imagesearch?q=girl&safeSearch=on&prettyPrint=true)
| maxItems |  Maximum number of items on the response. <br>Default: **50**.<br> Max: **200** | [maxItems=50](https://arquivo.pt/imagesearch?q=soccer&maxItems=50&prettyPrint=true) |
| fields | Selector specifying a subset of fields to include in the response. Separated by ",". <br>Possible fields: imgSrc, imgMimeType, imgHeight, imgWidth, imgTstamp, imgTitle, imgAlt, imgLinkToArchive, pageURL, pageTstamp, pageLinkToArchive, pageTitle, collection, imgThumbnailBase64, imgSrcURLDigest, imgDigest, pageProtocol, pageHost, pageImages, safe | [fields=collection, imgSrc, imgMimeType, imgTstamp,imgLinkToArchive](https://arquivo.pt/imagesearch?q=soccer&fields=collection,%20imgSrc,%20imgMimeType,%20imgTstamp,imgLinkToArchive&prettyPrint=true) |
| callback | Callback function. <ul><li>For more information, see the partial request section in the [REST from JavaScript](#rest-from-javascript). </li><li>Use for better performance.</li></ul> | [callback=hndlr](https://arquivo.pt/imagesearch?q=soccer&callback=hnldr&prettyPrint=true) |
| prettyPrint | Returns response with indentations and line breaks. <ul><li>Returns the response in a human-readable format if true. </li><li>Default value: false.</li><li>Whenever false, it can reduce the response payload size, which might lead to better performance in some environments. </li></ul> | [prettyPrint=true](https://arquivo.pt/imagesearch?q=soccer&prettyPrint=true) |
| collection | Filter requested images by Arquivo.pt collection. [A list of all the collections preserved by Arquivo.pt is publicly available](https://docs.google.com/spreadsheets/u/2/d/e/2PACX-1vSwVV3LqlmS7Ia4cFEO85cWr8Ip16TxMXCWFGPxVBCJhlpfkdqT45ykjDx3zLiYXsL3mC6OZuVyqwYS/pubhtml?gid=0&single=true) | [collection=AWP10](https://arquivo.pt/imagesearch?q=soccer&collection=AWP10) |

# Response fields
## Response Header
 **Field Name** | **Description** | **Examples** |
|:------|:-----------------------------|:--------|
| serviceName &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;| Service Name. &nbsp; &nbsp;| "serviceName": "Arquivo.pt - image search service."|
| linkToService | URL for the service, in the case arquivo.pt image search| "linkToService": "https://arquivo.pt/images.jsp" |
| nextPage | URL for the next N items. <br> N = offset + limit.<br> (offset=0 and limit=50). Default=50 | "nextPage":"https://arquivo.pt/imagesearch?q=test&maxItems=5&prettyPrint=true&offset=55" |
| previousPage | URL for previous N items.<br>N = offset - limit.<br> (offset=0 and limit=50). Default=0 | "previousPage":"https://arquivo.pt/imagesearch?q=sapo&maxItems=5&prettyPrint=true&offset=45" |
| totalItems | Total number of items for the search, without paging. | "totalItems": "554005" |
| offset | The position of the text indices where the search begins. | "offset": "100" |
| numberOfResponseItems | Total number of response items  | "responseItems": "50" |


## Response Items 
 **Field Name** | **Description** | **Examples** |
|:------|:-----------------------------|:--------|
| responseItems | Array of response item | "responseItems": [[...]](#example-response---image-search) |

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
| safe | Automatic classification score of the image. Number between 0.000 and 1.000. If the score is less than 0.500 the image is considered Not Safe for Work | "safe":":0.925" |


## Example Request - Image Search

Search for images related with the keyword _sapo_. Start in result 50, and show only 5 results.

https://arquivo.pt/imagesearch?q=sapo&offset=50&maxItems=5&prettyPrint=true


## Example Response - Image Search
```
{
  "serviceName": "Arquivo.pt - image search service.",
  "linkToService": "https://arquivo.pt/images.jsp",
  "linkToMoreFields": "https://arquivo.pt/imagesearch?q=sapo&offset=50&maxItems=5&prettyPrint=true&more=imgThumbnailBase64,imgSrcURLDigest,imgDigest,pageProtocol,pageHost,pageImages,safe",
  "nextPage": "https://arquivo.pt/imagesearch?q=sapo&maxItems=5&prettyPrint=true&offset=55",
  "previousPage": "https://arquivo.pt/imagesearch?q=sapo&maxItems=5&prettyPrint=true&offset=45",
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

https://arquivo.pt/imagesearch?q=Obama&siteSearch=nytimes.com&offset=0&maxItems=50&safeSearch=on&more=imgThumbnailBase64,imgSrcURLDigest,imgDigest,pageProtocol,pageHost,pageImages,safe&size=all&prettyPrint=true

## Example Advanced Response - Image Search
```
{
  "serviceName": "Arquivo.pt - image search service.",
  "linkToService": "https://arquivo.pt/images.jsp",
  "linkToMoreFields": "https://arquivo.pt/imagesearch?q=Obama&siteSearch=nytimes.com&offset=0&maxItems=50&safeSearch=on&size=all&prettyPrint=true&more=imgThumbnailBase64,imgSrcURLDigest,imgDigest,pageProtocol,pageHost,pageImages,safe",
  "nextPage": "https://arquivo.pt/imagesearch?q=Obama&siteSearch=nytimes.com&maxItems=50&safeSearch=on&more=imgThumbnailBase64%2CimgSrcURLDigest%2CimgDigest%2CpageProtocol%2CpageHost%2CpageImages%2Csafe&size=all&prettyPrint=true&offset=4",
  "previousPage": "https://arquivo.pt/imagesearch?q=Obama&siteSearch=nytimes.com&maxItems=50&safeSearch=on&more=imgThumbnailBase64%2CimgSrcURLDigest%2CimgDigest%2CpageProtocol%2CpageHost%2CpageImages%2Csafe&size=all&prettyPrint=true&offset=0",
  "totalItems": 4,
  "numberOfResponseItems": 4,
  "offset": 0,
  "responseItems": [
    {
      "pageHost": "cityroom.blogs.nytimes.com",
      "imgTstamp": 20091003004346,
      "imgHeight": 253.0,
      "imgAlt": "Paterson and Obama",
      "imgWidth": 480.0,
      "imgMimeType": "image/jpeg",
      "safe": 0.999,
      "pageProtocol": "http",
      "imgDigest": "6101097b77df0bcef733804870b0fa33769785b85f5eb844a330871bef4aa894",
      "imgThumbnailBase64": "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",
      "imgSrcURLDigest": "a9900b86ea1a5ec54fd782286065d0c4e304d60c12fd80e7909005ade7d776b8",
      "pageTstamp": 20091016023531,
      "pageURL": "http://cityroom.blogs.nytimes.com/tag/andrew-m-cuomo/",
      "collection": "AWP5",
      "imgSrc": "http://graphics8.nytimes.com/images/2009/09/21/nyregion/obamapatterson.480.1.jpg",
      "pageTitle": "ANDREW M. CUOMO - City Room Blog - NYTimes.com",
      "pageImages": 21,
      "imgLinkToArchive": "https://arquivo.pt/wayback/20091003004346/http://graphics8.nytimes.com/images/2009/09/21/nyregion/obamapatterson.480.1.jpg",
      "pageLinkToArchive": "https://arquivo.pt/wayback/20091016023531/http://cityroom.blogs.nytimes.com/tag/andrew-m-cuomo/"
    },
    {
      "imgSrcURLDigest": "db7699c8d06b7cd497ecb57cb5ed9543a0c0074106fe59761a4cfabb8a53b14e",
      "imgWidth": 337.0,
      "pageImages": 62,
      "imgDigest": "f614a01b16bb6ba67fabfce6c3a3f609f7ab0ef24d53752b01f87042bb5cb0e3",
      "imgTstamp": 20121231223324,
      "pageTitle": "The New York Times - Breaking News, World News & Multimedia",
      "imgMimeType": "image/jpeg",
      "safe": 0.998,
      "pageTstamp": 20121231222919,
      "imgThumbnailBase64": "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",
      "pageProtocol": "http",
      "collection": "FAWP11",
      "imgHeight": 253.0,
      "imgAlt": "President Obama on Monday delivered remarks about the fiscal negotiations.",
      "pageHost": "www.nytimes.com",
      "pageURL": "http://www.nytimes.com/",
      "imgSrc": "http://graphics8.nytimes.com/images/2012/12/31/us/31obama1_cnd/31obama1_cnd-hpMedium.jpg",
      "imgLinkToArchive": "https://arquivo.pt/wayback/20121231223324/http://graphics8.nytimes.com/images/2012/12/31/us/31obama1_cnd/31obama1_cnd-hpMedium.jpg",
      "pageLinkToArchive": "https://arquivo.pt/wayback/20121231222919/http://www.nytimes.com/"
    },
    {
      "pageHost": "thecaucus.blogs.nytimes.com",
      "imgTstamp": 20091004034222,
      "imgHeight": 75.0,
      "imgAlt": "75 Thumbnail",
      "imgWidth": 75.0,
      "imgMimeType": "image/jpeg",
      "safe": 0.997,
      "pageProtocol": "http",
      "imgDigest": "25c47bc5dcacdb87f9f11b3b8eadac451ee2d351e6ef4eea744ba6cdb5d2514e",
      "imgThumbnailBase64": "/9j/4AAQSkZJRgABAgAAAQABAAD/2wBDAAgGBgcGBQgHBwcJCQgKDBQNDAsLDBkSEw8UHRofHh0aHBwgJC4nICIsIxwcKDcpLDAxNDQ0Hyc5PTgyPC4zNDL/2wBDAQkJCQwLDBgNDRgyIRwhMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjL/wAARCABLAEsDASIAAhEBAxEB/8QAHwAAAQUBAQEBAQEAAAAAAAAAAAECAwQFBgcICQoL/8QAtRAAAgEDAwIEAwUFBAQAAAF9AQIDAAQRBRIhMUEGE1FhByJxFDKBkaEII0KxwRVS0fAkM2JyggkKFhcYGRolJicoKSo0NTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqDhIWGh4iJipKTlJWWl5iZmqKjpKWmp6ipqrKztLW2t7i5usLDxMXGx8jJytLT1NXW19jZ2uHi4+Tl5ufo6erx8vP09fb3+Pn6/8QAHwEAAwEBAQEBAQEBAQAAAAAAAAECAwQFBgcICQoL/8QAtREAAgECBAQDBAcFBAQAAQJ3AAECAxEEBSExBhJBUQdhcRMiMoEIFEKRobHBCSMzUvAVYnLRChYkNOEl8RcYGRomJygpKjU2Nzg5OkNERUZHSElKU1RVVldYWVpjZGVmZ2hpanN0dXZ3eHl6goOEhYaHiImKkpOUlZaXmJmaoqOkpaanqKmqsrO0tba3uLm6wsPExcbHyMnK0tPU1dbX2Nna4uPk5ebn6Onq8vP09fb3+Pn6/9oADAMBAAIRAxEAPwD12PTWfEim/G/BIUxFfw3ZIqR9MYqABfgqOHXyctnHbp/n8KuW8qC3jBUkgAEn/wDXTmnRVJELtjsMZP8A49RYCh/ZhSMRhdQJDZ35iJ7cc/Skl0tnlDf6eAABhGhAOO5+uP8AOTV03a9raYfgP/iqabvarHyLk+gATI/8eoArrprDCsL5uvzHyRnOPTHT/Jpg0uVpWPmX6pjABWDg569Kma8ZiMW98uBg4WPn/wAepPtbf88tQ/75j/xp2YXLUSKkUaNYSOQvLuseT7nB6047QSBpjH3wmP51BHJvUMZLlCcjbJsBqZLiIoMOXGMbsqc/rSsA4bSOdMYc45VP8ay7on7S+Imh6fIQOOPY4rU89Pf8x/jWVeMrXTkZxx3Hp9aLAU4NGeSWUqlq7Od2DId2CSeQPwqx/YE/e2t/+/hrwnxQ3j+DWtXu7TxHdwWEdzJ5caXzrsTcQAAPTgVkPc/EhLK2uz4p1DyrltsZGoSdfen7VrS5UaMpapH0gmgNt+e3jzk9HOKd/YH/AE7r/wB9mvnYR/E5tUbTh4qvfPWPzD/xMZNu361WW5+JDaZLfr4rvzDG+xh/aL7s/n05p+1fcaoTey/p7H0l/YH/AE7r/wB9mj+wP+ndf++zXzlIfibFc2tu3im+Ml0Mx41F8fjUTXPxJW/lsz4pv/NjOG/4mD4/Oj2z7h7CVr2PoK88ORzXCkpEAoxjzRnPPr+FVLTwg7WqboFLc5xIMda7JmRSC8bNx1ERbP40/wA6JeBHKPpG3+FUq011MuRHHP4Om48u3T/gUlXLezNhAts6orJnID+pz/WulNzGATsm47eW3+FY1+Q17IQGGcdQfQUpVJSVmw5EeNa/LM7a+zSHylndVXHffWOktzPHptlPEIoIWDKQMsxyea0/FdxIbrVrZEO3zXY4Xr8xrkBq8reIIJ5ndra2lUCNh8oQcHj35rmUHOTSO6Nb2dNLz/Q625Iu/EbSl5GhEYDELw2MZB/z2q1qDQy6LJZWqoHuJ1CLGuxP4eTjOO1cj4c119O8QQ6huYiNmWQE5GHUr/UflSyXc994qFyhCOZYDcmI7V/gQnH1/wAaPZNO7fQft27NLZr8DVmv75tTt5JDHJcWR2rGFwBjsap3t/OviWeVEMQlYNtkX5l4FW7oRJ4llFpE8u6UIzE5LkcEj/PSk1XTbuPVr29mgcW6mMK+c46isoS50dNelOguWfVafefRkqEy5Ee7gYbyt2D9cimeQpzugBzyP3PQ/wDfVPnVTKQUU4A5Kof5nNReWvQIoGOfki6fnXWeSOKNkMIc5HUQZz/499az7pdty4KEYwMBcDp9avgBcgIoVjyoWPH481QnI898KvX+6P6HFAHzh4svLyPxbq6Le3SD7Y4AWdgANx4xWdDLNM+2S4ncEEYMx5/nXfeJfgfeajq1/rK6uWW8uWlEMNkXZQ5Lf3hnGcZ9ax1+BF8YHl/tC8G0gbDpp3HOeQN/bHP1FZPDyeqZ0LFRiuVoxbZI7aznt0tUInxvYy5Yn8qqpalJZZFZx5qlZF83hgfwroP+FF3v/P5f/wDgrP8A8cpR8C70kD7dfjnHOln/AOOUvq9b+b8P+CH1qj/L+P8AwDmrm/vllCm9uzgDl7hm5pY9RvAQTf3ZywGBMa7g/s33wJH/AAkcJx6WbH/2akb9nK9QjPiKI5IA22Lnr9D+tT7F9WU8Sn9k+h9kTAblQnHUgGjy7fGNsWOnQdKaxAIBIzgDqB/Okyp/iHXrla6DlHiKAfdWIfRRWJf7FvZAqrjjoB6CtjcpJG8D6MuayL0gXkmGGOP7voKAJ1I8tCLmcEAfIJVA7cU5lGwg3lz8pB4mXI/xqiJpQBiWQYxgByBTjcznb++k7/xmgC3kGNh9rueeMmZMj8qXkLk3Vxlvlz5yZHTpx9PzqiLiYMcTSDgfxH1qSO8uY2fbM3OPvHP86ALLKrO3+lXI3HJAuFGD6VctYSzCUyzleys4ZT+VZv8AaV3/AM9f/HR/hR/aV3/z1/8AHR/hQBsEMW4EmPYgCghjgYlH0IrGGo3WP9b3/uj/AApf7Ruv+ev/AI6P8KANghs4/ej3BFY99u+2SfLJ27j0FH9o3X/PX/x0f4VXkleWQu5yx6nFAH//2Q==",
      "imgSrcURLDigest": "6ca1f12280bd89a305ba07fdfe4d72884647200203c6843314fb51bb064d9b19",
      "pageTstamp": 20091003033430,
      "pageURL": "http://thecaucus.blogs.nytimes.com/2008/07/08/obama-addresses-critics-on-centrist-moves/",
      "collection": "AWP5",
      "imgSrc": "http://nytimes.com/images/2009/09/10/us/politics/10obama.75.jpg",
      "pageTitle": "Obama Addresses Critics on ?Centrist? Moves - The Caucus Blog - NYTimes.com",
      "pageImages": 16,
      "imgLinkToArchive": "https://arquivo.pt/wayback/20091004034222/http://nytimes.com/images/2009/09/10/us/politics/10obama.75.jpg",
      "pageLinkToArchive": "https://arquivo.pt/wayback/20091003033430/http://thecaucus.blogs.nytimes.com/2008/07/08/obama-addresses-critics-on-centrist-moves/"
    },
    {
      "imgSrcURLDigest": "847a2ffd3506ac493f6085015abf2892cc7c37b131dce2edd96cd793bb2af3d8",
      "imgWidth": 75.0,
      "pageImages": 66,
      "imgDigest": "900b06ae29c9c960c3bde4fb8c97851b7d6123f8d2551cc149645c6a5bdc2382",
      "imgTstamp": 20121230170720,
      "pageTitle": "The New York Times - Breaking News, World News & Multimedia",
      "imgMimeType": "image/jpeg",
      "safe": 0.999,
      "pageTstamp": 20121230170527,
      "imgThumbnailBase64": "/9j/4AAQSkZJRgABAgAAAQABAAD/2wBDAAgGBgcGBQgHBwcJCQgKDBQNDAsLDBkSEw8UHRofHh0aHBwgJC4nICIsIxwcKDcpLDAxNDQ0Hyc5PTgyPC4zNDL/2wBDAQkJCQwLDBgNDRgyIRwhMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjL/wAARCABLAEsDASIAAhEBAxEB/8QAHwAAAQUBAQEBAQEAAAAAAAAAAAECAwQFBgcICQoL/8QAtRAAAgEDAwIEAwUFBAQAAAF9AQIDAAQRBRIhMUEGE1FhByJxFDKBkaEII0KxwRVS0fAkM2JyggkKFhcYGRolJicoKSo0NTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqDhIWGh4iJipKTlJWWl5iZmqKjpKWmp6ipqrKztLW2t7i5usLDxMXGx8jJytLT1NXW19jZ2uHi4+Tl5ufo6erx8vP09fb3+Pn6/8QAHwEAAwEBAQEBAQEBAQAAAAAAAAECAwQFBgcICQoL/8QAtREAAgECBAQDBAcFBAQAAQJ3AAECAxEEBSExBhJBUQdhcRMiMoEIFEKRobHBCSMzUvAVYnLRChYkNOEl8RcYGRomJygpKjU2Nzg5OkNERUZHSElKU1RVVldYWVpjZGVmZ2hpanN0dXZ3eHl6goOEhYaHiImKkpOUlZaXmJmaoqOkpaanqKmqsrO0tba3uLm6wsPExcbHyMnK0tPU1dbX2Nna4uPk5ebn6Onq8vP09fb3+Pn6/9oADAMBAAIRAxEAPwD1g9a5m9RZVmjYZDBhj866aucuCRKT/tH+dEtiVufP14hj1G4jPUEjH04qEzRKNhJLYxx2q14qb7H4iukXILSHAHUD2rA1KYJEqRjazcnnJPHPNds8Q1BKJyww6cnKRcfUbVZABjeOASc4p6XUMivtPOTkZ71z62srjKqTnoOpNSB2iB44JyMjjNYKvUTvc6HQg1axuJ80SqnLMcDFe9+D9M/szw7bREfOyhmPuRXztZ30iyowdWKkEoRgkD07GvpvR5Y7nRbKeI5SWFWB9iBWOLrOoopmuGpKm5NEGsECzkJOPlNcDNCPMOXOcDv7V32tAGxkyeApNeb3t/B9rfGOg/kK8ure56VLY9z/AIq5u5GZWA7sR+tdJzurktdufsWl6hdHP7mKRxj1AOP1xXqS2PKW58/eKdWju/EeoXEQ+VpSqeyrwD9Tgkemc1N4e0OPxFqqhuIY0UEAZyST/hXN3Su12y8s7NjjuT/9eu/8ASx6JZXF7eSwQJI6+WJ8jfgcgY6c5GcH6VlWlJQtHc6cPCMprm2PSbHwNp0EQxbqQVwQQOB7Vh6/4J05IZHSIbEUtswAAce3Wur0zxdaahp81wkJAgXcwVtwI9QRjP5A1zz+MbTVZZ7KV47aRztSPaWLE9MtwAT2Az9TXA3NbdD1LUmrNLU8FlRra8eMjDIxH0wa+jvh1dPc+A7FjljG0kYHoA2QP1rwXxHZTWniS6jdWGZSAT34H+Ir3P4VLt8CwqSTi4kHP4V2yfNBM8uC5ZtG7q8E1zZSRp8rspAJHQkV50fCeq5+Yox7nHWvW2RcZNQlI89vyrmlBPc6FI2fKO4ZmkP41xviuB7nw3q0EeTI0MgAHU45x+Qrtf4hXPXiB2lRhlWLAj2IIP8AOvRlsedFanzFatHH4ltWlx5XnqTk8YJ6/SvddDtdONkbTUI4VaAspEij5euRgj9K8G8QWT2OoywSLteJzGw9weD+IrvfAN9Dqlg8F3M73UTHcWYlmU8hueuDkflXJiov40ehg5pNwfU9PgudJiM6MY7eNoiAGGNw4x0GM4A4HQYHanWS6OA0ohWOUAAEjllGcEZ5A5OAQMVm6clhFbkX0180w4Lo64YewCnB9qz7yKMS3F611cGEAJCkpBI9SSAD+HtXE1Zc1z0U12OA+IJibxGjocm4cN0/hUY/HJ/UV6t8N4DF4Isy3/LRpHAAxwWIH8q8EvLt77Xbu6bdtRiqKSTgZwB7dz9TX0P4NQweDtMjAyVhGfqeT+prt5eSkkzypT56smjfZAygdMdKiMPPWplJKgkYPpTCWyeKhpPUtNm2YxuBBNc1ecTyD/bNdAruzZycDkn0rzzxlqmpxRiLQPIe4kmIkmkG5Y1A6jHBJP1xg12VJKKuzipxlKVkjyr4jadLbeJrmVkzFcASRnscjBH1BFWvB3hW808Wup3G+MXqN5QXoEGCGJ9SSMD069a5XxFd6zdarNDq1y8s0bYPIC9OCAABgj2r1n4da7B4h8NLo11Iialpo/clsDfEBgH6Dox7AAn0qKl5U9DalaNRcxqNePZIqz6e9yxHEkWMEe4PQ1n332nUS09xCLazt0LCPIJJAJBOK6loGAMMilZFOCrDBX8KkTSzcRtBgEyKQQRwBjqfYda8pq+lj2eXS99D51kWITG4gR/srSDdIeVDkZxnp1yce9fQ3g593hXT2BBBiGCDkH8a4D4r3mn2FnY+F9OSNTABLcBFAC8DaDj+Igbj3AI9awPhpq1xYeKre2WSRreeORPIMjBCxGQQOgPBwcd69Wd/Z69NTxoR/eaPc98ZgBk9KZ5q+tVV1G2kUCQSwDOMypgA/UZH41ZFuzDKnKnoQa5VPm+E6HFx+Ix5J5fEl/KIpHWxjO2KMHAcD+Jsdc9geAKtf2W0URjDEIBjB7fSofDSKkI2jHArYuCcda5p+/78tzuglTShHY+e/iFAIPFcykgkRKSQPriuYsLu6sb6O+s55Le4hYNFJGcFSOhH/wBfium+JTE+M7oZ42Rj/wAdrmcAdPSvVofw4+h5Ff8Aiy9T07TPiuhtEh1fSvMkjB2SWxAXOCAdhIKjgDAYDljjJqfVvi+xtXh0XTzC7Hia424XBJBCjOSAV+8SMqDg5NeVr90U6r5I3vYnnlblvoPuJ5ru5lubiV5ZpWLPI5JZmPUknqal0u7bTtUtLxCQYJlk49AQT+marntQQMH6U2rqzEnZ3R9ORWMEsQlZ96MMjJzkHpWdLZwrKwjllRAeFViAKj8MzSTeFtNkkcs5to8k/QVbb7xrwZLl2PeXvbn/2Q==",
      "pageProtocol": "http",
      "collection": "FAWP11",
      "imgHeight": 75.0,
      "imgAlt": "Michelle Obama, from left, in Michael Kors in her 2009 official portrait; an Alexander McQueen gown (2011); and in a Tracy Reese dress (2012).",
      "pageHost": "www.nytimes.com",
      "pageURL": "http://www.nytimes.com/",
      "imgSrc": "http://i1.nyt.com/images/2012/12/30/fashion/30MICHELLE1_SPAN/30MICHELLE1_SPAN-thumbStandard.jpg",
      "imgLinkToArchive": "https://arquivo.pt/wayback/20121230170720/http://i1.nyt.com/images/2012/12/30/fashion/30MICHELLE1_SPAN/30MICHELLE1_SPAN-thumbStandard.jpg",
      "pageLinkToArchive": "https://arquivo.pt/wayback/20121230170527/http://www.nytimes.com/"
    }
  ]
}
```

## REST from JavaScript
You can invoke the JSON ImageSearch API using REST from JavaScript, using the callback query parameter and a callback function. This allows you to write rich applications that display Custom Search data without writing any server side code.

The following example uses this approach to display 10 results for the query 'Lionel Messi':

```
<html>
  <head>
    <title>JSON ImageSearch API Example</title>
  </head>
  <body>
    <div id="content"></div>
    <script>
    function hndlr(response) {
      	for (var i = 0; i < response.responseItems.length; i++) {

        	var item = response.responseItems[i];
        	document.getElementById("content").innerHTML += "<a  class=\"center\" href=\""+item.pageLinkToArchive+"\">"+
          "<img class=\"center\" src=\""+item.imgLinkToArchive+"\"/></a>"+
          "<p class=\"center\"> "+item.imgTstamp.toString().substr(0,4)+"</p><br/>";

      	}
    }
    </script>
    <script src="https://arquivo.pt/imagesearch?q=Lionel%20Messi&from=19960101000000&to=20171022163016&maxItems=10&offset=0&callback=hndlr">
    </script>
  </body>
<style>
.center{
  width: 200px;
  display: block;
  margin-left: auto;
  margin-right: auto;  
  text-align: center
}
</style>  
</html>
```