# humann

`humann` packages HUMAnN for TAFFISH.

Package identity:

- name: `humann`
- command: `taf-humann`
- kind: `tool`
- version: `3.9-r1`
- license: Apache-2.0
- upstream: <https://github.com/biobakery/humann>

## What This App Packages

HUMAnN profiles microbial community metabolic potential from metagenomic or
metatranscriptomic reads. It combines taxonomic profiling, nucleotide search
against ChocoPhlAn, translated search against UniRef, and pathway reconstruction.

This TAFFISH app provides a fixed HUMAnN 3.9 runtime from Bioconda. Upstream
has 4.0 alpha tags, but the current stable package release is 3.9.

## Scope

This app supports:

- the `humann` functional profiling workflow for upstream-supported FASTQ/FASTA, SAM/BAM, alignment TSV, gene table, and BIOM inputs
- Bowtie2 nucleotide search, DIAMOND translated search, MetaPhlAn prescreening, MinPath/GLPK pathway reconstruction, and SAMtools-backed BAM input support
- official HUMAnN utility commands including database configuration, table join/split/renormalization/regrouping/renaming, pathway unpacking, and plotting helpers

This app does not:

- include production ChocoPhlAn, UniRef, MetaCyc, utility mapping, or MetaPhlAn databases inside the image
- download databases during wrapper startup or smoke tests
- replace quality control, host depletion, read preprocessing, or full metagenomics workflow orchestration
- claim scientific validation from the tiny smoke data

## Container Contents

- `humann`: default upstream command
- `humann_config`, `humann_databases`: configuration and database download helpers
- `humann_join_tables`, `humann_renorm_table`, `humann_split_table`, `humann_split_stratified_table`: common table utilities
- `humann_reduce_table`, `humann_regroup_table`, `humann_rename_table`, `humann_unpack_pathways`, `humann_barplot`: downstream interpretation and plotting helpers
- `humann_build_custom_database`, `humann_genefamilies_genus_level`, `humann_expand_cluster`, `humann_infer_taxonomy`: advanced HUMAnN helper scripts
- `humann_benchmark`, `humann_test`, `humann3`, `humann3_databases`: upstream testing/benchmarking tools and legacy HUMAnN 3 aliases
- `metaphlan`, `bowtie2`, `diamond`, `samtools`, `glpsol`: key runtime dependencies used by the HUMAnN workflow

The image stores package inventories under `/opt/humann/share/doc/humann/`.
It also applies a minimal Python 3 compatibility patch to
`humann_genefamilies_genus_level`, replacing an obsolete `dict.iteritems()`
call with `dict.items()`.

## Databases

Production HUMAnN databases are external resources. Keep them in a project or
site-managed directory and pass paths explicitly:

```sh
mkdir -p humann-db

taf-humann humann_databases --download chocophlan full "$PWD/humann-db"
taf-humann humann_databases --download uniref uniref90_diamond "$PWD/humann-db"
taf-humann humann_databases --download utility_mapping full "$PWD/humann-db"
```

For a run, point HUMAnN at the relevant database directories:

```sh
taf-humann reads.fastq.gz \
  --input-format fastq.gz \
  --output humann-out \
  --nucleotide-database "$PWD/humann-db/chocophlan" \
  --protein-database "$PWD/humann-db/uniref" \
  --threads 8
```

Database download requires network access, disk space, and time. Normal analysis
can run offline after compatible databases are present and visible to the
selected container backend.

HUMAnN can also persist database locations in its config using `humann_config`,
but explicit `--nucleotide-database` and `--protein-database` arguments are
recommended for reproducible TAFFISH runs.

## Usage

Access default upstream help:

```sh
taf-humann -- --help
```

Run with explicit databases:

```sh
taf-humann reads.fastq.gz \
  --input-format fastq.gz \
  --output humann-out \
  --nucleotide-database "$PWD/humann-db/chocophlan" \
  --protein-database "$PWD/humann-db/uniref" \
  --threads 8
```

Run a table utility:

```sh
taf-humann humann_join_tables --input humann-out --output joined.tsv --file_name genefamilies
taf-humann humann_renorm_table --input joined.tsv --output joined-cpm.tsv --units cpm
```

Inspect or download databases:

```sh
taf-humann humann_config --print
taf-humann humann_databases --help
```

## Command Mode

TAFFISH tool apps support automatic command mode. For non-option leading
commands, `taf-humann humann_join_tables ...` runs that executable inside the
same container.

Use `taf-humann -- --help` or `taf-humann -- --version` when passing
option-leading arguments to the default `humann` command.

## Inputs

| Input | Meaning | Notes |
| --- | --- | --- |
| FASTQ/FASTA reads | metagenomic or metatranscriptomic reads | HUMAnN can infer format or accept `--input-format` |
| SAM/BAM | nucleotide or translated alignment inputs | BAM support requires SAMtools, included here |
| blast-like TSV | translated alignment input | starts after earlier alignment steps |
| gene table / BIOM | already quantified feature table | useful for utility and downstream paths |
| database directories | ChocoPhlAn and UniRef resources | external to the image, passed by CLI or config |

## Outputs

Primary HUMAnN outputs include gene-family abundance, pathway abundance,
pathway coverage, reaction-level output, a MetaPhlAn profile, logs, and optional
intermediate alignment files. Utility outputs include joined, regrouped,
renormalized, renamed, split, or plotted tables.

## Platform and Resources

This package declares `linux/amd64` because the current Bioconda recipe does
not advertise additional platforms for `humann`. On Apple Silicon or other
arm64 hosts, Docker/Podman can run it through amd64 emulation.

Production runs can need substantial memory, CPU, disk, and database storage.
Upstream documentation recommends at least 16 GB memory and enough disk for the
sequence databases. Full UniRef and ChocoPhlAn databases should be managed
outside the image.

## Boundaries

The smoke test verifies the packaged runtime, helper commands, key native
dependencies, table utility functionality, and a controlled missing-database
failure. It intentionally avoids database downloads and does not validate
biological accuracy on real communities.

`humann_infer_taxonomy` depends on HUMAnN utility mapping files, so the command
is packaged and documented but production use requires downloading the external
utility mapping database first.

HUMAnN database licenses and upstream data terms are separate from this TAFFISH
app. Review the upstream database documentation before redistributing downloaded
database bundles.

## Troubleshooting

- If HUMAnN reports missing databases, download them with `humann_databases` or pass the correct existing paths with `--nucleotide-database` and `--protein-database`.
- If a database path is a symlink, make sure the target path is visible to Docker, Podman, or Apptainer.
- If an old tutorial relies on global config, prefer explicit database arguments for reproducible TAFFISH commands.
- If a table utility fails, inspect its upstream help with `taf-humann humann_renorm_table --help` or the relevant helper command.

## Testing

The smoke test covers:

- HUMAnN Python imports and runtime version
- `humann --version`, `humann --help`, `humann_config`, and `humann_databases`
- official table helper help surfaces
- Bowtie2, DIAMOND, MetaPhlAn, SAMtools, GLPK, Python, and plotting runtime availability
- small offline table join, renormalization, stratified split, and genus-level gene-family paths
- a controlled missing-database failure for the main workflow

It does not replace full scientific validation with production databases.

## License and Citation

TAFFISH app packaging: Apache-2.0.

Upstream HUMAnN is MIT-licensed. Cite upstream HUMAnN/bioBakery according to
the official documentation:

- <https://doi.org/10.7554/eLife.65088>
