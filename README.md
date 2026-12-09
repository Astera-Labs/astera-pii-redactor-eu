# Astera PII Redactor EU (`v1.0.0`)

**~~Large~~ Language Models** — Ultra-compact (`10.5–82.0 MB`), zero-PyTorch CPU multilingual PII & secrets redactors engineered for **maximum regulatory recall** (GDPR, HIPAA, PCI-DSS), **`0.00%` real-world source-code false positives**, and **5-minute localization/retraining** — shipped with full **Apache-2.0 Enterprise Compliance Bundles**.

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-Astera--Labs-yellow.svg)](https://huggingface.co/Astera-Labs)
[![Interactive Explorer](https://img.shields.io/badge/HF_Space-Interactive_Explorer-emerald.svg)](https://huggingface.co/spaces/Astera-Labs/astera-pii-redactor-eu-demo)
[![Compliance](https://img.shields.io/badge/Compliance-GDPR%20%7C%20HIPAA%20%7C%20PCI--DSS-green.svg)](#enterprise-compliance-bundle)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Astera-Labs/astera-pii-redactor-eu/blob/main/notebooks/quickstart_cpu.ipynb)
[![Localize & Retrain](https://img.shields.io/badge/Colab-Localize_%26_Retrain_(5_min)-orange.svg)](https://colab.research.google.com/github/Astera-Labs/astera-pii-redactor-eu/blob/main/notebooks/localize_and_finetune.ipynb)

### Try It in 1 Click (Zero GPU, Zero PyTorch)
- **Live Head-to-Head on *Your* Data (Speed, Size & Accuracy vs `piiranha-v1`):** [![Compare on Your Data](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Astera-Labs/astera-pii-redactor-eu/blob/main/notebooks/compare_on_your_data.ipynb) (`notebooks/compare_on_your_data.ipynb`)
- **Interactive Explorer Space (Browser, Zero Setup):** [`Astera-Labs/astera-pii-redactor-eu-demo`](https://huggingface.co/spaces/Astera-Labs/astera-pii-redactor-eu-demo)
- **Interactive CPU Quickstart & Pseudonymization Demo:** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Astera-Labs/astera-pii-redactor-eu/blob/main/notebooks/quickstart_cpu.ipynb) (`notebooks/quickstart_cpu.ipynb`)
- **5-Minute Localize & Retrain to Your Country/Company:** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Astera-Labs/astera-pii-redactor-eu/blob/main/notebooks/localize_and_finetune.ipynb) (`notebooks/localize_and_finetune.ipynb`)
- **CLI Custom Fine-Tune & ONNX Export Script:** [`scripts/finetune_custom_pii.py`](scripts/finetune_custom_pii.py)
- **Companion Prompt-Injection Guard:** [`Astera-Labs/astera-mcp-guard`](https://github.com/Astera-Labs/astera-mcp-guard) (OWASP ASI01/ASI02)

---

## Why Astera PII Redactor EU?

1. **14×–106× Smaller & Up to 50× Faster on CPU** than popular DeBERTa/mDeBERTa PII models (`3.53 ms` Nano / `10.4 ms` Small / `~19 ms` Pro on x86 CPU vs `~180 ms` for `1.12 GB` `iiiorg/piiranha-v1`) — **zero PyTorch, zero GPU required**.
2. **100% Commercially Permissive (`Apache-2.0`):** Trained exclusively on commercially permissive corpora (`CC-BY-4.0`, `Apache-2.0`, `CC0-1.0`, `MIT`) — zero `CC-BY-NC` / `NC-ND` license contamination that blocks enterprise deployment.
3. **Outperforms `iiiorg/piiranha-v1` Across Every Tier with `0.00%` Code FPR:** All 3 Astera tiers (`Pro`, `Small`, and `10.5 MB` `Nano`) beat `iiiorg/piiranha-v1` (`1,120 MB`) on zero-shot `ai4privacy-300k` F2, multilingual enterprise probes (`35–37/37` vs `25/37`), and real-world Python source code FPR (`0.00%` [`0/250`] vs `3.20%` [`8/250`]).
4. **Built to Localize & Pass Enterprise ARB:** Customize redaction policies at runtime (`RedactionPolicy`) or fine-tune new country/company entity types in <5 minutes, with a 6-file **Enterprise Compliance Bundle** (`AI_BOM.json`, `EVAL_REPORT.json`, `SECURITY_AUDIT.md`, `DEPLOYMENT_GUIDE.md`, `REGULATORY_MAPPING.md`, `SHA256SUMS.txt`) in every model repo.

---

## 10-Second Model Selection & Benchmarks

*Zero-shot `ai4privacy-300k` (canonical 29-entity mapped) and MBPP Python Code FPR (`250` real functions) are strictly unseen, public benchmarks.*

| Model | ONNX Size | Params | `L=64` CPU | Multilingual PII Recall | Blind 6-Lang Crit Recall | **0-Shot `ai4privacy` F2 / Typed F1** | **Python Code FPR** *(250 fns)* | **Enterprise Probes** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [**`astera-pii-redactor-eu-pro`**](https://huggingface.co/Astera-Labs/astera-pii-redactor-eu-pro) | **82.0 MB** | `85.4M` | `~19 ms` | **`97.3%`** (`95.2%` crit) | **`99.5%`** | **`77.7%`** / `65.0%` | **`0.00%`** (`0/250`) | **`37/37`** (`0` decoy FP) |
| [**`astera-pii-redactor-eu-small`**](https://huggingface.co/Astera-Labs/astera-pii-redactor-eu-small) | **34.4 MB** | `35.6M` | **`10.4 ms`** | **`96.9%`** (`94.9%` crit) | **`99.1%`** | **`76.8%`** / **`68.6%`** | **`0.00%`** (`0/250`) | `35/37` (`0` decoy FP) |
| [**`astera-pii-redactor-eu-nano`**](https://huggingface.co/Astera-Labs/astera-pii-redactor-eu-nano) | **10.5 MB** | `10.8M` | **`3.53 ms`** | **`95.7%`** (`94.0%` crit) | `95.6%` | `65.8%` / `61.4%` | **`0.00%`** (`0/250`) | `35/37` (`0` decoy FP) |
| *`iiiorg/piiranha-v1` (CC-BY-NC-ND)* | *1,120 MB* | *280M* | *~180 ms* | *—* | *—* | *64.7%* / *—* | *3.20% (8/250)* | *25/37 (1 decoy FP)* |

---

## Quickstart (Zero PyTorch)

```bash
pip install git+https://github.com/Astera-Labs/astera-pii-redactor-eu.git
```

```python
from astera_pii import PIIRedactor, RedactionPolicy

# 1. Load directly from Hugging Face Hub (zero PyTorch!)
redactor = PIIRedactor.from_pretrained("small")  # "pro", "small", or "nano"
text = "Wire 412.50 EUR to Lukas Bergmann (DE89 3704 0044 0532 0130 00), l.bergmann@t-online.de."

masked, restore_map = redactor.pseudonymize(text)
print(masked)
# -> Wire 412.50 EUR to <PERSON_1> (<BANK_ACCOUNT_1>), <EMAIL_1>.

# 2. Zero-retrain jurisdiction/company policy (no GPU needed)
policy = RedactionPolicy(
    mode="regulatory",                                # boosts recall on ambiguous tokens
    exclude_entities={"ORGANIZATION", "DATE"},        # avoid over-redacting B2B orgs/dates
    custom_patterns={"NZ_IRD": r"\b\d{2,3}-\d{3}-\d{3}\b"},
)
spans = redactor.detect(text, policy=policy)
```

---

## Localize & Retrain to Your Country or Company

Different jurisdictions and organizations define PII differently (e.g., NZ IRD/NHI, German Steuer-ID, French NIR, internal patient/case IDs, or whether `ORGANIZATION` / `DATE` count as PII). Astera supports **two tiers of localization**:

1. **Zero-Retrain Runtime Policy (`RedactionPolicy`):** Toggle `regulatory` vs `balanced` mode, exclude non-sensitive entity types, or register custom regex/validator patterns in 3 lines of Python.
2. **5-Minute Custom Fine-Tuning & Re-Export to `QUInt8` ONNX:** Add arbitrary country- or company-specific entity labels from a simple JSONL file using [`scripts/finetune_custom_pii.py`](scripts/finetune_custom_pii.py) or our 1-click [`notebooks/localize_and_finetune.ipynb`](https://colab.research.google.com/github/Astera-Labs/astera-pii-redactor-eu/blob/main/notebooks/localize_and_finetune.ipynb), then export straight back to a single zero-PyTorch `QUInt8` ONNX file.

---

## How It Works

1. **Zero-`<unk>` UTF-8 Byte-Fallback Vocab Slicing:** Multilingual encoders spend ~70% of parameters on oversized embedding tables, while naive vocab trimming collapses European proper nouns, umlauts, and IBANs to `<unk>`. Deterministic UTF-8 byte-fallback slicing (`32k` Pro/Small, `8k` Nano) cuts disk size up to **98%** with zero `<unk>` collapse.
2. **Hybrid Checksum Safety Net + Sliding-Window Union Merge:** Combines contextual neural span detection with deterministic Luhn (credit cards), SEPA IBAN mod-97, EU VAT, and high-entropy secret validators (`sk_live_`, `ghp_`, AWS/JWT tokens), plus stride-128 sliding windows for long enterprise documents.
3. **Recall-First CPU `QUInt8` ONNX Engine:** Head-excluded dynamic `QUInt8` quantization runs natively in `onnxruntime` on standard CPUs (`3.5–19 ms`) with reversible pseudonymization (`<PERSON_1>`, `<BANK_ACCOUNT_1>`) for safe LLM/MCP round-trips.

---

## 29 Supported Entities

`ACCOUNT_ID`, `AGE`, `BANK_ACCOUNT`, `COORDINATE`, `CREDIT_CARD`, `CREDIT_CARD_CVV`, `DATE`, `DATE_OF_BIRTH`, `DEVICE_ID`, `DRIVER_LICENSE`, `EMAIL`, `IP_ADDRESS`, `LICENSE_NUMBER`, `LOCATION`, `MAC_ADDRESS`, `MEDICAL_ID`, `NATIONAL_ID`, `ORGANIZATION`, `PASSPORT`, `PASSWORD`, `PERSON`, `PHONE`, `POSTCODE`, `SECRET`, `STREET_ADDRESS`, `TAX_ID`, `URL`, `USERNAME`, `VEHICLE_ID`

---

## Enterprise Compliance Bundle

Every Hugging Face model repository includes a 6-file audit-ready `compliance/` bundle:
- `compliance/AI_BOM.json` — Full software & commercially permissive data lineage bill of materials
- `compliance/EVAL_REPORT.json` — Structured per-suite recall, F2, F1, and source-code FPR metrics
- `compliance/SECURITY_AUDIT.md` — Threat model, checksum verification, and failure-mode controls
- `compliance/DEPLOYMENT_GUIDE.md` — CPU sizing, sliding-window chunking, and localization guide
- `compliance/REGULATORY_MAPPING.md` — GDPR Art. 4/25/32, HIPAA Safe Harbor, and PCI-DSS mapping
- `compliance/SHA256SUMS.txt` — Cryptographic checksums for `model.onnx`, `model.safetensors`, and tokenizer

## Citation

```bibtex
@misc{astera2026piiredactor,
  title  = {Astera PII Redactor EU v1.0: Ultra-Compact 10-82 MB Apache-2.0 CPU Multilingual PII and Secrets Redactors},
  author = {Astera Lab},
  year   = {2026},
  url    = {https://github.com/Astera-Labs/astera-pii-redactor-eu}
}
```
