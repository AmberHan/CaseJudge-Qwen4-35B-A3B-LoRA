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

# CaseJudge-Qwen4-35B-A3B-LoRA（案件研判插件）

[English](README.en.md) | 简体中文

下载与同步仓库：[GitHub](https://github.com/AmberHan/CaseJudge-Qwen4-35B-A3B-LoRA) · [Hugging Face](https://huggingface.co/amberhan12/CaseJudge-Qwen4-35B-A3B-LoRA) · [ModelScope](https://modelscope.cn/models/amberhan/CaseJudge-Qwen4-35B-A3B-LoRA)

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
| 底座 | [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)（官方底座，Apache 2.0）；GGUF 量化版用 [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) |
| 当前版本 | v0.9.0 预览版（2500 步）；数据清洗后重训版为 v1.0.0 |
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



## 部署

### 1. llama.cpp（本地 / CPU+GPU 混合）

```bash
# 底座 GGUF 从 unsloth/Qwen4-35B-A3B-GGUF 下载 UD-Q4_K_XL 两个分片，放同一目录
llama-cli -m UD-Q4_K_XL/Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf \
  --lora casejudge-c2500-lora-f16.gguf \
  --temp 0 -n 512 \
  -p "<|im_start|>system\nYou are an expert in Chinese crime-case assessment. Analyze the given text and output only one line of JSON: {"risk_level":"normal|gray_area|suspected_crime","category":"fraud|hate_speech|gray_market|pornography|gambling|forgery|drugs|financial_crime|personal_injury|theft_robbery|extortion|cybercrime_assistance|traffic_crime|firearms_contraband|account_fraud|other|none","crime_type":"","evidence":"","reasoning":"","escalation_level":0,"confidence":0.0}. evidence must be a verbatim quote from the text, or empty if none. reasoning is at most two sentences. escalation_level 0-3 indicates emotional escalation / retaliation / radicalization. crime_type, evidence and reasoning are in Chinese.<|im_end|>\n<|im_start|>user\n客服：您好，我是平台理赔专员，您的包裹丢失可获三倍赔偿，请点击链接填写银行卡和验证码完成退款。<|im_end|>\n<|im_start|>assistant\n"

# OpenAI 兼容服务
llama-server -m UD-Q4_K_XL/Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf \
  --lora casejudge-c2500-lora-f16.gguf --port 8080
```

### 2. Ollama / LM Studio（先合并，再导入）

新版 Ollama 已移除 Modelfile 的 ADAPTER 挂载，LM Studio 也不支持单独加载 LoRA。这两条通路需先用 llama.cpp 把 LoRA 合并进底座，生成完整 GGUF 再导入（已实测跑通，合并文件约 37GB，需预留约 40GB 磁盘）：

```bash
# 1. 合并底座分片为单文件
llama-gguf-split --merge Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf base-single.gguf
# 2. 删除 base-single.gguf 元数据中的 split.count / split.no / split.tensors.count 三个键
#    （不删 llama-export-lora 会拒绝分片模型；可用 gguf-py 的 gguf-dump / 任意 GGUF 元数据工具处理）
# 3. 合并 LoRA
llama-export-lora -m base-single.gguf --lora casejudge-c2500-lora-f16.gguf -o merged.gguf
```

Ollama 导入：

```bash
printf 'FROM ./merged.gguf\nPARAMETER temperature 0\nPARAMETER num_ctx 2048\n' > Modelfile
ollama create casejudge -f Modelfile
ollama run casejudge "客服：您好，我是平台理赔专员，您的包裹丢失可获三倍赔偿，请点击链接填写银行卡和验证码完成退款。"
```

LM Studio 导入合并后的 `merged.gguf` 作为普通模型加载，temperature 设为 0 即可。

### 3. Transformers + PEFT（GPU，需大显存，未端到端实测）

底座 BF16 权重约 114GB，需多卡或大显存+内存卸载；小显存卡的量化+卸载组合存在 peft 挂载兼容问题，暂未验证跑通。tokenizer 需指定子目录，写法如下：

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
    {"role": "user", "content": "客服：您好，我是平台理赔专员，您的包裹丢失可获三倍赔偿，请点击链接填写银行卡和验证码完成退款。"},
]
text = tok.apply_chat_template(messages, add_generation_prompt=True, tokenize=False)
inputs = tok(text, return_tensors="pt").to(model.device)
out = model.generate(**inputs, max_new_tokens=512, do_sample=False)
print(tok.decode(out[0][inputs["input_ids"].shape[1]:], skip_special_tokens=True))
```

### 4. vLLM（服务化，未实测）

vLLM 对 Qwen4 架构与 MoE LoRA 的支持尚未实测验证，以下命令仅供参考，欢迎反馈实测结果：

```bash
vllm serve Qwen/Qwen4-35B-A3B-FP8 \
  --enable-lora \
  --lora-modules casejudge=amberhan12/CaseJudge-Qwen4-35B-A3B-LoRA \
  --max-lora-rank 32 --max-model-len 2048
```

调用（OpenAI 兼容接口，llama-server / vLLM 通用）：

```bash
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"casejudge","temperature":0,"max_tokens":512,
       "messages":[{"role":"system","content":"You are an expert in Chinese crime-case assessment. Analyze the given text and output only one line of JSON: {"risk_level":"normal|gray_area|suspected_crime","category":"fraud|hate_speech|gray_market|pornography|gambling|forgery|drugs|financial_crime|personal_injury|theft_robbery|extortion|cybercrime_assistance|traffic_crime|firearms_contraband|account_fraud|other|none","crime_type":"","evidence":"","reasoning":"","escalation_level":0,"confidence":0.0}. evidence must be a verbatim quote from the text, or empty if none. reasoning is at most two sentences. escalation_level 0-3 indicates emotional escalation / retaliation / radicalization. crime_type, evidence and reasoning are in Chinese."},
                   {"role":"user","content":"客服：您好，我是平台理赔专员，您的包裹丢失可获三倍赔偿，请点击链接填写银行卡和验证码完成退款。"}]}'
```

硬件参考：UD-Q4_K_XL 底座文件约 36GB（两分片），内存+显存合计建议 40GB 级，纯 CPU 可运行但速度较慢；BF16 权重约 114GB，需多卡或大内存卸载。

## 效果

内部评测集（与训练数据零重叠，不公开）：综合卷 1000 条、诈骗专项卷 500 条。指标口径：准确率 / 漏判率（涉嫌判为正常或灰色）/ 误报率（正常判为涉嫌）。

综合卷（与官方底座同卷对比）：

| 模型 | 准确率 | 错误率 | 漏判率 |
|---|---|---|---|
| 官方底座（未微调） | 0.786 | 0.214 | 0.114 |
| **CaseJudge LoRA v0.9.0（2500 步，本版）** | **0.856** | **0.144** | **0.100** |
| **提升** | **+7.0 个百分点** | **相对下降 32.7%** | **相对下降 12.3%** |


诈骗专项卷（本版实测）：

| 准确率 | 漏判率 | 误报率 |
|---|---|---|
| 0.894 | 0.128 | 0.084 |

注：本版为英文 JSON schema 口径。内部评测仅供参考，不代表真实场景表现；不同量化精度结果会有差异。

## 适用与不适用

适用：案件文本初筛、举报/对话文本风险分级、结构化标注辅助、两段式流水线的精判环节。

不适用：作为定罪量刑或执法决定依据；中国大陆以外法域；未经人工复核的自动化处置；生成或美化违法内容。

## 局限

- 插件训练长度为 1024 tokens（底座本身支持 1M 上下文），远超此长度的文本研判可靠性未经评测，建议切分后逐段研判，跨段关联可能丢失
- 置信度为模型自评，未做概率校准，不宜直接作阈值依据，建议结合漏判/误报代价在自有数据上标定
- 对新型犯罪话术、方言与隐语覆盖有限
- 黑化等级为启发式分级，无临床或司法效力

## 版本

当前版本 `v0.9.0` 预览版（schema v2，2500 步）。数据清洗完成后重训的正式版为 `v1.0.0`。版本规则与每版发布清单见 [VERSIONING.md](VERSIONING.md)，历史变更与各版分数见 [CHANGELOG.md](CHANGELOG.md)。

## 下一阶段（v1.0.0 正式版筹备中）

v0.9.0 是预览版，正式版正在路上，重点做四件事：

- **全量数据清洗重训**：数百万条原始案件语料正在逐条清洗、去重、标注与配比，清洗完成后以精选数据重训 v1.0.0，目标是漏判率再降一档、证据原句引用更完整
- **诈骗专项再强化**：补齐底座同卷基线对照，针对早期话术、隐蔽变体与困难负例做专项加权训练
- **分场景评测公开**：按犯罪类型、场景与黑化等级拆分评测切片并公开分数，置信度做概率校准，给出高召回筛查 / 高精度复核两档阈值建议
- **部署更省心**：长文本版本（更长训练上下文）与分段研判合并脚本、约束解码示例（GBNF / guided JSON）保证输出恒为合法 JSON，Ollama / LM Studio 一键加载说明

新版本发布会在三处仓库同步更新并在 CHANGELOG 记录分数变化。欢迎 Star / 关注仓库，第一时间拿到 v1.0.0。

## 配套初筛模型

配套初筛模型：[CaseJudge-Decision-4B](https://huggingface.co/amberhan12/CaseJudge-Decision-4B)（4B，CPU 级别可跑）。建议两段式配合：先由 4B 决策模型对大批量文本做风险等级与犯罪大类初筛，疑难、高风险样本再升级本模型精判并输出证据与理由。下载：[Hugging Face](https://huggingface.co/amberhan12/CaseJudge-Decision-4B) · [ModelScope](https://modelscope.cn/models/amberhan/CaseJudge-Decision-4B) · [GitHub](https://github.com/AmberHan/CaseJudge-Decision-4B)。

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

底座 Qwen4、Unsloth 的量化发布与 llama.cpp 等开源工具。

感谢 [LINUX DO](https://linux.do/) 社区的交流与反馈。
