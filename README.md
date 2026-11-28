# aigc-suite-skills

漫剧（AI 短剧）创作技能套件，包含 10 个工作流 Skill 和 10 个风格 Skill，覆盖剧本、素材（人物 / 场景 / 道具）、分镜、镜头生成、整集剪辑与成片核验。

套件重点是**场景转场连贯、剧情分镜和人物建模质量**。

## 从哪里开始

- **有想法或小说**。从原创或改编开始，按故事单元分集，交付剧本、视觉化标注和人物小传。正片至少 60 秒，时长由剧情节拍决定。
- **已有剧本，要做素材或镜头**。先锁定剧目风格，验收人物、场景和道具，再制作分镜。分镜预检通过并获本批批准后，按项目选定的后端生成视频。
- **已有验收镜头或口播素材**。提供锁版分镜或剪辑表、素材路径和版本，直接进入整集剪辑。口播按实测旁白时长安排画面和字幕。

### 执行图与 UML 时序图

[![端到端调用图，从剧本、素材和分镜到出片、整集剪辑与交付](docs/assets/diagrams/end-to-end.png)](docs/assets/diagrams/end-to-end.png)

<details>
<summary>展开素材验收图和两张 UML 时序图</summary>

**素材分流与验收**

[![人物、场景和道具的素材分流与验收流程](docs/assets/diagrams/asset-review.png)](docs/assets/diagrams/asset-review.png)

**锁版到生成**

[![从分镜锁版、预检与报价到生成验真的 UML 时序图](docs/assets/diagrams/shot-generation.png)](docs/assets/diagrams/shot-generation.png)

**整集剪辑**

[![从剪辑预检、渲染与字幕导出到整集审片的 UML 时序图](docs/assets/diagrams/episode-editing.png)](docs/assets/diagrams/episode-editing.png)

</details>

[Mermaid 源图与流程说明](docs/flow-map.md) · [调用示例](docs/flow-map.md#四实际调用示例)

## 人物设定卡实测

下列四张截图记录了 `mimo-2.6-pro` 按 `character-studio` 生成指令，再用即梦 SD 模型一次提交指令直接出图的结果。各档位可对照全身视图、面部细节与七格布局。 [人物设定卡指令骨架](skills/character-studio/references/character-prompts.md) · [素材验收流程](docs/flow-map.md#二素材分流与验收)

- **省积分选 SD 5.0 Flash（3 积分）**。本轮出图稳定，优先用于批量做人物设定卡。
- **画质优先选 SD 5.5（6 积分）**。本轮面部、发丝和服饰材质细节表现更好。
- **本轮不推荐 5.0 Pro（8 积分）、5.0 Lite 与 4.7**。人物效果或版式表现未达到预期。

积分为本轮记录，提交前以即梦实时报价为准。七格数量、视角和跨格一致性仍按实际产图验收。

![即梦 SD 5.0 Flash 的人物设定卡实测](docs/assets/character-sheets/sd-5-0-flash.webp)

![即梦 SD 5.5 的人物设定卡实测](docs/assets/character-sheets/sd-5-5.webp)

<details>
<summary>查看 SD 5.0 Pro 与 SD 5.0 Lite 对照</summary>

![即梦 SD 5.0 Pro 的人物设定卡对照](docs/assets/character-sheets/sd-5-0-pro.webp)

![即梦 SD 5.0 Lite 的人物设定卡对照](docs/assets/character-sheets/sd-5-0-lite.webp)

</details>

## Skills（20 个）

| 链路 | Skill |
|------|-------|
| 剧本 | [novel-to-drama](skills/novel-to-drama/SKILL.md) 小说改编 · [idea-to-drama](skills/idea-to-drama/SKILL.md) 想法原创 |
| 素材 | [character-studio](skills/character-studio/SKILL.md) 人物 · [scene-studio](skills/scene-studio/SKILL.md) 场景 · [prop-studio](skills/prop-studio/SKILL.md) 道具 |
| 分镜 | [storyboard-director](skills/storyboard-director/SKILL.md) 交付锁版指令、逐镜矩阵和小传注记 |
| 出片检查 | [shot-qa](skills/shot-qa/SKILL.md) 正文机检、锁版与素材对账、报价和本批批准 |
| 执行 | [video-producer](skills/video-producer/SKILL.md) 单镜生成、试产锁参和产物验真 |
| 剪辑 | [episode-editor](skills/episode-editor/SKILL.md) 按分镜合片，支持字幕、混音、本地审片与重剪 |
| 审片 | [clip-review](skills/clip-review/SKILL.md) 逐镜验收、整集审片和问题回流 |
| 风格 | 剧目全程使用同一风格。现代都市题材未指定时用 [真人实拍质感](skills/style-photoreal/references/style-profile.md#真人实拍质感都市漫剧默认档2026-11-29-用户定)。[韩系彩漫](skills/style-kr-webtoon/SKILL.md) 使用厚涂插画词组。[十种风格索引](shared/style-library.md) |

执行任务时直接读取对应的 `SKILL.md`，再按需读取它指定的参考章。生成参数和参考图传递方式按项目选定的后端配置。 [Skill 加载契约](shared/skill-load.md) · [后端适配](shared/backends.md)

## 素材三分工

| 素材 | 主资产 | 变体与验收 |
|------|--------|------------|
| **人物** | 从小传取外貌锚，按完整骨架文生 **16:9 七格设定卡**。左三格全身正、背、纯侧，右四格头部正、纯侧、后脑、眼部。 | 逐格验收后锁定参考图（REF）。挂本角已锁卡图生 **一张表情九宫格**，验收后裁切单张表情（EXP）入库。换装、角度和姿态按需挂已锁资产。[人物指令骨架](skills/character-studio/references/character-prompts.md) |
| **场景** | 无人空镜主图，锁定空间布局、固定物件和光影。 | 按分镜补机位或剧情变体。验收人物活动空间、光影、门向和陈设连续性。 |
| **道具** | 只为关键且需要独立使用的道具出主视图。固定装饰并入场景，普通物件用画面描述交代。 | 状态变体挂主图图生，保留造型比例。试嵌入后核对比例、光影和特写可读性。 |

剧本记录事件与台词，`characters/` 记录人设及状态时间轴，`assets.json` 与 `asset_registry.json` 登记视觉资产。人物指令、涉及角色的道具指令及该角色参与的分镜，随锁版交付 `bio-refs/<编号>.json`，供下游核对所用小传字段。生成调用传提示词正文，参考图按资产 ID 挂载。 [小传与注记格式](shared/character-bio-card.md#五落盘与引用约定) · [资产编号与挂载](shared/id-and-registry.md) · [剧本视觉化标注](skills/novel-to-drama/references/visual-annotation-template.md)

## 生成校验

**先预检，再报价，取得本批账单批准后才运行。** 逐镜对账使用项目本地锁版、注册表和检查记录，Notion 可按项目选用。机检之外，仍须人工核对时间码、镜头内容与实际产物。 [共享硬闸](shared/hard-gates.md)

| 闸 | 工具 | 拦什么 |
|----|------|--------|
| 指令预检 | `tools/prompt_selfcheck.py` | 视频正文的 1000 中文字门槛、六类写作锚和时长检查。人物及道具出图按需传小传校验参数。 |
| 矩阵预检 | `tools/pre_gen_gate.py` | 批检分镜细节、素材与小传注记、剧情落点和本地项目来源。 |
| 逐镜对账 | `tools/shot_gate.py --matrix` | 锁版正文一致性、生成调用的参考图资源、小传注记和本地放行状态。 |
| 花钱门 | `tools/credit_gate.py` | 报价后记录本批批准人与费用上限。 |
| 广告 | `tools/brand_scan.py` | 品牌 / 商标 / 包装词 |
| 产物验真 | `tools/trust_audit.py` | 核对本次提交后产生的新资源。 |

## 本地测试

有本地 `tests/` 时可运行以下检查。全新检出可按安装指南自检。 [安装后自检](docs/install.md#三安装后自检)

```bash
python3 -m pytest tests/ -q
sh tests/skill-smoke/run.sh   # 检查本地指令样本的正文
```

## 安装

```bash
git clone https://github.com/nan1010082085/aigc-suite-skills.git ~/aigc-suite-skills

# Claude Code（symlink，git pull 即更新）
mkdir -p ~/.claude/skills
for skill in ~/aigc-suite-skills/skills/*; do
  ln -s "$skill" ~/.claude/skills/"$(basename "$skill")"
done
ln -s ~/aigc-suite-skills/shared ~/.claude/skills/aigc-suite-shared
```

**Cursor / Codex** 可将完整仓库克隆到项目的 `vendor/aigc-suite-skills`，在 `AGENTS.md` 按任务指定 `SKILL.md`。安装时保留 `skills/`、`shared/`、`tools/` 和 `vendor/ffmpeg-skill/` 的相对位置。 [安装指南](docs/install.md)

## 整集剪辑

`episode-editor` 用锁版分镜或剪辑表与已验收的素材建立 `edit.json`，记录视频路径、裁切入出点、字幕和音轨。运行需要 Python 3.10+ 与 FFmpeg/ffprobe 6.1+，硬字幕另需 FFmpeg 的 `subtitles` 滤镜。 [剪辑项目说明](skills/episode-editor/references/edit-project.md) · [上游及 MIT 许可](vendor/ffmpeg-skill/UPSTREAM.md)

```bash
python3 tools/episode_edit.py /path/to/E01/edit.json --plan
python3 tools/episode_edit.py /path/to/E01/edit.json --cache /path/to/E01/edit-cache
```

硬字幕写入 `captions`。需要可开关的字幕轨时，省略 `captions`，在渲染命令加 `--soft-srt /path/to/E01/subtitles.srt`。换镜后更新素材版本、入出点和受影响的字幕，使用新的输出文件名并复用缓存。

交付版本化剪辑项目、MP4、渲染报告和本地 HTML 审片页。逐镜核验通过后，整集播放检查切点、字幕和音画。剪辑问题回剪辑项目修正，源素材问题按镜号回流。 [整集剪辑时序](docs/flow-map.md#五整集剪辑时序)

## WorkBuddy

平台入口包括专家团「漫剧制片厂」（`aigc-drama-studio`）和剧本、素材、虚拟导演三个独立专家（`drama-episode-writer`、`drama-asset-designer`、`drama-virtual-director`）。平台版本与能力以实际发布的包为准。

## DSH 插件

`dsh-plugin-aigc-skill` 在 DSH Web 设置中提供技能、共享规则与机器闸门的浏览入口。 [npm 包](https://www.npmjs.com/package/dsh-plugin-aigc-skill)

```bash
dsh plugin --profile web add dsh-plugin-aigc-skill
```

## 用途声明

- `tools/fanqie_ocr.py` 等抽取工具仅用于**个人创作素材的本地抽取**（本地渲染 + 系统 OCR，不做对抗、不分发原文），请遵守来源平台服务条款；本仓库不提供任何绕过付费 / 反爬的对抗手段。
- 示例与文档中的人名 / 道具 / 剧名均为**脱敏占位**；真实剧内数据不在本仓库；`tools/lora_registry.json` 为占位示例，真实注册表存项目侧。
