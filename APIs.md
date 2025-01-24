## APIs specific to Arquivo.pt that enable the full exploration of its functions 
* [Arquivo.pt API (Full-text & URL search)](https://github.com/arquivo/pwa-technologies/wiki/Arquivo.pt-API)
* [Image Search API v1.1](https://github.com/arquivo/pwa-technologies/wiki/ImageSearch-API-v1.1)

## APIs based on international standards to enable interoperability among web archives and code reuse
* [CDX-server API (URL search)](https://github.com/arquivo/pwa-technologies/wiki/URL-search:-CDX-server-API)
* [Memento API (URL search)](https://github.com/arquivo/pwa-technologies/wiki/Memento--API)

## API usage limits
Each API has the following maximum usage limits. 
If the client exceeds the following maximum usage limits, it will receive an error "HTTP 429 Too many requests" and must decrease its access rate:

* [Arquivo.pt API (Full-text & URL search)](https://github.com/arquivo/pwa-technologies/wiki/Arquivo.pt-API): 250 requests/minute from the same IP address
* [Image Search API v1.1](https://github.com/arquivo/pwa-technologies/wiki/ImageSearch-API-v1.1): 400 requests/minute from the same IP address
* [CDX-server API (URL search)](https://github.com/arquivo/pwa-technologies/wiki/URL-search:-CDX-server-API): 250 requests/minute from the same IP address
* [Memento API (URL search)](https://github.com/arquivo/pwa-technologies/wiki/Memento--API): 400 requests/minute from the same IP address

**IP addresses that exceed these limits will be permanently blocked from using Arquivo.pt.**



## Learn more about APIs
* Training module on [Automatic processing of information preserved from the Web (module C)](https://sobre.arquivo.pt/en/collaborate/training-courses-by-arquivo-pt/automatic-access-and-processing-of-preserved-web-data-module-c/)
* [Tutorial in Python about how to explore the Arquivo.pt API](https://sobre.arquivo.pt/en/tutorial-for-humanities-researchers-about-how-to-use-arquivo-pt/)

# <a id="bulk" />Bulk download of web-archived resources
If you need to download a large amount of web-archived resources, such as all the URLs archived from a large website along time, we suggest the following methodology:

1. Analyse the [Arquivo.pt collections](http://arquivo.pt/collections) so that you may choose those which may contain the most interesting web-archived data for your use case. If you have any doubt, [contact us](https://arquivo.pt/contact).

2. Download the [CDXJ index files](https://arquivo.pt/cdxj), ([what is CDXJ?](https://pywb.readthedocs.io/en/latest/manual/indexing.html#cdxj-index)) of the [Arquivo.pt collections](http://arquivo.pt/collections) you selected to process. For this purpose, analyse the "column A: Collection ID" and the corresponding CDXJ index files on "column H: Collection CDXJ File");

3. Create a list of selected URLs to be downloaded, extracted from the CDXJ index files. E.g. using the [Linux grep command](https://www.gnu.org/software/grep/manual/grep.html) to get HTML pages successfully archived (status:200, mime:text/html): 

`> cat EAWP5.cdxj | grep  '\"status\": \"200\"'| grep  '\"mime\": \"text/html'| wc`

4. Download the web-archived resources for the list of selected URLs from Arquivo.pt by using the above APIs or, by building links to directly access the web-archived resources. These links are available on the Technical details of the Options top-right menu when accessing a [web-archived page](https://arquivo.pt/wayback/20120201160355/http://publico.pt/#). For instance, for the URL http://publico.pt/ with timestamp 20120201160355 extracted from the CDXJ index file, build the following links to download the:
* original file of the web-archived page (loses replay quality because the original internal links are **not rewritten** to reference web-archived images or stylesheets), notice that there is a suffix `id_` appended after the timestamp: https://arquivo.pt/noFrame/replay/20120201160355id_/http://publico.pt/
* web-archived page without the Arquivo.pt UI frame (internal links are rewritten to reference web-archived resources): https://arquivo.pt/noFrame/replay/20120201160355/http://publico.pt/

## Endpoints usage limits

If the client exceeds these following **maximum usage limits**, it will receive an error "HTTP 429 Too many requests" and **must decrease its access rate**:  

* https://arquivo.pt/wayback: 200 requests/minute from the same IP address
* https://arquivo.pt/noFrame/replay: 200 requests/minute from the same IP address
* https://arquivo.pt/noFrame/patching/record: 200 requests/minute from the same IP address
* https://arquivo.pt/save/now/record: 200 requests/minute from the same IP address

**IP addresses that exceed these limits will be permanently blocked from using Arquivo.pt.**

## Learn more about bulk download
* [CDXJ index files are available to support bulk access](https://sobre.arquivo.pt/en/cdxj-index-files-are-available-to-suppport-bulk-access/)

## Contact us

If you have any trouble using our APIs, [please contact us](https://sobre.arquivo.pt/en/contact/) so that we can try to help you.

Short link to this page: [arquivo.pt/api](https://arquivo.pt/api)