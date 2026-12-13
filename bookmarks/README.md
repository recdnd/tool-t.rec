# bookmarks

極簡個人書籤 / 書櫃. 只有封面卡片 + 左上一個 `+`.

`t-rec` 工具箱成員（原 `exe-rec/b/`，曾用名 BMK）。

## 怎麼用

雙擊 `rituals/自動localhost.command`（port 9092），或走工具箱 hub `t-rec/rituals/`（9090）。
**固定用同一個入口**——localStorage 綁 origin，換入口等於換一台機器。

### 操作

- 左上 `+`: 新增一張卡, 直接打書名. 一直看得見, 所以空的時候不會整頁全白(2026-08-07 那個坑)
- 點封面：上傳圖片（自動置中裁成 4:5、壓成 JPEG 存進 localStorage）
- 空封面點中間 emoji：循環切換 📕📗📘📙📚📖
- 膠囊第一行: 書名; 第二行: 進度 / 註記
- hover 卡片右上 `×`: 刪除(無 confirm)
- hover 卡片, 膠囊右上的 `🔗`: 開連結; `✏️`: 改連結(就地展開第三行輸入框)

## 設計

殼和色在 [`../t.css`](../t.css)(rec紅藍 + 圓角透明卡), 規格見 [`../README.md`](../README.md)〈畫風: 統一〉. 有封面時圖直接放, 外面不加框; 書名和進度浮在封面底部的毛玻璃上.

## 儲存

唯一 source of truth：`localStorage["bmk-cards-v1"]`
= `[{ id, title, note, cover, emoji, link }]`

> key 名 `bmk-*` 是 legacy，**刻意不改** —— 換 key 會讓既有書籤全部消失。

沒有後端、沒有 sync、沒有外部依賴。封面圖以 dataURL 內嵌，注意 localStorage 容量上限。

## 不做的事
- 資料夾 / tag / 排序（純扁平 grid）
- 自動抓 favicon / og:image（封面手動上傳）
- 雲端 sync
- 自有域名 / 自有品牌（t-rec 成員一律不獨立掛名，見 `../README.md`）

## 遷移註記（2026-08-07）

- 從 `exe-rec/b/` 移出；`exe-rec/b.html`（轉址頁）與 `exe-rec/index.html` 的 `/b$` 導向 script、`b/` 導鏈皆已刪除。
- 舊網址 `https://exe.rec.ooo/b/` 自此失效（無轉址）。這是刻意的：t-rec 成員不繼承 exe-rec 的個人服務命名空間。
