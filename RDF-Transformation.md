## Large files

* GUI textfile viewer `glogg`
* Transformation: Package `raptor2-utils` (not able to handle 10GB TTL)  
  http://librdf.org/raptor/rapper.html  
  rapper -i turtle -o ntriples in.ttl > out.nt
* https://www.w3.org/wiki/ConverterFromRdf
* https://github.com/knakk/rdf2rdf  
  `go get -u github.com/knakk/rdf2rdf`  
  `go env`  
  `{GOPATH}/bin/rdf2rdf -in=in.ttl -out=out.nt`