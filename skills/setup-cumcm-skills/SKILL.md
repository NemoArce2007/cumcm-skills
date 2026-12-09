---
name: setup-cumcm-skills
description: 在赛题工作区初始化 CUMCM 目录、contest-state.json 与忽略规则。在第一次使用本技能包、或目录里还没有 contest-state.json 时使用。不要在已初始化且用户只想建模时使用。
license: MIT
metadata:
  author: cumcm-skills
  version: "0.1.0"
  invocation: user
  graph-node: R0
disable-model-invocation: true
---

# setup-cumcm-skills

只建工作区，不解题。

## 何时使用

必须使用：当前目录没有 `contest-state.json`；用户说「初始化」「搭目录」。

禁止使用：已经初始化且用户要读题/写论文。不要覆盖已有 `data/raw`。

## 循环

目标：目录与状态文件就位，且原始数据目录可写但为空或仅有用户已放文件。

`max_rounds`: 2

## 步骤

1. 确认 cwd 是赛题仓库。如果 cwd 是本 skills 开源仓库（存在 `skills/contest-run`）→ 停，要求用户换到赛题目录。
2. 创建：`problem/` `data/raw/` `data/processed/` `src/` `scripts/` `configs/` `results/figures/` `results/tables/` `results/logs/` `paper/` `support/`。
3. 询问工作区还缺少的设置：年份、题号（A/B/C…，未选题可留空）、论文语言（`zh` / `en`）、论文引擎（`latex` / `word`）。
4. 若没有 `contest-state.json`，用用户的设置替换下例中的对应值，在赛题工作区根目录创建状态文件。未选题时 `problem_id` 写空字符串。若状态文件已存在，只补充用户确认的缺失设置，保留原有字段、数据和 `status`。

   ```json
   {
     "schema_version": "0.1.0",
     "contest": { "year": 2026, "problem_id": "", "language": "zh" },
     "status": "uninitialized",
     "problems": [],
     "paper": { "engine": "latex" }
   }
   ```

5. 确保赛题仓库 `.gitignore` 含 `.env`、身份类文件；提醒用户不要把 `problem/` 推到公开 remote。
6. 若 `paper/` 下没有已有稿件或模板，先从当前客户端加载 `setup-cumcm-skills/SKILL.md` 的技能目录找到同级技能 `paper-write`；也可以用当前客户端实际加载的 `paper-write/SKILL.md` 定位其目录。LaTeX 将其中的 `assets/latex/` 复制到 `paper/latex/`，Word 将 `assets/word/outline.md` 复制到 `paper/word-outline.md`。未安装 `paper-write` 时，提示用户先安装该技能；保留已创建的工作区和状态。重复运行时保留已有论文文件。

## 验收

- [ ] `contest-state.json` 可解析，新建文件包含上例所列字段和用户确认的设置
- [ ] 论文模板已复制、已有论文文件已保留，或已告知用户缺少 `paper-write`
- [ ] 上列目录存在
- [ ] 未删除用户已有数据文件
- [ ] 当前仓库不是误初始化在 skills 源码仓（除非用户明确要求）

## 输出

写入 `contest.*` 和 `paper.engine`。新建工作区的 `status` 为 `uninitialized`，由 `grill-problem` 在锁定题目后更新。

## 下一跳

`grill-problem`（用户确认题号后）。不要自动开始写论文。
