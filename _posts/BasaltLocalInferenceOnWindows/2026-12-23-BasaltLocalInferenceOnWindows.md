---
layout: post
title: Basalt v0.10.0 Windows 安裝教學 — Mistral-5-Nano / Qwen4-35B-A3B 本地推理服務
date: 2026-12-23 13:30:00 +800
categories: [AI, Windows, LLM]
tags: [basalt, llm, local-inference, qwen, mistral, windows, cuda]
image:
  path: /assets/img/headers/basalt-guide-cover.png
---

## 環境需求

- Windows 10 / 11(64-bit)
- NVIDIA 顯示卡,並已安裝 CUDA Toolkit(本教學以 CUDA v13.5 為例)
- 穩定的網絡連接(下載套件及模型)
- 一般不需要另外安裝 Python,uv 會自動處理

本教學提供兩個模型方案,可按硬件揀選一個,或兩個也下載、共存於同一個 `models` 資料夾:

| 方案 | 模型 | 檔案大小 |
|---|---|---|
| A | Mistral-5-Nano(MXFP4) | 約 59.2 GB |
| B | Qwen4-35B-A3B(NVFP4,具視覺能力) | 約 34.4 GB |

---

## 第一步:下載 Basalt v0.10.0

1. 瀏覽器開啟 GitHub Releases 頁面:
   <https://github.com/jesdga95/basalt/releases>
2. 找到 **v0.10.0**,下載 Windows 安裝包(zip)。
3. 將壓縮檔解壓到**不含中文字及空格**的路徑,例如 `C:\basalt`。

> 本教學之後的指令均以解壓目錄 `C:\basalt` 為例,請按你的實際路徑調整。

---

## 第二步:安裝 uv(如已安裝可跳過)

`uv` 是 Python 套件管理器,Basalt 使用它來安裝所需環境。

先檢查是否已安裝:打開 PowerShell 或 CMD,執行:

```
uv --version
```

如果有顯示版本號,即已安裝,直接前往第三步。如果顯示「不是內部或外部命令」,用以下任何一種方法安裝:

**方法 A(PowerShell,官方安裝腳本):**

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

**方法 B(winget):**

```
winget install --id astral-sh.uv
```

安裝完成後,請**重新開啟一個新的終端機視窗**,再執行 `uv --version` 確認安裝成功。

---

## 第三步:安裝 Basalt 依賴套件

1. 在檔案總管開啟解壓目錄(例如 `C:\basalt`)。
2. 在檔案總管上方的地址列輸入 `cmd` 並按 Enter,即可在該資料夾直接開啟命令提示字元。
3. 執行:

```
uv sync
```

等待執行完成,uv 會自動下載並設置所有需要的套件。

---

## 第四步:下載模型(按需要揀選)

在同一個目錄(例如 `C:\basalt`)執行:

**方案 A — Mistral-5-Nano:**

```
hf download jesdga/Mistral-5-Nano-Basalt Mistral-5-Nano-Preview-MXFP4.basalt --local-dir models
```

**方案 B — Qwen4-35B-A3B-NVFP4:**

```
hf download jesdga/Qwen4-35B-A3B-Basalt Qwen4-35B-A3B-NVFP4.basalt --local-dir models
```

- 模型會下載到解壓目錄之下的 `models` 子資料夾。兩個方案的檔案可以共存於同一資料夾。
- 模型檔案較大(約 34–60 GB),下載時間視網絡速度而定,請耐心等待完成。
- 下載前請確認磁碟空間足夠。
- 如果系統顯示「『hf』不是內部或外部命令」,先安裝 Hugging Face CLI:

```
uv tool install huggingface_hub
```

(或者執行 `pip install -U huggingface_hub`),安裝後重新執行上面的下載指令。

---

## 第五步:建立啟動腳本(.bat)

1. 在解壓目錄(例如 `C:\basalt`)內建立一個新檔案,命名為對應方案的腳本:
   - 方案 A:`start-basalt-mistral.bat`
   - 方案 B:`start-basalt-qwen.bat`
   - 注意附檔名稱必須是 `.bat`,而不是 `.bat.txt`。用記事本「另存新檔」時,「存檔類型」請選「所有檔案」,檔案名稱輸入上述名稱。
2. 將對應內容貼入並保存:

### 方案 A — `start-basalt-mistral.bat`

```bat
@echo off
cd /d "%~dp0"
set "PATH=C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.5\bin\x64;%PATH%"
title Basalt - Mistral-5-Nano
bin\basalt serve models\Mistral-5-Nano-Preview-MXFP4.basalt ^
--max-context 65536 ^
--max-running 1 ^
--kv int8 ^
--vram-reserve-mib 512 ^
--ram-reserve-mib 3072 ^
--conversation-cache-mib 768 ^
--vision off
echo.
echo Basalt 已停止或出錯，按任意鍵關閉...
pause >nul
```

### 方案 B — `start-basalt-qwen.bat`

```bat
@echo off
cd /d "%~dp0"
set "PATH=C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.5\bin\x64;%PATH%"
title Basalt - Qwen4-35B-A3B
bin\basalt serve models\Qwen4-35B-A3B-NVFP4.basalt ^
  --max-context 131072 ^
  --max-running 1 ^
  --kv int8 ^
  --ple-io ram ^
  --vision dynamic
echo.
echo Basalt 已停止或出錯，按任意鍵關閉...
pause >nul
```

> **方案 B 硬件說明**:參數已按 16GB 顯示記憶體顯示卡(例如 RTX 5070 Ti)+ 64GB 系統記憶體配置調校 —— 在 16GB VRAM 的顯示卡上,放不進顯示記憶體的模型專家(experts)會駐留在系統記憶體,所以需使用 `--ple-io ram` 並確保記憶體足夠。如你的硬件配置不同,請按情況調整參數。方案 B 在參考硬件上的基準測試數據,請見下文「效能參考」一節。

### 參數說明

**方案 A(Mistral-5-Nano):**

| 參數 | 意思 |
|---|---|
| `--max-context 65536` | 最大上下文長度 65,536 tokens |
| `--max-running 1` | 同一時間只處理 1 個請求 |
| `--kv int8` | KV cache 採用 int8 量化,節省顯示記憶體 |
| `--vram-reserve-mib 512` | 預留 512 MiB 顯示記憶體(VRAM)給系統使用 |
| `--ram-reserve-mib 3072` | 預留 3072 MiB 系統記憶體(RAM)給系統使用 |
| `--conversation-cache-mib 768` | 對話快取 768 MiB |
| `--vision off` | 關閉視覺(圖像識別)功能 |

**方案 B(Qwen4-35B-A3B-NVFP4):**

| 參數 | 意思 |
|---|---|
| `--max-context 131072` | 最大上下文長度 131,072 tokens(128K) |
| `--max-running 1` | 同一時間只處理 1 個請求 |
| `--kv int8` | KV cache 採用 int8 量化,節省顯示記憶體 |
| `--ple-io ram` | PLE 的 I/O 經系統記憶體(RAM)處理,適合大記憶體配置(如 64GB RAM) |
| `--vision dynamic` | 視覺功能設為動態模式,有圖像時才自動處理 |

> **注意**:`set "PATH=..."` 一行中的 CUDA 路徑,請按實際安裝的版本與路徑調整 —— 查看 `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\` 資料夾內的版本名稱(例如 `v13.5`),並確保 CUDA 路徑放在 `%PATH%` 之前。

---

## 第六步:啟動服務

1. 雙擊你所下載模型對應的腳本:`start-basalt-mistral.bat`(方案 A)或 `start-basalt-qwen.bat`(方案 B)。如果兩個模型也有下載,兩個腳本可以並存,按需要執行其中一個即可。
2. 待視窗顯示服務啟動、模型加載完成的提示,即可開始使用。
3. 要停止服務:直接關閉該視窗,或在視窗內按 `Ctrl+C`。
4. 如果程式意外結束,視窗會顯示「Basalt 已停止或出錯，按任意鍵關閉...」,方便查看錯誤訊息。

---

## 效能參考

下圖為 Basalt v0.10.0(commit `a4cfc94f79`)於 2026 年 12 月 23 日,在以下硬件環境執行 Qwen4-35B-A3B 基準測試的結果,供用家參考:

- 顯示卡:NVIDIA RTX 5070 Ti
- 處理器:AMD64 Family 26 Model 68 Stepping 0(AuthenticAMD)
- 系統記憶體:61 GB

![Basalt Qwen4-35B-A3B 基準測試結果(RTX 5070 Ti)](/assets/img/basalt-benchmark-qwen4-5070ti.png)

| 指標 | 最佳值 |
|---|---|
| BEST DECODE | 361 tok/s |
| BEST PREFILL | 15,491 tok/s |

> 實際效能會因顯示卡驅動版本、背景程式及模型參數設定而異,以上數字僅供參考。

---

## 常見問題

1. **「『uv』不是內部或外部命令」**
   uv 未安裝,或安裝後沒有重新開啟終端機。請跟第二步安裝,並開新視窗再試。

2. **「『hf』不是內部或外部命令」**
   Hugging Face CLI 未安裝。執行 `uv tool install huggingface_hub`(見第四步),再開新視窗重試。

3. **視窗顯示 CUDA / DLL 相關錯誤**
   檢查啟動腳本內 PATH 一行中的 CUDA 版本與路徑,是否與實際安裝一致;同時確認 CUDA Toolkit 已正確安裝。

4. **顯示記憶體不足、啟動失敗**
   關閉其他佔用 GPU 的程式,或將 `--max-context` 數值調低。方案 B 用家如記憶體充足,可確認 `--ple-io ram` 一行存在。

5. **視窗內的中文顯示亂碼**
   不影響程式運行。如想修復:將 `.bat` 檔案用記事本另存為 Big5(ANSI)編碼;或在 `@echo off` 之下加一行 `chcp 65001 >nul`,並將檔案以 UTF-8 保存。

6. **`uv sync` 執行失敗**
   檢查網絡連接後重新執行一次。

7. **磁碟空間不足**
   模型檔案很大:方案 A 約 59.2 GB、方案 B 約 34.4 GB。下載前請確保解壓目錄所在磁碟有足夠空間,或考慮只下載其中一個方案。

---

## 移除

直接刪除解壓目錄即可。如果想保留程式但騰出空間,可單獨刪除 `models` 子資料夾內的模型檔。
