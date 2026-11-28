# Interest Watchlist · AI 个人动态追踪

让 AI 按照你的兴趣清单，自动筛选人物、作品、品牌、机构和活动的新动态。

**选择对象 → 填写清单 → 执行 Skill → 接收简报**

## 使用方法

1. 下载并填写 [追踪清单模板](assets/watchlist-template.xlsx)，可从 [520 条候选记录](assets/candidates.csv) 中选择对象，也可自行添加。
2. 将本目录安装到支持 [Agent Skills](https://agentskills.io/specification) 的 AI 客户端，或将 [SKILL.md](SKILL.md) 与填写后的清单交给支持联网的 AI。
3. 输入：`使用 interest-watchlist，按照我的追踪清单生成本次动态简报。`
4. 如需每天自动推送，在支持定时任务的客户端设置运行时间，并确保任务能持续读取你的清单。

## 文件

| 文件 | 用途 |
| --- | --- |
| [SKILL.md](SKILL.md) | 核心执行规则：检索、核验、去重、输出 |
| [assets/watchlist-template.xlsx](assets/watchlist-template.xlsx) | 空白订阅表：对象、关注动态、频率等五个字段 |
| [assets/candidates.csv](assets/candidates.csv) | 可选候选库：8 大类、26 个细分领域、520 条记录 |

候选库不是默认订阅名单，记录尚未逐一核验最新活跃状态。请将填好的个人清单存放在私有位置，不要上传到公开仓库。自动执行与历史状态保存由客户端提供；本项目不包含后台调度程序。
