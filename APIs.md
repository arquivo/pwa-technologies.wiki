## APIs specific to Arquivo.pt that enable the full exploration of its functions 
* [Arquivo.pt API (Full-text & URL search)](https://github.com/arquivo/pwa-technologies/wiki/Arquivo.pt-API)
* [Image Search API v1.1](https://github.com/arquivo/pwa-technologies/wiki/ImageSearch-API-v1.1)

## APIs based on international standards to enable interoperability among web archives and code reuse
* [CDX-server API (URL search)](https://github.com/arquivo/pwa-technologies/wiki/URL-search:-CDX-server-API)
* [Memento API (URL search)](https://github.com/arquivo/pwa-technologies/wiki/Memento--API)

## API usage limits
Each API has the following maximum usage limits. 
If a client exceeds the following maximum usage limits, it will receive an error "HTTP 429 Too many requests" and must decrease its access rate:

* [Arquivo.pt API (Full-text & URL search)](https://github.com/arquivo/pwa-technologies/wiki/Arquivo.pt-API): 250 requests/60s from the same IP address
* [Image Search API v1.1](https://github.com/arquivo/pwa-technologies/wiki/ImageSearch-API-v1.1): 400 requests/60s from the same IP address
* [CDX-server API (URL search)](https://github.com/arquivo/pwa-technologies/wiki/URL-search:-CDX-server-API): 250 requests/60s from the same IP address
* [Memento API (URL search)](https://github.com/arquivo/pwa-technologies/wiki/Memento--API): 400 requests/60s from the same IP address

**IP addresses that exceed these limits will be permanently blocked from using Arquivo.pt.**

## Learn more about APIs
* Training module on [Automatic processing of information preserved from the Web (module C)](https://sobre.arquivo.pt/en/collaborate/training-courses-by-arquivo-pt/automatic-access-and-processing-of-preserved-web-data-module-c/)
* [Tutorial in Python about how to explore the Arquivo.pt API](https://sobre.arquivo.pt/en/tutorial-for-humanities-researchers-about-how-to-use-arquivo-pt/)

# <a id="bulk" />Bulk download and analysis of web-archived resources
To analyse or download a large amount of web-archived resources, see [Bulk download and analysis](Bulk-download-and-analysis).

To list all the captures of a website or of all its subdomains, without the limits of the CDX-server API, see the [Bulk CDXJ API](Bulk-CDXJ-API).

## Endpoints usage limits

If a client exceeds these following **maximum usage limits**, it will receive an error "HTTP 429 Too many requests" and **must decrease its access rate**:  

* https://arquivo.pt/wayback: 4000 requests/60s from the same IP address
* https://arquivo.pt/noFrame/replay: 4000 requests/60s from the same IP address
* https://arquivo.pt/noFrame/patching/record: 4000 requests/60s from the same IP address
* https://arquivo.pt/save/now/record: 4000 requests/60s from the same IP address

**IP addresses that exceed these limits will be permanently blocked from using Arquivo.pt.**

## Contact us

If you have any trouble using our APIs, [please contact us](https://sobre.arquivo.pt/en/contact/) so that we can try to help you.

Short link to this page: [arquivo.pt/api](https://arquivo.pt/api)