# 115 智慧雨林人才培育計畫

本 repo 是「115 智慧雨林人才培育計畫」長照場域痛點 AI 與 STEM 技術方案的**整包封存**：13 個單一題目（T1–T13）與 5 個整合組別（A–E 組）全部收在一個 repo 裡，結構與原始計畫資料夾一致，方便一次下載、一次瀏覽。

> **與各題目獨立 repo 的關係**：每個題目另外各有一個獨立的 repo（見下表連結），那邊是主力——題目各自獨立、方便單獨分享，純軟體題目還有網頁版可直接用瀏覽器開啟。本 repo 是整包的鏡像封存，內容與各題目 repo 相同。

## 115 智慧雨林工具集（18 項目合一程式）

不想逐一開 18 個連結的話，直接用工具集：一個程式開啟全部 18 個項目（T1–T13 + A–E 組），有搜尋與分類篩選，點卡片就在同一個程式內開啟該項目。

| 版本 | 連結 | 說明 |
| --- | --- | --- |
| 網頁版 | https://tsengmo.github.io/115-smart-rainforest-talent-program/ | 瀏覽器直接開，免安裝 |
| Android APK | [115-smart-rainforest-toolkit-1.2.2-android.apk](https://github.com/tsengmo/115-smart-rainforest-talent-program/blob/main/115-smart-rainforest-toolkit-1.2.2-android.apk) | 下載後安裝；debug 簽名，安裝時需允許「未知來源」 |
| Windows EXE | [Release v1.2.2](https://github.com/tsengmo/115-smart-rainforest-talent-program/releases/tag/v1.2.2) | portable 免安裝，雙擊即開；未簽名，SmartScreen 跳出時選「更多資訊 → 仍要執行」 |

工具集檔案就在本 repo 根目錄：`index.html`（工具集首頁）、`modules/`（18 個項目頁面）、`assets/icons/`（各項目圖示）。v1.2.1 起 T11 模組與遊戲內整合踏階計數面板（`modules/step-counter.js`，總次數／反應間隔／換算節奏／模擬演示），APK/EXE 離線可玩。

- **離線可用**：首頁、18 個模組與圖示都打包在本機，APK／EXE 不連網也能開啟全部項目；純軟體題目（T1–T6、T13、A、D 組）可完全離線使用。
- **MQTT 即時資料需網路**：感測題目（T7–T12、B、C、E 組）的儀表板透過公開 MQTT broker（`broker.emqx.io`）接收 ESP32 上傳的即時數據，ESP32 與瀏覽器／手機／電腦都需連上網路；未連線時儀表板會顯示等待狀態，各頁面也附有模擬模式可先看介面。
- 18 個項目清單與用途見下方「題目一覽」；每個項目在工具集內開啟的內容與其獨立 repo 的網頁版相同。

## 目錄結構

```
index.html                  ← 115 智慧雨林工具集首頁（GitHub Pages 入口）
modules/                    ← 工具集內的 18 個項目頁面
assets/icons/               ← 工具集與各項目圖示
115-smart-rainforest-toolkit-1.2.2-android.apk  ← 工具集 Android 版
115智慧雨林人才培育計畫/
└── 技術痛點方案/
    ├── T1一次輸入多處輸出照顧紀錄助理/
    ├── T2活動紀錄草擬與分級活動教案生成/
    ├── T3活動照片初篩與臉部遮蔽/
    ├── T4照顧計畫草擬與評鑑指標知識庫/
    ├── T5結構化交班摘要與家屬訊息草擬/
    ├── T6新進與外籍照服員多語照顧知識助理/
    ├── T7智慧秤重杯墊/
    ├── T8一鍵事件紀錄器/
    ├── T9刷卡出勤與上下車防跌提醒/
    ├── T10彎腰姿勢提醒/
    ├── T11踏階復健遊戲/
    ├── T12社區獨居長輩非影像活動感測/
    ├── T13量測完成看板與統計白話報告/
    ├── A組_T1+T5照顧紀錄與交班助理/
    ├── B組_T7+T8飲水與如廁一鍵紀錄/
    ├── C組_T11+T13踏階遊戲與成效報告/
    ├── D組_T4+T2評鑑知識庫與活動教案/
    └── E組_T12社區獨居活動感測/
```

每個題目資料夾內含程式原始碼（或韌體）、中文 README、使用步驟文件（`docs/程式及步驟.md`），純軟體題目另有可直接用瀏覽器開啟的網頁版 `index.html`。

## 題目一覽

### 單一題目（T1–T13）

| 題目 | 內容 | 獨立 repo |
| --- | --- | --- |
| T1 一次輸入多處輸出照顧紀錄助理 | 一次輸入，同時產出照顧紀錄、護理紀錄與交班草稿 | [t1-care-record-assistant](https://github.com/tsengmo/t1-care-record-assistant) |
| T2 活動紀錄草擬與分級活動教案生成 | 活動紀錄草擬，基礎／進階／挑戰三級教案生成 | [t2-activity-lesson-generator](https://github.com/tsengmo/t2-activity-lesson-generator) |
| T3 活動照片初篩與臉部遮蔽 | 活動照片本機初篩與臉部遮蔽，不上雲、無人臉資料庫 | [t3-photo-screening-face-blur](https://github.com/tsengmo/t3-photo-screening-face-blur) |
| T4 照顧計畫草擬與評鑑指標知識庫 | 照顧計畫草擬與評鑑指標知識庫 | [t4-care-plan-eval-knowledge-base](https://github.com/tsengmo/t4-care-plan-eval-knowledge-base) |
| T5 結構化交班摘要與家屬訊息草擬 | SBAR 結構化交班摘要與家屬訊息草擬 | [t5-sbar-handover-assistant](https://github.com/tsengmo/t5-sbar-handover-assistant) |
| T6 新進與外籍照服員多語照顧知識助理 | 中／印尼／越南多語照顧 SOP 問答助理 | [t6-multilingual-care-assistant](https://github.com/tsengmo/t6-multilingual-care-assistant) |
| T7 智慧秤重杯墊 | ESP32 + HX711 秤重杯墊，杯子變輕即為飲水，MQTT 上傳 | [t7-smart-drinking-cup](https://github.com/tsengmo/t7-smart-drinking-cup) |
| T8 一鍵事件紀錄器 | 旋鈕選事件代碼，一鍵紀錄，ESP32 + MQTT | [t8-one-click-event-recorder](https://github.com/tsengmo/t8-one-click-event-recorder) |
| T9 刷卡出勤與上下車防跌提醒 | RC522 RFID 刷卡出勤，FSR 踏階墊上下車防跌提醒 | [t9-rfid-attendance-fall-alert](https://github.com/tsengmo/t9-rfid-attendance-fall-alert) |
| T10 彎腰姿勢提醒 | MPU6050 彎腰超過 45° 持續 5 秒震動提醒 | [t10-posture-reminder](https://github.com/tsengmo/t10-posture-reminder) |
| T11 踏階復健遊戲 | Muscle Training Game 四肢力感測爬階遊戲（[線上遊玩](https://tsengmo.github.io/t11-step-rehab-game/)）＋ HX711 踏階計數儀表板（[dashboard](https://tsengmo.github.io/t11-step-rehab-game/dashboard.html)） | [t11-step-rehab-game](https://github.com/tsengmo/t11-step-rehab-game) |
| T12 社區獨居長輩非影像活動感測 | PIR 非影像活動感測，長時間無活動警示（已驗證可運作） | [t12-community-elderly-non-video-activity-sensing](https://github.com/tsengmo/t12-community-elderly-non-video-activity-sensing) |
| T13 量測完成看板與統計白話報告 | 量測完成看板與統計白話報告 | [t13-measurement-dashboard-report](https://github.com/tsengmo/t13-measurement-dashboard-report) |

### 整合組別（A–E 組）

| 組別 | 整合題目 | 內容 | 獨立 repo |
| --- | --- | --- | --- |
| A 組 | T1 + T5 | 照顧紀錄與交班助理，含伺服器、LINE／Discord、Gemini 選配 | [group-a-care-record-handover](https://github.com/tsengmo/group-a-care-record-handover) |
| B 組 | T7 + T8 | 飲水與如廁一鍵紀錄 | [group-b-drinking-toileting-tracker](https://github.com/tsengmo/group-b-drinking-toileting-tracker) |
| C 組 | T11 + T13 | 踏階遊戲與成效報告，四通道 HX711 復健主機 | [group-c-step-rehab-report](https://github.com/tsengmo/group-c-step-rehab-report) |
| D 組 | T4 + T2 | 評鑑知識庫與活動教案 | [group-d-eval-knowledge-lesson](https://github.com/tsengmo/group-d-eval-knowledge-lesson) |
| E 組 | T12 | 社區獨居活動感測（PIR 版） | [group-e-community-activity-sensing](https://github.com/tsengmo/group-e-community-activity-sensing) |

## 特別說明

- **T12 採用已驗證可運作的 PIR 版本**：原始計畫包裡的 T12 是音量模組＋門磁＋光感測、走區網 MQTT 的版本，已經被取代。本 repo 的 T12 是 HC-SR501 PIR＋蜂鳴器＋18650 電池偵測、走公開 MQTT broker 的版本，2026-12-11 已端對端驗證可運作（儀表板顯示活動正常、電池 70%）。E 組同樣改用 PIR，原本的 LD2420 雷達版韌體保留在 E 組資料夾內並標註為已取代。
- **T9 接線以程式碼為準**：RC522 的 SDA（SS／CS）接 GPIO 5、RST 接 GPIO 4。`.ino` 檔頭註解原本寫反了，已經修正。
- **E 組警示門檻**：目前韌體的無活動警示門檻是 30 秒（測試值），正式部署請改回 4 小時。
- **純軟體題目**：T1–T6、T13 與 A–E 組的網頁版（`index.html`）可直接用瀏覽器開啟使用，不需安裝 Node.js；原始 Node.js 程式保留在各資料夾內。A 組的伺服器／LINE／Discord／Gemini／xlsx 匯出功能僅能在伺服器版使用，不包含在網頁版。
- **機密檢查**：全部內容已掃描過，無真實帳號密碼或 API 金鑰，Wi-Fi 設定與金鑰皆為佔位符或以環境變數讀取，可公開存放。

## 台語語音模組（Breeze 4 整合方向）

老人長照場域很多長輩習慣講台語，華語語音辨識聽不懂就用不上。本工具集規劃整合 **Breeze 4** 台語語音辨識：由台大學生發起、聯發創新基地與聯發科教育基金會支持的台語 ASR 共創計畫，聚焦真實場景與各地腔調，讓 AI 聽懂長輩的台語。

- 計畫介紹：https://mashdigi.com/breeze-4-taiwanese-ai-project/
- **整合方式**：模型本體不塞進本 repo（體積大、授權與版本由計畫方維護），改用 API 呼叫或官方下載連結取得模型後在本機／伺服器端推論；工具集端只負責錄音上傳、接收辨識文字與顯示。
- **長照場景用法**：長輩講台語描述身體狀況或需求（例如頭暈、睡不好），辨識成文字後給照護者看，可再串接 T1 照顧紀錄、T5 交班摘要，把台語口述直接變成紀錄草稿，減少照護者逐字抄寫與語言代溝。
- **狀態**：整合方向已定，待 Breeze 4 釋出可用模型／API 後接上；目前工具集其他模組不受影響，離線功能照常可用。

## 展示與下載

- 下載最新版（APK／EXE）：https://github.com/tsengmo/115-smart-rainforest-talent-program/releases/latest
