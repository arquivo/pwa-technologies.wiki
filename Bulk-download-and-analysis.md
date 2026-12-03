If you need to analyse or download a large amount of web-archived resources, such as all the URLs archived from a large website along time, we suggest the following methodology:

1. Choose the [Arquivo.pt collections](http://arquivo.pt/collections) that may contain the most interesting web-archived data for your use case. If you have any doubt, [contact us](https://arquivo.pt/contact).

2. Find the web-archived resources you need in the [CDXJ index files](https://arquivo.pt/cdxj) ([what is CDXJ?](https://pywb.readthedocs.io/en/latest/manual/indexing.html#cdxj-index)) of those collections ("column A: Collection ID" and "column H: Collection CDXJ File" of the collections list). You can search them where they are published, without downloading them, with [cdxj-search](https://github.com/arquivo/replay-cdxj-indexing-tools/blob/main/docs/tools/cdxj-search.md). For example, the HTML pages successfully archived from publico.pt in collection AWP1:

   ```bash
   docker run --rm arquivo/replay-cdxj-indexing-tools:latest sh -c '
     cdxj-search --url http://publico.pt/ --matchType domain \
       --filter status=200 --filter "mime~text/html.*" \
       https://arquivo.pt/datasets/cdxj/AWP1.cdxj \
     | cdxj-to-csv --columns timestamp,url,status,mime' > publico.pt.csv
   ```

   To search all the collections at once, and for more examples, see the [Bulk CDXJ API](Bulk-CDXJ-API). To process a whole collection, download its CDXJ index file instead. CDXJ records can be converted to CSV with [cdxj-to-csv](https://github.com/arquivo/replay-cdxj-indexing-tools/blob/main/docs/tools/cdxj-to-csv.md), as in the `docker run` above.

3. Download the web-archived resources with the [APIs](APIs), or with links built from the `timestamp` and `url` of each record. For example, for http://publico.pt/ at 20120201160355:
* original file, with the `id_` suffix after the timestamp (internal links are **not rewritten**, so images and stylesheets are not loaded from the archive): https://arquivo.pt/noFrame/replay/20120201160355id_/http://publico.pt/
* page without the Arquivo.pt UI frame (internal links are rewritten to reference web-archived resources): https://arquivo.pt/noFrame/replay/20120201160355/http://publico.pt/

## Usage limits
* https://arquivo.pt/datasets, where the CDXJ index files are published, has a limit of concurrent downloads, shared by all users. Over the limit, the server answers "HTTP 429 Too many requests": try again later.
* The replay endpoints have the [endpoints usage limits](APIs#endpoints-usage-limits).

## Learn more
* [Bulk CDXJ API](Bulk-CDXJ-API): list all the captures of a website or of all its subdomains
* [CDXJ index files are available to support bulk access](https://sobre.arquivo.pt/en/cdxj-index-files-are-available-to-suppport-bulk-access/)
* [replay-cdxj-indexing-tools](https://github.com/arquivo/replay-cdxj-indexing-tools)
