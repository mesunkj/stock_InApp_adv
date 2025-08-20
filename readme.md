# 股票分析與報告自動化系統 README

## 專案簡介
[cite_start]此專案旨在開發一個基於 **Google Apps Script** 的自動化分析與報告系統，協助投資者自動化處理即時與歷史股票資料，並生成分析報告與即時通知，以簡化投資決策流程。系統主要目標包括：每日自動獲取股票資料、計算技術指標、進行策略分析、生成報告與即時通知，以及系統健康監控與日誌管理 [cite: 531, 532, 533, 534, 535, 536]。

## 系統架構
[cite_start]本系統採用模組化架構，主要分為以下層次[cite: 542]:
* **資料獲取層**：擷取股票資料並儲存為 `STOCK_DAY_ALLYYYYMMDD.json`。
* **資料處理層**：計算技術指標並整合為 `Daily_data_YYYYMMDD.json`。
* **策略分析層**：根據策略設定判斷交易訊號。
* **報告輸出層**：輸出至 Google Sheets 或 JSON，並透過郵件或 Google Chat 通知。
* **維護與監控層**：包含看門狗監控機制與管理介面。
* **外部介接層**：提供 Webhook 接口以供外部服務觸發。

---

## 模組說明
[cite_start]系統由多個 `.gs` 模組組成，各司其職[cite: 615]:
* `_AppConfig.gs`：系統核心設定檔，包含 API 金鑰、檔案路徑、策略及通知參數。
* `_StockDataFetcher.gs`：負責從外部 API 獲取股票資料。
* [cite_start]`_StockDataProcessor.gs`：執行技術指標計算，如 SMA、RSI、MACD、KDJ、BBANDS 等 [cite: 571]。
* [cite_start]`_StrategyAnalyzer.gs`：根據設定的策略分析並生成 BUY/SELL 警示訊號 [cite: 576]。
* [cite_start]`_ReportGenerator.gs`：生成各類報告，並更新相關 JSON 檔案 [cite: 579, 615]。
* [cite_start]`_NotificationService.gs`：根據日誌等級發送 Email 或 Google Chat 通知 [cite: 581, 615]。
* [cite_start]`_DailyMaintenanceCore.gs`：每日自動化任務的核心排程入口 [cite: 615]。
* [cite_start]`_MaintenanceAdmin.gs`：提供管理員手動操作介面，可強制執行維護、回補歷史資料等 [cite: 615, 616]。
* [cite_start]`_MaintenanceWatchdog.gs`：看門狗模組，定時檢查維護紀錄與錯誤日誌，發出異常警告 [cite: 615, 616]。
* [cite_start]`_WebHookService.gs`：提供 Webhook 接口供外部觸發任務或查詢數據 [cite: 583, 615]。

---

## 使用方法
### 1. 部署與初始化
1.  [cite_start]在 Google Apps Script 建立新專案，命名為「股票分析與報告自動化系統」 [cite: 659]。
2.  [cite_start]將各模組程式碼貼入對應檔案 [cite: 660]。
3.  [cite_start]在 Apps Script 編輯器中啟用 Google Drive API 與 Gmail API (如需郵件通知) [cite: 662, 663]。
4.  [cite_start]設定 `_AppConfig.gs`，填入 Google Drive 檔案 ID、API 金鑰及策略參數 [cite: 665, 666, 667]。
5.  [cite_start]在 Google Drive 建立指定資料夾及檔案結構 (`log`、`data`、`backup`) [cite: 669, 670, 671]。

### 2. 定時排程
1.  [cite_start]在 Apps Script 編輯器中建立觸發器 [cite: 673]。
2.  [cite_start]設定 `dailyMaintenanceTrigger()` 函數為每日固定時間執行 [cite: 674]。
3.  [cite_start]設定 `watchdogTrigger()` 函數為每 6 小時執行一次，用於監控任務異常 [cite: 675]。

---

## 測試說明
為確保系統穩定性，可進行以下測試：
* [cite_start]**手動測試**：根據《自動化交易系統測試計劃書》，手動執行各模組的測試案例，驗證功能是否符合預期 [cite: 704]。
* [cite_start]**自動化測試**：建立一個名為 `_TestRunner.gs` 的專用測試模組，包含一個主入口函數 `runAllTests()` [cite: 799, 800][cite_start]。此腳本能自動執行所有測試，並將結果輸出至 `test_report.txt` 檔案，大幅提升測試效率 [cite: 806, 846]。

---

## 檔案列表
* `1.1 系統需求總覽.docx`
* `1.2 功能與技術規格.docx`
* `1.3 模組與程式邏輯說明.docx`
* `1.4 使用與操作手冊.docx`
* `2.1 自動化交易系統測試計劃書.docx`
* `2.2 自動化測試腳本的設計思路及實作 使用方法.docx`