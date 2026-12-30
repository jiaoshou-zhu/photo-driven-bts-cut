# 花絮粗剪（照片驱动 / 无参考图）· Agent Skill

**智能粗剪花絮，挑出最有价值的内容。**

拍完一堆花絮视频懒得翻？它有两种用法：**有挑好的精修照片**，就自动找出每张照片是在哪段视频里拍的，把这些镜头和笑闹、互动这类热闹画面留下来；**没有参考图**，也能直接按画面质量粗剪，去掉没拍人的画面和无效抖动。最后剪成一条条竖屏粗剪素材。

> 它是一个**粗剪提效工具**，帮你把海量花絮缩到可精剪的范围；出来的是粗剪素材，不是可以直接交付的成片。精剪、调色、配乐和最终成片，仍然由你人工完成。

## 兼容哪些 AI 助手

它只是一份 Markdown 技能说明（`SKILL.md` + `references/`），不含可执行脚本，凡支持 Agent Skills 的宿主都能用：

| 宿主 | 技能目录 |
|---|---|
| WorkBuddy | `~/.workbuddy/skills/` |
| Codex CLI | `~/.codex/skills/` |
| Claude Code | `~/.claude/skills/` |
| 其它支持 Agent Skills 的工具 | 它自己的 skills 目录 |

同一份文件夹可以符号链接到多处，不必复制。命令、判据、目录分层和校验完全相同，不依赖任何宿主专有能力。

## 怎么装

**方式 A：下载 zip（最省事）**

1. 在本仓库点 `Code → Download ZIP`，或直接下载 `photo-driven-bts-cut.zip`；
2. 解压得到 `photo-driven-bts-cut/` 文件夹；
3. 把整个文件夹放进你所用宿主的技能目录（见上表，Mac 可在访达按 ⌘⇧G 输入路径）；
4. 新开一个对话，说「按照片剪花絮」就会触发。

**方式 B：git clone**

```bash
# WorkBuddy
git clone https://github.com/jiaoshou-zhu/photo-driven-bts-cut.git ~/.workbuddy/skills/photo-driven-bts-cut

# Codex CLI（或 Claude Code：换成 ~/.claude/skills/photo-driven-bts-cut）
git clone https://github.com/jiaoshou-zhu/photo-driven-bts-cut.git ~/.codex/skills/photo-driven-bts-cut
```

以后更新只需在该目录 `git pull`。

**方式 C：把链接丢给 AI，让它自己装**

```
帮我安装这个「花絮粗剪」技能（放到你的技能目录），装好后告诉我怎么用：https://github.com/jiaoshou-zhu/photo-driven-bts-cut
```

> 注意：不要只复制 `SKILL.md`，`references/workflow-details.md` 要一起带上。

## 大概怎么用

1. 准备花絮视频目录；有挑好的照片就再准备照片目录（没有也能剪）；
2. 再指一个输出文件夹，放粗剪素材和文档；
3. 在对话里说一句话，例如「帮我把这个花絮粗剪，参考这些底片，导出到某个文件夹」或「这次不用参考图，直接做粗剪，去掉无效抖动和没拍人的画面」；
4. 它会**先只试剪一条**给你确认，你点头后再批量剪剩下的；
5. 最后拿到：竖屏粗剪素材（原声、按拍摄顺序命名）、花絮说明、素材清单；有照片时再加逐张照片的时间对齐表与照片对照图，没有参考图时是多一份试剪与校验记录，以及方向校验图，方便回查。

## 环境要求

- 任意支持 Agent Skills 的宿主（WorkBuddy / Codex CLI / Claude Code 等）
- macOS 优先：B 模式的人像检测用 Apple Vision（Swift），whisper 用 MPS；Linux / Windows 需换成 OpenCV、MediaPipe 等检测器与 CPU 转写
- `ffmpeg` / `ffprobe`
- Python 3.10+，技能运行时会自己检查 OpenCV、Pillow、whisper 等依赖并说明缺什么

本地运行，只读扫描原始素材，不改动原片；产物全部落在你指定的输出文件夹。

## 目录

```
photo-driven-bts-cut/
├── SKILL.md                       # 技能主文档
├── references/workflow-details.md # 完整流程与判定标准（含跨宿主说明）
├── README.md                      # 本说明
└── photo-driven-bts-cut.zip       # 可直接下载安装的包（同上两个文档）
```
