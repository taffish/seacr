# seacr

TAFFISH tool app for [SEACR](https://github.com/FredHutch/SEACR), Sparse
Enrichment Analysis for CUT&RUN and related sparse chromatin profiling data.

## Package Identity

- TAFFISH app: `seacr`
- Command: `taf-seacr`
- Version: `1.3-r1`
- Upstream: `FredHutch/SEACR` `v1.3`
- TAFFISH app license: Apache-2.0
- Upstream license: GPL-2.0

## What Is Included

- `seacr`, a convenience command for the upstream `SEACR_1.3.sh` script.
- `SEACR_1.3.sh` and `SEACR_1.3.R` from the upstream `v1.3` source tag.
- `Rscript` / base R runtime for threshold calculation.
- `bedtools`, required by upstream SEACR and useful when preparing bedGraph
  inputs.
- Upstream README and GPL-2.0 license under `/opt/seacr/share/`.

## What Is Not Included

- No aligner, `samtools`, genome index, or workflow for BAM-to-bedGraph
  conversion is bundled.
- No external database, model, or reference package is required.
- No SEACR web server is included; this is the command-line runtime.

## Usage

Because this is a normal TAFFISH tool app with automatic command mode, SEACR's
positional arguments should be passed through an explicit packaged command:

```bash
taf-seacr seacr target.bedgraph 0.01 non relaxed output
taf-seacr seacr target.bedgraph control.bedgraph norm stringent output
taf-seacr SEACR_1.3.sh target.bedgraph control.bedgraph non stringent output
```

Use `taf-seacr -- --help` only when passing option-leading arguments to the
default `seacr` command. For normal positional SEACR runs, `taf-seacr seacr ...`
is the recommended form.

Output files follow upstream naming:

```text
output.stringent.bed
output.relaxed.bed
```

## Input Preparation

SEACR expects UCSC bedGraph files representing density across paired-end read
pairs, not individual reads. The upstream README recommends generating fragment
bedGraph files from paired-end BAMs with `bedtools bamtobed -bedpe`, filtering
proper pairs, converting to BED3 fragments, and running `bedtools genomecov -bg`.

This image includes `bedtools`, but it intentionally does not include aligners
or `samtools`. Prepare sorted/aligned BAMs and any sample-specific references
outside this app or with other TAFFISH apps.

## Runtime And Version Notes

Upstream SEACR does not provide a clean version command. This package binds the
runtime to the upstream `v1.3` source tarball and verifies:

- source SHA256:
  `da51d49bacfcfd7d37b9a151534dc7c0c8be5e2a5a1c9dc3157320bfc7385400`
- the installed shell/R scripts
- R runtime functionality
- bedtools availability
- a minimal numeric-threshold bedGraph peak-calling path
- a minimal control-bedGraph peak-calling path

The installed source record is available at:

```text
/opt/seacr/share/doc/seacr/source.txt
```

## Citation

If SEACR is useful in your research, cite:

Meers MP, Tenenbaum D, Henikoff S. Peak calling by Sparse Enrichment Analysis
for CUT&RUN chromatin profiling. Epigenetics Chromatin. 2019;12:42.
https://doi.org/10.1186/s13072-019-0287-4

## Boundaries

Smoke tests use small synthetic bedGraph files and do not replace scientific
validation on production CUT&RUN or CUT&Tag datasets. Numeric-threshold and
control-bedGraph modes are both exercised, while production-scale comparison
and BAM preparation stay outside the index test.
