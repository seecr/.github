# Seecr

Software craftsmanship from Ede, the Netherlands. We build custom applications, host
them and keep them secure: ISO 27001 certified since 2020. More about us and our work
on [seecr.nl](https://seecr.nl).

Our foundation is open source.

## What we build with today

Python libraries for interactive web applications, MIT licensed and on PyPI.

- [**SWL**](https://github.com/seecr/swl): interactive web applications in Python,
  without a JavaScript frontend, on Starlette, Jinja and htmx.
  [swl.seecr.nl](https://swl.seecr.nl)
- [**swindl**](https://github.com/seecr/swindl): the storage side of an SWL app: objects
  stored as JSON and searchable, as one store.
  [swindl.seecr.nl](https://swindl.seecr.nl)
- [**sil**](https://github.com/seecr/sil): a search index for Python applications, on
  tantivy, with drilldown, sorting and suggestions. No server, no JVM.
- [**sjdbl**](https://github.com/seecr/sjdbl): Python objects as plain JSON files, with
  crash-safe transactions and revisions.
- [**postduif**](https://github.com/seecr/postduif): async mail for web apps, through
  Postal, with an outbox for development.
- [**seecr-stdlib**](https://github.com/seecr/seecr-stdlib) and
  [**seecr-testtools**](https://github.com/seecr/seecr-testtools): small utilities and
  pytest helpers.

## Metadata harvesting and search: Meresco

Meresco is our platform for harvesting, indexing and providing metadata: OAI-PMH,
SRU/CQL and Lucene. Open source since 2007 (GPL-2.0), and in production every day:
Edurep for Kennisnet and HBO Kennisbank for SURF run on it.

- [meresco-core](https://github.com/seecr/meresco-core) and
  [meresco-components](https://github.com/seecr/meresco-components): the building
  blocks for search engines, repositories and archives.
- [meresco-oai](https://github.com/seecr/meresco-oai): the components to build an
  OAI-PMH repository. Its own index keeps repositories of over a million records
  fast.
- [meresco-lucene](https://github.com/seecr/meresco-lucene): Lucene search.
- [metastreams-harvester](https://github.com/seecr/metastreams-harvester): the
  harvester, successor of [meresco-harvester](https://github.com/seecr/meresco-harvester).
- [weightless-core](https://github.com/seecr/weightless-core): the coroutine-based
  networking Meresco runs on, and [cqlparser](https://github.com/seecr/cqlparser).

The easiest way to install Meresco, PyLucene included, is with our Debian packages,
available by subscription. [Get in touch](https://seecr.nl/en/contact).

## Other tools

- [seecr-license](https://github.com/seecr/seecr-license): applies license headers to
  the files of a project.
- [gustos-client](https://github.com/seecr/gustos-client): sends measurements to a
  central monitoring system; part of
  [Gustos](https://seecr.nl/en/projects/gustos), our own monitoring.
