# aigc-suite-skills 安装方案

从完整仓库安装，保留以下目录的相对位置。

| 组件 | 是什么 | 缺了会怎样 |
|------|--------|-----------|
| `skills/` | 10 个工作流 Skill、10 个风格 Skill | 无法加载工作流 |
| `shared/` | 规则、数据契约、词典（规则/品牌词/运镜词/风格库） | skill 引用落空，检查无依据 |
| `tools/` | 机检、花钱门与剪辑入口脚本 | 无法执行仓库的校验与剪辑命令 |
| `vendor/ffmpeg-skill/` | 整集剪辑使用的本地渲染脚本 | 无法执行整集渲染 |

以下 Claude Code 命令使用 `~/aigc-suite-skills`。安装到其他位置时，将示例路径换成实际路径。

```bash
git clone https://github.com/nan1010082085/aigc-suite-skills.git ~/aigc-suite-skills
```

---

## 一、Claude Code（推荐）

skills 通过符号链接安装，仓更新即生效，不用重拷：

```bash
mkdir -p ~/.claude/skills
for s in ~/aigc-suite-skills/skills/*; do
  ln -s "$s" ~/.claude/skills/$(basename "$s")
done
ln -s ~/aigc-suite-skills/shared ~/.claude/skills/aigc-suite-shared
```

验证：新开会话输入「帮我把小说改编成分集剧本」，应触发 `novel-to-drama` skill。

- 卸载：删除 `~/.claude/skills/` 下各同名 symlink 与 `aigc-suite-shared`
- 升级：`cd ~/aigc-suite-skills && git pull`，无需重装
- 说明：skill 文档内 `shared/…`、`tools/…` 均以仓库根为基准；克隆路径固定后 agent 可直接解析

## 二、Cursor 与 Codex

在使用套件的项目根目录克隆公开仓库。

```bash
mkdir -p vendor
git clone https://github.com/nan1010082085/aigc-suite-skills.git vendor/aigc-suite-skills
```

在使用套件的项目 `AGENTS.md` 中登记任务路由。

```markdown
## 任务路由
- 小说改编 → 读并执行 vendor/aigc-suite-skills/skills/novel-to-drama/SKILL.md
- 想法创作 → 读并执行 vendor/aigc-suite-skills/skills/idea-to-drama/SKILL.md
- 分镜创作 → 读并执行 vendor/aigc-suite-skills/skills/storyboard-director/SKILL.md
- 人物素材 → 读并执行 vendor/aigc-suite-skills/skills/character-studio/SKILL.md
- 场景素材 → 读并执行 vendor/aigc-suite-skills/skills/scene-studio/SKILL.md
- 道具素材 → 读并执行 vendor/aigc-suite-skills/skills/prop-studio/SKILL.md
- 出视频执行 → 读并执行 vendor/aigc-suite-skills/skills/video-producer/SKILL.md
- 风格段 → 按 vendor/aigc-suite-skills/shared/style-library.md 选取剧目风格。现代都市题材未指定时读 style-photoreal
- 出片检查 → 读并执行 vendor/aigc-suite-skills/skills/shot-qa/SKILL.md
- 整集剪辑 → 读并执行 vendor/aigc-suite-skills/skills/episode-editor/SKILL.md
- 审片与回流 → 读并执行 vendor/aigc-suite-skills/skills/clip-review/SKILL.md
```

## 三、安装后自检

从套件根目录运行下面的命令确认工具可用。整集剪辑需要 Python 3.10+ 和 FFmpeg/ffprobe 6.1+。导出硬字幕时，用最后一条命令确认 `subtitles` 滤镜可用。

```bash
python3 tools/skill_lint.py skills/episode-editor
python3 tools/brand_scan.py --help
python3 tools/episode_edit.py --help
ffmpeg -version
ffprobe -version
ffmpeg -hide_banner -h filter=subtitles
```

整集剪辑的输入与命令见 [剪辑项目说明](../skills/episode-editor/references/edit-project.md)。
