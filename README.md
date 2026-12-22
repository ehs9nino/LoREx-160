# LoREx-160

**Logistics Rate Confirmation Structured Extraction Dataset · v1.3**

LoREx-160 pairs 160 logistics screenshots with seven fields per record. The task is to extract the load number, pickup and drop-off details, total rate and rate per mile. Layout matters. For example, a model must associate each timestamp with the correct stop and distinguish a trip total from a per-mile price.

[Dataset card](dataset_card.md) · [License scope](LICENSE) · [Version history on Zenodo](https://doi.org/10.5281/zenodo.18687320)

## What changed in v1.3

The redacted edition masks driver names and tractor and trailer identifiers where identified. Images are lossless PNGs. The filenames in the JSON records now point to the corresponding PNGs. The seven target strings and original split assignments are unchanged. Masking can affect OCR output, so report the image version used in each experiment.

| Split | Image directory | Annotation file | Records |
| --- | --- | --- | ---: |
| Training | `images/train/` | `annotations/train.json` | 120 |
| Validation | `images/val/` | `annotations/val.json` | 16 |
| Test | `images/test/` | `annotations/test.json` | 24 |
| **Total** | | | **160** |

All paths in the table are relative to `rate_confirmations/`.

> **Before training** — The 160 records contain 156 distinct images by RGB pixel comparison. Two training images also appear in held-out splits. See the [duplicate audit](dataset_card.md#duplicate-audit) for the exact pairs, label discrepancies and suggested exclusions.

## Read and check the dataset

Run this Python 3 example from the directory containing `rate_confirmations/`. It verifies the file references and schema without printing shipment details.

```python
import json
from pathlib import Path

root = Path("rate_confirmations")
targets = {
    "load_number", "pickup_location", "pickup_time",
    "dropoff_location", "dropoff_time", "total_rate", "rate_per_mile"
}
records = {}
for split, count in {"train": 120, "val": 16, "test": 24}.items():
    path = root / "annotations" / f"{split}.json"
    rows = json.loads(path.read_text(encoding="utf-8"))
    folder = root / "images" / split
    names = {row["source_image"] for row in rows}
    assert len(rows) == len(names) == count
    assert names == {p.name for p in folder.glob("*.png") if p.is_file()}
    for row in rows:
        assert set(row) == targets | {"source_image"}
        assert all(isinstance(v, str) and v.strip() for v in row.values())
    records[split] = rows
    print(split, len(rows), "verified")

# Optional training subset for new experiments. Original files stay intact.
exclude = {"19.png", "62.png", "63.png", "64.png", "65.png"}
train_filtered = [r for r in records["train"] if r["source_image"] not in exclude]
print("Filtered training records", len(train_filtered))  # 115
```

## Example record

This fictional example illustrates the JSON format. It does not refer to an image in the dataset.

```json
{
  "source_image": "example.png",
  "load_number": "T-EXAMPLE01",
  "pickup_location": "ABC1 SAMPLE CITY, OH 00000",
  "pickup_time": "Mon, Jun 1, 08:00 EDT",
  "dropoff_location": "XYZ2 EXAMPLE CITY, PA 00000",
  "dropoff_time": "Mon, Jun 1, 15:00 EDT",
  "total_rate": "$900.00",
  "rate_per_mile": "$2.25/mi"
}
```

## Evaluation

Use `source_image` to join predictions to records within a split. Score the seven target fields separately. Report the split, any excluded records, normalization rules and handling of missing predictions. The annotations support field extraction. Full-page OCR error rates require separate page transcripts.

## Use and attribution

The benchmark is intended for document understanding research. Load numbers, routes, times and prices remain visible. Read the [dataset card](dataset_card.md) before reuse.

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) applies to the original contributions described in [LICENSE](LICENSE). Third-party rights in the screenshots are outside that grant.

Suggested citation for this edition

> Qader, Ehsan (2026). *LoREx-160: Logistics Rate Confirmation Structured Extraction Dataset* (v1.3, redacted edition). [Project repository](https://github.com/ehs9nino/LoREx-160).

For reproducibility, include the exact commit or archived version DOI used. The Zenodo link above groups versions. It does not identify this particular edition.

Contact [Ehsan Qader](mailto:eqader@hse.ru) privately for privacy concerns. For technical issues, use [GitHub Issues](https://github.com/ehs9nino/LoREx-160/issues) and refer to the split and filename without posting sensitive data.
