# Arquivo.pt web archive: open source and API

The main goal of the [Arquivo.pt](http://www.arquivo.pt) web archive is to preserve and provide access to web content that is longer available online on their original websites. Arquivo.pt was formerly known as the Portuguese Web Archive (PWA).

During the developing of the Arquivo.pt Information Retrieval system we faced limitations in searching speed, quality of results, scalability and usability. To cope with this, we modified the [Archive-access project](http://archive-access.sourceforge.net/) to support our web archive IR requirements. Nutchwax, Nutch and Wayback’s code were adapted to meet the requirements. 

Several optimizations were added, such as simplifications in the way document versions are searched and several bottlenecks were resolved. The Arquivo.pt search engine is a public service and a research platform for web archiving. As it predecessor Nutch, it runs over Hadoop clusters for distributed computing following the map-reduce paradigm. Its major features include fast full-text search, URL search, phrase search, faceted search (date, format, site), and sorting by relevance and date. 

The Arquivo.pt search engine is highly scalable and its architecture is flexible enough to enable the deployment of different configurations to respond to the different needs. 