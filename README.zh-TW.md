# Mini Taiwan Info

**一次一個主題，比較台灣 22 個縣市。**

選一個主題，地圖會替每個縣市上色。再選一個縣市，就能看到顏色背後的數字。
用瀏覽器就能看，免費，不必登入。

### [▶ 打開儀表板](https://mini-tw-info.itsmigu.com/)

[English](README.md) · **繁體中文** · [回報問題](https://github.com/ianlkl11234s/mini-taiwan-info/issues)

[![各縣市人均用水量地圖，旁邊是水庫和河川的數字](docs/images/water.jpg)](https://mini-tw-info.itsmigu.com/)

## 可以查什麼

| 主題 | 內容 | 狀態 |
|---|---|---|
| 基礎統計 | 行政區、土地、人口、年齡 | 可使用 |
| 水資源 | 水庫、雨量、河川、用水、淹水風險 | 可使用 |
| 消防 | 火災、消防分隊、消防栓、避難收容處所 | 可使用 |
| 人口 | 年齡和性別、老化、密度、增減 | 測試中 |
| 軌道運輸 | 車站、班次、運量 | 測試中 |
| 航運 | 港口、漁港、漁業、航線 | 測試中 |
| 醫療 | 醫院、急診、長照 | 測試中 |

漁業和林業還在規劃。

## 怎麼看

1. **先看全台。** 地圖和旁邊的短章節，會告訴你整體狀況。
2. **選一個縣市。** 它的儀表板會顯示與其他縣市的比較。
3. **點開一個數字。** 許多數字可以展開，看歷年變化或更細的分類。

## 使用資料前請先知道

- **只有標示 LIVE 的項目會經常更新。** 其他資料每月、每年更新，或只公布一次。
- **缺資料的地方會標明。** 我們不會用假數字補上。
- **有些數字是估算值。** 遇到這種情況，頁面會說明。
- **測試中的主題可能會變動。** 引用數字前，請先核對原始來源。

資料來自台灣的政府開放資料，包括內政部、交通部、水利署和消防署。

## 想找別的？

- **想看即時地圖**，例如飛機、船舶、列車和天氣，或 368 個鄉鎮市區的資料，請看 [Mini Taiwan Pulse](https://github.com/ianlkl11234s/mini-taiwan-pulse)。
- **想知道我們怎麼收集即時資料**，請看 [gis-data-collectors](https://github.com/ianlkl11234s/gis-data-collectors)。

## 怎麼做到的

- **一個主題就是一份設定檔。** 所有主題共用同一套版面，由 YAML 檔指定要顯示哪些數字、圖表和地圖顏色，所以新增主題時很少需要改版面程式。見 [`themes`](themes/) 資料夾和[範本](themes/_template.yaml)。
- **每個主題都是同樣的三層。** 從全台灣，到一個縣市，再到單一項目，例如一座水庫。學會一個主題，就會用全部。
- **缺口也是設計的一部分。** 版面有專門給缺漏資料的卡片，所以沒有資料時，不會看起來像是零。

## 在自己的電腦執行

你需要 [Node.js](https://nodejs.org) 22 以上版本、[pnpm](https://pnpm.io)，以及 [Mapbox 金鑰](https://account.mapbox.com/access-tokens/)。網站上的數字來自 Supabase 資料庫，這部分沒有公開。**沒有自己的資料庫，儀表板會是空的。** 如果只是想看看，請用[線上網站](https://mini-tw-info.itsmigu.com/)。

```bash
git clone --depth 1 https://github.com/ianlkl11234s/mini-taiwan-info.git
cd mini-taiwan-info/frontend
pnpm install
pnpm dev
```

需要哪些設定，以及資料夾結構，請看[技術文件](docs/TECHNICAL.md)。每個主題由 [`themes/`](themes) 裡的一個檔案描述；版面為什麼這樣設計，請看[設計文件](docs)。

使用 React、TypeScript、Vite、Mapbox GL JS 和 Supabase 製作。

## 授權

程式碼採用 [MIT 授權](LICENSE)，你可以自由使用和修改。

**MIT 授權不包含資料。** 各來源有自己的規定。

---

Migu 的個人專案。歡迎到 [Threads](https://www.threads.com/@ianlkl1314) 打招呼。
