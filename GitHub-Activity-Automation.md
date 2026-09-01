# GitHub Activity Automation

GitHub Profile README 的 **Recent Activity** 與 **GitHub Activity & Achievements** 由 GitHub Actions 每天自動更新。Push 活動會根據實際變更檔案與 diff，透過 OpenAI Responses API 產生一句簡短的英文摘要。

## 更新內容

- 顯示最近 6 筆具代表性的公開活動
- 合併同一 Repository、同一台灣日期的 PushEvent
- 摘要 merged pull request、建立 Repository、發布 Release 與 Push
- 自動更新公開 Repository 數量、近一年 contributions 與 merged pull requests
- 保留人工管理的 GitHub Achievements 與 Developer Program Member 資訊
- 在 Recent Activity 與統計區塊右下角分別標示 UTC+8 的最後更新時間
- 排除 Profile Repository 自己的自動提交，避免 Recent Activity 被更新機器人洗版

排程設定為每天台灣時間 **09:30** 執行，也可以在 GitHub Actions 頁面手動執行。

## LLM 摘要流程

1. 從公開 PushEvent 取得 `before` 與 `head` commit SHA。
2. 使用 GitHub Compare API 取得變更檔案與 patch。
3. 最多取 20 個檔案；單一 patch 最多 1,500 字元，合併後的 diff 輸入最多 50,000 字元。
4. 將 diff 視為不可信資料，要求模型只產生一句英文摘要，不執行 diff 內的任何指令。
5. 每次更新最多對實際顯示的 6 筆活動呼叫模型。
6. OpenAI API、GitHub Compare API 或輸出驗證失敗時，退回 `Pushed updates`，不讓整個更新流程失敗。

OpenAI request 使用 `store: false`，不將回應保留供後續 API 讀取。

`max_output_tokens` 維持 500，這個額度同時包含 reasoning tokens 與最後輸出文字。50,000 的調整只套用於送入模型的 diff 字元上限，不會放寬輸出額度。

## GitHub Secret

到 Repository 的以下位置設定：

`Settings → Secrets and variables → Actions → Secrets`

新增 Repository Secret：

```text
OPENAI_API_KEY
```

API Key 只會在 GitHub Actions 執行時注入環境變數，不應放進 README、Wiki、程式碼或 Action log。

## 修改模型

平常要更換模型時，到：

`Settings → Secrets and variables → Actions → Variables`

新增或修改 Repository Variable：

```text
OPENAI_MODEL=gpt-5.4-mini
```

模型選擇優先順序如下：

1. 手動執行 workflow 時輸入的 `model`
2. Repository Variable `OPENAI_MODEL`
3. 程式預設值 `gpt-5.4-mini`

因此平常只要修改 `OPENAI_MODEL` Variable，不需要修改程式或重新提交。若只是想測試其他模型，可以從 **Actions → Update GitHub activity → Run workflow**，在 `model` 欄位輸入模型名稱；該值只會套用於這一次執行。

## 相關檔案

| 路徑 | 用途 |
| --- | --- |
| `scripts/update-github-activity.mjs` | 取得 GitHub 資料、diff、呼叫 OpenAI 並更新 README |
| `.github/workflows/update-github-activity.yml` | 每日排程、Secret 與模型設定 |
| `tests/update-github-activity.test.mjs` | 驗證事件篩選、模型參數、摘要輸出與呼叫上限 |

## 相關連結

- [GitHub Profile](https://github.com/Hikari-Tsai)
- [Repository Actions](https://github.com/Hikari-Tsai/Hikari-Tsai/actions)
- [OpenAI API Quickstart](https://developers.openai.com/api/docs/quickstart)
