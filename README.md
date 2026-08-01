# Speak — Codex 語音回覆技能

這個 repository 包含 Speak 技能，以及「任務完成時用語音通知」的 Codex 使用設定。

## 內容

- `SKILL.md`：Speak 技能規則與觸發條件
- `speak.ps1`：PowerShell 編排器與播放備援鏈
- `speak_stream.py`：Edge-TTS 串流播放程式
- `VOICE_REPLY.md`：用語音回答與完成通知的設定
- `AGENTS.md`：在此 repository 中工作的 Codex 行為規則
- `site/`：GitHub Pages 說明頁

## 快速使用

```powershell
pwsh -NoProfile .\speak.ps1 "這是一段語音回覆。"
```

預設使用台灣中文語音 `zh-TW-YunJheNeural`，優先採用 Edge-TTS 串流播放；若串流環境不可用，會依序退回整檔播放與 Windows SAPI 離線朗讀。

## 語音回覆設定

請參考 [`VOICE_REPLY.md`](VOICE_REPLY.md)。簡要規則是：使用者明確要求語音時朗讀回覆；任務完成時提供簡短語音通知；除非使用者明確指定聲音，否則使用 Speak 預設聲音。

## 部署

`site/` 會由 `.github/workflows/pages.yml` 自動部署到 GitHub Pages。將 repository 推送到 `main` 後，GitHub Actions 會建立公開說明頁。
