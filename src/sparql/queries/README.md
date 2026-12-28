# Example queries

This folder holds ready-to-use queries on the published graph, as examples for users of the data. They are not part of the build.

Put one query in each `.rq` file. The first line is a comment (`#`) that says what the query returns. `make test` runs every query on the built graph and expects at least one result.

To run a query, paste it into the [LINDAS SPARQL editor](https://lindas.admin.ch/sparql/), or send the file to the SPARQL endpoint of the project (`lindas.sparql` in `project.yml`):

``` sh
curl -X POST "https://agriculture.ld.admin.ch/query" \
     -H "Content-Type: application/sparql-query" \
     -H "Accept: text/csv" \
     --data-binary @test.rq -o result.csv
```

The `Accept` header selects the format of the result: `text/csv`, `application/sparql-results+json` or `application/sparql-results+xml`.
