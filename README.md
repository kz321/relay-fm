<h1 align="center">情報前哨站</h1>

<p align="center"><b>AI、資安、軟體開發與 ACGN 的重要消息，每天早晚兩次，由各分類的主播用速報播給你聽。</b></p>

<p align="center"><a href="https://kz321.github.io/relay-fm/">▶ 收聽：kz321.github.io/relay-fm</a></p>

## 節目

- **時段**：每天 08:00（早間）與 18:00（晚間），台北時間
- **速報**：每個分類各自一集，只播上次之後新出現、夠重要的新聞，最多 6 則；沒有夠重要的新聞時，那個分類就不出集
- **主播**

  | 分類 | 主播 |
  |---|---|
  | 軟體開發 | 里歐 |
  | AI | 米亞 |
  | 資安 | 艾琳 |
  | ACGN | 小雛 |

- **全部新聞**：每天收集到的新聞都列在「全部新聞」頁，已播報的會標示出來，可以連到那一集
- 節目是 HTML 網頁而不是影片：播放進度會帶動投影片、字幕、角色與新聞的連結卡片，台本也可以直接閱讀

## 製作方式

台本與聲音在本機產生，再發布到這裡：

1. 從各新聞網站的 RSS 收集新聞，依分類的關鍵字評分，挑出各分類的速報
2. 由 Claude 依新聞原文寫成台本，並檢查數字與內容都有出處
3. 用 VoxCPM2 在本機合成主播的聲音（依文字描述設計的 AI 聲音，不是複製真人）
4. `tools/publish.sh` 發布到 GitHub Pages（`gh-pages` 分支）

音檔不放進 main 分支；`publish.sh` 每次重建 `gh-pages`，只放最近 30 天的音檔（`station.json` 的 `audio.keep_days`）。

## 檔案

```
station.json         電台設定（名稱、時段、主播、語言、音檔的保存天數）
index.html           播放器
news.html            全部新聞
episodes.json        節目一覽
episodes/<日期>-<時段>-<分類>-<語言>.json   台本與時間軸
digests/<日期>-<語言>.json                  當天收集到的全部新聞
audio/               聲音（不進 main，publish.sh 只把最近的放上 gh-pages）
character/           主播的角色圖
tools/publish.sh     發布到 GitHub Pages
docs/formats.md      JSON 格式
```

## 授權與出處

- 播放器與程式（`index.html`、`news.html`、`tools/`）：MIT License，改自 [myradio](https://github.com/monoradio102/myradio)（monoradio102）
- 角色（`character/`）：暫時沿用 [myradio](https://github.com/monoradio102/myradio) 範本（monoradio102）的角色，依範本的條件使用
- 聲音：VoxCPM2（Apache-2.0），依文字描述設計的 AI 聲音
- 新聞：內容與圖片的權利屬於各新聞來源；每則都附上原文連結，連結卡片的圖片直接顯示來源網站公開的分享用圖片
- 天氣：Open-Meteo（CC BY 4.0）
