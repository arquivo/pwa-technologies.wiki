This page explains briefly how to execute URL searches for all the world Web archiving initiatives that support memento time travel (including Arquivo.pt).

For more informations visit the [Time Travel APIs](http://timetravel.mementoweb.org/guide/api/) page

# Time travel Timemap Search

**Example:** http://timetravel.mementoweb.org/timemap/json/http://www.google.pt
The above query lists which world Web archives contain versions for the url http://google.pt. 

The response is given in json file format.

**Example of a Response**: 
 

    {"original_uri":"http://www.google.pt",
    "timegate_uri":"http://timetravel.mementoweb.org/timegate/http://www.google.pt",
    "timemap_index": [
    {"uri":"http://web.archive.org/web/timemap/link/http://www.google.pt",
    "memento_compliant":"yes",
    "archive_id":"ia"
    },{"uri":"http://www.webarchive.org.uk/wayback/archive/timemap/link/http://www.google.pt", "memento_compliant":"yes",
    "archive_id":"blarchive"
    },{"uri":"http://timetravel.mementoweb.org/can/timemap/link/http://www.google.pt",
    "memento_compliant":"no",
    "archive_id":"gcwa"
    },{"uri":"http://arquivo.pt/wayback/timemap/*/http://www.google.pt",
    "memento_compliant":"yes",
    "archive_id":"pt"
    },{"uri":"http://timetravel.mementoweb.org/cat/timemap/link/http://www.google.pt",
    "memento_compliant":"no",
    "archive_id":"cat"
    },{"uri":"http://digital.library.yorku.ca/wayback/timemap/link/http://www.google.pt",
    "memento_compliant":"yes",
    "archive_id":"yorku"
    },{"uri":"http://timetravel.mementoweb.org/es/timemap/link/http://www.google.pt",
    "memento_compliant":"no",
    "archive_id":"es"
    }],"timemap_uri": {"json_format": "http://timetravel.mementoweb.org/timemap/json/http://www.google.pt",        "link_format": "http://timetravel.mementoweb.org/timemap/link/http://www.google.pt"
    }}

As seen in the above example, there is a **uri** for each Web archive that has at least one version for the url http://www.google.pt, including the [timemap of Arquivo.pt](http://arquivo.pt/wayback/timemap/*/http://www.google.pt). 

Each of these timemap uris, will return a file with all the archived versions of the correspondent Web archive.

[Visit this page](https://github.com/arquivo/pwa-technologies/wiki/Memento-API-----URL-Search-in-Arquivo.pt), for more informations on the Arquivo.pt timemap 

# Search for a URL near a specific Date
**Example:** http://timetravel.mementoweb.org/api/json/20051013182712/http://publico.pt

In the above example we are searching for archived Web pages of the site http://publico.pt near 13 October, 2005.

**Example of a Response**: 

    {"original_uri":"http://publico.pt",
    "mementos":{
    "last":{"datetime":"2016-06-06T15:50:23Z","uri":["http://web.archive.org/web/20160606155023/https://www.publico.pt/"]},
    "next":{"datetime":"2005-10-16T01:29:19Z","uri":["http://web.archive.org/web/20051016012919/http://www.publico.pt/","http://web.archive.bibalex.org:80/web/20051016012919/http://www.publico.pt/"]},
    "closest":{"datetime":"2005-10-13T06:08:19Z","uri":["http://web.archive.org/web/20051013060819/http://www.publico.pt/","http://web.archive.bibalex.org:80/web/20051013060819/http://www.publico.pt/"]},
    "first":{"datetime":"1996-10-13T18:27:12Z","uri":["http://arquivo.pt/wayback/19961013182712/http://www.publico.pt/"]},
    "prev":{"datetime":"2005-10-13T05:49:06Z","uri":["http://web.archive.org/web/20051013054906/http://www.publico.pt/","http://arquivo.pt/wayback/20051013054906/http://www.publico.pt/","http://web.archive.bibalex.org:80/web/20051013054906/http://www.publico.pt/"]}},
    "timegate_uri":"http://timetravel.mementoweb.org/timegate/http://publico.pt","timemap_uri":{"json_format":"http://timetravel.mementoweb.org/timemap/json/http://publico.pt","link_format":"http://timetravel.mementoweb.org/timemap/link/http://publico.pt"}}

The **closest** field, contains the date and the uri(s) of the archived Web page(s) whose date is (are) closest from the one requested (20051013060819). In the above example both web.archive.org and web.archive.bibalex.org contain a version of publico.pt at 2005-10-13T06:08:19Z.

The **next** field contains a list of uris that are the next closest to the requested date, i.e they are the next closest after the **closest** field. 

The **prev** field contains a list of uris that are the previous closest to the requested date. 

The **last** field contains the more recent version of the requested URL 

The **first** field contains the oldest archived version of the requested URL 
