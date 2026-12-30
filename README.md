# FleetVision｜車況影像治理

把來源與品質不一的車輛影像，整理成可追溯、經人工複核、能用來評估車損模型的資料。

這是三階段車況系統中的第二階段，也是我負責的部分，範圍包含資料治理、標註檢查、人工複核與模型評估。拍攝端與後台屬於整體系統的其他階段。目前開發暫停，未正式上線。

**[目前進度](docs/02_workflow/PROJECT_STATUS.md)** ・ [快速開始](#快速開始) ・ [系統架構](#系統架構) ・ [模型結果](#模型結果) ・ [限制](#限制) ・ [文件](#文件)

## 核心能力

### ✅ 已完成

程式與自動測試都在這個 repo，但不等於模型已可正式使用。

- **影像盤點**：建立影像資料清單與待複核佇列，記錄來源與處理狀態。
- **外部資料匯入**：檢查壓縮檔、路徑與 COCO 標註；發現異常就停止，不留下半套資料。
- **去除重複影像**：以 SHA-256 找出完全相同的檔案，以感知雜湊列出相似影像供人工判斷。
- **標註檢查**：統一類別、修正邊界框，並檢查同組影像是否跨越訓練與測試資料。
- **人工複核工具**：Streamlit 中文介面搭配 SQLite，可中斷續做，保留操作紀錄與備份。
- **錯誤分析**：比對誤判與漏判，產出下一輪資料改善清單。

### 🔭 規劃中

- **前後車況比較**：同車、同角度的新增損傷比對尚未完成。

## 快速開始

需要 Python 3.10 以上。自動測試不需要私人影像或模型權重。

```bash
# 建立並啟用虛擬環境（Windows PowerShell）
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 安裝
python -m pip install -e ".[dev]"

# 測試
python -m pytest -q -p no:cacheprovider
```

專案以 Windows 開發。在 Linux 上，有 2 項檢查 Excel 圖片連結的測試會因路徑格式不同而失敗。

## 系統架構

```mermaid
flowchart TB
    A[車輛影像] --> B[影像盤點]
    X[外部資料集] --> Y[匯入檢查與去重]
    B --> C[人工複核]
    C --> D[標註檢查與資料切分]
    Y --> D
    D --> E[YOLOv8 評估]
    E --> F[誤判與漏判分析]
```

### 技術棧

- **資料與影像**：Python、pandas、OpenCV、Pillow
- **模型**：Ultralytics YOLOv8，目前只辨識 `damage` 一個類別
- **人工複核**：Streamlit、SQLite
- **測試**：pytest

`docker-compose.yml` 另有 PostgreSQL 與 MLflow，供開發試用，尚未接入主要流程。

### 主要目錄

```text
src/fleetvision/data/         盤點、匯入、去重、標註檢查
src/fleetvision/review/       人工複核工具
src/fleetvision/evaluation/   模型錯誤分析
scripts/                      各步驟的執行入口
configs/                      資料、複核與模型設定
tests/                        自動測試
docs/                         說明、狀態與決策
```

## 模型結果

以下是 YOLOv8s 的歷史基準，用來驗證評估流程，並非可上線的模型。

| 指標 | 驗證集 | 測試集 |
|---|---:|---:|
| Precision | 0.4868 | 0.5423 |
| Recall | 0.3508 | 0.3883 |
| mAP50 | 0.3516 | 0.3804 |
| mAP50-95 | 0.1620 | 0.1756 |

召回率仍低，代表不少損傷沒有被找到。目前的改善方向是資料與標註品質。測試集只評估過一次，不參與調參，數據來源見[結果登錄表](docs/02_workflow/RESULTS_REGISTRY.md)。

## 限制

- 沒有通過品質門檻的正式模型，也沒有部署紀錄。
- 不判斷損傷嚴重程度、理賠、責任或維修價格。
- 影像、模型權重與複核成果未公開，因此無法只靠這個 repo 重現模型數據。

## 文件

- [專案說明](docs/01_portfolio/PROJECT_OVERVIEW.md)：範圍與個人負責內容
- [架構](docs/01_portfolio/ARCHITECTURE.md)：三階段關係與狀態定義
- [資料流程](docs/01_portfolio/DATA_PIPELINE.md)：各步驟的輸入與檢查
- [模型評估](docs/01_portfolio/MODEL_EVALUATION.md)：指標與資料切分
- [成果與限制](docs/01_portfolio/RESULTS_AND_LIMITATIONS.md)：每項說法對應的證據
