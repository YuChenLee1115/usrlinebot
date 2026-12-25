# usrlinebot

東吳大學 USR 計畫的 LINE 聊天機器人，介紹士林三大廟的剪黏作品。

- `linebotfunc.py`：Flask 服務與 LINE webhook（`/callback`）
- `replies.py`：每個關鍵字要回覆的文字、圖片與按鈕，修改內容只需要改這裡

## 環境變數

| 名稱 | 用途 |
| --- | --- |
| `LINE_CHANNEL_ACCESS_TOKEN` | LINE Channel access token，未設定無法啟動 |
| `LINE_CHANNEL_SECRET` | LINE Channel secret，未設定無法啟動 |
| `OPENAI_API_KEY` | `gpt:` 開頭的訊息使用 |

## 測試

```bash
python -m unittest
```
