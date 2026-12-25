---
license: cc-by-nc-4.0
language:
  - zh
base_model: huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF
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

Mirrors: [GitHub](https://github.com/AmberHan/CaseJudge-Qwen4-35B-A3B-LoRA) · [Hugging Face](https://huggingface.co/amberhan12/CaseJudge-Qwen4-35B-A3B-LoRA) · [ModelScope](https://modelscope.cn/models/amberhan/CaseJudge-Qwen4-35B-A3B-LoRA)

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
| Base model | [huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF) (Qwen4-35B-A3B, Apache 2.0) |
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

More examples in `examples/` (all fictional).

## Deployment

### 1. llama.cpp (local, CPU+GPU)

```bash
llama-cli -m Qwen4-35B-A3B-UD-Q4_K_XL.gguf \
  --lora casejudge-lora.gguf \
  --temp 0 -n 512 \
  -p "<|im_start|>system\n<system prompt><|im_end|>\n<|im_start|>user\n<text><|im_end|>\n<|im_start|>assistant\n"

llama-server -m Qwen4-35B-A3B-UD-Q4_K_XL.gguf \
  --lora casejudge-lora.gguf --port 8080
```

### 2. Ollama

```dockerfile
# Modelfile
FROM ./Qwen4-35B-A3B-UD-Q4_K_XL.gguf
ADAPTER ./casejudge-lora.gguf
PARAMETER temperature 0
```

```bash
ollama create casejudge -f Modelfile
ollama run casejudge "客服：您好，我是平台理赔专员，您的包裹丢失可获三倍赔偿，请点击链接填写银行卡和验证码完成退款。"
```

### 3. LM Studio

Load the base GGUF, then load `casejudge-lora.gguf` as the LoRA adapter in model settings; set temperature to 0.

### 4. Transformers + PEFT (GPU)

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import PeftModel

base = "huihui-ai/Huihui-Qwen4-35B-A3B-abliterated"  # BF16 safetensors
adapter = "AmberHan/CaseJudge-Qwen4-35B-A3B-LoRA"

tok = AutoTokenizer.from_pretrained(base)
model = AutoModelForCausalLM.from_pretrained(base, torch_dtype=torch.bfloat16, device_map="auto")
model = PeftModel.from_pretrained(model, adapter)

messages = [
    {"role": "system", "content": "<system prompt above>"},
    {"role": "user", "content": "客服：您好，我是平台理赔专员，您的包裹丢失可获三倍赔偿，请点击链接填写银行卡和验证码完成退款。"},
]
inputs = tok.apply_chat_template(messages, add_generation_prompt=True, return_tensors="pt").to(model.device)
out = model.generate(inputs, max_new_tokens=512, temperature=0, do_sample=False)
print(tok.decode(out[0][inputs.shape[1]:], skip_special_tokens=True))
```

### 5. vLLM (serving)

```bash
vllm serve huihui-ai/Huihui-Qwen4-35B-A3B-abliterated \
  --enable-lora \
  --lora-modules casejudge=AmberHan/CaseJudge-Qwen4-35B-A3B-LoRA \
  --max-lora-rank 16
```

OpenAI-compatible call (llama-server / vLLM):

```bash
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"casejudge","temperature":0,"max_tokens":512,
       "messages":[{"role":"system","content":"<system prompt above>"},
                   {"role":"user","content":"客服：您好，我是平台理赔专员，您的包裹丢失可获三倍赔偿，请点击链接填写银行卡和验证码完成退款。"}]}'
```

Hardware: the Q4 base needs roughly 30GB-class RAM/VRAM (see base repo file sizes); CPU-only works but is slow. BF16 weights are ~114GB and need multi-GPU or large-memory offload.

## Evaluation

Internal held-out sets (zero overlap with training data, not released): a 1000-item general set and a 500-item fraud set. Metrics: accuracy / miss rate (suspected judged as normal or gray) / false-alarm rate (normal judged as suspected) / JSON parse rate.

| Model | General acc. | General miss | Fraud acc. | Fraud miss | JSON parse |
|---|---|---|---|---|---|
| Adapter base (no adapter) | 0.698 | 0.176 | — | — | — |
| Official base (no adapter, for reference) | 0.786 | 0.114 | — | — | — |
| CaseJudge LoRA (300-step preview, measured) | 0.868 | 0.097 | 0.914 | 0.120 | — |

Scores above are from the measured 300-step preview; the v1.0.0 (3000-step) results will replace them after evaluation. Internal evaluation is indicative only and does not guarantee real-world performance; results vary by quantization.

## Intended Use / Out of Scope

Intended: first-pass screening of case text, risk grading of reports and transcripts, structured-labeling assistance, precision stage in two-stage pipelines.

Out of scope: basis for conviction, sentencing, or enforcement decisions; jurisdictions outside mainland China; automated action without human review; generating or facilitating wrongdoing.

## Limitations

- Adapter trained at 1024 tokens (the base itself supports 1M context); reliability far beyond that length is unevaluated — chunk long texts, noting cross-chunk context may be lost
- Confidence is self-reported and uncalibrated; calibrate thresholds on your own data
- Limited coverage of novel scam scripts, dialects, and coded language
- Escalation level is a heuristic grade with no clinical or judicial validity

## Versions

Current version `v1.0.0` (schema v2). See [VERSIONING.md](VERSIONING.md) for the versioning rules and per-release checklist, and [CHANGELOG.md](CHANGELOG.md) for history and per-version scores.

## Roadmap

- Confidence calibration with per-scenario threshold guidance (high-recall screening / high-precision review)
- Periodic incremental training on emerging scam scripts, released as updated adapters
- Dedicated escalation-level labeling and per-level evaluation
- Long-context version and a chunk-and-merge assessment script
- Constrained-decoding examples (GBNF / guided JSON) for guaranteed-valid JSON output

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

Qwen4 base model, huihui-ai's quantized release, and open-source tools including Unsloth and llama.cpp.
