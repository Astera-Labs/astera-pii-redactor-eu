# Astera PII Redactor EU (`v1.0.0`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Hugging Face](https://img.shields.io/badge/HuggingFace-Astera--Labs-yellow)](https://huggingface.co/Astera-Labs)

**10 MB–82 MB Zero-PyTorch CPU Multilingual PII & Secrets Redactors** — engineered for **top-notch regulatory recall** (GDPR, HIPAA, PCI-DSS), **`0.00%` real-world source-code false positives**, and **5-minute localization/retraining** to your country or company's exact PII definition.

---

## 10-Second Model Selection

| Tier | Disk Size (`QUInt8` ONNX) | Params | CPU Latency (`L64`) | Multilingual PII Recall | Zero-Shot `ai4privacy-300k` F2 / Typed F1 | Real Python Code FPR (`250` fns) | Enterprise Probes |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **[`astera-pii-redactor-eu-pro`](https://huggingface.co/Astera-Labs/astera-pii-redactor-eu-pro)** | **82.0 MB** | `85.4M` | `~19 ms` | **`97.3%`** (`95.2%` crit) | **`77.7%`** / `65.0%` | **`0.00%`** (`0/250`) | **`37/37` (0 decoy FP)** |
| **[`astera-pii-redactor-eu-small`](https://huggingface.co/Astera-Labs/astera-pii-redactor-eu-small)** | **34.4 MB** | `35.6M` | **`10.4 ms`** | **`96.9%`** (`94.9%` crit) | **`76.8%`** / **`68.6%`** | **`0.00%`** (`0/250`) | `35/37` (`0` decoy FP) |
| **[`astera-pii-redactor-eu-nano`](https://huggingface.co/Astera-Labs/astera-pii-redactor-eu-nano)** | **10.5 MB** | `10.8M` | **`3.53 ms`** | **`95.7%`** (`94.0%` crit) | `65.8%` / `61.4%` | **`0.00%`** (`0/250`) | `35/37` (`0` decoy FP) |
| *Baseline: `iiiorg/piiranha-v1` (NC-ND)* | *1,120 MB* | *280M* | *~180 ms* | *—* | *64.7%* / *—* | *3.20% (8/250)* | *25/37 (1 decoy FP)* |

---

## Install & Run in 3 Lines (Zero PyTorch)

```bash
pip install git+https://github.com/Astera-Labs/astera-pii-redactor-eu.git
```

```python
from astera_pii import PIIRedactor

redactor = PIIRedactor.from_pretrained("small")  # "pro", "small", or "nano"
masked, restore_map = redactor.pseudonymize("Wire 412 EUR to Lukas Bergmann, DE89 3704 0044 0532 0130 00.")
print(masked)  # Wire 412 EUR to <PERSON_1>, <BANK_ACCOUNT_1>.
```

---

## Localize & Retrain to Your Country or Company

Different jurisdictions and companies interpret PII differently (e.g. NZ IRD/NHI, German Steuer-ID, French NIR, internal patient/case IDs, or excluding `ORGANIZATION`/`DATE`). Astera supports **two tiers of localization**:

1. **Zero-Retrain Runtime Policy (`RedactionPolicy`):**
   ```python
   from astera_pii import PIIRedactor, RedactionPolicy

   policy = RedactionPolicy(
       mode="regulatory",                                # boosts recall on ambiguous tokens
       exclude_entities={"ORGANIZATION", "DATE"},       # don't over-redact B2B orgs/dates
       custom_patterns={"NZ_IRD": r"\b\d{2,3}-\d{3}-\d{3}\b"},
   )
   spans = redactor.detect(text, policy=policy)
   ```
2. **5-Minute Custom Fine-Tuning (`scripts/finetune_custom_pii.py` & `notebooks/localize_and_finetune.ipynb`):**
   Add arbitrary country- or company-specific entity labels from a simple JSONL file, fine-tune with recall-weighted loss on a free T4 GPU or laptop, and export straight back to a **zero-PyTorch `QUInt8` ONNX** model.

## Enterprise Compliance Bundles
Every model repository on Hugging Face ships with a 6-file `compliance/` bundle (`AI_BOM.json`, `EVAL_REPORT.json`, `SECURITY_AUDIT.md`, `DEPLOYMENT_GUIDE.md`, `REGULATORY_MAPPING.md`, `SHA256SUMS.txt`). All weights are **Apache-2.0** and trained strictly on commercially permissive datasets (`CC-BY-4.0`, `Apache-2.0`, `CC0-1.0`, `MIT`).
