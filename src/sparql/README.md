# SPARQL

This folder holds the SPARQL files of the project (`.rq`). Each file declares its own prefixes, the same ones as `src/rdf/prefixes.ttl`.

- `inference/`: rules that derive new statements, written as SPARQL updates (`INSERT ... WHERE`). The build applies all rules again and again until nothing new is derived.
- `processing/`: SPARQL updates (`INSERT`, `DELETE`) that change the graph after inference, e.g. to link or clean up data. The build applies each file once, in alphabetical order; a number at the start of the file name sets the order. A file that is not an update (e.g. a `SELECT` query) stops the build.
- `queries/`: example queries for users of the data. They are not part of the build.

## Inference

`inference/rdfs.rq` belongs to the template; do not change it. Its rules cover RDFS: sub-classes, sub-properties, domains and ranges. This is not an OWL reasoner: restrictions, inverse or transitive properties are not evaluated, and the ontology is not checked for consistency.

If the ontology relies on such a construct (e.g. `owl:inverseOf`), add a further file to `inference/` with a rule for it.
