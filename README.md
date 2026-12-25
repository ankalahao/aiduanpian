# 《Work, Work》—— 魔兽争霸 AI 短片 · 完整制片包

> **Logline（一句话故事）**：杜隆塔尔的同一日黎明，一名兽人苦工与一名兽人战士，在两条战线上做着同一件事——为部落流汗，为部落流血。黄昏归营，他们在篝火旁相遇，把"For the Horde"还给了真正配得上它的人。
>
> **片长**：60 秒
>
> **基调**：好莱坞实拍 CG 真实感（ILM/WETA 级 PBR 渲染）+ 严格保留魔兽视觉 DNA · 纯魔兽争霸世界观
> **形式**：AI 生成（即梦 Seedream 2.0 + 即梦 Seedance 2.0）+ 真人配音 + Suno 配乐
> **主题**：英雄的史诗，是无数没有名字的人用同一种疲惫堆出来的
> **剪辑哲学**：**主题呼应剪辑（thematic match cut）**——不是 MV 那种图像镜像，而是真正的电影 CG 语法（v3 关键升级）

---

## 制片包目录

| # | 文档 | 内容 | 给谁用 |
|---|------|------|--------|
| 00 | [方案_魔兽争霸AI短片.md](方案_魔兽争霸AI短片.md) | 项目总览 / 立意 / 工具链 | 老板 / 投资人 / 自己 |
| 01 | [docs/01_角色设计.md](docs/01_角色设计.md) | 4 个角色档案、服装、武器、心理弧光、一致性 Prompt | 美术 / Prompt 工程师 |
| 02 | [docs/02_场景设计.md](docs/02_场景设计.md) | 5 大场景的地貌、建筑、道具、光照、色温 | 美术 / 画分镜 |
| 03 | [docs/03_剧情与剧本.md](docs/03_剧情与剧本.md) | 三幕结构 + 情感曲线 + 18 镜头完整剧本 | 导演 / 剪辑 |
| 04 | [docs/04_视听风格.md](docs/04_视听风格.md) | 摄影、调色、美术、字体、音乐、音效全规范 | 摄影 / 调色 / 声音 |
| 05 | [docs/05_Prompt总表.md](docs/05_Prompt总表.md) | 18 镜头 × Seedream 2.0 + Seedance 2.0 双 Prompt（可复制即用） | AI 操作员 |
| 06 | [docs/06_音轨表.md](docs/06_音轨表.md) | 精确到 0.5 秒的 BGM / 对白 / 音效时间码 | 剪辑 / 混音 |
| 07 | [docs/07_制片包.md](docs/07_制片包.md) | 排期、预算估算、资产清单、投放策略 | 制片 / 项目管理 |

---

## 主创信息

| 角色 | 备注 |
|------|------|
| 编剧 / 导演 / 制片 | ankalahao（maintainer） |
| AI 操作 | ankalahao + Kiro |
| 配音 | 魔兽原声（"Work, work" / "For the Horde"）+ ElevenLabs / Fish Audio |
| 配乐 | Suno v4（双段式定制） |
| 后期 | DaVinci Resolve（必须）+ After Effects（字幕特效） |

## 项目阶段标记

- [x] 立意定稿
- [x] 结构定稿（双线平行 + 镜像剪辑 v1）
- [x] 完整制片包成稿（v1）
- [x] **风格升级 v2（ILM/WETA 真实感 + 即梦 Seedream/Seedance 2.0 工具链）**
- [x] **剪辑哲学升级 v3（图像镜像 → 主题呼应剪辑；角色个体差异最大化）**
- [ ] 角色锚定图测试通过
- [ ] 18 镜头关键帧出图
- [ ] 18 镜头视频抽卡
- [ ] 配乐 / 配音 / 音效定版
- [ ] 剪辑 v1
- [ ] 调色 / 终混 / 字幕
- [ ] 投放

## 文件夹结构

```
aiduanpian/
├── README.md                       # 你正在看的这个
├── 方案_魔兽争霸AI短片.md            # 项目总览
├── docs/                           # 7 本制片分册
│   ├── 01_角色设计.md
│   ├── 02_场景设计.md
│   ├── 03_剧情与剧本.md
│   ├── 04_视听风格.md
│   ├── 05_Prompt总表.md
│   ├── 06_音轨表.md
│   └── 07_制片包.md
└── assets/                         # 实际生产资产存放（开工后）
    ├── references/                 # 视觉参考截图
    ├── characters/                 # 角色一致性图（Seedream 锚定图）
    └── scenes/                     # 场景关键帧
```

---

## About this project (English)

**aiduanpian** is an open production package for AI-generated short films. It documents a complete, reproducible workflow — from concept and screenplay to character/scene design, shot-by-shot prompt tables (image + video models), audio cue sheets timed to 0.5s, and a post-production plan — so other creators can adapt the same pipeline to their own AI short-film projects.

### What's inside

- `docs/01_角色设计.md` — character sheets, costumes, weapons, consistency prompts
- `docs/02_场景设计.md` — locations, lighting and color-temperature specs
- `docs/03_剧情与剧本.md` — three-act structure and full 18-shot screenplay
- `docs/04_视听风格.md` — cinematography, grading, typography, music and sound design
- `docs/05_Prompt总表.md` — copy-ready prompts for every shot (image + video)
- `docs/06_音轨表.md` — BGM / dialogue / SFX cue sheet
- `docs/07_制片包.md` — schedule, budget estimate, asset list, distribution plan

### How to use

Start with `方案_魔兽争霸AI短片.md` for the concept and toolchain, then work through `docs/` in order. The prompt tables are model-agnostic in structure and can be adapted to other image/video generation tools.

### Maintenance & contributing

This project is actively maintained by its primary maintainer, [@ankalahao](https://github.com/ankalahao), who reviews issues and pull requests, updates the prompt tables as generation models evolve, and manages releases. Issues and PRs are welcome — especially prompt improvements, workflow adaptations for other models, and translations.

### License

The original documentation and workflow in this repository are licensed under [CC BY 4.0](LICENSE). This is a non-commercial fan project: Warcraft and related intellectual property belong to Blizzard Entertainment, and this project is not affiliated with or endorsed by Blizzard.
