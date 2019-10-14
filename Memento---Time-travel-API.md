PWA-Technologies software supports [Memento Protocol](https://tools.ietf.org/html/rfc7089) natively, because it uses [pywb](https://github.com/ikreymer/pywb) for the replay of the archived Webpages.

"[Memento API](https://pywb.readthedocs.io/en/latest/manual/memento.html) helps you find and view versions of web pages that existed at some time in the past" 

Arquivo.pt has the following  memento configurations:

* TimeGate: http://arquivo.pt/wayback/**<url\>**
* TimeMap: http://arquivo.pt/wayback/timemap/**<type\>**/<url\>

**Type** can be any of the following:

* link – returns an application/link-format as required by the Memento spec
* cdxj – returns a timemap in the native CDXJ format.
* json – returns the timemap as newline-delimited JSON lines (NDJSON) format.

Memento API **only allows URL Search**. 
For more informations visit:
* [How to make a URL Search in arquivo.pt using memento time travel API](https://github.com/arquivo/pwa-technologies/wiki/Memento-API-----URL-Search-in-Arquivo.pt) 
 

* [How to make a URL Search in World Web Archives, using memento time travel API](https://github.com/arquivo/pwa-technologies/wiki/Memento-API-%E2%80%93-URL-Search-in-World-Web-Archives)


