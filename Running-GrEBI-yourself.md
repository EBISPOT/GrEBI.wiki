# Running GrEBI yourself

The GrEBI pipeline runs periodically at EBI to produce two outputs: [(1) materialised query results](https://github.com/EBISPOT/GrEBI#1-materialised-queries) you can download as CSV files, and [(2) database exports](https://github.com/EBISPOT/GrEBI#2-database-exports) of Neo4j and Solr databases you can download and query yourself. These outputs are available [publicly on the EBI FTP server](https://ftp.ebi.ac.uk/pub/databases/spot/kg/).

This article **"Running GrEBI yourself"** is provided the event that you would like to run the GrEBI pipeline yourself, for example to create graphs from your own data, or to customise how the pipeline works. It describes how to load the latest version of the [MONARCH Initiative KG](https://monarch-initiative.github.io/monarch-ingest/Sources/) to generate and query Neo4j and Solr databases.

## Prerequisites

* Docker

## Cloning the Repo

    git clone https://github.com/EBISPOT/grebi.git

You should now have a folder called `grebi`. Future instructions will assume you are working from this directory, so `cd` into it:

    cd grebi

## Downloading some data

The Monarch KG is available as a tar archive containing a nodes and edges file, represented in [JSON Lines](https://jsonlines.org/) files (JSONL). We need to download and extract this archive. There is a convenience script called `fetch.sh` in the `dataload/00_fetch_data/monarch` folder of the repository which will do this for us:

    cd dataload/00_fetch_data/monarch
    ./fetch.sh

You should now have two files: `monarch-kg_nodes.jsonl.gz` and `monarch-kg_edges.jsonl.gz`.

## Configuring the pipeline

The main purpose of GrEBI is to aggregate [lots of datasources](https://github.com/EBISPOT/GrEBI#full-list-of-datasources) performantly: hundreds of millions of nodes and edges in an HPC environment. Since we are running locally and only loading the MONARCH KG which is much smaller than this, we will need a different configuration.

GrEBI's configurations are stored in the `dataload/configs` directory of the repository. These are divided into:

* *Datasource configs*: These configure how a specific datasource, such as the GWAS Catalog or the MONARCH KG, is loaded into GrEBI.
* *Subgraph configs*: These configure the pipeline as a whole. Each execution of the GrEBI pipeline creates a "subgraph". The GrEBI [web application](https://wwwdev.ebi.ac.uk/kg) provides a UI and API to access multiple of these subgraphs.

In this example we will be loading one subgraph consisting of one datasource (the MONARCH KG). There is already a *datasource config* for the MONARCH KG in the repository at `dataload/configs/datasource_configs/monarch.yaml`, which looks like this:

```yaml
name: MONARCH
enabled: true
ingests:
  - globs: ["dataload/00_fetch_data/monarch/monarch-kg_edges.jsonl.gz"]
    command: '
      grebi_ingest_kgx_edges
          --kgx-inject-key-prefix monarch:'
  - globs: ["dataload/00_fetch_data/monarch/monarch-kg_nodes.jsonl.gz"]
    command: '
      grebi_transform_jsonl
          --json-rename-field category:grebi:type
          --json-inject-key-prefix monarch:'
```

The `command` blocks are shell commands to which the input file will be piped (stdin) and the output file will be captured (stdout). The output file always has to be a JSONL file. In this case they use two Rust programs, `grebi_ingest_kgx_edges` and `grebi_transform_jsonl`. These programs are written in Rust so are very fast; they stream rather than loading everything into memory so can work with big files; and are part of the GrEBI pipeline and so can be used in any datasource configuration.

* `grebi_ingest_kgx_edges` transforms a JSONL file with KGX edges into the format expected by GrEBI, which is also JSONL but has a slightly different shape. The `--kgx-inject-key-prefix monarch:` option adds the prefix `monarch:` to any property names which are not already prefixed.

* `grebi_transform_jsonl` provides lots of different options to transform a JSONL file. In this case `--json-rename-field category:grebi:type` renames the `category` field of each node to `grebi:type`. The former is standard in KGX, whereas the latter is what GrEBI uses to establish labels in Neo4j. The `--json-inject-key-prefix monarch:` option adds the prefix `monarch:` to any property names which are not already prefixed.

We can also find a *subgraph config* for MONARCH



