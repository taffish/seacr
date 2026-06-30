FROM debian:12-slim AS source

ARG DEBIAN_FRONTEND=noninteractive
ARG SEACR_VERSION=1.3
ARG SEACR_SHA256=da51d49bacfcfd7d37b9a151534dc7c0c8be5e2a5a1c9dc3157320bfc7385400

RUN apt-get -o Acquire::Retries=5 update && apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
    ca-certificates \
    curl \
    tar \
  && rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/seacr-build

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      -o seacr.tar.gz "https://github.com/FredHutch/SEACR/archive/refs/tags/v${SEACR_VERSION}.tar.gz"; \
    echo "${SEACR_SHA256}  seacr.tar.gz" | sha256sum -c -; \
    mkdir src; \
    tar -xzf seacr.tar.gz -C src --strip-components=1; \
    install -Dm0755 src/SEACR_1.3.sh /opt/seacr/bin/SEACR_1.3.sh; \
    install -Dm0644 src/SEACR_1.3.R /opt/seacr/bin/SEACR_1.3.R; \
    install -Dm0644 src/README.md /opt/seacr/share/doc/seacr/README.md; \
    install -Dm0644 src/LICENSE /opt/seacr/share/licenses/seacr/LICENSE; \
    { \
        echo "SEACR ${SEACR_VERSION}"; \
        echo "source=https://github.com/FredHutch/SEACR/archive/refs/tags/v${SEACR_VERSION}.tar.gz"; \
        echo "source_sha256=${SEACR_SHA256}"; \
        echo "upstream_commit=5a0efe59f06fb17cf9d34d415bb0c1a1f7a77a3c"; \
        echo "runtime=bash, Rscript, bedtools, coreutils"; \
        echo "upstream_license=GPL-2.0"; \
    } > /opt/seacr/share/doc/seacr/source.txt

FROM debian:12-slim

LABEL org.opencontainers.image.title="seacr" \
      org.opencontainers.image.description="TAFFISH wrapper for SEACR sparse enrichment peak calling" \
      org.opencontainers.image.source="https://github.com/FredHutch/SEACR" \
      org.opencontainers.image.licenses="Apache-2.0"

ARG DEBIAN_FRONTEND=noninteractive
ARG SEACR_VERSION=1.3
ENV TAFFISH_ENV=TAFFISH \
    TAFFISH_NAME=seacr \
    TAFFISH_VERSION=${SEACR_VERSION} \
    TAFFISH_RELEASE=1

RUN apt-get -o Acquire::Retries=5 update && apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
    bash \
    bedtools \
    coreutils \
    gawk \
    grep \
    r-base-core \
    sed \
  && rm -rf /var/lib/apt/lists/*

COPY --from=source /opt/seacr /opt/seacr

RUN set -eux; \
    ln -s /opt/seacr/bin/SEACR_1.3.sh /usr/local/bin/SEACR_1.3.sh; \
    ln -s /opt/seacr/bin/SEACR_1.3.R /usr/local/bin/SEACR_1.3.R; \
    ln -s /opt/seacr/bin/SEACR_1.3.sh /usr/local/bin/seacr; \
    grep -F "source_sha256=da51d49bacfcfd7d37b9a151534dc7c0c8be5e2a5a1c9dc3157320bfc7385400" /opt/seacr/share/doc/seacr/source.txt >/dev/null; \
    { seacr --help 2>&1 || true; } | grep -F "Sparse Enrichment Analysis" >/dev/null; \
    { Rscript /usr/local/bin/SEACR_1.3.R --help 2>&1 || true; } | grep -F "Calculate area under the curve threshold" >/dev/null; \
    Rscript -e 'x <- density(c(1,2,3,4,5)); stopifnot(length(x$x) > 0); cat("r-runtime-ok\n")' | grep -F "r-runtime-ok" >/dev/null; \
    bedtools --version 2>&1 | grep -F "bedtools" >/dev/null; \
    tmp=/tmp/taf-seacr-build-check; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    cd "$tmp"; \
    i=1; \
    while [ "$i" -le 25 ]; do \
      start=$((i * 20)); \
      end=$((start + 10)); \
      printf 'chr1\t%s\t%s\t%s\n' "$start" "$end" "$i"; \
      i=$((i + 1)); \
    done > target.bedgraph; \
    seacr target.bedgraph 0.25 non stringent smoke > run.log 2>&1; \
    test -s smoke.stringent.bed; \
    grep -F "chr1" smoke.stringent.bed >/dev/null; \
    grep -F "Done:" run.log >/dev/null; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    cd "$tmp"; \
    f=1; \
    while [ "$f" -le 60 ]; do \
      base=$((f * 100)); \
      if [ "$f" -gt 40 ]; then tv=60; else tv=$(( (f % 8) + 3 )); fi; \
      cv=$(( (f % 5) + 1 )); \
      b=0; \
      while [ "$b" -lt 3 ]; do \
        start=$((base + b * 10)); \
        end=$((start + 10)); \
        printf 'chr1\t%s\t%s\t%s\n' "$start" "$end" "$tv" >> target.bedgraph; \
        printf 'chr1\t%s\t%s\t%s\n' "$start" "$end" "$cv" >> control.bedgraph; \
        b=$((b + 1)); \
      done; \
      f=$((f + 1)); \
    done; \
    seacr target.bedgraph control.bedgraph non stringent ctrl > run.log 2>&1; \
    test -s ctrl.stringent.bed; \
    grep -F "chr1" ctrl.stringent.bed >/dev/null; \
    grep -F "Done:" run.log >/dev/null; \
    rm -rf "$tmp"

WORKDIR /work
