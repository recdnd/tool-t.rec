# notes

簡單記事本。寫作、自動儲存、一鍵匯出 / 匯入全部記事為單個 `.md` 檔。

`t-rec` 工具箱成員（原 `CommonLibrary/memo-rec`）。

## 怎麼用

雙擊 `index.html`、或本地 server：`python3 -m http.server 8000`

### 兩種版式(右上燈泡列的切換鈕)

按鈕顯示的是**切過去會變成的版式**, 不是當前版式. 一張筆記 = 一張圓角透明卡, 兩種版式畫的是同一張卡.

| 鈕 | 切到 | 樣子 |
|---|---|---|
| `⇊` | **flow**(瀑布) | 所有筆記攤開, 卡上有第一行 + 內文 + 時間 |
| `≡` | **editor**(單筆) | 左欄 280px 的卡(第一行 + 時間), 右邊一整張是正在寫的 |

版式記在 `localStorage["notes.view.v1"]`.

### 操作

- `+` / `n` 鍵: 新建, 直接進去寫
- 點卡: 打開那張(flow 裡點了會切到 editor)
- 停止打字 400ms 自動存
- 左欄指到卡出 `×`, 點了刪除(無 confirm); 刪到空會自動補一張空白
- flow 裡超過 **140 字**(`COLLAPSE_CHARS`)的卡先收著, 右下 `▼` / `▲` 收放. 展開狀態不記
- 搜尋格同時管兩種版式, `Esc` 清掉
- `❮` / `❯`: 收放左欄. 手機上左欄和正在寫的那張輪流佔滿
- `e` 鍵: 匯出全部為 `notes-export-YYYY-MM-DD.md`; `i` 鍵: 匯入 `.md` / `.json`(merge by id)
- 重新整理回到上次的筆記, 版式, 捲動位置(`notes.pos.v1`)

### 匯出格式（單檔 `.md`、含 YAML frontmatter）

```markdown
---
id: m-abc123
updated: 2026-06-01T03:00:00.000Z
---
記事內容
多行可以

---
id: m-def456
updated: 2026-06-01T04:15:00.000Z
---
另一筆
```

可貼進 Obsidian / VSCode / 任何 markdown 工具讀。

## 設計

殼和色在 [`../t.css`](../t.css)(rec紅藍 + 圓角透明卡), 規格見 [`../README.md`](../README.md)〈畫風: 統一〉. 這一頁自己的:

- 卡的第一行 rec藍; 現在開著的那張底深一階, 第一行 rec紅.
- 一行最長 800px.
- **沒有底部 status bar**(2026-08-08 移除): 字數 / 存檔時間對記事本沒有決策價值. 自動儲存靜默進行.
- **flow 排版零 JS**: CSS `columns: 260px`, 卡片 `break-inside: avoid`.
- **blur 只存不重畫**: 剛打完字就去點別張卡, 當場重畫會把按住的那張換掉, 那一下就點空. 點完才補畫.
- 永遠至少一張筆記, 這同時是空狀態逃生口.

## 儲存

唯一 source of truth：`localStorage.memo.notes.v1` = `[{ id, content, updatedAt }]`

> key 名 `memo.*` 是 legacy，**刻意不改** —— 換 key 會讓既有記事全部消失。
> 這是「內部識別碼」不是「品牌」，不在去品牌化範圍內。

沒有後端、沒有 sync、沒有外部依賴。

## 不做的事
- markdown render preview（保留純文字）
- tag / 分類 / folder（純扁平 list、search 解決）
- rich text / 字體 toggle
- 雲端 sync / 多裝置（匯出檔自己搬）
- confirm 對話框（無 toast、無彈窗）
- 自有域名 / 自有品牌（t-rec 成員一律不獨立掛名，見 `../README.md`）
