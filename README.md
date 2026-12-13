# W25 Flash driver

[![crates.io](https://img.shields.io/crates/v/w25.svg)](https://crates.io/crates/w25) [![Documentation](https://docs.rs/w25/badge.svg)](https://docs.rs/w25)

This is a generic async driver for the W25 flash chips from Winbond.

Supported series:
- Q
- X

More series support is welcomed!

This crate provides two APIs, an asynchronous (through the `async` feature,
enabled by default) and a blocking (through the `blocking` feature) one.

Defmt is also supported through the `defmt` feature.

4-byte addressing is supported and enabled automatically for chips larger
than 16 MB (e.g. W25[qx]256 and up), allowing the full capacity of these
chips to be addressed.

This crate is adopted from <https://github.com/tweedegolf/w25q32jv>

## TODO

- _Unreleased_: Fast read support. So far there's only support for the normal
  read, so don't use a SPI speed of > 50Mhz

## Changelog

### Unreleased

- Implements a Blocking API, when the SpiDevice implemented is the blocking
  version.
- Implements the 'Fast Read' instruction for both X and Q series that support
  it.
- Added 4-byte addressing support, automatically enabled for chips larger
  than 16 MB (e.g. W25[qx]256 and up).

### 0.8.0 2026-09-20

- dont unwrap when we can return the error - #6
- Yield in the busy loops to avoid executor starvation - #8
- *Breaking:* Await idle in constructor - #9

### 0.7.2 2026-08-14

- Fixed autodetect issue for W25[qx]512.

### 0.7.1 2026-08-11

- Added fetching JEDEC ID & constructor which autodetects the chip capacity.

### 0.7.0 2026-07-07

- Added a no-pin constructor
- *breaking*: Removed the pin error variant from the error enum

### 0.6.0 2025-07-07

- Continued from <https://github.com/tweedegolf/w25q32jv> 0.5.1
- Driver and driver struct has been renamed to W25
- Series is now a generic so the driver can support multiple series
- The capacity is now given at runtime so we don't need feature flags
