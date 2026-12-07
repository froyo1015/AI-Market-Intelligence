# ChatGPT ↔ Grok Bot 協作交接

呢個資料夾係 Enoch、ChatGPT Plus 同 Grok Bot 嘅共享交接區。Google Drive 已滿，所以用呢個 GitHub repo 做唯一共享空間。呢度淨係放協作文件，唔改策略 code、workflow、worker 或者 config。

## 點解要咁分工

兩個 AI 適合做嘅嘢唔同，亦唔應該互相重複貼大段內容：

| | ChatGPT Plus | Grok Bot |
|---|---|---|
| 計費 | 月費制（唔係按 token 計，但有訊息上限） | 按用量計 |
| 環境 | 冇持久電腦；要人手 paste 進出 | 常開雲端電腦、定時 routines、GitHub / Google / X connectors，可以跑 script |
| 適合 | 「坐低諗、寫、改」 | 「跑、核實、監察、定時」 |

將「諗同寫」交畀 ChatGPT，將「跑同核實」留畀 Grok Bot，可以明顯慳 Grok Bot 用量。

## 分工

**ChatGPT 負責（諗同寫）**

- 策略腦震盪
- 撰寫或者 review code（包括 cTrader cBot、Pepperstone US500 CFD M5 策略）
- 解讀回測結果
- 起草規則（例如 Desk Rules）
- 讀長文、做研究、寫總結

**Grok Bot 負責（跑同核實）**

- 跑 script
- 定時查官方宏觀日曆 / broker trading hours
- 監察
- 喺 repo 上面操作
- 核實 ChatGPT 寫嘅 code 實際上跑唔跑得
- 將結果寫返入 repo

**Enoch 負責**

- 決定做邊條 track、批準規則數字、review 結果
- 將 ChatGPT 產出 commit 入 repo（或者叫 Grok Bot 代為放入指定路徑）
- 真錢相關決定：永遠由人批，AI 唔可以自己郁 live funds

## 端到端交接流程

1. Enoch 向 ChatGPT 提出任務（可複製 `prompts/chatgpt-starter.md` 做起手）。
2. ChatGPT 產出完整、可直接 commit 嘅檔案；交接單放喺 `docs/ai-collab/handoffs/`，並跟 `handoffs/_TEMPLATE.md`。
3. 檔案被 commit 入呢個 repo（由 Enoch 放入，或者明確叫 Grok Bot 寫入指定路徑）。
4. Grok Bot 按交接單入面嘅檔案路徑拎起任務，跑／核實，再將結果寫返同一張交接單嘅「結果」部分，必要時更新 `TASKS.md`。
5. Enoch review 結果，決定下一去做、改、定停。

## 兩條 track，永遠唔好混

必須分開，唔可以寫喺同一張交接單，亦唔可以喺同一個變更入面一齊改：

- **Track A**：策略開發同 code 變更。
- **Track B**：broker trading hours，同官方來源嘅宏觀新聞日曆研究；用嚟做 out-of-sample 驗證。

Repo 原則（兩邊都要跟）：

- **Real data first**：只用真實、可追溯來源嘅數據。
- **Visible upstream failure**：上游失敗要清楚寫出嚟。
- **No silent fallback**：唔好靜靜用後備數據或者臆測頂住。

## 交接檔必須自成一體

每一張 handoff 都要自己講得明：目標、track、背景、輸入檔路徑、預期產出、接受標準、限制。接收嘅 AI **唔應該**需要另一邊嘅 chat history 先做得成。缺背景就寫「未知，請 Enoch 補」，唔好猜。

## 慳 Grok Bot 用量

- 畀檔案路徑，唔好貼大段原文或者整份 chat。
- 一次過交齊相關任務，避免來回好多短輪。
- 長文、草稿、code 先由 ChatGPT 寫好再 commit；Grok Bot 只讀路徑、跑同寫結果。
- 淨係喺需要跑 script、核實、定時或者用 connectors 先叫 Grok Bot。
- 用 `TASKS.md` 睇狀態，唔好重新解釋成件事。

## 呢個資料夾有咩

| 檔案 | 用途 |
|---|---|
| `TASKS.md` | 簡單任務板 |
| `handoffs/_TEMPLATE.md` | 交接單範本 |
| `handoffs/` | 實際交接單（每項任務一份） |
| `prompts/chatgpt-starter.md` | 開 ChatGPT 時複製用嘅起手 prompt |
| `DESK_RULES_TEMPLATE.md` | 交易規則範本（數字全部留空） |
| `JOURNAL_TEMPLATE.md` | 交易日誌欄位範本 |
