The Bulk CDXJ API runs [CDX](URL-search:-CDX-server-API) queries at large scale: it lists all the captures of a website, of all its subdomains or of a section of it, in one collection or in the whole Arquivo.pt archive.

It is not a server-side service. Arquivo.pt publishes its CDXJ index files ([what is CDXJ?](https://pywb.readthedocs.io/en/latest/manual/indexing.html#cdxj-index)), and you query them from your own computer with the open-source [cdxj-search](https://github.com/arquivo/replay-cdxj-indexing-tools/blob/main/docs/tools/cdxj-search.md) tool. The tool downloads only the parts of the index files that the query needs, so there is no need to download the complete index files, which are very large. The results can be filtered and converted to CSV with [cdxj-to-csv](https://github.com/arquivo/replay-cdxj-indexing-tools/blob/main/docs/tools/cdxj-to-csv.md).

## When to use it

Need | Use
-----|----
A few captures of a URL, interactively or from an application | [CDX server API](URL-search:-CDX-server-API)
All the URLs (captures) of a website or of all its subdomains, from thousands to millions of records | **Bulk CDXJ API**
All the records of a whole collection | download the collection's CDXJ index file, see [Bulk download and analysis](Bulk-download-and-analysis)

The CDX server API returns at most 100,000 lines per request and has [usage limits](APIs#api-usage-limits). The Bulk CDXJ API has no limit on the number of results nor on processing time, because the query runs on your computer.

## Requirements

* [Docker](https://docs.docker.com/get-docker/). All the examples on this page use the `arquivo/replay-cdxj-indexing-tools` image, which needs no setup:

  ```bash
  docker run --rm arquivo/replay-cdxj-indexing-tools:latest cdxj-search --help
  ```

* Or Python 3.11 or later, with `pip install "replay-cdxj-indexing-tools[http]"`. Then run the commands of the examples without the `docker run ...` prefix.

## Index files

Index | Location | Content
------|----------|--------
Collection CDXJ | `https://arquivo.pt/datasets/cdxj/<Collection ID>.cdxj`, e.g. https://arquivo.pt/datasets/cdxj/AWP1.cdxj | captures of one collection. The collection IDs and CDXJ files are in "column A: Collection ID" and "column H: Collection CDXJ File" of the [collections list](https://arquivo.pt/cdxj)
Whole archive ZipNum | https://arquivo.pt/datasets/zipnum/awp.idx | captures of all the collections, see [ZipNum availability](https://github.com/arquivo/pwa-technologies/issues/1505)

The ZipNum index is a compressed index split into `awp-XXXX.cdx.gz` files, with the `awp.idx` file as a summary of their content. `cdxj-search` reads the summary and downloads only the parts of the `awp-XXXX.cdx.gz` files that contain the captures of the query.

Several collection CDXJ files can be given to the same command, e.g. `.../AWP1.cdxj .../AWP2.cdxj`. Add `--sort` to sort the results of all the files by URL and timestamp, and `--dedupe` to remove the captures repeated in more than one file.

## Query options

Option | Description | CDX server API equivalent
-------|-------------|--------------------------
`--url URL` | URL to search for | `url`
`--surt SURT` | [SURT](https://heritrix.readthedocs.io/en/latest/glossary.html#surt) key to search for, instead of `--url` | 
`--matchType TYPE` | `exact` (default), `prefix`, `domain` or `subdomains`, see [match types](#match-types) | `matchType`
`--from TIMESTAMP` / `--to TIMESTAMP` | only captures in this date range, inclusive, see [dates](#dates) | `from` / `to`
`--filter EXPR` | only captures whose fields match `EXPR`, see [filters](#filters). Can be repeated: a capture must match all the filters | `filter`
`--limit N` | at most `N` results | `limit`
`--sort` | sort the results by URL and timestamp | 
`--dedupe` | remove repeated captures (same URL and timestamp) | 

See [cdxj-search](https://github.com/arquivo/replay-cdxj-indexing-tools/blob/main/docs/tools/cdxj-search.md) for all the options.

### Match types

The scheme (`http://`, `https://`) and a leading `www.` are ignored: `--url http://www.publico.pt/` and `--url https://publico.pt/` are the same query.

matchType | Matches | Example
----------|---------|--------
`exact` | only the given URL | `--url http://www.publico.pt/`: the home page of publico.pt
`prefix` | the URLs that start with the given URL | `--url http://www.publico.pt/politica/`: the URLs under `/politica/`
`domain` | all the URLs of the host of the given URL, **without** its subdomains | `--url http://blogs.sapo.pt/`: all the URLs of blogs.sapo.pt
`subdomains` | all the URLs of all the subdomains of the host, **without** the host itself | `--url http://blogs.sapo.pt/`: all the URLs of `*.blogs.sapo.pt`, e.g. abc.blogs.sapo.pt

`domain` here corresponds to `matchType=host` of the CDX server API. To get a host **and** all its subdomains, as `matchType=domain` of the CDX server API does, run a `domain` query and a `subdomains` query, see the [example](#a-website-and-all-its-subdomains).

### Dates

Write `--from` and `--to` as full 14-digit timestamps, `YYYYMMDDhhmmss`, in UTC. For example, to get the captures of 2022: `--from 20220101000000 --to 20221231235959`.

### Filters

The fields of each capture, such as `url`, `mime` and `status`, can be filtered with:

Expression | Matches
-----------|--------
`--filter status=200` | field `status` is `200`
`--filter status!=200` | field `status` is not `200`
`--filter 'mime~text/html'` | field `mime` matches the regular expression `text/html`, anywhere in the value
`--filter 'mime!~image/'` | field `mime` does not match the regular expression `image/`

The syntax is different from the CDX server API, e.g. `filter==status:200` there is `--filter status=200` here. To see the fields of the captures, run `cdxj-to-csv --list-columns` on some results.

## Output

Each result is one line in CDXJ format, `<urlkey> <timestamp> <JSON with the other fields>`, as in the [CDX server API](URL-search:-CDX-server-API#output):

```
pt,publico)/ 20120201160355 {"url": "http://publico.pt/", "mime": "text/html", "status": "200", ...}
```

To get CSV, send the results to `cdxj-to-csv`, with the columns to export:

```bash
cdxj-search ... | cdxj-to-csv --columns timestamp,url,status,mime > result.csv
```

Add `-d '\t'` for TSV, or `--no-header` to leave out the header row. See [cdxj-to-csv](https://github.com/arquivo/replay-cdxj-indexing-tools/blob/main/docs/tools/cdxj-to-csv.md) for all the options.

To open a capture, build its link from its `timestamp` and `url`: `https://arquivo.pt/wayback/<timestamp>/<url>`. To download it, see [Bulk download and analysis](Bulk-download-and-analysis).

## Examples

To run a pipeline of several commands inside the container, use `sh -c '...'`. The output redirection (`> file`) after the closing quote writes the file on your computer.

Before running a large query, try it first with `--limit 100`.

### The first URLs of a website in a collection

The first 100 captures of publico.pt in collection AWP1:

```bash
docker run --rm arquivo/replay-cdxj-indexing-tools:latest \
  cdxj-search --url http://www.publico.pt/ --matchType domain --limit 100 \
  https://arquivo.pt/datasets/cdxj/AWP1.cdxj
```

The same, as CSV:

```bash
docker run --rm arquivo/replay-cdxj-indexing-tools:latest sh -c '
  cdxj-search --url http://www.publico.pt/ --matchType domain --limit 100 \
    https://arquivo.pt/datasets/cdxj/AWP1.cdxj \
  | cdxj-to-csv --columns timestamp,url,status,mime' > publico.pt.csv
```

### All the captures of a website in the whole archive

All the captures of oglobo.globo.com, from all the collections:

```bash
docker run --rm arquivo/replay-cdxj-indexing-tools:latest \
  cdxj-search --url http://oglobo.globo.com/ --matchType domain \
  https://arquivo.pt/datasets/zipnum/awp.idx > oglobo.globo.com.cdxj
```

### All the blogs of a blogging platform

All the captures of the blogs of SAPO Blogs (`*.blogs.sapo.pt`) until the end of 2022:

```bash
docker run --rm arquivo/replay-cdxj-indexing-tools:latest \
  cdxj-search --url http://blogs.sapo.pt/ --matchType subdomains \
  --to 20221231235959 \
  https://arquivo.pt/datasets/zipnum/awp.idx > blogs_sapo_pt.cdxj
```

### A website and all its subdomains

All the captures of up.pt and of all its subdomains (e.g. sigarra.up.pt, www.fe.up.pt), as one CSV file:

```bash
docker run --rm arquivo/replay-cdxj-indexing-tools:latest sh -c '
  { cdxj-search --url http://up.pt/ --matchType domain https://arquivo.pt/datasets/zipnum/awp.idx
    cdxj-search --url http://up.pt/ --matchType subdomains https://arquivo.pt/datasets/zipnum/awp.idx
  } | cdxj-to-csv --columns timestamp,url,status,mime' > up.pt.csv
```

### The subdomains of a website

The subdomains of sapo.pt, with their number of captures, most captured first:

```bash
docker run --rm arquivo/replay-cdxj-indexing-tools:latest sh -c '
  cdxj-search --url http://sapo.pt/ --matchType subdomains \
    https://arquivo.pt/datasets/zipnum/awp.idx \
  | cdxj-extract-field --field url --raw \
  | awk -F/ "{print \$3}" | sort | uniq -c | sort -rn' > sapo.pt-subdomains.txt
```

### A section of a website

The HTML pages under http://www.publico.pt/politica/ archived successfully in 2010:

```bash
docker run --rm arquivo/replay-cdxj-indexing-tools:latest sh -c '
  cdxj-search --url http://www.publico.pt/politica/ --matchType prefix \
    --from 20100101000000 --to 20101231235959 \
    --filter status=200 --filter "mime~text/html" \
    https://arquivo.pt/datasets/zipnum/awp.idx \
  | cdxj-to-csv --columns timestamp,url' > publico.pt-politica-2010.csv
```

### All the versions of a page

All the successful captures of the home page of the Portuguese Government, to study how it changed over time:

```bash
docker run --rm arquivo/replay-cdxj-indexing-tools:latest sh -c '
  cdxj-search --url http://www.portugal.gov.pt/ --filter status=200 \
    https://arquivo.pt/datasets/zipnum/awp.idx \
  | cdxj-to-csv --columns timestamp,url,digest' > portugal.gov.pt-home.csv
```

Captures with the same `digest` have the same content.

### The list of distinct URLs of a website

Each URL of publico.pt once, however many times it was captured:

```bash
docker run --rm arquivo/replay-cdxj-indexing-tools:latest sh -c '
  cdxj-search --url http://www.publico.pt/ --matchType domain \
    https://arquivo.pt/datasets/zipnum/awp.idx \
  | cdxj-extract-field --field url --raw | sort -u' > publico.pt-urls.txt
```

### Captures per year

The number of captures of publico.pt per year:

```bash
docker run --rm arquivo/replay-cdxj-indexing-tools:latest sh -c '
  cdxj-search --url http://www.publico.pt/ --matchType domain \
    https://arquivo.pt/datasets/zipnum/awp.idx \
  | cut -d " " -f 2 | cut -c 1-4 | sort | uniq -c'
```

### All the PDF documents of a website

Download links for the original files of all the PDF documents archived from dges.gov.pt:

```bash
docker run --rm arquivo/replay-cdxj-indexing-tools:latest sh -c '
  cdxj-search --url http://dges.gov.pt/ --matchType domain \
    --filter status=200 --filter mime=application/pdf \
    https://arquivo.pt/datasets/zipnum/awp.idx \
  | cdxj-to-csv --columns timestamp,url --no-header -d "\t" \
  | awk -F "\t" "{print \"https://arquivo.pt/noFrame/replay/\" \$1 \"id_/\" \$2}"' > dges.gov.pt-pdfs.txt
```

The files can then be downloaded, within the [endpoints usage limits](APIs#endpoints-usage-limits), e.g. with `wget --wait=1 -i dges.gov.pt-pdfs.txt`.

### A list of websites

The captures of each website in `sites.txt` (one URL per line), one CSV file per website:

```bash
while read -r site; do
  name=$(echo "$site" | awk -F/ '{print $3}')
  docker run --rm arquivo/replay-cdxj-indexing-tools:latest sh -c '
    cdxj-search --url "$1" --matchType domain https://arquivo.pt/datasets/zipnum/awp.idx \
    | cdxj-to-csv --columns timestamp,url,status,mime' sh "$site" > "$name.csv" < /dev/null
done < sites.txt
```

Run the queries one after the other, as above, rather than in parallel: see [usage limits](#usage-limits).

### Analysing the results in Python

The CSV files can be loaded with [pandas](https://pandas.pydata.org/), for example to count the captures per MIME type:

```python
import pandas as pd

captures = pd.read_csv("publico.pt.csv", dtype={"timestamp": str, "status": str})
print(captures["mime"].value_counts())
```

## Usage limits

https://arquivo.pt/datasets, where the index files are published, has a limit of concurrent downloads, shared by all users. Over the limit, the server answers "HTTP 429 Too many requests", and the tools wait and try again. To avoid it, run one query at a time.

## Learn more

* [Bulk download and analysis](Bulk-download-and-analysis): methodology to analyse or download large amounts of web-archived resources
* [CDX server API](URL-search:-CDX-server-API) and [all the APIs](APIs)
* [cdxj-search](https://github.com/arquivo/replay-cdxj-indexing-tools/blob/main/docs/tools/cdxj-search.md), [cdxj-to-csv](https://github.com/arquivo/replay-cdxj-indexing-tools/blob/main/docs/tools/cdxj-to-csv.md), [cdxj-extract-field](https://github.com/arquivo/replay-cdxj-indexing-tools/blob/main/docs/tools/cdxj-extract-field.md) and [remote indexes](https://github.com/arquivo/replay-cdxj-indexing-tools/blob/main/docs/remote-indexes.md) in [replay-cdxj-indexing-tools](https://github.com/arquivo/replay-cdxj-indexing-tools)
* [CDXJ index files are available to support bulk access](https://sobre.arquivo.pt/en/cdxj-index-files-are-available-to-suppport-bulk-access/)
