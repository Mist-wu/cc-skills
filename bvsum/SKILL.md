---
name: bvsum
description: 总结哔哩哔哩视频。用户给出 B 站链接（bilibili.com / b23.tv）或 BV 号并想知道视频讲了什么、要总结或要字稿时使用。下载音频，取官方字幕或本地 Whisper 转录，必要时联网补充，然后自由组织总结。
allowed-tools: Bash, Read, WebSearch, WebFetch
---

# BVSum

## 1. 取材料

```bash
skill_dir="${CLAUDE_SKILL_DIR:-${CODEX_HOME:-$HOME/.codex}/skills/bvsum}"
if [ ! -f "$skill_dir/scripts/prepare.py" ]; then
  skill_dir="$HOME/.claude/skills/bvsum"
fi
python3 "$skill_dir/scripts/prepare.py" '<B站链接或BV号>'
```

脚本下载音频（m4a），优先取 B 站官方字幕，没有字幕就用本地 Whisper 转录。裸 BV 号和 `b23.tv` 短链可以直接传。短链只跟随仍在 B 站域名上的跳转，再从 `/video/<BV>` 路径或页面的 canonical / og:url 取 BV。页面里靠前的推荐视频不会被当成目标。所有文件放在 `/tmp/bvsum/<BV号>/`，重启后自动清空。最后一行输出 `.bvsum.json` manifest 路径，里面有 `pubdate`、简介，每个分 P 有 `transcript_path`、`srt_path`、`audio_path`、`source`、`chapters`。

只有新转录才使用本次的 `--language` 和 `--backend`。复用机器字稿时按 BV、分 P 和 cid 匹配旁边的 `.transcript.json` 或旧清单，缺少可靠来源的字段记为 `unknown`。cid 冲突时须加 `--force` 才能重转。`--metadata-only` 保留匹配分 P 已记录的字稿来源。

把字稿完整读完再动笔。长视频转录可能需要几分钟。工具支持后台运行时等待完成通知，前台运行时给 shell 留足超时（例如 30 分钟）。

机器转录会把专有名词听错，中英混杂时尤其多（模型名、公司名、人名常被写成音近的词）。读的时候先在心里建一张"转录→实际"的对照表，拿不准的可以联网确认。

- 默认不传 `--language`，让 Whisper 自动识别语言。不要因为标题或简介是中文就指定 `zh`：搬运视频常是外语原声，强制中文会让 Whisper 边听边翻译，还会大段重复。
- 字稿乱码、语言识别错误或大段重复：先确认视频实际说的是哪种语言，再用 `--force --language <该语言>` 重转。
- 长视频后半段明显漂移：用 ffmpeg 把 m4a 切成 10–20 分钟的段分别转录。
- 只要字稿不要音频：`--no-audio`（仅在有官方字幕时生效）。

## 2. 联网补充

拿不准的专有名词、关键数字，或视频发布后可能已变化的信息，可以用当前工具的网页搜索查一下，查到的结果直接融进总结里。

## 3. 写总结

形式完全由这个视频决定。篇幅、语气、结构、用不用标题、列表、表格、时间线、引用原话，都看什么最能把这个视频的内容讲清楚。不要沿用上一次总结的开头和骨架，也不要往固定栏目里填内容。

只有几条底线：

- 依据字稿的真实内容，不能只凭标题和简介。重要的例子、数据、转折、不同人的分歧要留下来。
- 交代材料来源：B 站官方字幕（含 AI 字幕 `ai-zh`）还是本地机器转录，不能把机器转录说成官方字幕。机器转录里听不清、可能识别错的专有名词，要标出来或联网确认。
- 结尾给出 `/tmp/bvsum/<BV号>/` 路径，说明重启后会清空。

## 遇到问题

- 视频需要登录、付费或只开放预览：说明能访问的范围，不要假装总结了完整视频。
- 不要索取用户的 Cookie，除非用户明确提出。
- HTTP 412 是 B 站风控，常见原因是请求没带游客 cookie。脚本会先取 `buvid3` 并随所有 B 站请求发送；视频信息接口仍返回 412 时，自动改从视频页读元数据。仍然失败就过几分钟再跑，不要连续重试，也不要绕开脚本手动下载和转录，否则不会生成 manifest。
- 缺 ffmpeg / uvx：告诉用户 `brew install ffmpeg uv`。
- 网页搜索不可用时，按已有字幕或转录总结。
