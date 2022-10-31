## APIs specific to Arquivo.pt that enable the full exploration of its functions 
* [Arquivo.pt API (Full-text & URL search)](https://github.com/arquivo/pwa-technologies/wiki/Arquivo.pt-API)
* [Image Search API v1.1 (beta version)](https://github.com/arquivo/pwa-technologies/wiki/ImageSearch-API-v1.1-(beta))

## APIs based on international standards to enable interoperability among web archives and code reuse
* [CDX-server API (URL search)](https://github.com/arquivo/pwa-technologies/wiki/URL-search:-CDX-server-API)
* [Memento API (URL search)](https://github.com/arquivo/pwa-technologies/wiki/Memento--API)

## Usage limits
Each API has the following usage limits (thresholds), please check if you are exceeding these limits if you start receiving the HTTP response status Error 429 too many requests:

* [Arquivo.pt API (Full-text & URL search)](https://github.com/arquivo/pwa-technologies/wiki/Arquivo.pt-API): 250 requests per minute
* [Image Search API v1.1 (beta version)](https://github.com/arquivo/pwa-technologies/wiki/ImageSearch-API-v1.1-(beta)): 400 requests per minute
* [CDX-server API (URL search)](https://github.com/arquivo/pwa-technologies/wiki/URL-search:-CDX-server-API): 250 requests per minute
* [Memento API (URL search)](https://github.com/arquivo/pwa-technologies/wiki/Memento--API): 400 requests per minute
 
## Learn more
* Training module on [Automatic processing of information preserved from the Web (module C)](https://sobre.arquivo.pt/en/collaborate/training-courses-by-arquivo-pt/automatic-access-and-processing-of-preserved-web-data-module-c/)

# Bulk download of web-archived resources
If you need to download a large mount of web-archived resources, such as all the URLs archived from a large website along time, we suggest the following methodology:

1. Download the [CDXJ index files](https://pywb.readthedocs.io/en/latest/manual/indexing.html) of the [Arquivo.pt collections](http://arquivo.pt/collections) you decide to process;

2. Create a list of selected URLs to be downloaded, extracted from the CDXJ index files (e.g. using Linux grep command);

3. Download the web-archived resources for the list of selected URLs from Arquivo.pt by:
* Building links to directly access the web-archived resources. These links are available on the Technical details of the Options top-right menu when accessing a [web-archived page](https://arquivo.pt/wayback/20120201160355/http://publico.pt/#). For instance, for the URL http://publico.pt/ with timestamp 20120201160355 extracted from the CDXJ index file, build the following links to download the:

** original file of the web-archived page: https://arquivo.pt/noFrame/replay/20120201160355id_/http://publico.pt/

** text extracted from the web-archived page: https://arquivo.pt/textextracted?m=http%3A%2F%2Fpublico.pt%2F%2F20120201160355

** web-archived page without the Arquivo.pt UI frame (embedded URLs were rewritten to reference web-archived resources): https://arquivo.pt/noFrame/replay/20120201160355/http://publico.pt/

Or using the Arquivo.pt APIs:
*** [CDX-server API (URL search)](https://github.com/arquivo/pwa-technologies/wiki/URL-search:-CDX-server-API)
*** [Memento API (URL search)](https://github.com/arquivo/pwa-technologies/wiki/Memento--API)
*** [Arquivo.pt API (Full-text & URL search)](https://github.com/arquivo/pwa-technologies/wiki/Arquivo.pt-API)
*** [Image Search API v1.1 (beta version)](https://github.com/arquivo/pwa-technologies/wiki/ImageSearch-API-v1.1-(beta))

## Contact us

If you have any trouble using our APIs, [please contact us](https://sobre.arquivo.pt/en/contact/) so that we can try to help you.

Short link to this page: [arquivo.pt/api](https://arquivo.pt/api)