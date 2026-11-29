# -*- mode: dockerfile; coding: utf-8 -*-
FROM rust:trixie AS build
RUN apt-get update && apt-get install -y \
  git ca-certificates make build-essential clang libclang-dev cmake pkg-config \
  autoconf automake libtool rsync zlib1g-dev \
  && rm -rf /var/lib/apt/lists/*
ENV RUSTUP_TOOLCHAIN=nightly-2026-10-27
WORKDIR /build
RUN git clone https://github.com/playX18/capyscheme.git --depth=1 --branch=v3.1.0
WORKDIR /build/capyscheme
RUN make -j"$(nproc)" PREFIX=/usr/other install

FROM debian:trixie-slim
RUN apt-get update && apt-get install -y binutils \
  && rm -rf /var/lib/apt/lists/*
COPY --from=build /usr/other/ /usr/other/
ENV PATH=/usr/other/bin:${PATH}
COPY scheme-banner /usr/local/bin/
COPY scheme-r7rs /usr/local/bin/
CMD ["scheme-banner"]
