# category 与 crime_type 支持类型 / Supported Categories & Crime Types

`category` 为大类英文固定枚举（下表左列对应的英文代码见 README 枚举说明），下游统计聚合直接用它。`crime_type` 为中文自由文本（罪名或类型名），不是固定枚举：模型会根据文本输出最贴切的罪名，下表是训练覆盖的主要类别与代表性取值。未列出的刑法罪名也可能输出，此时 `category` 为 `other`。

`crime_type` is free-text Chinese (charge or type name), not a fixed enum. The table lists the main covered categories with representative values; other charges under mainland China criminal law may also be output. For aggregation, group values by category keywords.

| 类别 Category | 代表性取值 Representative values |
|---|---|
| 诈骗 Fraud | 诈骗、诈骗-刷单返利类、诈骗-冒充电商物流客服类、诈骗-贷款/代办信用卡类、诈骗-虚假网络投资理财类、诈骗-虚假征信类、诈骗-虚假购物/服务类、冒充熟人诈骗、冒充官方诈骗 |
| 仇恨言论与谩骂 Hate speech & abuse | 仇恨言论、谩骂引战 |
| 灰产与垃圾信息 Gray-market & spam | 垃圾/灰产信息、黑产广告、虚假广告 |
| 人身伤害 Personal injury | 故意伤害、寻衅滋事、聚众斗殴 |
| 赌博 Gambling | 赌博博彩、开设赌场 |
| 毒品与违禁药品 Drugs | 违禁药品交易、贩卖毒品、容留他人吸毒 |
| 金融违法 Financial crime | 非法吸收公众存款、传销、洗钱、地下黑贷、非法经营、违规提现 |
| 盗窃抢劫 Theft & robbery | 盗窃、抢劫、抢夺 |
| 证件票据造假 Forgery | 办假证、虚假证明、伪造国家机关公文证件印章、伪造身份证件 |
| 色情与招嫖 Pornography & solicitation | 招嫖色情、低俗色情、传播淫秽物品 |
| 账号与办卡 Account/card fraud | 虚假办卡、虚假手机卡 |
| 交通违法 Traffic crime | 危险驾驶、交通肇事 |
| 敲诈勒索 Extortion | 敲诈勒索 |
| 帮信与个人信息 Cybercrime assistance & personal data | 帮助信息网络犯罪活动、侵犯公民个人信息 |
| 枪支与违禁品 Firearms & contraband | 非法持有枪支弹药、走私 |
| 其他刑法罪名 Other charges | 故意杀人、强奸、非法拘禁、放火、职务侵占、受贿、掩饰隐瞒犯罪所得、污染环境、滥伐林木、妨害公务等 |

说明 / Notes:

- `risk_level=normal` 时 `crime_type` 为空；`gray_area` 时多为灰产、仇恨言论等灰色类型。
- 同一案件涉及多罪名时，`crime_type` 可能输出组合罪名（如「敲诈勒索罪、非法拘禁罪」）。
- 本表随版本更新，新增覆盖类型会在此登记。
