# RDF sources

This folder holds the RDF that is written by hand, as Turtle files (`.ttl`). `make build` merges it into the graph.

- `prefixes.ttl`: every prefix of the project, declared once. All other files use these prefixes with the same namespaces.
- `ontology/model.owl.ttl`: the OWL ontology, i.e. the classes and properties of the data model.
- `shapes/model.shacl.ttl`: the SHACL shapes of the data model of the standard, best practice or auxiliary. The graph is validated against them, and the data model pages of the documentation are generated from them. `codelist.shacl.ttl` and `glossary.shacl.ttl` validate other reoccuring structures, these files should only be edited upstream in <https://github.com/blw-ofag-ufag/semantic-web-template>.
- `data/`: manually curated master or reference data, including the glossary for this document (`glossary.skos.ttl`). Every `.ttl` file in this folder is merged into the graph.

Data that comes from another source (a database, an API, CSV files) does not belong here. It is converted to RDF by the scripts in `src/python/pipeline/`.
