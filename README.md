# SHIFU AI 環境安裝（macOS）

一鍵把你的 Mac 調成「能跑 AI Agent」的狀態。

給完全沒寫過程式的人用——下載、雙擊一次、跟著畫面走，就這樣。

## ⬇️ 下載

**[點這裡下載安裝包](https://github.com/shifuairesearch/shifu-ai-env/releases/latest/download/shifu-ai-env-mac.zip)**

需要 macOS 11 或更新版本（Intel 與 Apple Silicon 都支援）。

## 怎麼用

1. 點上面的連結下載（瀏覽器通常會自動解壓成一個 App）
2. 雙擊 **SHIFU AI 環境安裝**（一次就好，不要連點）
3. 跟著終端機畫面走
4. 如果它請你先裝「命令列工具」：裝完之後**再雙擊 App 一次**接續

整個過程大約 10～20 分鐘，網路慢的話會再久一點。中間畫面會刷過很多字，那是正常的，讓它跑就好。

中途可能會請你輸入 Mac 密碼，或開瀏覽器登入 GitHub，這些都是正常的。輸入密碼時螢幕上不會顯示任何字，那是 Mac 的正常行為，打完按 Enter 就好。

裝到一半關掉也沒關係，重新雙擊會從斷掉的地方接續，已經裝好的會自動跳過。

## 它會對你的電腦做什麼

以下就是全部，沒有其他動作。安裝過程中每一個指令都會顯示在終端機畫面上，你可以邊看邊確認。

### 裝這 6 樣

| | 裝什麼 | 為什麼需要它 |
|:--|:--|:--|
| 1 | **git** | 版本控制。讓 AI 記得每一步改了什麼，隨時可以反悔 |
| 2 | **Homebrew** | Mac 的軟體管家，後面幾樣都靠它安裝 |
| 3 | **GitHub CLI** | 讓 AI 能幫你操作 GitHub |
| 4 | **GitHub 登入** | 連結你的帳號，AI 才能幫你備份、管理專案 |
| 5 | **Claude Code** | AI Agent 本體，裝完在終端機打 `claude` 就能用 |
| 6 | **node / uv / jq / ffmpeg** | AI 的手腳：接外掛、跑 Python 腳本、讀資料、處理影音 |

已經裝過的會自動跳過。重複執行不會弄壞任何東西。

### 會動到的檔案，只有這三個

| 檔案 | 動了什麼 |
|:--|:--|
| `~/.zprofile` | 加一行，讓系統找得到 Homebrew（僅 Apple Silicon，且之前沒加過時）|
| `~/.claude/CLAUDE.md` | 加一段有明確標記的區塊，告訴 AI 本機有哪些工具可用。你原本寫的內容不會被動到 |
| `~/.shifu-ai-env/version` | 記下安裝的版本，之後回報問題時方便查 |

### 它不會做的事

- ❌ 不常駐、不開機自動執行、不設任何排程
- ❌ 不蒐集、不回傳任何資料
- ❌ 不會動你既有的檔案、專案或設定
- ❌ 裝完就結束，不會在背景繼續跑

## 想移除的話

```bash
# 移除裝的工具（Homebrew 本身建議留著，很多東西會用到）
brew uninstall node uv jq ffmpeg gh
brew uninstall --cask claude-code

# 清掉留下的紀錄
rm -rf ~/.shifu-ai-env
```

另外兩處請手動編輯：

- `~/.claude/CLAUDE.md` — 刪掉 `# >>> SHIFU AI 環境` 到 `# <<< SHIFU AI 環境` 之間那段
- `~/.zprofile` — 刪掉標示 `# Homebrew (SHIFU AI 研究所 install-mac.sh)` 的那幾行

## 遇到問題

**「App 打不開」／被系統擋下來**
這個 App 有經過 Apple 公證，正常情況下雙擊就能開。如果還是被擋，對 App 按**右鍵 → 打開**。

**裝到一半卡住 / 出錯**
先把這行的結果記下來，再到 [Issues](https://github.com/shifuairesearch/shifu-ai-env/issues) 回報：

```bash
cat ~/.shifu-ai-env/version
```

回報時請附上：這行的輸出、你的 macOS 版本、終端機上的錯誤訊息（截圖就好）。

## 授權

免費使用，個人與商業用途皆可，不限台數。詳見 [使用條款](LICENSE)。

本軟體僅以安裝包形式提供，原始碼不公開。它安裝的 git、Homebrew、Claude Code、Node.js、uv、jq、ffmpeg 等工具皆透過各自的官方管道取得，各受其原本授權條款約束。

---

由 [SHIFU AI 研究所](https://shifu.tw) 製作與維護。
