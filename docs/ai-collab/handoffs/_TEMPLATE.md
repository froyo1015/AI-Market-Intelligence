# 交接單：<簡短標題>

- 日期（Asia/Taipei）：
- 發起人：Enoch / ChatGPT / Grok Bot
- 接收人：ChatGPT / Grok Bot / Enoch
- 狀態：queued / in progress / blocked / done / cancelled
- Track：（只揀一項）A 策略開發同 code 變更　／　B broker trading hours 同官方宏觀日曆研究（out-of-sample 驗證用）

## 目標

用一兩句講清楚要完成咩。

## 背景（必須自成一體）

接收人不應需要任何一方嘅 chat history。寫低足夠上下文：而家做到邊、點解而家先做、相關決定。唔知就寫「未知，請 Enoch 補」，唔好猜。

## 輸入／檔案

列出路徑或者連結，唔好貼大段原文。例如：

- `path/to/file`
- 相關 commit / PR：

## 預期產出

具體檔案路徑同格式。例如：核實結果寫返呢份交接單嘅「結果」；code 變更（如有，而且只限 Track A）要講明路徑。

## 接受標準

點先算完成。盡量可檢查，例如：script 成功跑完、結果寫入指定路徑、upstream 失敗有寫明而唔係 silently fallback。

## 限制

- 永遠唔好郁 live funds；公司戶口同個人戶口都唔可以擅自操作。
- 先 paper，真錢要 Enoch 明確批准，並且跟 Desk Rules 嘅晉升階梯。
- 唔好發明數據。只用真實、可追溯來源；upstream 失敗要寫明（visible upstream failure），禁止 silent fallback。
- 唔好將 Track A 同 Track B 混喺同一個變更或者同一張交接單。
- 其他限制：

## 結果（接收人填）

- 完成時間（Asia/Taipei）：
- 實際產出路徑：
- 做咗咩：
- 核實結果（跑得？對唔對得上預期？）：
- 失敗／阻塞（如有，包括上游錯誤原文或者證據路徑）：
- 建議下一步：
