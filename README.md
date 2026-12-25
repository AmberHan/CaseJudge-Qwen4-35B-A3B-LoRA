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

# CaseJudge-Qwen4-35B-A3B-LoRA（案件研判插件）

[English](README.en.md) | 简体中文

同步仓库：[GitHub](https://github.com/AmberHan/CaseJudge-Qwen4-35B-A3B-LoRA) · [Hugging Face](https://huggingface.co/amberhan12/CaseJudge-Qwen4-35B-A3B-LoRA) · [ModelScope](https://modelscope.cn/models/amberhan/CaseJudge-Qwen4-35B-A3B-LoRA)

面向中文犯罪案件文本的结构化研判 LoRA 插件。输入案件描述、聊天对话或举报文本，输出单行 JSON：`risk_level`（风险等级）、`category`（大类）、`crime_type`（犯罪类型）、`evidence`（证据原句）、`reasoning`（判断理由）、`escalation_level`（黑化等级，情绪升级 / 报复 / 极端化程度，0–3）与 `confidence`（置信度），可直接解析入库，或接「小模型粗筛 + 本插件精判」的两段式流水线。

> 本项目为社区微调作品，与阿里巴巴 / Qwen 团队无关。输出为辅助研判，不构成法律意见，重要案件请人工复核。

## 亮点

- **数据量大**：从 25 万+ 条中文案件语料中去重、清洗、配比精选训练，涉嫌 / 正常 / 灰色三类均衡覆盖，避免只会报案不会放行
- **数据新**：语料含近年新型电信网络诈骗真实对话形态与最新话术变体，不是拿老教材凑数；诈骗专项单独强化
- **类型丰富**：诈骗、盗窃、抢劫、毒品、赌博、非法集资、传销、敲诈勒索、故意伤害、寻衅滋事、危险驾驶、洗钱、帮信等主要犯罪类型全覆盖，另含灰产、仇恨言论等灰色地带与情绪升级（黑化）识别
- **结构化输出**：固定 JSON schema，下游零解析成本
- **低漏判优先**：训练与选型以漏判率优先、误报率其次
- **中国大陆法律口径**：罪名与判断标准按现行中国大陆法律
- **轻量插件**：LoRA adapter，挂载于 35B-A3B 底座（MoE，激活参数约 3B），Q4 量化即可本地运行

## 模型信息

| 项目 | 内容 |
|---|---|
| 底座 | [huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF)（Qwen4-35B-A3B，Apache 2.0） |
| 形式 | LoRA adapter（r=16），非完整模型，须配合底座使用 |
| 语言 | 中文输入；JSON 字段为英文，crime_type/evidence/reasoning 值为中文 |
| 上下文 | 底座原生支持 1M tokens；本插件在 1024 tokens 长度上训练，超长文本建议切分后逐段研判 |
| 许可证 | CC BY-NC 4.0（非商用）；商用须授权，见文末 |

## 输入 / 输出格式

System 提示须固定为（与训练一致，改动会影响效果）：

```text
You are an expert in Chinese crime-case assessment. Analyze the given text and output only one line of JSON: {"risk_level":"normal|gray_area|suspected_crime","category":"fraud|hate_speech|gray_market|pornography|gambling|forgery|drugs|financial_crime|personal_injury|theft_robbery|extortion|cybercrime_assistance|traffic_crime|firearms_contraband|account_fraud|other|none","crime_type":"","evidence":"","reasoning":"","escalation_level":0,"confidence":0.0}. evidence must be a verbatim quote from the text, or empty if none. reasoning is at most two sentences. escalation_level 0-3 indicates emotional escalation / retaliation / radicalization. crime_type, evidence and reasoning are in Chinese.
```

User 为待研判文本。采样建议：`temperature=0`，`max_tokens=512`。

示例（虚构文本）：

```text
输入：客服：您好，我是平台理赔专员，您的包裹丢失可获三倍赔偿，请点击链接填写银行卡和验证码完成退款。
输出：{"risk_level": "suspected_crime", "category": "fraud", "crime_type": "诈骗", "evidence": "请点击链接填写银行卡和验证码完成退款", "reasoning": "冒充平台客服以理赔为由索要银行卡与验证码，符合电信网络诈骗特征。", "escalation_level": 0, "confidence": 0.93}
```

字段说明：

| 字段 | 类型 | 取值 |
|---|---|---|
| risk_level | string | `normal` / `gray_area` / `suspected_crime` |
| category | string | 大类英文枚举，见 [CRIME_TYPES.md](CRIME_TYPES.md)；normal 时为 `none` |
| crime_type | string | 罪名或类型名（中文）；normal 时为空 |
| evidence | string | 原文中支撑判断的原句；无则为空 |
| reasoning | string | 一至两句理由（中文） |
| escalation_level | int | 0–3，情绪升级 / 报复 / 极端化程度 |
| confidence | float | 0–1，模型自评，未校准 |


枚举说明：

- `risk_level`：`normal` 正常 / `gray_area` 灰色地带（违规或灰产，未达涉嫌犯罪）/ `suspected_crime` 涉嫌犯罪
- `category`：`fraud` 诈骗 / `hate_speech` 仇恨言论 / `gray_market` 灰产 / `pornography` 色情 / `gambling` 赌博 / `forgery` 造假 / `drugs` 毒品 / `financial_crime` 金融违法 / `personal_injury` 人身伤害 / `theft_robbery` 盗窃抢劫 / `extortion` 敲诈勒索 / `cybercrime_assistance` 帮信与个人信息 / `traffic_crime` 交通违法 / `firearms_contraband` 枪支违禁品 / `account_fraud` 账号办卡 / `other` 其他 / `none` 无
- `escalation_level`：`0` 无情绪升级 / `1` 轻微不满或言语冲突 / `2` 明确报复威胁或持续骚扰 / `3` 极端化、暴力威胁或实施倾向
- `crime_type`：中文罪名或类型自由文本，常见取值如 `诈骗`、`诈骗-刷单返利类`、`故意伤害`、`盗窃`、`抢劫`、`敲诈勒索`、`赌博博彩`、`仇恨言论`、`垃圾/灰产信息` 等；`normal` 时为空。完整支持类别见 [CRIME_TYPES.md](CRIME_TYPES.md)，下游做统计聚合时建议按类别关键词归并

更多示例见仓库 `examples/`（均为虚构合成文本）。

## 部署

### 1. llama.cpp（本地 / CPU+GPU 混合）

```bash
# 底座 GGUF 从底座仓库下载（UD-Q4_K_XL 或更高精度）
llama-cli -m Qwen4-35B-A3B-UD-Q4_K_XL.gguf \
  --lora casejudge-lora.gguf \
  --temp 0 -n 512 \
  -p "<|im_start|>system\n<系统提示><|im_end|>\n<|im_start|>user\n<待研判文本><|im_end|>\n<|im_start|>assistant\n"

# OpenAI 兼容服务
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

加载底座 GGUF 后，在模型设置中加载 `casejudge-lora.gguf` 作为 LoRA adapter，temperature 设为 0。

### 4. Transformers + PEFT（GPU）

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
    {"role": "system", "content": "<系统提示，见上>"},
    {"role": "user", "content": "客服：您好，我是平台理赔专员，您的包裹丢失可获三倍赔偿，请点击链接填写银行卡和验证码完成退款。"},
]
inputs = tok.apply_chat_template(messages, add_generation_prompt=True, return_tensors="pt").to(model.device)
out = model.generate(inputs, max_new_tokens=512, temperature=0, do_sample=False)
print(tok.decode(out[0][inputs.shape[1]:], skip_special_tokens=True))
```

### 5. vLLM（服务化）

```bash
vllm serve huihui-ai/Huihui-Qwen4-35B-A3B-abliterated \
  --enable-lora \
  --lora-modules casejudge=AmberHan/CaseJudge-Qwen4-35B-A3B-LoRA \
  --max-lora-rank 16
```

调用（OpenAI 兼容接口，llama-server / vLLM 通用）：

```bash
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"casejudge","temperature":0,"max_tokens":512,
       "messages":[{"role":"system","content":"<系统提示，见上>"},
                   {"role":"user","content":"客服：您好，我是平台理赔专员，您的包裹丢失可获三倍赔偿，请点击链接填写银行卡和验证码完成退款。"}]}'
```

硬件参考：Q4 量化底座约需 30GB 级内存/显存（以底座仓库文件大小为准），纯 CPU 可运行但速度较慢；BF16 权重约 114GB，需多卡或大内存卸载。

## 效果

内部评测集（与训练数据零重叠，不公开）：综合卷 1000 条、诈骗专项卷 500 条。指标口径：准确率 / 漏判率（涉嫌判为正常或灰色）/ 误报率（正常判为涉嫌）/ JSON 可解析率。

| 模型 | 综合卷准确率 | 综合卷漏判率 | 诈骗卷准确率 | 诈骗卷漏判率 | JSON 可解析率 |
|---|---|---|---|---|---|
| 本插件底座（未微调） | 0.698 | 0.176 | — | — | — |
| 官方底座（未微调，供参考） | 0.786 | 0.114 | — | — | — |
| CaseJudge LoRA（300 步先行版实测） | 0.868 | 0.097 | 0.914 | 0.120 | — |

注：上表为 300 步先行版实测，v1.0.0（3000 步）评测完成后更新本表。内部评测仅供参考，不代表真实场景表现；不同量化精度结果会有差异。

## 适用与不适用

适用：案件文本初筛、举报/对话文本风险分级、结构化标注辅助、两段式流水线的精判环节。

不适用：作为定罪量刑或执法决定依据；中国大陆以外法域；未经人工复核的自动化处置；生成或美化违法内容。

## 局限

- 插件训练长度为 1024 tokens（底座本身支持 1M 上下文），远超此长度的文本研判可靠性未经评测，建议切分后逐段研判，跨段关联可能丢失
- 置信度为模型自评，未做概率校准，不宜直接作阈值依据，建议结合漏判/误报代价在自有数据上标定
- 对新型犯罪话术、方言与隐语覆盖有限
- 黑化等级为启发式分级，无临床或司法效力

## 版本

当前版本 `v1.0.0`（schema v2）。版本规则与每版发布清单见 [VERSIONING.md](VERSIONING.md)，历史变更与各版分数见 [CHANGELOG.md](CHANGELOG.md)。

## 发展路线

- 置信度校准与分场景阈值建议表（高召回筛查 / 高精度复核）
- 随新型犯罪话术持续增量训练，定期发布新版 adapter
- 黑化等级专项标注与分级评测
- 长文本版本（更长训练上下文）与分段研判合并脚本
- 约束解码示例（GBNF / guided JSON），保证输出恒为合法 JSON

## 授权

- 本插件以 **CC BY-NC 4.0** 发布：可自由使用、修改、再分发，须署名，**禁止商业用途**。
- 以下情形属于商业用途，须事先取得作者书面授权：企业或机构内部部署使用、集成进产品或服务（含 SaaS / API 转售）、用于收费业务流程。
- 商用授权联系：amberhan1207@gmail.com
- 底座模型遵循其原始许可证（Apache 2.0）；底座的再分发请遵循底座仓库条款。

## 引用

```bibtex
@misc{casejudge2026,
  title  = {CaseJudge: A LoRA Adapter for Structured Chinese Crime-Case Assessment},
  author = {AmberHan},
  year   = {2026},
  url    = {https://github.com/AmberHan/CaseJudge-Qwen4-35B-A3B-LoRA}
}
```

## 致谢

底座 Qwen4 与 huihui-ai 的量化发布、Unsloth / llama.cpp 等开源工具。
