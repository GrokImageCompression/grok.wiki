# Welcome to the Grok wiki!

[Grok](https://github.com/GrokImageCompression/grok) is an open-source JPEG 2000 codec licensed under AGPL v3.

## Features

- **High Throughput JPEG 2000 (HTJ2K)** — Part 15 support
- **Random-access sub-image decoding** — TLM + PLT markers
- **Cloud storage** — Read JPEG 2000 files directly from AWS S3, Azure Blob, Google Cloud Storage, and Azure Data Lake via `/vsis3/`, `/vsiaz/`, `/vsigs/`, `/vsiadls/` paths
- **Async/swath-based decompression** — Used by the [JP2Grok GDAL driver](https://github.com/GrokImageCompression/gdal) for streaming large images
- **ICC color profiles, XML/IPTC/XMP/EXIF metadata**
- **Transcode API** — Rewrite JP2 metadata boxes and inject TLM/PLT/SOP/EPH markers, truncate layers, strip resolutions, reorder progression — without full decompression
- **Color spaces** — Monochrome, sRGB, palette, YCC, extended YCC, CIELab, CMYK
- **1–16 bit precision**
- **MJ2 (Motion JPEG 2000)** — Multi-frame compress and decompress for `.mj2` containers, with per-sample C API
- **I/O formats** — JPEG, PNG, BMP, TIFF, RAW, PNM, PAM, PGX, MJ2
- **Language bindings** — Python, C#, Java (SWIG), Rust (bindgen)
- **Platforms** — Linux (x86-64/AArch64), Windows, macOS, WebAssembly

## Performance

Benchmark results (16 threads, GDAL release build, Fedora 42):

| Workflow                     | Grok (JP2Grok) | Kakadu (JP2KAK) | OpenJPEG     |
|------------------------------|----------------|------------------|--------------|
| Spot 6 (Network Storage)    | 35.17 s        | 344 s            | 85 s         |
| Spot 6 (Local Storage)      | 26.92 s        | 30.57 s          | 52.09 s      |
| Pleiades (Region)           | 0.74 s         | 1.41 s           | 4.28 s       |

## Testing

- 2,000+ unit tests
- Continuous fuzzing via [OSS-Fuzz](https://issues.oss-fuzz.com/issues?q=proj:grok)

## Documentation

### Command-Line Tools
1. [grk_decompress](01.-grk_decompress) — Decompress JPEG 2000 to other formats
2. [grk_compress](02.-grk_compress) — Compress images to JPEG 2000
3. [grk_dump](03.-grk_dump) — Inspect JPEG 2000 file headers

### Guides
4. [Cloud Storage / S3 Support](04.-Cloud-Storage) — AWS S3, Azure, GCS, ADLS, HTTP

5. [Environment Variables](05.-Environment-Variables) — GRK_DEBUG, cloud config, and more
6. [Language Bindings](06.-Language-Bindings) — Python, C#, Java, Rust
7. [GDAL Integration](07.-GDAL-Integration) — JP2Grok driver
8. [Async Decompression API](08.-Async-Decompression-API) — Swath-based tile retrieval for library users
9. [MJ2 (Motion JPEG 2000)](09.-MJ2-(Motion-JPEG-2000)) — Multi-frame compress/decompress CLI and C API

### Reference
10. [Additional Test Images](10.-Additional-Test-Images)
11. [Gigapixel Test Images](11.-Gigapixel-Test-Images)
12. [JPEG 2000 Standard and Related Documents](12.-JPEG-2000-Standard-and-Related-Documents)
13. [Transcode API](13.-Transcode-API) — Rewrite JP2 boxes and codestream (TLM/PLT/SOP/EPH/layer/resolution/progression)

## Quick Build

```
git clone --recursive https://github.com/GrokImageCompression/grok.git
cd grok
cmake -B build
cmake --build build --parallel
```

See [INSTALL.md](https://github.com/GrokImageCompression/grok/blob/master/INSTALL.md) for full build instructions including WebAssembly and platform-specific details.

## Links

- [GitHub Repository](https://github.com/GrokImageCompression/grok)
- [Installation Guide](https://github.com/GrokImageCompression/grok/blob/master/INSTALL.md)
- [Issue Tracker](https://github.com/GrokImageCompression/grok/issues)
