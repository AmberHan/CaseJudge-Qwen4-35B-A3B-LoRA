# 版本管理 / Versioning

所有版本在 GitHub、Hugging Face、ModelScope 三处统一按本规则发布。

## 版本号

语义化版本 `vMAJOR.MINOR.PATCH`，三处仓库同号同步：

- **MAJOR**：输出 schema 不兼容变更（如字段增删、枚举改名）
- **MINOR**：数据更新、增量训练、效果提升，schema 兼容
- **PATCH**：文档修正、文件补齐，不换权重

当前定版：`v0.9.0` 预览版（schema v2，2500 步，官方底座 Qwen/Qwen4-35B-A3B）。全量数据清洗完成后重训的正式版为 `v1.0.0`；后续增量训练发布 `v1.1.0`、`v1.2.0`……；schema 再大改才升 `v2.0.0`。

## 每版发布清单

1. 权重文件：PEFT 标准名 `adapter_model.safetensors` + `adapter_config.json` + `chat_template.jinja`，GGUF 命名带训练步数（如 `casejudge-c2500-lora-f16.gguf`）；新版不覆盖旧版文件时在 CHANGELOG 注明对应关系
2. `VERSIONING.md` 与 `CHANGELOG.md` 随每版同步上传三处仓库根目录；`CHANGELOG.md` 新增一节：发布日期、底座、schema 版本、数据变化、评测分数（综合卷 / 诈骗卷）、文件 SHA256、已知问题
3. README 评测表更新为最新版分数，历史分数保留在 CHANGELOG
4. 发布前核对：部署指令实测（含 GGUF 挂底座推理）、示例输出与当前 schema 一致、授权条款未变、三处文件清单与哈希一致

## 回滚

任一版发现问题时，README 顶部标注问题版本与推荐回退版本，旧版文件不删除。
