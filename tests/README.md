# Tests

This folder holds the test suite (Pytest).

- `make check` runs the tests of the sources. They need neither the built graph nor the network and take about a second.
- `make test` builds the graph and runs all tests.
- `venv/bin/pytest tests/test_naming.py -v` runs a single file.

The existing test files belong to the template; do not change them. Put the tests of the project into new files named `test_*.py`.

- A test that needs the built graph takes the fixture `final_graph` (rdflib) or `final_store` (pyoxigraph, for SPARQL) as an argument. `make check` then leaves it out automatically.
- A test that needs the network is marked with `pytestmark = pytest.mark.network`.
- The project configuration is read with `import project_config`.

Tests that produce a report write it to `build/test/`.
