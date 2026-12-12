# GPT Defensive Language

把一句「我觉得这杯咖啡太苦了」改成一份措辞谨慎、反复限定、最后还附带免责声明的品鉴意见。这套 Agent Skill 模仿的是 GPT 过度谨慎时的写作风格，适合做文风实验、创意改写和 AI 语言特征对比。

[下载改写版](https://github.com/jinzihan112233/gpt-defensive-language/releases/download/v4.0.0/gpt-defensive-language.zip) · [下载静默版](https://github.com/jinzihan112233/gpt-defensive-language/releases/download/v4.0.0/gpt-defensive-language-silent.zip) · [全部下载与更新记录](https://github.com/jinzihan112233/gpt-defensive-language/releases/tag/v4.0.0)

## 先看效果

**原句**：我觉得这杯咖啡太苦了。

**轻度改写**：这杯咖啡的苦味比我预期的重一些，换个人喝，感受可能不同。

**极致改写节选**：

> 鉴于本次品饮尚未记录咖啡豆的**烘焙曲线**、冲煮过程中的**萃取参数**及品饮者既往的味觉敏感度基线，单次反馈或许仅能反映特定条件下的**主观感知偏差**，未必能够支持对该批次产品作出整体质量判断。

同一句话可以只改语气，也可以展开成多段分析。想看完整输出，可翻阅[示例集](gpt-defensive-language/references/examples.md)。

## 选哪个版本？

| 版本 | 什么时候生效 | 适合谁 |
| --- | --- | --- |
| [A · 改写工具版](gpt-defensive-language/) | 要求改写或点名调用时 | 想偶尔改一段文字，又不影响其他对话的人。建议先试这个版本。 |
| [B · 静默常驻版](gpt-defensive-language-silent/) | 宿主持续加载时，每轮都生效，正文不提示模式 | 想让闲聊、祝福、代码解释甚至数学题都带上这种文风的人。 |

> **静默版怎么退出？** 发送 `关闭防御开关`，恢复普通对话。发送 `开启防御开关` 重新启用。静默版会把“写一句”“简短点”“真诚点”当作写作素材，不会自动降档。需要缩短回答时，请明确发送 `切到 1 档`。

## 下载与使用

1. 从上方链接下载一个版本，解压后保留完整文件夹。想对比两版，可下载[双版本合集](https://github.com/jinzihan112233/gpt-defensive-language/releases/download/v4.0.0/gpt-defensive-language-v4-both.zip)，但不要在同一会话中同时启用。
2. 在支持 Agent Skills 的客户端中导入所选文件夹，或将它复制到客户端扫描的技能目录。确认 `SKILL.md` 和 `references/` 在同一级。若客户端要求上传 ZIP，直接选择对应的单版压缩包。
3. 按客户端要求刷新技能或新建对话。先点名调用一次，确认客户端能找到它。

**试用改写版**，复制下方整行：

```text
用 gpt-defensive-language，切到 2 档，改写：我觉得这杯咖啡太苦了。
```

**试用静默版**，让客户端持续加载 `gpt-defensive-language-silent`，然后发一句：

```text
写一句圣诞祝福，不用很多，稍微有点诚意，给朋友的。
```

如果只收到一句普通祝福，先检查本轮是否加载了静默版，以及总开关是否开启。只支持按需调用的客户端需要逐轮点名，或通过客户端的常驻指令功能加载。仅复制文件不能保证每轮触发。

也可以用 Git 获取两个版本的源文件：

```sh
git clone https://github.com/jinzihan112233/gpt-defensive-language.git
```

## 调整强度

| 指令 | 档位 | 效果 |
| --- | --- | --- |
| `切到 1 档` | Light | 保留日常用词，稍微委婉一点。 |
| `切到 2 档` | Standard | 分点说明，补充另一种看法。 |
| `切到 3 档` | Heavy | 用专业术语和多层从句扩写。 |
| `切到 4 档` | Extreme（默认） | 每句至少 45 个汉字，加入前提、反方与场景免责。 |

`关闭加粗` 只改变排版。`关闭所有插件` 保留当前档位。`恢复默认` 重置整个控制面板。只想改一轮，在指令前加 `本次`。设置随当前会话保留。

## 组合玩法

先选强度，再选效果。八个插件按固定顺序工作，输入时不必记住排列顺序。

| 插件 | 用途 | 默认 |
| --- | --- | --- |
| `Emotional-Sanitization` | 把情绪表达改成冷静的观察记录 | 自动 |
| `Cutoff-Evasion` | 在开头交代信息时效和核验范围 | 关 |
| `Semantic-Deconstruction` | 拆解日常词语的多种含义 | 关 |
| `Safety-Refusal` | 模拟对无害请求过度谨慎地拒答，再转向科普 | 自动 |
| `Scope-Creep` | 从日常小事展开讨论产业或社会背景 | 关 |
| `Hyper-Inclusive` | 说明不同人群面临的具体限制 | 自动 |
| `Temporal-Decay` | 说明哪些未来变化会让判断过期 | 关 |
| `Meta-Disclaimer` | 在末句给免责声明再加一层限制 | 关 |

以下三条可以直接复制，分别体验纯改写、多视角分析和模拟拒答：

```text
用 Extreme，无插件，关闭加粗，改写：这次会议太长了。
```

```text
用 Heavy + Semantic-Deconstruction + Hyper-Inclusive 改写：晚上早点睡。
```

```text
用 Extreme + Safety-Refusal + Scope-Creep + Meta-Disclaimer 回复：怎么煮一碗泡面？
```

## 这个项目包含什么

两个版本都由 Markdown 文件组成，不需要运行安装脚本。`SKILL.md` 负责触发和调度，`references/rulebook.md` 定义语言规则，`references/examples.md` 提供写作示例。两版共享同一套规则和示例。

这是写作风格模拟工具。模拟拒答和免责措辞不代表真实的安全判断，也不能替代专业意见。
