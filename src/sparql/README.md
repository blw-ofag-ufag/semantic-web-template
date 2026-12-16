# SPARQL

This folder holds the SPARQL files of the project (`.rq`). Each file declares its own prefixes, the same ones as `src/rdf/prefixes.ttl`.

- `inference/`: rules that derive new statements, written as SPARQL updates (`INSERT ... WHERE`). The build applies all rules again and again until nothing new is derived. `rdfs.rq` belongs to the template; add a further file for rules of your own.
- `processing/`: SPARQL updates (`INSERT`, `DELETE`) that change the graph after inference, e.g. to link or clean up data. The build applies each file once, in alphabetical order; a number at the start of the file name sets the order.
- `queries/`: example queries for users of the data. They are not part of the build.
