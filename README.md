# TranslateLocally — Installation Manual for Ubuntu 24.04 LTS

## Overview

TranslateLocally is a fast, privacy-preserving machine translation tool that runs entirely on your local machine. No official package exists for Ubuntu 24.04 (Noble). The `.deb` binaries distributed for Ubuntu 20.04 fail due to missing dependencies (`libpcre++-dev` was dropped from Noble). Installation requires building from source.

---

## Prerequisites

Verify your Ubuntu version before proceeding:

```bash
lsb_release -a
```

Expected output: `Release: 24.04`

---

## Step 1 — Install build dependencies

```bash
sudo apt install -y \
  cmake git build-essential \
  libpcre2-dev \
  libarchive-dev \
  libprotobuf-dev protobuf-compiler \
  qt6-base-dev qt6-svg-dev qt6-tools-dev qt6-tools-dev-tools \
  libssl-dev \
  libopenblas-dev
```

> **Note:** `libopenblas-dev` is required. Without it, cmake will find no BLAS backend and the binary will crash (core dump) at runtime when attempting translation.

---

## Step 2 — Clone the repository

```bash
git clone https://github.com/XapaJIaMnu/translateLocally.git
cd translateLocally
git submodule update --init --recursive
```

---

## Step 3 — Build

```bash
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
```

Verify that cmake output contains:

```
-- Checking for [openblas] -- libraries found
-- CBLAS library found: /usr/lib/x86_64-linux-gnu/libopenblas.a
```

If OpenBLAS is not detected, stop and re-check Step 1.

Then compile:

```bash
make -j$(nproc)
```

This takes several minutes. The full marian and bergamot-translator backends are compiled from source.

---

## Step 4 — Install

```bash
sudo make install
```

The binary is installed to `/usr/local/bin/translateLocally`.

---

## Step 5 — Verify

```bash
translateLocally --version
```

---

## Step 6 — Download a language model

List all available models:

```bash
translateLocally -a
```

The full model catalogue is also available at: https://translatelocally.com/models

Download a model (example: German→English tiny):

```bash
translateLocally -d de-en-tiny
```

---

## Step 7 — Translate

```bash
# From stdin
echo "Hallo wie bist du?" | translateLocally -m de-en-tiny

# From a file
translateLocally -m de-en-tiny -i input.txt -o output.txt
```

---

## Known issues

### broadcom-sta-dkms build failure

During `apt install` runs you may see repeated errors of the form:

```
Error! Bad return status for module build on kernel: 6.17.0-22-generic (x86_64)
dkms autoinstall on 6.17.0-22-generic/x86_64 failed for broadcom-sta(10)
```

This is a pre-existing Broadcom WiFi driver incompatibility with kernel 6.17 and is **unrelated to TranslateLocally**. It does not affect the build or runtime of TranslateLocally. It should be addressed separately.

### No AVX512 / no MKL

The cmake output will warn that MKL (Intel Math Kernel Library) was not found and that AVX512 is not available. This is expected on most consumer hardware. OpenBLAS is used as the BLAS backend instead. Translation will work correctly but may be slower than on systems with MKL or AVX512.

---

## Summary of what does NOT work on Ubuntu 24.04

| Approach | Result |
|---|---|
| `translateLocally-Ubuntu-20.04.compat.deb` | Fails — `libpcre++-dev` not in Noble repos |
| `apt install -f` to fix deps | Removes the package instead |
| Build from source without OpenBLAS | Builds but crashes at runtime (core dump) |
| **Build from source with OpenBLAS** | **Works** |
