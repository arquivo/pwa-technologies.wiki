# API Reference
CDX-server API allows automatic access in order to list, sort, and filter preserved pages from a given URL.

## url

The only **required** parameter to the cdx-server api is the url, eg: [http://arquivo.pt/wayback/-cdx?url=publico.pt](http://arquivo.pt/wayback/-cdx?url=publico.pt)

will return a list of captures for 'publico.pt'

## from / to

Setting from=<ts> or to=<ts> will restrict the results to the given date/time range (inclusive).

Timestamps may be <=14 digits and will be padded to either lower or upper bound.

For example, [http://arquivo.pt/wayback/-cdx?url=sapo.pt&from=**2014**&to=**2014**](http://arquivo.pt/wayback/-cdx?url=sapo.pt&from=2014&to=2014) will return results of sapo.pt that have a timestamp between **20140101000000** and **20141231235959**
