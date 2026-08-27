# 馏 · 分馏塔 pattern 库

18 块塔板，Fabric 规范，纯 markdown。每块塔板是一个独立的 `system.md`，可以单独用，也可以串成一座塔。

和 `extract_wisdom` 的区别在三处：**分层出料**（不同沸点的东西分开收，不揉成一份清单）、**残渣可查**（塔底专门报告被扔掉的是什么、扔得有没有风险）、**可复蒸**（馏分能再进一次塔，析出母题、冲突、缺口、动作）。

## 装

```bash
cp -r patterns/* ~/.config/fabric/patterns/
install -m 755 liu /usr/local/bin/liu     # 可选，串塔用
```

自定义 pattern 放在 `~/.config/fabric/patterns/` 下不会被 `fabric -U` 覆盖。

## 用

```bash
# 单块塔板
pbpaste | fabric -p distill_model
curl -s https://example.com/essay | fabric -p mind_blindspots

# 整座塔（各塔板并行）
cat transcript.txt | liu video
cat 芒格全集.txt   | liu mind > 芒格.md

# 复蒸：把上一轮的馏分再送一次
cat book.txt | liu book | liu redistill

# 跨来源合流
cat a.md b.md c.md | liu redistill
```

`liu --list` 看塔型。`LIU_MODEL=claude-sonnet-4-6 liu book` 指定模型。

## 塔型

| 塔 | 塔板（塔顶 → 塔底） |
|---|---|
| `general` | 决策 · 模型 · 主张 · 事实 · 残渣 |
| `video` | 决策 · 模型 · 话题 · 密度 · 残渣 |
| `book` | 决策 · 模型 · 骨架 · 比喻 · 残渣 |
| `mind` | 判断 · 否决 · 信念 · 表达 · 盲区 |
| `redistill` | 母题 · 冲突 · 缺口 · 动作 |

塔板互相不知道对方在做什么。这是故意的——一次调用出五个分区，模型会在分区之间自我协调，决策层容易退化成事实层的复述。分开跑，纯度更高。

## 出料格式

每条两行，第二行是成分标签：

```
- 当竞争对手降价时，先算清自己的边际成本再决定跟不跟
  · 推断 · 迁移度 85 · ⌐ 价格战打的是成本结构
```

- `原文 / 推断` — 原料里明说的，还是模型推的。防幻觉的地基。
- `迁移度 0-100` — 离开原语境后还能不能用。模型层看这个数，低于 60 的基本是伪装成模型的案例总结。
- `⌐ 锚点` — 不超过 20 字的原文定位片段，用来回查。

残渣层第二行不同：`· 无损 / 可能有损 · ⌐ 锚点`。复蒸层是 `· 合流 / 新推 · 依据 …`。

格式是可 grep 的：

```bash
grep -B1 '迁移度 9' 蒸馏.md      # 只看高迁移度的
grep -B1 '可能有损' 蒸馏.md      # 先看这次蒸馏丢了什么关键的
grep -A20 '## conflict' 复蒸.md  # 跨来源的矛盾点
```

## 在 Claude Code 里用

不需要 fabric CLI，pattern 就是 markdown：

```
读 ~/.config/fabric/patterns/mind_blindspots/system.md，
按它处理 ./interviews/ 下的全部文件
```

或者把塔型写进项目的 `CLAUDE.md`，让 Claude 每次自己串。

## 塔板清单

**通用**：`distill_fact` `distill_claim` `distill_model` `distill_move`
**口语**：`distill_topic`（按话题合流，不按时间切）`distill_dense`（高信息密度片段）
**书**：`distill_spine`（论证骨架 + 最薄一环）`distill_metaphor`（作者的核心比喻）
**人**：`mind_rules`（决策函数）`mind_veto`（否决线）`mind_beliefs`（不证自明的前提）`mind_dna`（可模仿的语言指纹）`mind_blindspots`（盲区与最强反例）
**质检**：`distill_residue`
**复蒸**：`redistill_theme` `redistill_conflict` `redistill_gap` `redistill_act`

## 已知的坑

- 长原料超上下文时 fabric 不会自动分块，先自己切，或者只跑 `distill_topic` 做一遍合流再进塔。
- `mind` 塔需要足够语料。三五篇文章出来的"决策函数"是噪音，判断层至少要能从多个不同案例里归纳出同一条规则。
- `redistill_conflict` 在单一来源上通常返回"无冲突"，这是对的。它的价值在跨来源。
