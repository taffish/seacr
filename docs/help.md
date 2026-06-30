seacr 1.3-r1

Purpose:
  SEACR packaged for TAFFISH. SEACR calls peaks and enriched regions from
  sparse CUT&RUN or chromatin profiling bedGraph inputs.

Usage:
  taf-seacr -- --help
  taf-seacr seacr target.bedgraph 0.01 non relaxed output
  taf-seacr seacr target.bedgraph control.bedgraph norm stringent output
  taf-seacr SEACR_1.3.sh target.bedgraph control.bedgraph non stringent output

Input fields:
  1. target bedGraph file, omitting zero-signal regions
  2. control bedGraph file, or a numeric threshold between 0 and 1
  3. norm or non
  4. relaxed or stringent
  5. output prefix

Key outputs:
  output.stringent.bed    enriched regions from stringent mode
  output.relaxed.bed      enriched regions from relaxed mode

Packaged commands:
  seacr           convenience command for SEACR_1.3.sh
  SEACR_1.3.sh    upstream shell driver
  Rscript         R runtime used by SEACR_1.3.R
  bedtools        required by upstream SEACR and useful for bedGraph prep

Input preparation:
  SEACR expects paired-end read-pair density in UCSC bedGraph format. This
  image includes bedtools, but it does not include aligners or samtools. If
  starting from BAM, prepare fragment bedGraph files before running SEACR.

Notes:
  No external database or model is required.
  Upstream SEACR has no clean version command; this app binds version by the
  v1.3 source tag and checked source checksum.
  Because taf-seacr uses standard TAFFISH command mode, positional SEACR
  arguments should be passed through an explicit command such as
  taf-seacr seacr target.bedgraph ...
  Use taf-seacr -- --help only for option-leading arguments to the default
  seacr command.

Detailed documentation:
  https://github.com/FredHutch/SEACR

Wrapper options:
  taf-seacr --help       Show this TAFFISH help.
  taf-seacr --version    Show TAFFISH wrapper version.
  taf-seacr --compile    Compile the TAFFISH wrapper.
  taf-seacr -- --help    Pass option-leading arguments to seacr.
