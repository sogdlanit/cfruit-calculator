# 版本紀錄

| 版本 | 日期 | main commit | 說明 |
|---|---|---|---|
| V1 | 2026-12-04 | `2ed7fd6fdaf89e265f0fc206f5e498be023784cd` | 首個定版（PR #1–#20） |

## V1 內容
- 46 款官方配方（對齊 2026 生管排程表），TFDA 營養資料庫數值。
- 商品法規標籤：預設法定 4-9-4 熱量；維生素 C／鉀預設不標；每份 = 標示每 100g × 份量／100；飽和、反式脂肪照實四捨五入。
- 手機下載：系統分享面板或長按存圖；列印、複製純文字在預覽下方。
- 導覽列：商品法規標籤、水果搭配計算、🚧 開發中（解鎖後顯示成本庫等五頁、快速模板、包裝規格、資料備份；「結束開發中」鎖回）。
- 人工處理費預設 8 元／盒。

## 復原到 V1
1. `git checkout -b restore-v1 origin/main`
2. `git checkout 2ed7fd6fdaf89e265f0fc206f5e498be023784cd -- .`
3. commit 後開 PR 合併至 main，Vercel 自動上線。

或在 Vercel 後台 Deployments 找到 commit `2ed7fd6` 的部署，按「Promote to Production」立即切回（不需改程式）。
