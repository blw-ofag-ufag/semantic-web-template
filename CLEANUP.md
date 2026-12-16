# Setting up a project from this template

This template ships with a working demo pipeline based on the Chinook music database, which integrates data with Python, infers with RDFS rules, post-processes the graph with SPARQL, validates it with SHACL and Pytest, builds the documentation with Quarto and publishes the graph on LINDAS.

This guide describes how to remove the demo components and replace them with a custom domain model.

## Setting up the local development environment

The following tools must be installed:

* Python 3 (>= 3.10)
* Quarto CLI (for the documentation)
* curl (for the deployment to LINDAS)

Then run in the project directory:

```bash
make setup
```

This creates a virtual environment in `venv/`, installs the Python packages (including those that Quarto needs to run the Python code chunks of the documentation).

> [!NOTE]
> On Posit Workbench or in paths containing @, VS Code may report Unable to handle .../.venv.
> In this case, select the interpreter manually: `Ctrl + Shift + P` -> Python: Select Interpreter -> Enter interpreter path... -> `venv/bin/python`.

## Project configuration (`project.yml`)

Start here: `project.yml` states what the project is, and the build, the tests and the documentation derive everything else from it. Replace the demo values of all four sections. `make check` validates the file.

**`date` and `ech`: the eCH document.** The values are language-neutral codes; `docs/_extensions/ech/ech_vocabulary.yml` lists the allowed codes and translates them into the labels of the title page.

``` yaml
date: 2026-10-01          # date of issue
ech:
  number: eCH-1234
  category: standard      # standard | best-practice | auxiliary | white-paper | addendum
  maturity: defined       # experimental | defined | established
  version: 2.4.1
  status: approved        # in-progress | draft | proposal | approved | replaced | repealed | suspended
  decision-date: 2026-09-15
  replaces: { version: 2.4.0, change: minor }   # minor | major | new
  prerequisites: [eCH-0200]                     # optional, printed as "---" if empty
  attachments: [model.ttl, shapes.ttl]          # optional, printed as "---" if empty
  languages: { original: de, translations: [fr, en] }
  group: AgriFood         # the "Fachgruppe" prefix is added per language
```

The number and the major version determine the project namespace (see [Prefixes](#prefixes-srcrdfprefixesttl)). As long as the status is `in-progress`, `draft` or `proposal`, the website shows a banner and the dataset is marked as a draft.

**`project`: repository and contact.** The repository (`owner/name` on GitHub) gives the links of the website and, unless `homepage` is set, the landing page of the dataset (the GitHub Pages site). The contact appears on the website and in the dataset.

**`lindas`: where the graph lives.** `graph` is the IRI of the named graph and of the dataset, `graph-store` the endpoint the graph is uploaded to, `sparql` the public SPARQL endpoint of the graph, and `yasgui` the query editor that the data model pages link to.

**`dataset`: the description of the graph.** Titles, descriptions and keywords per language, the publisher, themes, terms of use and update frequency, so that the graph can be found on LINDAS and opendata.swiss. Title and description are required in every documentation language. `make build` turns this section into `build/rdf/metadata.ttl` and sets the modification date by comparing the graph with the one on LINDAS.

## Removing demo data and building the domain model

### Prefixes (`src/rdf/prefixes.ttl`)

> [!IMPORTANT]
> All prefixes used in the project must be declared in this file. The build uses only these prefixes, and the test suite checks that they are used consistently across the repository.

The file consists of three blocks:

* **Project-specific:** replace the demo prefixes (album, artist, track, etc.) with the project namespace and its sub-namespaces.
* **LINDAS-specific:** optional, can remain in the file.
* **Globally used:** W3C and other standards, keep them.

### Data integration (`src/python/pipeline/`)

The Makefile runs all Python scripts in this folder in alphabetical order. It calls each script with `--output build/rdf/00-integrated.ttl`, and the script must write its triples as Turtle to exactly this file. The build then merges this file into the graph. If there are several scripts, only the first one may overwrite the file; every further script must add its triples to the existing file, otherwise the triples of the previous scripts are lost. 

**Option A: with data integration** (e.g. from a database, an API or CSV files)

1. Delete the demo script: `rm src/python/pipeline/01_integrate_example_data.py`
2. Add a custom script to this folder, e.g. `01_import_data.py`, that reads the target file from the `--output` argument (e.g. with argparse).

**Option B: static Turtle files only**

Delete all scripts with `rm -f src/python/pipeline/*.py`. The Makefile then creates an empty file instead.

### Static data, code lists and glossary (`src/rdf/data/`)

All Turtle files in this folder are merged into the graph: master data (`people.ttl`), the genre taxonomy (`genres.ttl`) and the code lists (`mediatypes.ttl`, `units.ttl`). A code list is a `schema:CategoryCodeSet`; its values are `schema:CategoryCode`s with a code value, a name and a description per language and at least one alternate name. This structure is the same in every project: `src/rdf/shapes/codelist.shacl.ttl` prescribes it and `tests/test_codelists.py` checks it, both maintained by the template like the glossary shapes, and it is not part of the project's data model. A property shape of the data model restricts its values to a code list with `sh:node [ sh:property [ sh:path schema:inCodeSet ; sh:hasValue <list> ] ]`, which the documentation renders as a link to the list; the values of all code lists appear in the chapter "Code lists" (`codelists.md`). If the project has no code lists, remove that chapter from `docs/*/index.qmd`. Delete the demo files and add the project's own master data, code lists and vocabularies:

```bash
rm src/rdf/data/genres.ttl src/rdf/data/mediatypes.ttl src/rdf/data/people.ttl src/rdf/data/units.ttl
```

> [!IMPORTANT]
> Do not delete `glossary.skos.ttl`: the documentation requires it. Replace its demo concepts and the demo namespace with the project's own terms and namespace instead.

### Ontology (`src/rdf/ontology/model.owl.ttl`)

Replace the demo classes and properties with the custom OWL model, following the [naming conventions](.github/CONTRIBUTING.md#rdf-resource-naming-convention).

### SHACL shapes (`src/rdf/shapes/model.shacl.ttl`)

Replace the demo shapes with shapes for the custom classes. Provide all labels and messages in every documentation language. Do not change `glossary.shacl.ttl` and `codelist.shacl.ttl`; they are maintained by the template.

### SPARQL post-processing (`src/sparql/processing/`)

After inference, the build applies all SPARQL updates in this folder to the graph, in alphabetical order. Delete the demo updates:

```bash
rm src/sparql/processing/02_author_linking.rq src/sparql/processing/03_create_companies.rq
```

Custom updates can be added as further `.rq` files. They must use SPARQL Update (INSERT/DELETE) and declare their prefixes; SELECT queries abort the build.

### Inference rules (`src/sparql/inference/`)

Keep `rdfs.rq`; it is maintained by the template. Its rules derive new statements from the sub-classes, sub-properties, domains and ranges of the ontology, and the build applies them until nothing new is derived. They are not an OWL reasoner. If the custom ontology relies on other constructs (e.g. `owl:inverseOf`), add a further `.rq` file with a rule for each of them.

### Example queries (`src/sparql/queries/`)

The test suite runs every query in this folder against the built graph. Replace the demo query `test.rq` with queries on the project's data. Each query must start with a descriptive `#` comment and return at least one result.

## Adapting the documentation (`docs/`)

The pages `entities.md`, `namespaces.md` (prefixes and namespaces used by the data model), `codelists.md` (values of the code lists of the graph) and `glossary.md` are generated from the SHACL shapes, the graph and the glossary on every `make docs`. Everything else is maintained manually.

### Figures and code chunks (Python)

The pages may contain executable Python code chunks (e.g. for figures), which Quarto runs with Jupyter on every render. `make docs` points Quarto to the interpreter of the virtual environment (`QUARTO_PYTHON=venv/bin/python`), so the chunks use exactly the packages of `src/python/requirements.txt`; add the packages of the project's own code chunks there. By default only the output of a chunk is shown (`execute: echo: false` in `docs/_quarto.yml`); add `#| echo: true` to a chunk to show its code. Figures follow the plot style described in the [contributing guidelines](.github/CONTRIBUTING.md#figures). The documentation uses Python only; do not add R code chunks.

### Website configuration (`docs/_quarto.yml`)

The title of the website, the links to the repository, the language menu and the announcement banner are generated from `project.yml`; nothing has to be adapted here.

If `make docs` fails because the Word template referenced under `reference-doc` cannot be downloaded, delete or comment out this line.

### Landing pages (`docs/{de,en,fr}/index.qmd`)

Replace the template texts with the project description, and replace the Chinook examples in `docs/data/` that the pages include.

The metadata of the eCH title page comes from the section `ech` of `project.yml` (see [Project configuration](#project-configuration-projectyml)) and is shared by all languages.

The Lua filter `docs/_extensions/ech/ech_metadata.lua` translates these codes with `docs/_extensions/ech/ech_vocabulary.yml` into the labels of the PDF title page, header and footer (`typst-template.typ`) and of the HTML title block (`title-metadata.html`). The vocabulary lists the allowed codes; an unknown code aborts the render. Only `title`, `abstract` and `lang` remain in the front matter of each language version, and the eCH number is prefixed to the title automatically.

The status sentence of chapter "Status" is inserted with the shortcode `{{< ech status >}}`, which prints the status with its definition from eCH-0003 in the language of the page. `{{< ech title >}}` yields the full title "eCH-0000 – Name", e.g. for table captions. The appendices "Abbildungsverzeichnis" and "Tabellenverzeichnis" are generated by `{{< ech figures >}}` and `{{< ech tables >}}` as linked lists of all captions (PDF and website).

The website follows the eCH look (Noto Sans, eCH red links, borderless metadata list, PDF-like tables) through `docs/_extensions/ech/ech.scss`; `docs/_extensions/ech/ech_dark.scss` overrides its colour variables for the dark theme, which readers switch to with the toggle in the header. `docs/_extensions/ech/ech_captions.lua` sets the "Tabelle 3:" prefix of captions in bold on the website, as the PDF does.

References live in `docs/references.yaml` (CSL YAML, shared by all languages). Every entry has an explicit `citation-label`, which the alphanumeric style `docs/_extensions/ech/din_1505_2_alphanumeric.csl` prints in the text and in the bibliography; other eCH standards are cited by number and version. `[@eCH-0265:1.0.0]` renders as "[eCH-0265 1.0.0]", the in-text form `@eCH-0265:1.0.0` as "eCH-0265 1.0.0" without the brackets (`docs/_extensions/ech/ech_citations.lua`).

The translations are checked by the test suite: every heading needs a reference ID, and all language versions must have the same headings, the same number of lines, code blocks, images and table rows, and a similar text length.

### Languages

The template is set up for German (`de`), English (`en`) and French (`fr`). Each language requires a folder in `docs/` and matching language tags in the SHACL shapes.

For a single-language project, delete the folders of the other languages. For example, for a German-only project:

``` bash
rm -rf docs/en docs/fr
```

Then remove these languages from `ech.languages` in `project.yml`. Quarto renders exactly the folders of the languages listed there, and the language menu of the website follows.

## Adapting the build (`Makefile`)

The Makefile orchestrates the whole pipeline and is meant to be adapted to the project: add or remove steps, tools and inputs as the project requires (`make help` lists the targets with their descriptions). Keep the targets `setup`, `build`, `test`, `publish` and `docs`, since the CI pipeline in `.github/workflows/ci.yml` calls them in this order.

## Running the pipeline locally

``` bash
make check  # check the sources in about a second, without building the graph
make test   # build the graph (integration, reasoning, SPARQL, SHACL) and run the test suite
make docs   # generate the documentation in build/docs/
make        # both of the above
```

If a step fails, `build/log/` contains a log file for each step. `make clean` removes all build artifacts.

## Deployment to LINDAS

The CI pipeline tests every pull request. On `main`, it also publishes the graph to LINDAS. The documentation is published to GitHub Pages when a release tag (`v*`) is created. For the publication of the graph, add `LINDAS_USER` and `LINDAS_PASSWORD` as repository secrets under Settings > Secrets and variables > Actions.

For a manual deployment, create a `.env` file in the root directory (it is ignored by Git). Do not use quotes, as the Makefile reads the values literally:

``` dotenv
LINDAS_USER=blw-service-account
LINDAS_PASSWORD=my-secure-password
```

``` bash
make publish   # run the tests and replace the named graph on LINDAS with the new graph
make delete    # only clear the named graph on LINDAS
```

## Removing this guide

After these steps, the repository contains only the project's own model, data and documentation, and the pipeline is ready for development and deployment. This guide has served its purpose; delete it as the last step:

``` bash
rm CLEANUP.md
```
