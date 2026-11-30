# Puzzle Design Skill · 实景解谜出题与关卡设计技能

> 一套沉淀自实景解谜方法论（*Puzzlecraft* / *Escape the Game* / Scott Nicholson）、线下商业标杆拆解、真实玩家避雷复盘，以及大型户外推理综艺《忙忙碌碌寻宝藏》玩法精华的 **AI 出题与审题 Skill**。

专门解决户外实景出题中最常见的三大痛点：**“坐在家里就能猜出来”、“整场全在数数填密码”、“先到者无聊、后到者陪跑”**。

---

## 一、怎么用？（3 种零门槛方式）

### 方式 1：直接把链接或 `SKILL.md` 发给 AI（最快）
如果你的 AI 工具支持联网读网页，直接把下面这个主提示词链接发给它即可：
- 主提示词直达链接（Raw）：`https://raw.githubusercontent.com/amiduai/puzzle-design-skill/main/SKILL.md`
- 或直接复制仓库里的 [`SKILL.md`](./SKILL.md) 全文粘贴进对话，再把你要用的点位照片/描述发给它。

### 方式 2：一键安装到 Agent 工具（Claude Code / Codex / Cursor / Antigravity）
```bash
npx skills add https://github.com/amiduai/puzzle-design-skill
```
或者直接克隆到本地个人 Skill 目录：
```bash
git clone https://github.com/amiduai/puzzle-design-skill.git ~/.agents/skills/puzzle-design
```

### 方式 3：下载安装包上传（Claude Desktop / Claude.ai）
直接下载 [`dist/puzzle-design.skill`](./dist/puzzle-design.skill)（或 [`dist/puzzle-design.zip`](./dist/puzzle-design.zip)），在 **Settings → Capabilities / Skills → Upload skill** 中上传即可。

---

## 二、推荐提问模板

### 1. 给某个真实点位出新题
> “请按 `puzzle-design` 规范帮我设计第 X 关谜题：  
> - **地点与实景**：[附上点位描述或照片，比如：百年老井 / 古建牌匾 / 彩窗]  
> - **手里已有道具**：[比如：《折叠地图》《通用密码本》《红色滤镜片》]  
> - **上一关产出 / 本关目标**：[比如：上一关用过“数数”，这关希望用归纳或空间对齐，推出下一站门牌号]”

### 2. 给写好的题目草稿排雷 / 升级
> “请用 `puzzle-design` 里的 3×5 矩阵和避雷红线，评审下面这道题：  
> [贴出题面和答案]  
> 重点检查：能不能在家蒙出来？是不是又退化成数数？有没有多解或盲猜风险？”

### 3. 策划《忙忙碌碌寻宝藏》风格的多队寻宝局
> “请用 `puzzle-design` 的综艺技法库，帮我策划一场 N 人分 4 队的公园/街区寻宝局：  
> - 4 队开局道具模态不同（防抄作业），最后收束到同一个终点；  
> - 包含 1 套“一物多吃”道具复用、三层隐藏设计，以及终局“赢家盲区 / 宝藏猎人”防陪跑反转。”

### 4. 一口气设计一整条“环环相扣”的 6 关单线剧本
> “请用 `puzzle-design` 的单线咬合设计法，围绕[地点/街区]帮我串联一条 6 关环环相扣的主线：  
> - 要求：开局道具一物多吃、第 1 关埋的伏笔在终局回旋反转、每关用“解谜即寻路”找下一站、相邻两关题型绝不重复；  
> - 给出整条线的齿轮咬合表 + 每关的实体道具与 3 级提示。”

---

## 三、仓库内容导航

| 文件 | 核心内容 |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | **主工作流**：4 条出题红线（含 `X=(X明,X采,X库)` 三缺一防抄公式）+ 5 步出题法 + 3 级递进提示 + 自检清单 |
| [`references/chain_design_recipes.md`](./references/chain_design_recipes.md) | **单线环环相扣设计法**：5 大咬合齿轮 + 综艺 10 步全链路解剖 + 3 套拿来即用的 6 关完整配方（护宝悬疑 / 茶楼内鬼 / 规则怪谈） |
| [`references/matrix_3x5_and_book_anatomy.md`](./references/matrix_3x5_and_book_anatomy.md) | **3×5 正交矩阵**：明规/暗规归纳/破规 × 提取/映射/变换/规划/约束收敛 + 隐写定位 + `E1–E8` 三媒介切分 |
| [`references/knowledge_and_mechanisms.md`](./references/knowledge_and_mechanisms.md) | **知识与机制库**：12 大知识工具箱 × 12 大实景核心机制 × 6 大实物与数字结合范式 |
| [`references/variety_show_mechanisms.md`](./references/variety_show_mechanisms.md) | **综艺高阶技法**：提炼自《忙忙碌碌寻宝藏》的 8 种零贴纸题型、多线单点收束、三层隐藏、赢家盲区与宝藏猎人 |
| [`references/escape_flow_and_playtest.md`](./references/escape_flow_and_playtest.md) | **流控与排雷**：8 条实景产品死亡红线（100~350m 步距/永久物锚定等）、关卡流控与盲测 4 指标 |
| [`references/puzzlecraft_and_story_bank.md`](./references/puzzlecraft_and_story_bank.md) | **构造与侦探库**：*Puzzlecraft* 谜题构造法、地点五步法（`F/L/X/P` 事实标签）与 18 类侦探诡计 |
| [`dist/`](./dist/) | 打包好的 [`puzzle-design.skill`](./dist/puzzle-design.skill) 与 [`puzzle-design.zip`](./dist/puzzle-design.zip) |
