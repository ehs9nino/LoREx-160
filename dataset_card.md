# Dataset card · LoREx-160 v1.3

**Maintainer** — Ehsan Qader · [Contact](mailto:eqader@hse.ru)<br>
**Task** — Extract seven structured fields from English-language logistics screenshots.<br>
**Edition** — Redacted PNG images with the original split assignments and target strings.

## Source and coverage

The source material consists of screenshots captured during freight operations in the Amazon Relay interface. The collection includes compact load cards and expanded stop tables. Layout, scale, currency formatting and time-zone abbreviations vary. Expanded views can contain multiple amounts and times for a single trip.

The collection represents one operational interface. It does not establish performance on other brokers, languages, scanned contracts or handwritten forms. The sampling procedure and independence of the original splits have not been established. No affiliation with or endorsement by the platform is implied.

## Records and annotations

Each JSON file is an array of objects. Match each record to a PNG in the corresponding split using the exact filename. All values are strings. The filename is metadata and is excluded from scoring.

| Key | Meaning |
| --- | --- |
| `source_image` | PNG basename within the split |
| `load_number` | Shipment identifier, including any prefix |
| `pickup_location` | Origin facility and location as annotated |
| `pickup_time` | Pickup date, time and time-zone text |
| `dropoff_location` | Destination facility and location as annotated |
| `dropoff_time` | Drop-off date, time and time-zone text |
| `total_rate` | Trip amount with currency formatting |
| `rate_per_mile` | Unit price with currency and distance notation |

The 120 training, 16 validation and 24 test records contain 1,120 target strings. The labels come from the earlier LoREx-160 annotations. The conversion updates image references only. It preserves punctuation, capitalization, date formatting and known inconsistencies. Independent double annotation and adjudication are undocumented. The release provides neither full-page transcripts nor word bounding boxes.

## Duplicate audit

Comparing image dimensions and decoded RGB pixels yields 156 distinct images across 160 records. The same four matching pairs occur in the source and redacted editions. Filenames below refer to v1.3.

| First record | Matching record | Comparison of the seven targets |
| --- | --- | --- |
| `train/63.png` | `val/16.png` | Pickup day has a leading zero in the validation label only |
| `train/64.png` | `test/160.png` | All seven match |
| `train/17.png` | `train/65.png` | All seven match |
| `train/19.png` | `train/62.png` | Load number and pickup time disagree |

For historical comparisons, state whether the original splits were used. A model trained on all 120 records can encounter a validation and a test image during training. This also matters when selecting few-shot examples or building a retrieval index.

For new experiments, one conservative option is to exclude training records 63 and 64 to remove the two held-out matches, 65 to retain only one copy of 17, and both 19 and 62 pending label review. This leaves **115 training, 16 validation and 24 test records**. The [README example](README.md#read-and-check-the-dataset) applies this filter in memory. Report it separately from the original split. Exact matching cannot rule out near-duplicates or related shipments.

## Image preparation and privacy

Redaction used opaque rectangles at reviewed image coordinates. The process masked driver regions in 150 images. It covered equipment identifier rows at both stops in 37 expanded images and lower controls in 14 compact images. These groups overlap. In total, 158 images received masks and two had no identified region to mask.

The output uses lossless RGB PNGs with original dimensions. The conversion checks masked pixels, verifies that pixels outside the rectangles are unchanged and removes embedded image metadata. Masks can change OCR reading order and model predictions. Do not assume earlier benchmark scores carry over to this edition.

The images and annotations retain operational information, including shipment identifiers, facility locations, dates, times and rates. These details may link records to outside information. Redaction reduces exposure and does not guarantee anonymity. Report concerns privately using the split and filename.

## Evaluation guidance

- Keep validation and test examples out of training, prompt demonstrations and retrieval indexes. Use the duplicate audit when constructing these sets.
- Report field-level exact matches and any normalized scores separately. Specify how you handle whitespace, currency separators, leading zeros and time zones.
- Report the denominator, failed outputs and empty fields. If evaluating a subset, identify the included records and selection rule.
- Distinguish extraction from raw screenshots from extraction over supplied OCR text. Record the OCR engine, model version, prompt and decoding settings where applicable.

## Rights and citation

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) covers the original contributions specified in [LICENSE](LICENSE). Third-party rights in screenshots and underlying content remain outside that grant. The intended application is research on document understanding. The labels are unsuitable for dispatch, billing or driver identification.

See the [README](README.md#use-and-attribution) for citation guidance. Record the version and evaluation subset alongside published results.
