# Running GrEBI yourself

The GrEBI pipeline runs periodically at EBI to produce two outputs: [(1) materialised query results](https://github.com/EBISPOT/GrEBI#1-materialised-queries) you can download as CSV files, and [(2) database exports](https://github.com/EBISPOT/GrEBI#2-database-exports) of Neo4j and Solr databases you can download and query yourself. These outputs are available [publicly on the EBI FTP server](https://ftp.ebi.ac.uk/pub/databases/spot/kg/).

This article **"Running GrEBI yourself"** is provided the event that you would like to run the GrEBI pipeline yourself, for example to create graphs from your own data, or to customise how the pipeline works. It describes how to load the latest version of the [MONARCH Initiative KG](https://monarch-initiative.github.io/monarch-ingest/Sources/) to generate and query Neo4j and Solr databases.

## Prerequisites

* Docker
* 64 GB RAM

## Cloning the Repo

    git clone
 https://github.com/EBISPOT/grebi.git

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

In this example we will be loading one subgraph consisting of one datasource (the MONARCH KG).

### Datasource config

There is already a *datasource config* for the MONARCH KG in the repository at `dataload/configs/datasource_configs/monarch.yaml`, which looks like this:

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

### Subgraph config

We can also find a ready-made *subgraph config* in `dataload/configs/subgraph_configs/monarch.json`. This is configured to load only the above `monarch.yaml` as a datasource. It also contains lots more configuration, including:

* `identifier_props[]` - Which properties should be considered identifiers? For example, `dcterms:identifier` and `skos:exactMatch` are both properties which assert an identifier for an entity. Entities with the same identifier become part of the same clique, and each clique is a single graph node in GrEBI's databases.

* `additional_equivalence_groups[]` - In addition to those that share identifiers, which further groups of entities should be considered to be equivalent and therefore merged into the same clique? This is mostly used to inject equivalences for metadata properties like names and descriptions where we probably don't need more than one way to express them in the KG.

* `exclude_props[]` - Which properties should be excluded from the KG completely? This can be used to exclude large values or to break overly connected edges.

* `exclude_self_referential_edges[]` - Which properties should be excluded from forming self-references? GrEBI automatically creates edges for properties where a property value is the ID of a node, but this is not always helpful when the property points to the node itself (for example: all identifier properties, which are excluded automatically based on `identifier_props`).

We don't need to change any of these for our example, but the subgraph config file is helpful as it contains the instructions for all of the "magic" which is performed by the pipeline.

## Kicking it off

There is a script provided to run the pipeline locally with consumer hardware requirements (64 GB RAM). This script will run Nextflow in Docker (to avoid dependencies on Nextflow/Java or specific versions of them), and Nextflow will in turn start each stage of the pipeline in the same Docker engine using the [GrEBI dataload](https://github.com/EBISPOT/GrEBI/pkgs/container/grebi_dataload) image which contains everything needed by the pipeline.

To run the script first set the `GREBI_SUBGRAPH` environment variable to `monarch`, which will cause the subgraph configuration to be loaded from `dataload/configs/subgraph_configs/monarch.json`. (There is no other special meaning to "monarch" in this context, so you can create more subgraph configs as required). Then run the script.

    export GREBI_SUBGRAPH=monarch
    ./dataload/scripts/dataload_local.sh

If it's working, you should see something like this:

```
executor >  local (5)
[ee/aa0bb0] ingest (1)                     | 2 of 2 ✔
[94/5d6f28] build_equiv_groups             | 1 of 1 ✔
[92/b71473] assign_ids (1)                 | 1 of 2
[-        ] merge_ingests                  -
[-        ] index                          -
[-        ] link                           -
[-        ] merge_graph_metadata_jsons     -
[-        ] create_compressed_blobs        -
[-        ] create_sqlite                  -
[-        ] prepare_neo                    -
[-        ] create_neo_ids_csv             -
[-        ] create_neo                     -
[-        ] run_materialised_queries       -
[-        ] results_to_csv                 -
[-        ] link_results                   -
[-        ] add…etadatas_to_graph_metadata -
[-        ] prepare_solr                   -
[-        ] create_solr_nodes_core         -
[-        ] create_solr_edges_core         -
[-        ] create_solr_autocomplete_core  -
Plus 3 more processes waiting for tasks…
```
