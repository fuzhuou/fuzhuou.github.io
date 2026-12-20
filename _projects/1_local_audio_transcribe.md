---
layout: page
title: local-audio-transcribe
description: Privacy-first, offline Agent Skill for local audio-to-text transcription and speaker diarization (FunASR).
img:
importance: 1
category: work
related_publications: false
---

**local-audio-transcribe** is an open-source **Agent Skill** for turning meeting recordings and voice memos (`m4a`, `mp3`, `wav`, `aac`, `mp4`, etc.) into structured, speaker-labeled transcripts **completely on-device**—no audio ever leaves the local machine.

### Key Features

- **100% Local & Privacy-First**: Runs entirely offline on CPU (no cloud ASR APIs, no audio upload).
- **FunASR Pipeline**:
  - **ASR**: `Paraformer-zh` (SeACo-Paraformer with custom hotword biasing for domain terms and names)
  - **VAD & Punctuation**: `fsmn-vad` + `ct-punc`
  - **Speaker Diarization**: `cam++` speaker clustering with customizable speaker name mapping
  - **Optional Cross-Check**: `SenseVoiceSmall` for noisy, accented, or far-field recordings
- **End-to-End CLI Scripts**:
  - `convert_audio.py`: Converts common audio/video formats to 16 kHz mono 16-bit PCM WAV via local FFmpeg
  - `transcribe.py`: Runs `paraformer` or `sensevoice` transcription with sentence timestamps and speaker IDs
  - `format_transcript.py`: Merges consecutive same-speaker turns into clean Markdown or plain-text transcripts
  - `pipeline.py`: One-command wrapper (`convert → transcribe → format`) for batch processing

---

### 简介（中文）

**local-audio-transcribe** 是一款面向 AI 智能体（如 Claude Code、Codex、Antigravity CLI）的开源**本地离线语音转写 Skill**：

- **全程本地运行、隐私零外泄**：所有音频转换与语音识别均在本地 CPU 环境完成，不调用任何云端转写接口。
- **多模型协同流水线**：基于 FunASR 集成 `Paraformer-zh`（支持热词偏置）、`fsmn-vad` 语音端点检测、`ct-punc` 标点恢复与 `cam++` 说话人分离，并支持 `SenseVoiceSmall` 交叉校验。
- **开箱即用**：内置 `convert_audio.py`、`transcribe.py`、`format_transcript.py` 与一键批处理脚本 `pipeline.py`，可直接输出带时间戳与说话人标注的 Markdown 会议纪要。
