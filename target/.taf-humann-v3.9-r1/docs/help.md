humann 3.9-r1

Purpose:
  Microbial community functional profiling from metagenomic or
  metatranscriptomic reads with HUMAnN.

Usage:
  taf-humann -- --help
  taf-humann reads.fastq.gz --input-format fastq.gz --output humann-out \
    --nucleotide-database DB/chocophlan --protein-database DB/uniref
  taf-humann humann_databases --download chocophlan full DB
  taf-humann humann_join_tables --input humann-out --output joined.tsv \
    --file_name genefamilies

Databases:
  Production ChocoPhlAn, UniRef, utility mapping, MetaCyc, and MetaPhlAn
  databases are not bundled in the image. Download or reuse local databases,
  then pass paths explicitly.

  mkdir -p humann-db
  taf-humann humann_databases --download chocophlan full "$PWD/humann-db"
  taf-humann humann_databases --download uniref uniref90_diamond "$PWD/humann-db"
  taf-humann humann_databases --download utility_mapping full "$PWD/humann-db"

  Recommended run:
    taf-humann reads.fastq.gz --input-format fastq.gz --output humann-out \
      --nucleotide-database "$PWD/humann-db/chocophlan" \
      --protein-database "$PWD/humann-db/uniref" --threads 8

Table utilities:
  taf-humann humann_join_tables --input humann-out --output joined.tsv \
    --file_name genefamilies
  taf-humann humann_renorm_table --input joined.tsv \
    --output joined-cpm.tsv --units cpm

Packaged commands:
  humann                         Default functional profiling workflow.
  humann_config                  Print or update HUMAnN config.
  humann_databases               Download/register upstream database bundles.
  humann_join_tables             Join per-sample output tables.
  humann_reduce_table            Collapse or summarize tables.
  humann_renorm_table            Renormalize abundance tables.
  humann_split_table             Split merged tables by sample.
  humann_split_stratified_table  Split stratified and unstratified features.
  humann_regroup_table           Regroup features with mapping files.
  humann_rename_table            Attach feature names.
  humann_unpack_pathways         Expand pathways into contributing genes.
  humann_barplot                 Plot HUMAnN tables.
  humann_build_custom_database   Build custom nucleotide/protein databases.
  humann_genefamilies_genus_level
                                 Create genus-level gene-family summaries.
  humann_expand_cluster          Expand clustered UniRef table features.
  humann_infer_taxonomy          Infer taxonomy; needs utility mappings.
  humann3, humann3_databases     Upstream HUMAnN 3 compatibility aliases.

Upstream help and version:
  taf-humann -- --help
  taf-humann -- --version

Inputs:
  FASTQ/FASTA reads     Quality-controlled metagenomic/metatranscriptomic reads.
  SAM/BAM               Alignment inputs supported by upstream HUMAnN.
  blast-like TSV        Translated alignment input.
  gene/BIOM tables      Downstream table utility inputs.
  database directories  External ChocoPhlAn and UniRef resources.

Key outputs:
  genefamilies.tsv      Gene-family abundance table.
  pathabundance.tsv     Pathway abundance table.
  pathcoverage.tsv      Pathway coverage table.
  metaphlan profile     Taxonomic profile produced or reused by HUMAnN.

Platform and resources:
  This app is linux/amd64 only. On arm64 hosts, Docker/Podman use amd64
  emulation. Production runs can require substantial CPU, memory, disk, and
  database storage.

Boundaries:
  The image contains the HUMAnN runtime, not production databases.
  Smoke tests stay offline and do not validate biological accuracy.
  Database downloads require network access when humann_databases is run.

Detailed documentation:
  https://github.com/biobakery/humann

Wrapper options:
  taf-humann --help       Show this TAFFISH help.
  taf-humann --version    Show TAFFISH wrapper version.
  taf-humann --compile    Compile the TAFFISH wrapper.
  taf-humann -- --help    Pass option-leading arguments to the default command.
