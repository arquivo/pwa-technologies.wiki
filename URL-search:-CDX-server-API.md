Arquivo.pt supports the [CDX(J) Server API](https://pywb.readthedocs.io/en/latest/manual/cdxserver_api.html) provided by [pywb](https://github.com/webrecorder/pywb).

CDX-server API allows automatic access in order to list, sort, and filter preserved pages from a given URL.

To list all the captures of a website or of all its subdomains, from thousands to millions of records, use the [Bulk CDXJ API](Bulk-CDXJ-API) instead.

**Endpoint**: [https://arquivo.pt/wayback/cdx](https://arquivo.pt/wayback/cdx?url=publico.pt)

**OpenAPI specification**: [https://arquivo.pt/wayback/cdx/api-docs/v3](https://arquivo.pt/wayback/cdx/api-docs/v3)

**Try it out**: the [Swagger playground](https://arquivo.pt/api-docs/?urls.primaryName=CDX%2FCDXJ+API) lists every parameter and lets you send requests to the API from the browser.

## `url`

The only **required** parameter to the cdx-server api is the URL, for example: 
* [https://arquivo.pt/wayback/cdx?url=publico.pt](https://arquivo.pt/wayback/cdx?url=publico.pt)

will return a list of captures for 'publico.pt'.

## `from` / `to`

Setting from=<ts> or to=<ts> will restrict the results to the given date/time range (inclusive).

Timestamps may be <=14 digits and will be padded to either lower or upper bound, for example: 
* [https://arquivo.pt/wayback/cdx?url=sapo.pt&from=**2014**&to=**2014**](https://arquivo.pt/wayback/cdx?url=sapo.pt&from=2014&to=2014) 

will return results of sapo.pt that have a timestamp between **20140101000000** and **20141231235959**

## `matchType`

The cdx-server supports the following `matchType`

* **exact** -- default setting, will return captures that match the url exactly

* **prefix** -- return captures that begin with a specified path, eg: http://sapo.pt/noticias/*

* **host** -- return captures for the given host (the path segment is ignored if specified)

* **domain** -- return captures for the current host and all subdomains, eg. *.example.com

Instead of specifying a separate matchType parameter, wildcards may be used in the url:

 * [?url=http://www.sapo.pt/noticias/*](https://arquivo.pt/wayback/cdx?url=http://www.sapo.pt/noticias/*) is equivalent to   [?url=http://www.sapo.pt/noticias/&**matchType=prefix**](https://arquivo.pt/wayback/cdx?url=http://www.sapo.pt/noticias/&matchType=prefix)
* [?url=*.sapo.pt]( https://arquivo.pt/wayback/cdx?url=*.sapo.pt) is equivalent to [?url=sapo.pt&**matchType=domain**](https://arquivo.pt/wayback/cdx?url=sapo.pt&matchType=domain)

## `limit`
Setting `limit` will limit the number of index lines returned. Limit must be set to a positive integer, up to 100,000. If no limit is provided, up to 100,000 matching lines are returned, which may be slow. To get more results, e.g. all the captures of a large website, use the [Bulk CDXJ API](Bulk-CDXJ-API).

Example: [https://arquivo.pt/wayback/cdx?url=http://www.sapo.pt/noticias/&matchType=prefix&**limit=1500**](https://arquivo.pt/wayback/cdx?url=http://www.sapo.pt/noticias/&matchType=prefix&limit=1500) will show the first 1500 results.

## `sort` / `closest`

The `sort` param can be set as follows:

* **reverse**: will sort the matching captures in reverse order (newest first). It is only recommended for exact query as reversing a large match may be very slow.

* **closest**: sorts captures by time distance from the timestamp given in `closest=<ts>`. This option will only work correctly for exact query.

Setting `closest=<ts>` on its own is enough; `sort=closest` is implied. For example, [`?url=publico.pt&closest=20100601&limit=3`](https://arquivo.pt/wayback/cdx?url=publico.pt&closest=20100601&limit=3&output=json) returns the 3 captures of publico.pt nearest to 1 June 2010.

## `output`

The `output` param selects the response format:

output                | content type              | description
----------------------|---------------------------|---------------------------------------
`cdxj` (**default**)  | `text/x-cdxj`             | one capture per line: `<urlkey> <timestamp> <JSON object with the other fields>`
`json`                | `text/x-ndjson`           | one JSON object per line (newline-delimited JSON, **not** a JSON array, so parse it line by line)
`text`                | `text/plain`              | space-separated values, in the native field order of the underlying index
`link`                | `application/link-format` | [Memento](https://www.rfc-editor.org/rfc/rfc7089) TimeMap

Using **output=json** is recommended for extensive analysis, because every line has the same named fields.

Example: [https://arquivo.pt/wayback/cdx?url=publico.pt&**output=json**](https://arquivo.pt/wayback/cdx?url=publico.pt&output=json)

### Response fields

Field             | Description
------------------|---------------------------------------
`urlkey`          | [SURT](https://heritrix.readthedocs.io/en/latest/glossary.html#surt)-canonicalized form of `url`, used as the index sort key, eg. `pt,publico)/`
`timestamp`       | capture date and time (UTC), `YYYYMMDDhhmmss`. Some older records have fewer than 14 digits
`url`             | original URL of the capture
`mime`            | content (MIME) type of the captured resource, or `warc/revisit` for [revisit records](#resolverevisits)
`status`          | HTTP status code of the capture. May be missing (eg. on revisit records)
`digest`          | content digest (SHA-1, base32) of the payload; identical content has the same digest
`length`          | length in bytes of the (compressed) record in the WARC/ARC file
`offset`          | byte offset of the record in the WARC/ARC file
`filename`        | name of the WARC/ARC file containing the record
`collection`      | Arquivo.pt collection the capture belongs to, eg. `Roteiro`, `EAWP33`
`source`          | index the record was read from
`source-coll`     | index source type
`orig.length`, `orig.offset`, `orig.filename` | only with [`resolveRevisits=true`](#resolverevisits)

### `filter`

The `filter` param can be specified multiple times to filter by specific fields in the cdx index; a capture must match **all** filters. Field names correspond to the fields returned in the JSON output. Filters can be specified as follows:

[`?url=publico.pt/*&filter==mime:text/html&filter=!=status:200`](https://arquivo.pt/wayback/cdx?url=publico.pt/*&filter==mime:text/html&filter=!=status:200)
  Return captures from publico.pt/* where mime is text/html and http status is not 200.

The `!` modifier before `=status` indicates negation. The `=` and `~` modifiers are optional and specify exact or regular expression matches, respectively. The default (no specific modifier) is to filter whether the query string is contained in the field value. Negation and exact/regex modifier may be combined, eg. `filter=!~text/.*`

The formal syntax is: `filter=<fieldname>:[!][=|~]<expression>` with the following modifiers:

modifier(s)    | example                   | description
---------------|---------------------------|---------------------------------------
 (no modifier) | `filter=mime:html`        | field "mime" contains string "html"
 `=`           | `filter==mime:text/html`  | exact match: field "mime" is "text/html"
 `~`           | `filter=~mime:.*/html$`   | regex match: expression matches beginning of field "mime" (cf. [re.match](https://docs.python.org/3/library/re.html#re.match))
 `!`           | `filter=!mime:html`       | field "mime" does not contain string "html"
 `!=`          | `filter=!=mime:text/html` | field "mime" is not "text/html"
 `!~`          | `filter=!~mime:.*/html`   | expression does not match beginning of field "mime"

If the field name is omitted (eg. `filter=EAWP33`), the filter is applied to the whole index line.

### `fields`

The `fields` param can be used to specify which fields to include in the output (all fields are returned if it is omitted). Any of the [response fields](#response-fields) can be used. `fl` is accepted as an alias.

Fields can be comma delimited, for example [`?url=publico.pt&fields=url,timestamp,status&output=json`](https://arquivo.pt/wayback/cdx?url=publico.pt&fields=url,timestamp,status&output=json) will only include the **`url`**, **`timestamp`** and **`status`** in the output.

## `collapseTime`

Setting `collapseTime=<n>` collapses consecutive captures that have the same HTTP status and whose timestamps share the first `n` digits, keeping only the first of each run. It is useful to reduce the results for URLs captured many times in a short period: `collapseTime=4` keeps about one capture per year, `6` per month, `8` per day, `10` per hour.

Example: [`?url=publico.pt&filter==status:200&collapseTime=8`](https://arquivo.pt/wayback/cdx?url=publico.pt&filter==status:200&collapseTime=8&output=json) returns at most one successful capture of publico.pt per day.

## `resolveRevisits`

When a page is captured again and its content has not changed, the archive may store a lightweight *revisit* record (`mime` is `warc/revisit`) that points to the earlier capture with the same `digest`, instead of storing the content again.

Setting `resolveRevisits=true` looks up the original capture of each revisit record: the revisit's `mime` and `status` are filled in from the original, and `orig.length`, `orig.offset` and `orig.filename` are added with the location of the original record (`-` if it could not be found).

## Responses

* A query with no matching captures returns HTTP **200** with an empty body.
* Invalid requests (eg. missing `url`, unsupported `output`) return HTTP **400** with a JSON body such as `{"message": "The \"url\" param is required"}`.
