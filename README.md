# 文学创作通用抽象引擎 v9.0

把十九世纪五大家的叙事手艺剥掉时代表皮，抽成题材无关、可正交组合的底层写作机制。给 AI 写小说用的五维全栈规范——现代都市、悬疑、历史、科幻、奇幻、纯文学，同一套编号通用。

| 层 | 内容 | 数量 |
| --- | --- | --- |
| 公理底座 | `AXIOM 1–8` 现实因果、心理实证、人格流动、叙述节制、叙事经济、语域真实、复调主体、张力压舱 | 8 条 |
| 剧情动力学 | `P01–P15` 五大范式 × 15 套参数化五拍骨架 | 15 套 |
| 行动动力学 | `A01–A05` 双极拉锯 / 惰性瘫痪 / 理念错位 / 反效用自证 / 良知跃迁 | 5 套 |
| 对话机制 | `D01–D05` 表里双轨 / 错位留白 / 观念击剑 / 预判自反 / 对偶落锤 | 5 套 |
| 语言肌理 | `L01–L05` 粗粝复沓 / 极简去饰 / 渐变光色 / 急促脉搏 / 高反差油画 | 5 套 |
| 中微观算子 | `M01–M19` 心理纵深、人物群像、视角示现、时空高压、结构因果五大功能域 | 19 项 |
| 稳压校准 | `C01–C11` 风格过拟合双向稳压律 | 11 项 |
| 反模式拦截 | `AP01–AP20` AI 伪文学高频病灶 | 20 类 |
| 质检门禁 | `G1–G8` 通用底座 + `C-I…C-V` 条件触发 | 两级 |

## 目录结构

```
SKILL.md                              主入口：预设、公理、流水线、路由表、门禁、模板
references/01-craft-operators.md      M01–M19 算子库
references/02-plot-dynamics.md        P01–P15 剧情动力学 + 11 套跨维度组装配方
references/03-dialogue-mechanics.md   D01–D05 对话机制
references/04-action-dynamics.md      A01–A05 行动动力学
references/05-prose-textures.md       L01–L05 语言肌理
references/06-calibration-antipatterns.md  C01–C11 稳压律 + AP01–AP20 反模式
```

按需加载：起盘只读 `02`，写人读 `04` 和 `03`，落笔读 `05`，打磨时从 `01` 挂 2–3 个算子，交付前跑 `06` + 两级门禁。

## 安装

- **DeepSeek Harness / 通用 skills 目录**：整个文件夹放进 `~/.dsh/skills/` 或对应宿主的 skills 目录即可，`name` 字段为 `literature-writing-generalized`
- **Claude Code / 其他支持 Agent Skills 的宿主**：放进该宿主的 skills 目录，或把 `SKILL.md` 作为项目说明直接挂载
- **纯对话使用**：只要把 `SKILL.md` 粘进上下文，它自己会按 §4 的按需加载规则去读 references

六套预设：`epic_dialectic` / `minimal_subtext` / `lyrical_typology` / `polyphonic_abyss` / `epic_contrast` / `modular_hybrid`。推荐用 `modular_hybrid` 跨维度自由组装。

## 许可

本仓库以 **Creative Commons Attribution 4.0 International（CC BY 4.0）** 发布，全文见 [LICENSE](./LICENSE)。

转载、修改、商用、再分发都可以，唯一要求是保留署名：

> 文学创作通用抽象引擎 v9.0 · 作者名或 ID · CC BY 4.0 · 本仓库链接

想换成更宽松的 MIT，或换成要求衍生作品同样开放的 CC BY-SA 4.0，直接替换 `LICENSE` 文件内容即可。仓库里只留一份许可文本，别同时放两份，否则 GitHub 的许可证识别会判断不清。

## 内容来源说明

技法体系提炼自托尔斯泰、契诃夫、屠格涅夫、陀思妥耶夫斯基、雨果的原作、书信与文论，五家原作均早已进入公有领域。文中的示范引文为短句引用并标注出处；中译本受译者版权保护，如需大段引用译文请自行取得授权，或改用自译、改写版本。
