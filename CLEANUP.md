# Setting up a project from this template

The template ships with a working demo on the Chinook music database. This guide lists what to delete and what to replace, step by step, until the repository holds only the project's own model, data and documentation.

Each step names the files to change. What belongs into a folder, and the rules that apply there, is described in the README of that folder.

## 1. Set up the development environment

Install the tools listed in the [README](README.md#getting-started), then run:

``` sh
make setup
```

> [!NOTE]
> On Posit Workbench or in paths containing @, VS Code may report Unable to handle .../.venv.
> In this case, select the interpreter manually: `Ctrl + Shift + P` -> Python: Select Interpreter -> Enter interpreter path... -> `venv/bin/python`.

## 2. Configure the project (`project.yml`)

Start here: the build, the tests and the documentation derive everything else from this file. Replace the demo values of all sections; the [README](README.md#configuration) describes them. `make check` validates the file.

## 3. Replace the demo model and data

| Path | What to do | Rules |
| --- | --- | --- |
| `src/rdf/prefixes.ttl` | Replace the demo prefixes (album, artist, track, ...) with the project namespace and its sub-namespaces. Keep the blocks of LINDAS and of the standards. | [src/rdf](src/rdf/README.md#naming) |
| `src/rdf/ontology/model.owl.ttl` | Replace the demo classes and properties with the project's own. | [src/rdf](src/rdf/README.md#naming) |
| `src/rdf/shapes/model.shacl.ttl` | Replace the demo shapes with shapes for the project's classes. Keep `codelist.shacl.ttl` and `glossary.shacl.ttl` as they are. | [src/rdf](src/rdf/README.md#shapes) |
| `src/rdf/data/` | Delete the demo files and add the project's own master data and code lists. Keep `glossary.skos.ttl`, and replace its demo terms and the demo namespace. | [src/rdf](src/rdf/README.md#code-lists) |
| `src/python/pipeline/` | Delete the demo script. Add the project's own scripts, or none if all data is written by hand. | [src/python](src/python/README.md#pipeline-scripts) |
| `src/sparql/processing/` | Delete the demo updates and add the project's own, if any. | [src/sparql](src/sparql/README.md) |
| `src/sparql/inference/` | Keep `rdfs.rq`. Add rules only if the ontology needs more than RDFS. | [src/sparql](src/sparql/README.md#inference) |
| `src/sparql/queries/` | Replace the demo query `test.rq` with queries on the project's data. | [src/sparql/queries](src/sparql/queries/README.md) |

The demo files can be deleted with:

``` sh
rm src/rdf/data/genres.ttl src/rdf/data/mediatypes.ttl src/rdf/data/people.ttl src/rdf/data/units.ttl
rm src/python/pipeline/01_integrate_example_data.py
rm src/sparql/processing/02_author_linking.rq src/sparql/processing/03_create_companies.rq src/sparql/processing/04_country_iris.rq
```

## 4. Replace the documentation (`docs/`)

1. Replace the template texts in `docs/{de,fr,en}/index.qmd` with the text of the standard, and the Chinook examples in `docs/data/` that the documents include.
2. Remove the languages that the project does not need: delete their folders (e.g. `rm -rf docs/en docs/fr` for a German-only project) and their entries under `ech.languages` in `project.yml`.
3. If the project has no code lists, remove the chapter "Code lists" from the documents.

The [README of the folder](docs/README.md) describes how the documentation is written.

## 5. Adapt the build (optional)

The `Makefile` is meant to be adapted: add or remove steps, tools and inputs as the project requires. Keep the targets `setup`, `check`, `build`, `test`, `publish` and `docs`, since the CI pipeline in `.github/workflows/ci.yml` calls them.

## 6. Check the result

``` sh
make check   # check the sources in about a second
make         # build the graph, test it and render the documentation
```

If a step fails, its log is in `build/log/`.

## 7. Set up the publication

Add `LINDAS_USER` and `LINDAS_PASSWORD` as repository secrets, so that the CI pipeline can publish the graph. The [README](README.md#publication) describes what is published when.

## 8. Finish

Rewrite `README.md` for the project: its title, the badges and the introduction still describe the template. Then delete this guide:

``` sh
rm CLEANUP.md
```
