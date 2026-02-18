# LoREx-160: Logistics Rate Confirmation Structured Extraction Dataset

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18687321.svg)](https://doi.org/10.5281/zenodo.18687321)


LoREx-160 is a structured information extraction dataset consisting of **160 logistics rate confirmation screenshots**.

This dataset is designed for evaluating:

- OCR systems  
- Post-OCR correction pipelines  
- Prompt engineering strategies  
- LLM-based structured extraction  
- Domain-aware semantic inference  

---

## Dataset Overview

### Rate Confirmation Subset (160 samples)

- **160 logistics rate confirmation screenshots**
- Organized into:
  - `train/`
  - `val/`
  - `test/`
- Structured ground truth provided in:
  - `train.json`
  - `val.json`
  - `test.json`

Each annotated record includes:

- Load Number  
- Pickup Location  
- Pickup Time  
- Dropoff Location  
- Dropoff Time  
- Total Rate  
- Rate per Mile  

### Example Annotation

```json
{
  "source_image": "136.jpg",
  "load_number": "T-1144GWBNN",
  "pickup_location": "MC15 LENEXA, KS 66219",
  "pickup_time": "Mon, Sep 29, 12:10 EDT",
  "dropoff_location": "FTW6 Coppell, TX 75019",
  "dropoff_time": "Mon, Sep 29, 23:48 CDT",
  "total_rate": "$1,230",
  "rate_per_mile": "$2.28/mi"
}
```

---

## Research Motivation

Unlike traditional OCR benchmarks (e.g., receipts, scanned forms), LoREx-160 focuses on:

- Operational UI screenshots  
- Implicit field semantics  
- Layout-dependent meaning  
- Context-based inference  

For example:

- The load number is not explicitly labeled as "Load Number".
- Locations and timestamps must be interpreted from layout grouping.
- Time zones vary (EDT / CDT).
- Monetary fields appear without semantic tags.

This makes LoREx-160 suitable for evaluating:

- Post-OCR structured extraction  
- LLM reasoning over OCR outputs  
- Domain-specific information extraction  
- Robust prompt engineering  

---

## Intended Use

LoREx-160 can be used for:

- OCR performance evaluation (WER / CER)  
- Post-OCR correction research  
- LLM structured extraction benchmarking  
- Few-shot / zero-shot prompt engineering  
- Layout-aware document understanding  

---

## Not Intended For

- Commercial deployment  
- Real-time logistics operations  
- Reverse engineering proprietary platforms  

---

## Data Ethics and Privacy

- Screenshots are operational UI captures.  
- Sensitive identifiers have been anonymized where applicable.  
- No personal biometric data are included.  
- Dataset is released strictly for **research and non-commercial use**.  

By using this dataset, you agree to respect these conditions.

---

## License

This dataset is released under the:

**Creative Commons Attribution–NonCommercial 4.0 International (CC BY-NC 4.0)** license.

You are free to:

- Share  
- Adapt  
- Modify  

For **non-commercial research purposes only**, with appropriate attribution.

Commercial use is not permitted.

---

## Dataset Structure

```
rate_confirmations/
│
├── images/
│   ├── train/
│   ├── val/
│   └── test/
│
├── annotations/
│   ├── train.json
│   ├── val.json
│   └── test.json
```

---

## Citation (Provisional)

If you use LoREx-160 in your research, please cite:

```
@dataset{lorex160_2026,
  title={LoREx-160: Logistics Rate Confirmation Structured Extraction Dataset},
  author={Qader, Ehsan},
  year={2026},
  publisher={Zenodo},
  doi={10.5281/zenodo.18687321},
  url={https://doi.org/10.5281/zenodo.18687321}
}

```
---

## Contact

For dataset-related inquiries:

**Ehsan Qader**

Email: eqader@hse.ru  
GitHub Issues: https://github.com/ehs9nino/LoREx-160/issues
