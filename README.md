---
license: cc0-1.0
task_categories:
  - image-to-text
  - text-to-image
  - zero-shot-image-classification
tags:
  - aesthetics
  - design
  - art-direction
  - lancedb
  - parquet
  - siglip2
  - multimodal
  - cc0
  - dstack
pretty_name: dstack Open Multimodal Aesthetics Corpus (aesthetics-corpus-v2)
size_categories:
  - 1K<n<10K
configs:
  - config_name: default
    default: true
    data_files:
      - split: train
        path: data/train-*.parquet
  - config_name: lancedb_full
    data_files:
      - split: train
        path: aesthetics-corpus.parquet
  - config_name: lite
    data_files:
      - split: train
        path: aesthetics-corpus-lite.parquet
---

# dstack Open Multimodal Aesthetics Corpus (`aesthetics-corpus-v2`)

A **100% commercially clean (CC0 / Public Domain / MIT / CDLA-Permissive-2.0)** multimodal aesthetics universe for art-direction agents, visual essays, and Nano Banana 3 shoots.

- **Total verified styles:** `1064`
- **Visual plates (`image_vec` + 320px WebP thumbnails):** `1038`
- **Mean quality / craft / anti-slop:** `Q = 0.885` · `craft = 3.48/4` · `p_slop = 0.030`
- **Embedding diversity:** `sample60 Vendi = 4.43` · `family entropy = 2.95 bits`
- **Unified open vector space:** `google/siglip2-b16-224 (768-d open-weights two-tower)` (strictly separated 768-d `text_vec` and `image_vec` columns, zero API lock-in)
- **Interactive 2D Visual Taste-Space Atlas:** [https://vamsiramakrishnan.github.io/dstack-aesthetics-corpus/](https://vamsiramakrishnan.github.io/dstack-aesthetics-corpus/)

## Instant Hydration (1 Command)

```bash
python3 skills/dstack/scripts/dstack_cli.py aesthetics-sync pull
python3 skills/dstack/scripts/dstack_cli.py aesthetics-search "architectural brutalist poster" --backend siglip --k 6
```

Or pull the pre-indexed LanceDB snapshot directly (0 index build time):

```bash
python3 skills/dstack/scripts/dstack_cli.py aesthetics-sync pull --mode lance-tar
```

## Zero-Download Remote SQL via DuckDB

Query the open Apache Parquet corpus directly over HTTPS or Hugging Face Hub without downloading the full database:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT id, title, predicted_family, ROUND(craft_score, 2) AS craft, primary_hex
FROM read_parquet('https://raw.githubusercontent.com/vamsiramakrishnan/dstack-aesthetics-corpus/main/aesthetics-corpus-lite.parquet')
WHERE p_slop <= 0.10 AND craft_score >= 3.4
ORDER BY quality_score DESC
LIMIT 15;
```

Or via Hugging Face Datasets Python / `hf://`:

```python
from datasets import load_dataset
ds = load_dataset("vamsiramakrishnan/dstack-aesthetics-cc0", split="train")
```

Direct artifact links:
- Full Parquet (with 320px WebP thumbnails & 768-d SigLIP 2 vectors): `https://raw.githubusercontent.com/vamsiramakrishnan/dstack-aesthetics-corpus/main/aesthetics-corpus.parquet`
- Lite Parquet (768-d SigLIP 2 vectors + metadata only): `https://raw.githubusercontent.com/vamsiramakrishnan/dstack-aesthetics-corpus/main/aesthetics-corpus-lite.parquet`
- Interactive 2D Taste-Space Atlas (Live Web): `https://vamsiramakrishnan.github.io/dstack-aesthetics-corpus/`
- Standalone Atlas HTML download: `https://raw.githubusercontent.com/vamsiramakrishnan/dstack-aesthetics-corpus/main/aesthetics-atlas.html`

## Family Distribution

| Family | Total Styles | Visual Plates |
|---|---:|---:|
| `printmaking_archival` | 255 | 237 |
| `material_craft_3d` | 243 | 243 |
| `photographic_darkroom` | 167 | 167 |
| `architectural_technical` | 97 | 96 |
| `scientific_cartographic` | 69 | 67 |
| `editorial_grid` | 62 | 59 |
| `packaging_industrial` | 48 | 47 |
| `cinematic_lighting` | 42 | 42 |
| `spatial_optical_type` | 42 | 42 |
| `motion_illustration` | 39 | 38 |

## License Provenance (100% Commercially Clean)

| License | Styles |
|---|---:|
| MIT / Original | 477 |
| CC0 1.0 (Smithsonian Open Access) | 283 |
| CC0 1.0 (National Gallery of Art) | 102 |
| CC0 1.0 (Cleveland Museum of Art) | 87 |
| Public Domain (Library of Congress) | 53 |
| CDLA-Permissive-2.0 (cyberagent/crello) | 27 |
| PDM (Wellcome Collection) | 24 |
| Public Domain (US Gov / LoC HABS) | 6 |
| Public Domain (NASA) | 5 |

## Release Artifacts & SHA-256 Checksums

| File | Size | SHA-256 (prefix) |
|---|---:|---|
| `aesthetics-corpus.parquet` | 18.87 MB | `6c07485198f40a6b...` |
| `aesthetics-corpus-lite.parquet` | 8.03 MB | `aa39503b5c386f0a...` |
| `aesthetics-lance.tar.gz` | 20.21 MB | `144a11ac21eb6f0b...` |
| `aesthetics-atlas.html` | 4.37 MB | `1840a60c5147a999...` |
