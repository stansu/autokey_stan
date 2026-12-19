# autokey_stan

> 🌐 [English](README.md) | 繁體中文

AutoKey（Linux X11）設定備份：文字縮寫與數個系統控制腳本（螢幕反轉／關閉、亮度、休眠、X11 滑鼠鍵切換）。這是 2015 年左右的個人設定匯出，不是獨立應用程式。

## 內容

| 路徑 | 用途 |
| --- | --- |
| `abbr/` | AutoKey 的片語／縮寫展開（含個人 email 捷徑） |
| `script/display_invert.py` | 以 `xcalib` 反轉螢幕顏色 |
| `script/display_off.py` | 以 `xset dpms force off` 關閉螢幕 |
| `script/hibernate.py` | 透過終端機執行 `sudo pm-hibernate` 休眠 |
| `script/screen_brightness1.py` | 亮度選單；呼叫 `~/Documents/bash/` 下的外部腳本 |
| `script/screen_dark.py`、`screen_normal.py` | 暗／正常螢幕預設，使用同一個外部腳本 |
| `script/stan_clicks_on.py`、`stan_clicks_off.py` | 以 `xkbset` 與 `xmodmap` 把鍵盤按鍵變成滑鼠鍵（或還原） |
| `.*.json` | AutoKey 各項目 metadata |

## 使用方式

1. 在 X11 上安裝 AutoKey（這份設定使用 X11 工具，無法直接支援 Wayland）。
2. 把資料夾／檔案複製到 AutoKey 設定，或個別匯入。
3. 啟用前先檢查每個腳本：部分會呼叫 `xcalib`、`xset`、`xkbset`、`xmodmap` 或 `sudo pm-hibernate`，依賴 X11 session 與已安裝套件。
4. `screen_brightness1.py` 與螢幕預設腳本需要 `~/Documents/bash/test`；請建立它或修改路徑。

`abbr/` 內含個人縮寫（包含 email 地址），若要重用請替換。

## 測試／驗證

沒有自動化測試。請在 X11 session 驗證：

```bash
python3 -m py_compile script/*.py
```

接著在安全環境手動觸發每個 AutoKey 項目：螢幕顏色變化、關閉螢幕、亮度選單、螢幕預設，以及滑鼠鍵切換後是否已還原（使用 `_off` 腳本）。`xkbset` 與 `xmodmap` 的變更是 session 狀態——必要時登出或重新執行 off 腳本。

## 授權

GPL-3.0 — 見 `LICENSE`。
