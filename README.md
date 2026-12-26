# bpdf

A zero-dependency, ultra-fast, single-binary **PDF to Markdown** converter and library written in **Pure Blood** (`anomalyco/blood`).

- **Zero external dependencies** — uses only Blood's standard library (`std`).
- **Zero `unsafe` blocks** — memory-safe ownership checked at compile time.
- **Single native binary** — compiles to ~603 KB on macOS arm64.
- **Structured output** — Markdown for humans, RFC 8259 JSON for AI agents and pipelines.

## Features

- **PDF Parsing (`src/parser.blood`)**
  - Classic `xref` tables with `/Prev` chains and PDF 1.5+ cross-reference streams (`/Type /XRef`) and object streams (`/Type /ObjStm`).
  - Fallback linear object scanner for slightly malformed PDFs.
  - Zero-copy stream offset references (embedded image payloads are never copied).
  - Clear errors for encrypted (`/Encrypt`) and image-only/scanned PDFs.
- **Stream Decompression (`src/deflate.blood`)**
  - `/FlateDecode` (RFC 1950 zlib via `std.compress.deflate`, with raw RFC 1951 fallback and trailing-whitespace tolerance).
  - PNG predictors (10–15: None, Sub, Up, Average, Paeth) and TIFF predictor 2.
  - `/ASCIIHexDecode` and `/ASCII85Decode` support.
- **Text Extraction & Encodings (`src/text_extractor.blood`)**
  - `BT ... ET` text objects, `Tj`, `TJ`, `'`, `"`, `Tf`, `Tm`, `Td`, `TD`, `T*`, `TL`, `Tc`, `Tw`, `Tz`, `q`/`Q`/`cm`.
  - Recursive Form XObject (`/Subtype /Form`) traversal via `Do` with inline image (`BI ... ID ... EI`) skipping.
  - `UTF-16BE`/`UTF-16LE`/`UTF-8` BOM, `PDFDocEncoding`, `WinAnsiEncoding`, `MacRomanEncoding`, `/Encoding /Differences` glyph maps, and `/ToUnicode` CMap (`beginbfchar`/`beginbfrange`), preserving Turkish (`ğ Ğ ş Ş ı İ ç Ç ö Ö ü Ü`) and European characters.
- **Markdown & JSON Rendering (`src/markdown.blood`)**
  - Weighted dominant body font size detection for `#`, `##`, `###` headings.
  - Vertical gap analysis for paragraph merging (with basic de-hyphenation) and breaks.
  - Bullet (`•`, `·`, `-`, `*`, `+`) and numbered (`1.`, `2)`) list normalization.
  - Aligned X/Y column detection converted to Markdown tables (`| col1 | col2 |`).
  - Structured JSON output (`page_count`, `title`, per-page `headings` and typed `blocks`).

## Installation & Build

Requires the [Blood toolchain](https://github.com/anomalyco/blood) (`v0.0.24+`).

```bash
git clone https://github.com/aligunesv/bpdf.git
cd bpdf
blood build -o bpdf
```

Run tests, type-check, and lint:

```bash
blood test
blood check
blood lint
```

## CLI Usage

```bash
# Convert to stdout
./bpdf document.pdf

# Write Markdown to a file
./bpdf document.pdf -o output.md

# Convert a specific page range (1-based: 1-5, 3, 2-, -4)
./bpdf document.pdf --pages 1-5

# Emit structured JSON (ideal for AI agents / RAG pipelines)
./bpdf document.pdf --json

# Help and version
./bpdf --help
./bpdf --version
```

### Example JSON Output

```json
{
  "page_count": 3,
  "title": "bpdf Teknik Rapor şğı",
  "pages": [
    {
      "page": 1,
      "headings": ["bpdf Technical Report", "Introduction"],
      "blocks": [
        { "type": "heading", "level": 1, "text": "bpdf Technical Report" },
        { "type": "paragraph", "text": "bpdf converts PDF files into structured Markdown..." }
      ]
    }
  ]
}
```

## Library API

Add `bpdf` as a Blood dependency and call its public entrypoints from `src/lib.blood`:

```blood
pub fn pdf_to_markdown(bytes: [u8]) -> Result<str, PdfError>
pub fn pdf_to_markdown_with_options(bytes: [u8], opts: ConvertOptions) -> Result<str, PdfError>
pub fn pdf_to_json(bytes: [u8], opts: ConvertOptions) -> Result<str, PdfError>
pub fn parse_page_range(spec: str) -> Result<(u64, u64), PdfError>
```

## Project Layout

```text
bpdf/
├── package.blood           # Blood package manifest
├── src/
│   ├── lib.blood           # Public library API & PdfError
│   ├── parser.blood        # PDF binary parser, xref/objstm, stream decoding
│   ├── deflate.blood       # FlateDecode, predictors, ASCIIHex/ASCII85
│   ├── text_extractor.blood# Content stream interpreter & encodings/CMap
│   ├── markdown.blood      # Layout heuristics, Markdown & JSON renderers
│   ├── main.blood          # CLI entrypoint
│   └── lib_tests.blood     # End-to-end integration tests
├── LICENSE                 # MIT
└── README.md
```

## Benchmarks

Measured on Apple Silicon (macOS arm64, `blood 0.0.24`, release build `blood build -o bpdf`):

| Workload | Binary Size | Min Time | Median Time | Output Size |
| --- | ---: | ---: | ---: | ---: |
| 3-page real-world PDF (49 KB, TrueType `/Widths`, Quartz) | 603 KB | 3.39 ms | 3.73 ms | 9.0 KB |
| 50-page FlateDecode PDF (25 lines + heading per page) | 603 KB | 5.20 ms | 5.88 ms | 107.8 KB |

*Times include full OS process startup and file read (10 runs each).*

## Limitations

- Password-protected/encrypted PDFs (`/Encrypt`) are rejected with a descriptive error.
- Scanned image-only PDFs without an embedded text layer require OCR and return `NoTextLayer`.
- Complex multi-column layouts, rotated text, and nested/borderless tables use best-effort heuristics.
- Legacy LZWDecode/CCITTFax/JBIG2 stream filters are not currently implemented.

## License

[MIT](LICENSE)
