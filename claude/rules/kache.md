---
paths:
  - "**/*.rs"
  - "**/Cargo.toml"
---

## Rust builds go through kache

`~/.cargo/config.toml` makes kache (a build cache) rustc's wrapper, and the host C/C++ compiler wrapper for build scripts. If a build fails or misbehaves in a way the cache could explain, rebuild once with `KACHE_DISABLED=1`. If kache itself won't run, use `RUSTC_WRAPPER= HOST_CC=cc HOST_CXX=c++` instead, which takes cargo off kache entirely. `RUSTC_WRAPPER=` alone still sends C/C++ code through kache.
