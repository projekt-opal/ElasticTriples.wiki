## Large files

### RDF2RDF

* https://github.com/knakk/rdf2rdf
* `go get -u github.com/knakk/rdf2rdf`  
  `go env`  
  `{GOPATH}/bin/rdf2rdf -in=in.ttl -out=out.nt`

### OpenRDF
 * org.openrdf.rio.RDFParser
 * e.g. used in [AGDISTIS](https://github.com/dice-group/AGDISTIS/blob/elasticsearch_development/src/main/java/org/aksw/agdistis/indexWriter/TripleIndexCreator.java#L31)
 * Not tested yet

### glogg

* GUI textfile viewer
* https://glogg.bonnefon.org/

### Raptor

* http://librdf.org/raptor/rapper.html
* Package `raptor2-utils`
* Not able to handle 10GB TTL
* `rapper -i turtle -o ntriples in.ttl > out.nt`

### Misc

* https://www.w3.org/wiki/ConverterFromRdf