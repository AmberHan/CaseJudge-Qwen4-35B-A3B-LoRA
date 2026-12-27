# Changelog

## v0.9.0（2026-12-27 发布，预览版）

- 首个公开权重版本（CC BY-NC 4.0，商用须授权）
- 底座：官方 Qwen/Qwen4-35B-A3B（GGUF 量化版用 unsloth/Qwen4-35B-A3B-GGUF UD-Q4_K_XL）
- Schema v2：英文 JSON 字段，含 `category` 大类枚举；`crime_type`/`evidence`/`reasoning` 为中文
- 训练：2500 步 LoRA（r=16），25 万+ 语料池精选配比，涉嫌 / 正常 / 灰色均衡覆盖，诈骗专项强化
- 评测（内部评测集，与训练数据零重叠）：综合卷 1000 条准确率 0.856 / 错误率 0.144 / 漏判率 0.100（官方底座同卷 0.786 / 0.214 / 0.114，错误率相对下降 32.7%）；诈骗专项卷 500 条准确率 0.894 / 漏判率 0.128 / 误报率 0.084
- GGUF 权重已挂官方底座 UD-Q4_K_XL 实测推理通过（llama.cpp，诈骗 / 正常样本输出格式与判断正确）
- 下一版 v1.0.0：全量数据清洗完成后重训

文件 SHA256：

| 文件 | SHA256 |
|---|---|
| adapter_model.safetensors | a9d625df75e99ac27b10f9a4db10ee0877c220f42d98ef975a855a7534de90e9 |
| casejudge-c2500-lora-f16.gguf | 2bb85d5603bababea87430a1f72862749966f53c3c6155c12f72f5cbc91e11e0 |
| adapter_config.json | a07bc9d255300b6def09586ec205179e5b9b9978da12577f2271837edc2ec1e2 |
| chat_template.jinja | 50383841da44f207c2963a785171af043576cd160e905140878537cf72dd4e78 |
