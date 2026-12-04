# 汽車險理賠系統：結案寫入理賠帳款檔

| 檔案 | 說明 |
|---|---|
| `src/App.js` | 預估／決算金額拆強制險、任意險；結案呼叫 close-claim，寫入成功才結案；右上「結束」回產險系統選單 |
| `supabase/car-claim.sql` | claims 新增 4 個金額欄位＋賠款號碼 iclose（舊案件金額歸任意險） |
| `supabase/functions/close-claim/index.ts` | Edge Function：讀案件 → 呼叫住火 /api/external（claim-close）→ 標記結案、回寫 iclose |

## 部署順序
1. 住火系統 v14 推上 GitHub → 部署完成後開一次 `/api/init`（建立理賠帳款檔、賠款科目）
2. Supabase（smrywtpsfrybqslypttj）SQL Editor 執行 `car-claim.sql`
3. Edge Functions → 新增 `close-claim`，貼上 `index.ts` → 部署 → Details 關閉 **Verify JWT**
4. Edge Functions → Secrets 新增 `LEDGER_API_URL`＝`https://fire-eq-quote-sigma.vercel.app/api/external`、`LEDGER_API_KEY`＝與住火相同
5. 用 `src/App.js` 取代 GitHub 上的檔案，等 Vercel 部署
