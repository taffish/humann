FROM mambaorg/micromamba:1.5.10-bookworm-slim

ARG HUMANN_VERSION=3.9

USER root
ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            bzip2 \
            ca-certificates \
            coreutils \
            curl \
            findutils \
            grep \
            gzip \
            libx11-6 \
            sed \
            tar \
            xz-utils; then \
        break; \
      fi; \
      if [ "$attempt" = "5" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

USER mambauser

ENV MAMBA_DOWNLOAD_THREADS=1
ENV MAMBA_EXTRACT_THREADS=1

RUN set -eux; \
    for attempt in 1 2 3; do \
      micromamba clean -a -y || true; \
      rm -rf /opt/conda/pkgs/*; \
      if micromamba install -y -n base \
          -c conda-forge -c bioconda \
          pip \
          "python=3.12" \
          "humann=${HUMANN_VERSION}" \
          "biom-format" \
          "matplotlib-base" \
          "samtools"; then \
        break; \
      fi; \
      if [ "$attempt" = "3" ]; then exit 1; fi; \
      sleep 10; \
    done; \
    micromamba clean -a -y

ENV PATH=/opt/conda/bin:${PATH}

USER root
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

RUN set -eux; \
    mkdir -p /opt/humann/share/doc/humann /opt/humann/share/licenses/humann /opt/humann/share/testdata; \
    micromamba list -n base > /opt/humann/share/doc/humann/conda-packages.txt; \
    python -m pip freeze > /opt/humann/share/doc/humann/pip-freeze.txt; \
    python -c 'from pathlib import Path; import humann.tools.genefamilies_genus_level as module; path = Path(module.__file__); text = path.read_text(); path.write_text(text.replace("genus_values.iteritems()", "genus_values.items()"))'; \
    python -m pip download --no-deps --no-binary :all: "humann==${HUMANN_VERSION}" -d /tmp/humann-sdist; \
    tarball="$(find /tmp/humann-sdist -maxdepth 1 -type f -name '*.tar.gz' | sed -n '1p')"; \
    mkdir -p /tmp/humann-src; \
    tar -xzf "$tarball" -C /tmp/humann-src --strip-components=1; \
    if [ -f /tmp/humann-src/LICENSE ]; then cp /tmp/humann-src/LICENSE /opt/humann/share/licenses/humann/LICENSE; fi; \
    if [ -f /tmp/humann-src/LICENSE.txt ]; then cp /tmp/humann-src/LICENSE.txt /opt/humann/share/licenses/humann/LICENSE.txt; fi; \
    { \
      printf 'upstream_name=HUMAnN\n'; \
      printf 'upstream_version=v%s\n' "${HUMANN_VERSION}"; \
      printf 'upstream_repo=https://github.com/biobakery/humann\n'; \
      printf 'upstream_tag=https://github.com/biobakery/humann/tree/v%s\n' "${HUMANN_VERSION}"; \
      printf 'runtime_source=bioconda::humann=%s\n' "${HUMANN_VERSION}"; \
      printf 'runtime_patch=humann_genefamilies_genus_level Python 3 dict.items compatibility\n'; \
      printf 'databases_bundled=false\n'; \
    } > /opt/humann/share/doc/humann/source.txt; \
    rm -rf /opt/conda/pkgs /tmp/humann-sdist /tmp/humann-src

RUN set -eux; \
    for exe in \
      bowtie2 \
      bowtie2-build \
      bowtie2-inspect \
      diamond \
      glpsol \
      humann \
      humann3 \
      humann3_databases \
      humann_barplot \
      humann_benchmark \
      humann_build_custom_database \
      humann_config \
      humann_databases \
      humann_expand_cluster \
      humann_genefamilies_genus_level \
      humann_infer_taxonomy \
      humann_join_tables \
      humann_reduce_table \
      humann_regroup_table \
      humann_rename_table \
      humann_renorm_table \
      humann_split_stratified_table \
      humann_split_table \
      humann_test \
      humann_unpack_pathways \
      metaphlan \
      python \
      python3 \
      samtools; do \
      if [ -e "/opt/conda/bin/${exe}" ]; then ln -sf "/opt/conda/bin/${exe}" "/usr/local/bin/${exe}"; fi; \
    done

RUN cat > /opt/humann/share/testdata/humann-smoke.sh <<'EOF'
#!/bin/sh
set -eu

tmp="${1:-/tmp/taf-humann-smoke-$$}"
rm -rf "$tmp"
mkdir -p "$tmp/tables" "$tmp/out" "$tmp/missing"

cat > "$tmp/tables/sampleA_genefamilies.tsv" <<'TSV'
# Gene Family	sampleA
UNMAPPED	10
UniRef90_A	30
UniRef90_A|g__Bug.s__bug	20
TSV

cat > "$tmp/tables/sampleB_genefamilies.tsv" <<'TSV'
# Gene Family	sampleB
UNMAPPED	5
UniRef90_A	15
UniRef90_A|g__Bug.s__bug	10
TSV

humann_join_tables --input "$tmp/tables" --output "$tmp/joined.tsv" --file_name genefamilies >/tmp/humann-join.log 2>&1
test -s "$tmp/joined.tsv"
grep -F "sampleA" "$tmp/joined.tsv" >/dev/null
grep -F "sampleB" "$tmp/joined.tsv" >/dev/null

humann_renorm_table --input "$tmp/joined.tsv" --output "$tmp/renorm.tsv" --units cpm >/tmp/humann-renorm.log 2>&1
test -s "$tmp/renorm.tsv"
grep -F "UNMAPPED" "$tmp/renorm.tsv" >/dev/null

humann_split_stratified_table --input "$tmp/joined.tsv" --output "$tmp/split" >/tmp/humann-split.log 2>&1
test -d "$tmp/split"
find "$tmp/split" -type f | grep -E 'stratified|unstratified' >/dev/null

humann_genefamilies_genus_level -i "$tmp/joined.tsv" -o "$tmp/genus.tsv" >/tmp/humann-genus.log 2>&1
test -s "$tmp/genus.tsv"
grep -F "# Gene Family" "$tmp/genus.tsv" >/dev/null
grep -F "UNMAPPED" "$tmp/genus.tsv" >/dev/null

cat > "$tmp/reads.fq" <<'FASTQ'
@r1
ACGTACGTACGTACGTACGTACGTACGTACGT
+
IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII
FASTQ

if humann --input "$tmp/reads.fq" --output "$tmp/out" --threads 1 --bypass-prescreen --nucleotide-database "$tmp/missing/chocophlan" --protein-database "$tmp/missing/uniref" >"$tmp/humann.stdout" 2>"$tmp/humann.stderr"; then
  echo "humann unexpectedly succeeded without required databases" >&2
  exit 1
fi
grep -Eiq "database|directory|not found|missing|error" "$tmp/humann.stdout" "$tmp/humann.stderr"

rm -rf "$tmp" /tmp/humann-join.log /tmp/humann-renorm.log /tmp/humann-split.log /tmp/humann-genus.log
EOF

RUN set -eux; \
    chmod 0755 /opt/humann/share/testdata/humann-smoke.sh; \
    python -c 'import humann, metaphlan, biom, matplotlib; print("humann-import-ok")' | grep -Fx "humann-import-ok" >/dev/null; \
    humann --version 2>&1 | grep -F "${HUMANN_VERSION}" >/dev/null; \
    humann3 --version 2>&1 | grep -F "${HUMANN_VERSION}" >/dev/null; \
    humann --help 2>&1 | grep -F -- "--input" >/dev/null; \
    humann --help 2>&1 | grep -F -- "--nucleotide-database" >/dev/null; \
    humann_databases --help 2>&1 | grep -F -- "--download" >/dev/null; \
    humann3_databases --help 2>&1 | grep -F -- "--download" >/dev/null; \
    humann_config --print 2>&1 | grep -F "database" >/dev/null; \
    humann_benchmark --help 2>&1 | grep -F "HUMAnN Benchmark" >/dev/null; \
    humann_build_custom_database --help 2>&1 | grep -F -- "--input" >/dev/null; \
    humann_expand_cluster --help 2>&1 | grep -F -- "--gene" >/dev/null; \
    humann_genefamilies_genus_level --help 2>&1 | grep -F -- "--input" >/dev/null; \
    { humann_infer_taxonomy --help 2>&1 || true; } | grep -E "utility mapping|usage|HUMAnN" >/dev/null; \
    humann_join_tables --help 2>&1 | grep -F -- "--input" >/dev/null; \
    humann_reduce_table --help 2>&1 | grep -F -- "--function" >/dev/null; \
    humann_renorm_table --help 2>&1 | grep -F -- "--units" >/dev/null; \
    humann_split_stratified_table --help 2>&1 | grep -F -- "--output" >/dev/null; \
    humann_barplot --help 2>&1 | grep -F -- "--input" >/dev/null; \
    humann_test --help 2>&1 | grep -F -- "--run-functional-tests-tools" >/dev/null; \
    metaphlan --version 2>&1 | grep -F "MetaPhlAn" >/dev/null; \
    bowtie2 --version 2>&1 | grep -F "bowtie2-align" >/dev/null; \
    diamond version 2>&1 | grep -Ei "diamond|version" >/dev/null; \
    samtools --version 2>&1 | grep -F "samtools" >/dev/null; \
    glpsol --version 2>&1 | grep -F "GLPSOL" >/dev/null; \
    /opt/humann/share/testdata/humann-smoke.sh /tmp/humann-build-smoke; \
    export LD_LIBRARY_PATH="/opt/conda/lib:${LD_LIBRARY_PATH:-}"; \
    { find /opt/conda/lib -type f -name '*.so*' -print0 | xargs -0 -r ldd > /tmp/humann-ldd.txt; } || true; \
    if grep -F "not found" /tmp/humann-ldd.txt; then exit 1; fi; \
    rm -f /tmp/humann-ldd.txt

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=humann
