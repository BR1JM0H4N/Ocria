---
library_name: onnx
pipeline_tag: image-to-text
license: other
license_name: ocria-nano-1-license
license_link: LICENSE
language:
  - multilingual
tags:
  - ocr
  - pdf
  - markdown
  - document-parsing
  - tables
  - layout
  - onnx
  - cpu
  - liteparse
  - parsebench
---

<p align="center">
  <img src="assets/llamaindex-logo.png" alt="LlamaIndex" width="96"/>
</p>

<h1 align="center">OCRia-nano-1</h1>

<p align="center">
  <a href="https://www.llamaindex.ai/ocria/ocria-nano-1-report.pdf">Technical report</a> ·
  <a href="https://www.llamaindex.ai/blog/introducing-ocria-nano-1">Blog post</a> ·
  <a href="https://github.com/run-llama/liteparse">LiteParse</a> ·
  <a href="https://huggingface.co/llamaindex/OCRia-1">OCRia-1</a> ·
  <a href="https://github.com/run-llama/ParseBench">ParseBench</a>
</p>

OCRia-nano-1 is an 8.1M-parameter model pipeline for document parsing on CPU from [LlamaIndex](https://www.llamaindex.ai).
It pairs a detector–recognizer OCR stack with LayoutNet, a joint table and layout model, and it runs inside
[LiteParse](https://github.com/run-llama/liteparse), the open-source local document parser. Its models are distilled
from [OCRia-1](https://huggingface.co/llamaindex/OCRia-1), our 4B document VLM, with 1/500th of its parameters.

- **Accuracy:** 59.2 on [ParseBench-2](https://github.com/run-llama/ParseBench), ahead of the CPU parsers Indra (55.1) and
  Marker (52.5), and 74.8 on OmniParseBench. It lifts LiteParse from 48.7 with Tesseract. See [Benchmarks](#benchmarks).
- **Speed:** 27.8 pages per second on 16 vCPUs, 426 ms per page on one core, about twice LiteParse with Tesseract.
- **Tables and layout:** LayoutNet finds tables (rows, columns, spanning header cells) and classifies layout blocks
  (headings, lists, captions, page headers and footers) on scanned and born-digital pages.
- **Scripts:** a router sends each text line to one of four recognizers: Latin, CJK, right-to-left (Arabic, Hebrew),
  and a world-script model for about 17 more scripts.
- **CPU only, everywhere LiteParse runs:** the CLI, Python and Node.js on Linux, macOS and Windows, and the browser and
  edge runtimes through WebAssembly.

> [!NOTE]
> These are the model files LiteParse runs; they are not a standalone model with its own inference script. LiteParse
> renders the page, runs the detector, router and recognizers, merges the OCR text with the PDF text layer, runs
> LayoutNet, and writes Markdown or JSON with bounding boxes. Use them through LiteParse (see [Quickstart](#quickstart)).

<p align="center">
  <img src="assets/accuracy_cost.png" alt="ParseBench-2 against throughput and parameters" width="860"/>
</p>

## Examples

Text lines detected on scanned pages, colored by the recognizer the router picked for each line:

<p align="center">
  <img src="assets/ocr_routing.png" alt="Detected lines colored by recognizer" width="860"/>
</p>

LayoutNet's layout blocks on two multi-column pages, from the PDF text layer alone:

<p align="center">
  <img src="assets/layout_blocks.png" alt="LayoutNet layout blocks on multi-column pages" width="760"/>
</p>

## Quickstart

Install LiteParse (`pip install liteparse`, `npm i -g @llamaindex/liteparse` or `cargo install liteparse`), then pull
the models once. `lit models pull` downloads this repository's files and ONNX Runtime and checks every file against
its pinned sha256; after that, OCRia-nano-1 is LiteParse's OCR backend.

```bash
lit models pull ocria-nano                    # once: models + ONNX Runtime (60-75 MB)
lit parse scan.pdf --format markdown          # OCR, tables and layout with OCRia-nano-1
lit parse scan.pdf --ocr-backend tesseract    # Tesseract for one run
```

### Python

```python
from liteparse import LiteParse, models

models.pull("ocria-nano")
result = LiteParse(ocr_backend="ocria-nano", output_format="markdown").parse("scan.pdf")
print(result.text)
```

### Node.js

```typescript
import { LiteParse, models } from "@llamaindex/liteparse";

models.pull("ocria-nano");
const result = await new LiteParse({ ocrBackend: "ocria-nano", outputFormat: "markdown" }).parse("scan.pdf");
console.log(result.text);
```

### Browser and edge (WebAssembly)

The WASM build runs the same models in WebAssembly, with no server and no ONNX Runtime. `fromUrl` downloads the files
from this repository and checks their sha256.

```typescript
import init, { LiteParse, OcriaNano } from "@llamaindex/liteparse-wasm";
await init();

const ocria = await OcriaNano.fromUrl();   // or { scripts: ["latin"], layout: false } for 1.5 MB of models
const parser = LiteParse.withOcriaNano({ ocrEnabled: true, outputFormat: "markdown" }, ocria);
const result = await parser.parse(pdfBytes);
```

### Input

- PDFs, images and Office documents (through LiteParse's conversion). Pages with a text layer use it; OCR runs where the
  text layer is missing or incomplete.
- Pages render at 250 DPI for OCR by default (`--dpi` changes it).
- Language detection is automatic: the router picks a recognizer per line, so no language setting is needed.

### Output

LiteParse's Markdown, text or JSON. With OCRia-nano-1:

| Content | How it is written |
|---|---|
| Tables | Markdown tables, or HTML with `colspan` / `rowspan` for spanning cells |
| Headings and lists | Markdown headings and list items, from LayoutNet's layout classes |
| Page headers and footers | removed from the Markdown by default, kept with `--keep-headers-footers` |
| Layout blocks | with `--extract-blocks`, JSON blocks (heading, paragraph, table, figure, ...) with boxes and links to their text items |
| Words and lines | JSON text items with bounding boxes and OCR confidence |

## How it works

| Model | File | Role | Parameters |
|---|---|---|---:|
| Line detector | `det.onnx` | segmentation map of text lines, depthwise-separable | 0.08M |
| Script router | `router.onnx` | picks a recognizer per line crop, and detects upside-down lines | 0.04M |
| Latin recognizer | `rec_latin.onnx` | CTC, int8, 791 characters | 0.80M |
| World-script recognizer | `rec_world.onnx` | CTC, about 17 scripts | 0.98M |
| RTL recognizer | `rec_rtl.onnx` | CTC, Arabic and Hebrew | 0.71M |
| CJK recognizer | `rec_cjk.onnx` | CTC, Chinese, Japanese and Korean | 1.27M |
| LayoutNet | `tablenet.bin` / `tablenet.onnx` | 6-layer transformer over text units with a CNN image branch: table, row, column, cell and layout-block relations, 13 layout classes | 4.27M |
| **Total** | | | **8.1M** |

The OCR stack is 3.9M parameters. LiteParse runs the ONNX models on ONNX Runtime natively and on
[tract](https://github.com/sonos/tract) in WebAssembly; LayoutNet runs in Rust on macOS (where it is faster through
Accelerate) and on ONNX Runtime elsewhere.

## Benchmarks

Results from the [technical report](https://www.llamaindex.ai/ocria/ocria-nano-1-report.pdf). Every local system runs on
the same 16-vCPU machine; throughput is measured on 300 ParseBench-1 pages with one worker per core.

| System (CPU) | ParseBench-2 | OmniParseBench | ParseBench-1 | olmOCR-bench | BHL CER ↓ | pages/s |
|---|---:|---:|---:|---:|---:|---:|
| LiteParse (Tesseract) | 48.7 | 42.3 | 40.5 | 45.7 | 0.275 | 14.2 |
| Indra 1.1.2 | 55.1 | 70.9 | 42.6 | 60.8 | 0.062 | **29.6** |
| Marker 2.2.0 (fast) | 52.5 | 69.8 | 40.4 | 60.8 | 0.067 | 24.7 |
| **LiteParse + OCRia-nano-1** | **59.2** | **74.8** | **52.7** | **60.9** | **0.048** | 27.8 |

ParseBench-2 v2.07 with the official `parse-bench` scorer (`parse-bench run liteparse_ocria_nano` reproduces our row);
OmniParseBench v1.7, ParseBench-1 and olmOCR-bench with their own harnesses; BHL IMPACT character error rate.

### ParseBench-2 by dimension

| System | Overall | Text | Formatting | Tables | Charts | Layout | Forms |
|---|---:|---:|---:|---:|---:|---:|---:|
| LiteParse (Tesseract) | 48.7 | 58.8 | 78.0 | 36.2 | 1.2 | 49.4 | 68.5 |
| Marker 2.2.0 (fast) | 52.5 | 62.5 | 75.5 | 43.6 | 3.1 | 61.0 | 69.2 |
| Indra 1.1.2 | 55.1 | 68.4 | 76.1 | 47.6 | 3.1 | 65.2 | **70.2** |
| **LiteParse + OCRia-nano-1** | **59.2** | **68.5** | **82.2** | **59.5** | 3.1 | **72.4** | 69.8 |
| *OCRia-1 in LlamaParse (teacher, GPU)* | *87.0* | *87.0* | *92.7* | *89.9* | *77.4* | *89.2* | *85.6* |

Notes:

- Swapping in larger OCR models (PP-OCRv6 small and medium, 2–9× larger) adds at most 0.9 ParseBench-2 points, at a
  fifth of the throughput for PP-OCRv6 small.
- Each stage adds accuracy: the PDF text layer alone scores 46.3 on ParseBench-2, LayoutNet without OCR 53.7, OCR
  without LayoutNet 51.2, and both together 59.2.
- ParseBench is maintained by LlamaIndex. OmniParseBench, olmOCR-bench and BHL are independent.

## Speed

On a 16-vCPU container (mean over five hosts, one worker per core):

| Configuration | ParseBench-2 | pages/s | ms per page, 1 core (mean / P90) |
|---|---:|---:|---:|
| LiteParse (Tesseract) | 48.7 | 14.2 | 751 / 2,420 |
| LiteParse + PP-OCRv6 tiny | 58.9 | 14.7 | 773 / 1,568 |
| LiteParse + PP-OCRv6 small | 59.9 | 5.7 | 1,963 / 4,988 |
| Indra 1.1.2 | 55.1 | 29.6 | 440 / 871 |
| Marker 2.2.0 (fast) | 52.5 | 24.7 | 578 / 1,111 |
| **LiteParse + OCRia-nano-1** | **59.2** | 27.8 | **426 / 862** |
| OCRia-nano-1 OCR only (no LayoutNet) | 51.2 | 37.2 | 325 / 751 |

In WebAssembly the models run on one thread: about 1–4 s per scanned page on a laptop.

## Training

All models are trained by distillation, with no hand labelling beyond existing human-labelled public sets. The full
account is in the [technical report](https://www.llamaindex.ai/ocria/ocria-nano-1-report.pdf).

**Labels come from two sources, checked by an agreement filter:**

- **the page itself:** the PDF text layer, and synthetic pages whose text is known exactly;
- **the teacher, [OCRia-1](https://huggingface.co/llamaindex/OCRia-1):** called directly on our pages, running inside
  LlamaParse (which adds layout blocks and word boxes), and through the annotations OCRia-1 was itself trained on;
- **agreement:** an independent reader (PP-OCRv6 or Tesseract) reads each line again, and a line is kept only when the
  two agree to within a character error rate of 0.15.

**OCR data.** 35.2k web-crawled PDF pages with a text layer, 10.1k scanned pages, 30.0k synthetic pages of Wikipedia
text in 47 languages, 11.1k grounded teacher pages, handwriting from Wikimedia Commons, typewriting from the CIA CREST
archive, 658k table-cell crops, and the public HierText, GNHK, CORD, CORU and CATMuS sets.

**LayoutNet data.** 18.3k pages of teacher tables and 23.7k pages of teacher layout blocks from OCRia-1's training
corpus, and 7.0k PubMed Central Open Access pages (CC BY, BY-SA, CC0). Each teacher table or block is grounded to
LiteParse's text units by box overlap and matching text, so LayoutNet learns from the same units it sees at inference.

No customer data is used for training.

## Limitations

- **No chart understanding:** charts are not turned into data, which leaves ParseBench-2's charts dimension at 3.1.
- **Non-Latin scripts trail larger OCR systems.** On OmniParseBench text tests, OCRia-nano-1 is close to Indra on Latin
  (61.1% against 63.3%) and Greek and near it on Thai, but trails on most other scripts, most on Hebrew, Ethiopic,
  Armenian and Lao. One world recognizer covers about 17 scripts.
- **Handwriting and old scans** remain the weakest inputs, as for every OCR system compared.
- **Layout grounding** (72.4 on ParseBench-2) trails the VLM parsers (80–89).
- **Math on scanned pages is not recovered** as LaTeX; math with a PDF text layer is.
- **In WebAssembly**, output matches the native build on clean pages; on very noisy scans a few characters can differ,
  because the int8 Latin recognizer is evaluated with slightly different rounding.

## Files

| File | What | sha256 |
|---|---|---|
| `det.onnx`, `det.meta.json` | line detector and its tuned thresholds | `70ea641d…`, `ada6b3c5…` |
| `router.onnx` | script router | `daccb2e3…` |
| `rec_latin.onnx`, `rec_latin.charset.json` | Latin recognizer and its characters | `7ac8f681…`, `d386eea5…` |
| `rec_cjk.onnx`, `rec_cjk.charset.json` | CJK recognizer | `ad7154b5…`, `0e48eca8…` |
| `rec_rtl.onnx`, `rec_rtl.charset.json`, `rec_rtl.meta.json` | right-to-left recognizer | `9ccee36b…`, `8ad9b8f6…`, `31fd2893…` |
| `rec_world.onnx`, `rec_world.charset.json` | world-script recognizer | `c57d01a9…`, `ebfd3914…` |
| `tablenet.bin` | LayoutNet weights (Rust runtime) | `27b5f3ff…` |
| `tablenet.onnx` | LayoutNet (ONNX Runtime) | `3b913866…` |
| `LICENSE` | the OCRia-nano-1 Model License | |
| `assets/` | images for this card | |

Release `v1.0.0` is the tag LiteParse pins; `lit models pull` checks every file against its full sha256.

## License

The weights are released under the [OCRia-nano-1 Model License](LICENSE), based on the AI Pubs Open RAIL-M license and
the same terms as OCRia-1:

- **Free for research:** academic and non-profit research, teaching, evaluation and benchmarking by anyone (including
  publishing the results), and internal R&D that does not reach a product or production workflow.
- **Free for personal use, and for commercial use** by organizations under $2M in annual revenue and under $2M in
  total funding.
- **Commercial license needed** above those thresholds, and for any use in a document parsing, OCR or extraction
  product or service that competes with LlamaParse or LlamaCloud, whatever your size.
  [Contact us](https://www.llamaindex.ai/contact), or use OCRia-1 through [LlamaParse](https://cloud.llamaindex.ai).

**Licensing:** anyone interested in licensing OCRia-nano-1 may contact LlamaIndex at
[https://www.llamaindex.ai/contact](https://www.llamaindex.ai/contact).

You own your outputs. [LiteParse](https://github.com/run-llama/liteparse), which runs the models, is open source under
the Apache License 2.0 and is not covered by this license; ONNX Runtime (MIT), which LiteParse downloads to run them,
keeps its own license. See Attachment B of the license.

## Citation

```bibtex
@techreport{markewich2026ocrianano1,
  title       = {{OCRia-nano-1}: distilling a 4B document {VLM} into an 8.1M-parameter {CPU} pipeline},
  author      = {Markewich, Logan},
  institution = {LlamaIndex},
  year        = {2026},
  url         = {https://www.llamaindex.ai/ocria/ocria-nano-1-report.pdf},
}
```
