Welcome to the ZIPBOM wiki!
ZipBomb — CLI Zip Bomb Generator for Authorized Security Testing

Generate zip bombs in three modes for testing compression limits, 
AV/upload scanners, and sandbox boundaries.

> **Authorized use only.** This tool is intended for penetration testers,
> security researchers, and blue-team engineers testing their own systems
> or systems they are explicitly authorized to assess.

## Features

- **No-overlap mode:** Classic recursive nesting (exponential growth)
- **Overlap mode:** Non-recursive file overlapping (linear growth, ~1032:1 per file)
- **Quoted-overlap mode:** DEFLATE block quoting (quadratic growth, up to 98M:1 ratio with Zip64)

## Quick Start

```bash
python3 zipbomb.py --mode overlap -N 10 -R 10240 -o test.zip
unzip -l test.zip