# Nelson Private Bank — 雲端同步啟用說明

頁面已經寫好雲端同步，但要先喺 Supabase 建一張表，先至會啟用。
未建表之前，頁面會自動用本機儲存（localStorage），功能照常，只係唔同裝置之間唔會同步。

## 啟用步驟（只需做一次）

1. 登入 [Supabase](https://supabase.com/dashboard)，揀返 Overcooked 用緊嗰個項目。
2. 左邊選單撳 **SQL Editor**，再撳 **New query**。
3. 貼上下面成段 SQL，撳 **Run**。
4. 之後開一次 Nelson Private Bank 頁面，現有資料會自動寫入雲端；之後 Nelson 部機同 RM 後台（網址加 `?rm=1`）就會睇到同一份數。

## SQL

```sql
create table if not exists public.npb_state (
  id text primary key,
  data jsonb not null,
  updated_at timestamptz not null default now()
);

alter table public.npb_state enable row level security;

drop policy if exists "npb anon full access" on public.npb_state;
create policy "npb anon full access"
  on public.npb_state
  for all
  to anon
  using (true)
  with check (true);
```

## 說明

- 成份狀態（可用額度、權益、交易紀錄）存喺一行 `id = 'nelson'` 嘅 `data` 入面。
- 呢個係私人玩意，所以 policy 畀 anon 全權限讀寫，唔使登入。唔好喺入面放真實銀行資料。
- RM 後台：喺網址尾加 `?rm=1`，用 RM PIN 登入（PIN 喺 `index.html` 頂部 `RM_PIN` 常數，可自行更改）。
- 實體 NFC 卡寫入嘅網址：`https://8ytxybb7cg-web.github.io/nelson-private-bank/?from=nfc`
