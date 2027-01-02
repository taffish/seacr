# SEACR

SEACR calls enrichment peaks from bedGraph tracks for CUT&RUN and related sparse chromatin profiles.

SEACR is developed by the [SEACR project](https://github.com/FredHutch/SEACR). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `seacr` · `1.3-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/seacr/1.3-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/seacr) and [GHCR](https://github.com/taffish/seacr/pkgs/container/seacr).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

SEACR 1.3 provides `seacr` as an alias for `SEACR_1.3.sh`, with the companion `SEACR_1.3.R` script for threshold calculations. It expects prepared fragment-level bedGraph input. Aligners and SAMtools are separate.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install seacr 1.3-r1
```

## Quick Start

Supply `target.bedgraph` with nonzero signal intervals. Reserve prefix `output`.

```sh
taf-seacr-v1.3-r1 seacr target.bedgraph 0.01 non relaxed output
```

Read the intervals in `output.relaxed.bed`.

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

### TAFFISH help

```sh
taf-seacr-v1.3-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/seacr/1.3-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Input Preparation

SEACR expects UCSC bedGraph files representing density across paired-end read
pairs, not individual reads. The upstream README recommends generating fragment
bedGraph files from paired-end BAMs with `bedtools bamtobed -bedpe`, filtering
proper pairs, converting to BED3 fragments, and running `bedtools genomecov -bg`.

This image includes `bedtools`, but it intentionally does not include aligners
or `samtools`. Prepare sorted/aligned BAMs and any sample-specific references
outside this app or with other TAFFISH apps.

## Technical Details

Release: [v1.3-r1](https://github.com/taffish/seacr/tree/v1.3-r1) · [Package manifest](https://github.com/taffish/seacr/blob/10fd093c1e4e51123062a7686eb7ac90874c66fb/taffish.toml) · Image: `ghcr.io/taffish/seacr:1.3-r1`

<details>
<summary>Package overview</summary>

TAFFISH tool app for [SEACR](https://github.com/FredHutch/SEACR), Sparse
Enrichment Analysis for CUT&RUN and related sparse chromatin profiling data.

</details>

<details>
<summary>Package Identity</summary>

- TAFFISH app: `seacr`
- Command: `taf-seacr`
- Version: `1.3-r1`
- Upstream: `FredHutch/SEACR` `v1.3`
- TAFFISH app license: Apache-2.0
- Upstream license: GPL-2.0

</details>

<details>
<summary>What Is Included</summary>

- `seacr`, a convenience command for the upstream `SEACR_1.3.sh` script.
- `SEACR_1.3.sh` and `SEACR_1.3.R` from the upstream `v1.3` source tag.
- `Rscript` / base R runtime for threshold calculation.
- `bedtools`, required by upstream SEACR and useful when preparing bedGraph
  inputs.
- Upstream README and GPL-2.0 license under `/opt/seacr/share/`.

</details>

<details>
<summary>What Is Not Included</summary>

- No aligner, `samtools`, genome index, or workflow for BAM-to-bedGraph
  conversion is bundled.
- No external database, model, or reference package is required.
- No SEACR web server is included; this is the command-line runtime.

</details>

<details>
<summary>Runtime And Version Notes</summary>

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

</details>

<details>
<summary>Boundaries</summary>

Smoke tests use small synthetic bedGraph files and do not replace scientific
validation on production CUT&RUN or CUT&Tag datasets. Numeric-threshold and
control-bedGraph modes are both exercised, while production-scale comparison
and BAM preparation stay outside the index test.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-2.0.

### Citation

If SEACR is useful in your research, cite:

Meers MP, Tenenbaum D, Henikoff S. Peak calling by Sparse Enrichment Analysis
for CUT&RUN chromatin profiling. Epigenetics Chromatin. 2019;12:42.
https://doi.org/10.1186/s13072-019-0287-4

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
