---
license: cc-by-nc-4.0
language:
  - zh
base_model: Qwen/Qwen4-35B-A3B
pipeline_tag: text-generation
tags:
  - lora
  - chinese
  - legal
  - crime-detection
  - structured-output
---

# CaseJudge-Qwen4-35B-A3B-LoRA

English | [简体中文](README.md)

Downloads & mirrors: [GitHub](https://github.com/AmberHan/CaseJudge-Qwen4-35B-A3B-LoRA) · [Hugging Face](https://huggingface.co/amberhan12/CaseJudge-Qwen4-35B-A3B-LoRA) · [ModelScope](https://modelscope.cn/models/amberhan/CaseJudge-Qwen4-35B-A3B-LoRA)

A LoRA adapter for structured assessment of Chinese crime-case text. Given a case description, chat transcript, or report text, it outputs a single-line JSON with risk level, crime type, evidence quote, reasoning, escalation level (0–3, emotional escalation / retaliation / radicalization), and confidence — ready to parse into a database or to serve as the precision stage in a two-stage pipeline (small-model screening + CaseJudge).

> Community fine-tune, not affiliated with Alibaba or the Qwen team. Output is an assessment aid, not legal advice; important cases require human review. The legal scope is mainland China law; input text is Chinese; JSON keys are English, crime_type/evidence/reasoning values are Chinese.

## Highlights

- **Large training corpus**: curated and class-balanced (suspected / normal / gray-area) from a pool of 250k+ Chinese case texts, so the model learns to clear innocent text, not just flag crime
- **Fresh data**: includes recent telecom/online-fraud dialogue patterns and current scam scripts, with a dedicated fraud reinforcement set
- **Broad coverage**: fraud, theft, robbery, drugs, gambling, illegal fundraising, pyramid schemes, extortion, intentional injury, affray, dangerous driving, money laundering, aiding cybercrime, plus gray-area conduct, hate speech, and escalation ("radicalization") grading
- **Structured output**: fixed JSON schema, zero parsing cost downstream
- **Miss-rate first**: training and model selection prioritize low miss rate, then low false-alarm rate
- **Mainland-China legal scope**: charges and criteria follow current mainland China law
- **Lightweight adapter**: LoRA on a 35B-A3B MoE base (~3B active parameters); runs locally at Q4 quantization

## Model Details

| Item | Value |
|---|---|
| Base model | [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) (official base, Apache 2.0); for GGUF use [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) |
| Current version | v0.9.0 preview (2500 steps); v1.0.0 will be retrained on fully cleaned data |
| Form | LoRA adapter (r=16), not a standalone model; requires the base |
| Language | Chinese input; English JSON keys, Chinese values for crime_type/evidence/reasoning |
| Context | Base natively supports 1M tokens; this adapter was trained at 1024 tokens — chunk longer texts and assess per chunk |
| License | CC BY-NC 4.0 (non-commercial); commercial use requires authorization, see below |

## Input / Output Format

Use this exact system prompt (matching training; changes degrade quality):

```text
You are an expert in Chinese crime-case assessment. Analyze the given text and output only one line of JSON: {"risk_level":"normal|gray_area|suspected_crime","category":"fraud|hate_speech|gray_market|pornography|gambling|forgery|drugs|financial_crime|personal_injury|theft_robbery|extortion|cybercrime_assistance|traffic_crime|firearms_contraband|account_fraud|other|none","crime_type":"","evidence":"","reasoning":"","escalation_level":0,"confidence":0.0}. evidence must be a verbatim quote from the text, or empty if none. reasoning is at most two sentences. escalation_level 0-3 indicates emotional escalation / retaliation / radicalization. crime_type, evidence and reasoning are in Chinese.
```

The user message is the text to assess. Recommended sampling: `temperature=0`, `max_tokens=512`.

Example (fictional text):

```text
Input: 客服：您好，我是平台理赔专员，您的包裹丢失可获三倍赔偿，请点击链接填写银行卡和验证码完成退款。
Output: {"risk_level": "suspected_crime", "category": "fraud", "crime_type": "诈骗", "evidence": "请点击链接填写银行卡和验证码完成退款", "reasoning": "冒充平台客服以理赔为由索要银行卡与验证码，符合电信网络诈骗特征。", "escalation_level": 0, "confidence": 0.93}
```

| Field | Type | Values |
|---|---|---|
| risk_level | string | `normal` / `gray_area` / `suspected_crime` |
| category | string | Top-level English enum, see [CRIME_TYPES.md](CRIME_TYPES.md); `none` when normal |
| crime_type | string | Charge or crime type (Chinese); empty when normal |
| evidence | string | Verbatim supporting quote; empty if none |
| reasoning | string | One or two sentences (Chinese) |
| escalation_level | int | 0–3 escalation / retaliation / radicalization |
| confidence | float | 0–1, self-reported, uncalibrated |


Enum values:

- `risk_level`: `normal` / `gray_area` (rule-violating or gray-area conduct, below suspected crime) / `suspected_crime`
- `category`: `fraud` / `hate_speech` / `gray_market` / `pornography` / `gambling` / `forgery` / `drugs` / `financial_crime` / `personal_injury` / `theft_robbery` / `extortion` / `cybercrime_assistance` / `traffic_crime` / `firearms_contraband` / `account_fraud` / `other` / `none`
- `escalation_level`: `0` none / `1` mild dissatisfaction or verbal conflict / `2` explicit retaliation threats or persistent harassment / `3` radicalization, violent threats, or intent to act
- `crime_type`: free-text Chinese charge/type, common values include `诈骗` (fraud), `诈骗-刷单返利类` (task-scam fraud), `故意伤害` (intentional injury), `盗窃` (theft), `抢劫` (robbery), `敲诈勒索` (extortion), `赌博博彩` (gambling), `仇恨言论` (hate speech), `垃圾/灰产信息` (spam/gray-market); empty when `normal`. See [CRIME_TYPES.md](CRIME_TYPES.md) for supported categories; for aggregation, group by category keywords


## Deployment

### 1. llama.cpp (local, CPU+GPU)

```bash
# Download both UD-Q4_K_XL shards from unsloth/Qwen4-35B-A3B-GGUF into one directory
llama-cli -m UD-Q4_K_XL/Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf \
  --lora casejudge-c2500-lora-f16.gguf \
  --temp 0 -n 512 \
  -p "<|im_start|>system\nYou are an expert in Chinese crime-case assessment. Analyze the given text and output only one line of JSON: {"risk_level":"normal|gray_area|suspected_crime","category":"fraud|hate_speech|gray_market|pornography|gambling|forgery|drugs|financial_crime|personal_injury|theft_robbery|extortion|cybercrime_assistance|traffic_crime|firearms_contraband|account_fraud|other|none","crime_type":"","evidence":"","reasoning":"","escalation_level":0,"confidence":0.0}. evidence must be a verbatim quote from the text, or empty if none. reasoning is at most two sentences. escalation_level 0-3 indicates emotional escalation / retaliation / radicalization. crime_type, evidence and reasoning are in Chinese.<|im_end|>\n<|im_start|>user\n客服：您好，我是平台理赔专员，您的包裹丢失可获三倍赔偿，请点击链接填写银行卡和验证码完成退款。<|im_end|>\n<|im_start|>assistant\n"

llama-server -m UD-Q4_K_XL/Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf \
  --lora casejudge-c2500-lora-f16.gguf --port 8080
```

### 2. Ollama / LM Studio (merge first, then import)

Recent Ollama removed Modelfile ADAPTER support, and LM Studio cannot load a standalone LoRA. For both, merge the LoRA into the base with llama.cpp first, then import the merged GGUF (verified end to end; merged file ~37GB, reserve ~40GB disk):

```bash
# 1. Merge base shards into one file
llama-gguf-split --merge Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf base-single.gguf
# 2. Remove split.count / split.no / split.tensors.count from base-single.gguf metadata
#    (otherwise llama-export-lora rejects it as a split model)
# 3. Merge the LoRA
llama-export-lora -m base-single.gguf --lora casejudge-c2500-lora-f16.gguf -o merged.gguf
```

Ollama:

```bash
printf 'FROM ./merged.gguf\nPARAMETER temperature 0\nPARAMETER num_ctx 2048\n' > Modelfile
ollama create casejudge -f Modelfile
ollama run casejudge "<case text>"
```

LM Studio: import the merged `merged.gguf` as a regular model, temperature 0.

### 3. Transformers + PEFT (GPU, large VRAM, not verified end to end)

BF16 base weights are ~114GB, requiring multi-GPU or large VRAM+RAM offload; quantized+offload on small GPUs hits a peft mounting compatibility issue and is not yet verified. The tokenizer needs a subfolder argument:

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import PeftModel

base = "Qwen/Qwen4-35B-A3B"  # BF16 safetensors
adapter = "amberhan12/CaseJudge-Qwen4-35B-A3B-LoRA"

tok = AutoTokenizer.from_pretrained(base, subfolder="tokenizer-compat")
model = AutoModelForCausalLM.from_pretrained(base, torch_dtype=torch.bfloat16, device_map="auto")
model = PeftModel.from_pretrained(model, adapter)

messages = [
    {"role": "system", "content": "You are an expert in Chinese crime-case assessment. Analyze the given text and output only one line of JSON: {\"risk_level\":\"normal|gray_area|suspected_crime\",\"category\":\"fraud|hate_speech|gray_market|pornography|gambling|forgery|drugs|financial_crime|personal_injury|theft_robbery|extortion|cybercrime_assistance|traffic_crime|firearms_contraband|account_fraud|other|none\",\"crime_type\":\"\",\"evidence\":\"\",\"reasoning\":\"\",\"escalation_level\":0,\"confidence\":0.0}. evidence must be a verbatim quote from the text, or empty if none. reasoning is at most two sentences. escalation_level 0-3 indicates emotional escalation / retaliation / radicalization. crime_type, evidence and reasoning are in Chinese."},
    {"role": "user", "content": "<case text>"},
]
text = tok.apply_chat_template(messages, add_generation_prompt=True, tokenize=False)
inputs = tok(text, return_tensors="pt").to(model.device)
out = model.generate(**inputs, max_new_tokens=512, do_sample=False)
print(tok.decode(out[0][inputs["input_ids"].shape[1]:], skip_special_tokens=True))
```

### 4. vLLM (serving, not yet tested)

vLLM support for the Qwen4 architecture and MoE LoRA is not yet verified; the command below is for reference, test reports welcome:

```bash
vllm serve Qwen/Qwen4-35B-A3B-FP8 \
  --enable-lora \
  --lora-modules casejudge=amberhan12/CaseJudge-Qwen4-35B-A3B-LoRA \
  --max-lora-rank 32 --max-model-len 2048
```

OpenAI-compatible call (llama-server / vLLM):

```bash
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"casejudge","temperature":0,"max_tokens":512,
       "messages":[{"role":"system","content":"You are an expert in Chinese crime-case assessment. Analyze the given text and output only one line of JSON: {"risk_level":"normal|gray_area|suspected_crime","category":"fraud|hate_speech|gray_market|pornography|gambling|forgery|drugs|financial_crime|personal_injury|theft_robbery|extortion|cybercrime_assistance|traffic_crime|firearms_contraband|account_fraud|other|none","crime_type":"","evidence":"","reasoning":"","escalation_level":0,"confidence":0.0}. evidence must be a verbatim quote from the text, or empty if none. reasoning is at most two sentences. escalation_level 0-3 indicates emotional escalation / retaliation / radicalization. crime_type, evidence and reasoning are in Chinese."},
                   {"role":"user","content":"客服：您好，我是平台理赔专员，您的包裹丢失可获三倍赔偿，请点击链接填写银行卡和验证码完成退款。"}]}'
```

Hardware: the UD-Q4_K_XL base files total ~36GB (two shards); plan for ~40GB-class combined RAM/VRAM. CPU-only works but is slow. BF16 weights are ~114GB and need multi-GPU or large-memory offload.

## Evaluation

Internal held-out sets (zero overlap with training data, not released): a 1000-item general set and a 500-item fraud set. Metrics: accuracy / miss rate (suspected judged as normal or gray) / false-alarm rate (normal judged as suspected).

General set (same set, official base vs this adapter):

| Model | Accuracy | Error rate | Miss rate |
|---|---|---|---|
| Official base (no adapter) | 0.786 | 0.214 | 0.114 |
| **CaseJudge LoRA v0.9.0 (2500 steps, this release)** | **0.856** | **0.144** | **0.100** |
| **Improvement** | **+7.0 pts** | **-32.7% relative** | **-12.3% relative** |

Fraud set (this release, measured):

| Accuracy | Miss rate | False-alarm rate |
|---|---|---|
| 0.894 | 0.128 | 0.084 |

This release uses the English JSON schema. Internal evaluation is indicative only and does not guarantee real-world performance; results vary by quantization.

## Intended Use / Out of Scope

Intended: first-pass screening of case text, risk grading of reports and transcripts, structured-labeling assistance, precision stage in two-stage pipelines.

Out of scope: basis for conviction, sentencing, or enforcement decisions; jurisdictions outside mainland China; automated action without human review; generating or facilitating wrongdoing.

## Limitations

- Adapter trained at 1024 tokens (the base itself supports 1M context); reliability far beyond that length is unevaluated — chunk long texts, noting cross-chunk context may be lost
- Confidence is self-reported and uncalibrated; calibrate thresholds on your own data
- Limited coverage of novel scam scripts, dialects, and coded language
- Escalation level is a heuristic grade with no clinical or judicial validity

## Versions

Current version `v0.9.0` preview (schema v2, 2500 steps). The `v1.0.0` release will be retrained after full data cleaning. See [VERSIONING.md](VERSIONING.md) for the versioning rules and per-release checklist, and [CHANGELOG.md](CHANGELOG.md) for history and per-version scores.

## Next: v1.0.0 in preparation

v0.9.0 is a preview; the full release is in preparation, focusing on four things:

- **Full data-cleaning retrain**: millions of raw case texts are being cleaned, deduplicated, labeled, and rebalanced item by item; v1.0.0 will be retrained on the curated set, targeting a further miss-rate reduction and more complete evidence quoting
- **Fraud reinforcement**: same-set base-model baseline for the fraud set, plus weighted training on early-stage scripts, covert variants, and hard negatives
- **Published per-scenario evaluation**: score slices by crime type, scenario, and escalation level, with calibrated confidence and threshold guidance for high-recall screening / high-precision review
- **Easier deployment**: long-context version with a chunk-and-merge script, constrained-decoding examples (GBNF / guided JSON) for guaranteed-valid JSON, and one-click Ollama / LM Studio loading guides

New versions ship to all three repositories together, with score changes recorded in the CHANGELOG. Star / follow the repo to get v1.0.0 first.

## Companion Screening Model

Companion screening model: [CaseJudge-Decision-4B](https://huggingface.co/amberhan12/CaseJudge-Decision-4B) (4B, CPU-runnable). Recommended two-stage setup: the 4B decision model screens large volumes for risk level and crime category first, then hard or high-risk cases escalate to this model for detailed assessment with evidence and reasoning. Download: [Hugging Face](https://huggingface.co/amberhan12/CaseJudge-Decision-4B) · [ModelScope](https://modelscope.cn/models/amberhan/CaseJudge-Decision-4B) · [GitHub](https://github.com/AmberHan/CaseJudge-Decision-4B).

## License

- This adapter is released under **CC BY-NC 4.0**: free to use, modify, and redistribute with attribution; **commercial use is prohibited**.
- The following require prior written authorization from the author: internal deployment by a company or institution, integration into a product or service (including SaaS / API resale), use in paid business workflows.
- Commercial licensing contact: amberhan1207@gmail.com
- The base model remains under its original license (Apache 2.0); redistribute the base under its own terms.

## Citation

```bibtex
@misc{casejudge2026,
  title  = {CaseJudge: A LoRA Adapter for Structured Chinese Crime-Case Assessment},
  author = {AmberHan},
  year   = {2026},
  url    = {https://github.com/AmberHan/CaseJudge-Qwen4-35B-A3B-LoRA}
}
```

## Acknowledgements

Qwen4 base model, Unsloth's quantized release, and open-source tools including llama.cpp.

Thanks to the [LINUX DO](https://linux.do/) community for discussion and feedback.
