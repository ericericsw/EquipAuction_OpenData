# EquipAuction_OpenData

Results of the **unmanned HentaiVerse equipment auction** run by `ericeric91` on the E-Hentai forums,
published automatically for price-lookup tools and anyone else who wants the data.

HentaiVerse 無人自動裝備拍賣的成交資料，每一期拍賣結清後自動上傳，供價格查詢系統與任何人取用。

- Each auction session is published **once, after it is fully settled** (every item has reached its final
  outcome). Files are not updated afterwards except to correct mistakes.
- Everything here is already public in the session's forum thread (`thread_url`); this repo only puts it in a
  machine-readable form.
- All times are **UTC**. All amounts are **Credits** (including Isekai sessions, which settle in main-world
  Persistent Credits).

每一期在**全部品項結清之後上傳一次**，之後只有更正錯誤才會改動。這裡的內容在該期的論壇討論串
（`thread_url`）都已公開，只是整理成程式讀得懂的格式。時間一律 **UTC**，金額單位為 **Credits**
（異世界期次亦以主世界 Credits 結算）。

## Layout / 目錄

```
index.json                 list of all published sessions / 所有已公開的期次
<year>/<world>/<NNN>.json  one auction session / 一期拍賣
```

| Part | Meaning |
| :--- | :--- |
| `<year>` | Year of the session's `bidding_end` (UTC) / 截標時刻（UTC）的年份 |
| `<world>` | `main` (persistent world) or `isekai` / 主世界或異世界 |
| `<NNN>` | Session number, 3 digits / 期次編號（三位數） |

Example / 例：`2026/main/001.json`, `2026/isekai/012.json`

If a session number is reused within the same year (the Isekai session list restarts at `I001` after a season reset),
the later session is published as `<year>/<world>/<NNN>-<YYYYMMDD>.json` (`YYYYMMDD` = its `bidding_start` date, UTC).
Always take file paths from `index.json` instead of building them yourself.
同一年內期次編號重複使用時（異世界換季後從 `I001` 重新開始），後來的那一期放在
`<year>/<world>/<NNN>-<YYYYMMDD>.json`（`YYYYMMDD` 為該期 `bidding_start` 的 UTC 日期）。檔案路徑請一律以 `index.json` 為準，不要自行拼湊。

## How to crawl / 怎麼抓

1. Read `index.json` and compare its `sessions` with what you already have.
2. Fetch each new `path`, e.g.
   `https://raw.githubusercontent.com/hv-auto-shop/EquipAuction_OpenData/main/2026/main/001.json`

先讀 `index.json`，再依每一期的 `path` 抓取尚未取得的檔案。也可以直接 `git clone` / `git pull` 整個 repo。

## `index.json`

| Field | Type | Description |
| :--- | :--- | :--- |
| `schema_version` | int | Format version (see below) |
| `times` | string | Always `"UTC"` |
| `second_price_note` | string | Reminder of what `second_price` means |
| `sessions[]` | array | One entry per published session, oldest first |
| `sessions[].session_no` | string | Session number as used in item IDs: `001` (main), `I001` (isekai) |
| `sessions[].generation` | int | `1` unless session numbers have wrapped around after 999 |
| `sessions[].world` | string | `main` / `isekai` |
| `sessions[].bidding_start` / `bidding_end` | string | Bidding period, ISO 8601 UTC (`2026-12-04T08:00:00Z`) |
| `sessions[].thread_url` | string \| null | The session's forum thread |
| `sessions[].pricing_mode` | string | How the winner's price is set; see [About the price](#about-the-price--關於價格) |
| `sessions[].path` | string | Path of the session file in this repo |

## Session file / 期次檔

Top level: `schema_version`, `session_no`, `generation`, `world`, `bidding_start`, `bidding_end`, `thread_url`,
`pricing_mode`, `second_price_note` (same meaning as in `index.json`) and `items[]`. Items are in catalog order.

Items withdrawn before bidding started are not listed. / 開標前就撤回的品項不列出。

| Field | Type | Description |
| :--- | :--- | :--- |
| `item_id` | string | Auction item ID, e.g. `P001One01` (main; older sessions without `P`) / `I001One01` (isekai) |
| `equip_id` | string | HentaiVerse equipment ID |
| `equip_url` | string \| null | Equipment page; stays valid while the equipment exists |
| `equip_name` | string | Full equipment name |
| `category` | string \| null | e.g. `One-handed`, `Staff`, `Cloth` |
| `quality` | string \| null | `Peerless`, `Legendary`, `Magnificent`, `Exquisite`, `Superior`, `Average`, `Fair`, `Crude` |
| `level` | int | Equipment level |
| `pab` | string \| null | Primary attribute bonuses, e.g. `DA`, `IW` |
| `base_average` | number \| null | Average of the base stat values |
| `base_percentage` | number \| null | Average base percentage |
| `seller` | string \| null | Seller's display name |
| `start_price` | int | Starting (reserve) price |
| `valid_bids` | int | Number of valid bids — the `Bidders:` number in the thread |
| `outcome` | string | See below |
| `winner` | string \| null | Winner's display name; `null` when there is no winner |
| `second_price` | int \| null | **2nd-highest valid bid**; `null` with fewer than 2 valid bids. Whether the winner paid it depends on `pricing_mode` |
| `winning_price` | int \| null | Price the winner paid, only in `SECOND_PRICE` / `FIRST_PRICE_DISCLOSED` sessions and only for `SOLD`; otherwise `null` |

### `outcome`

| Value | Meaning |
| :--- | :--- |
| `SOLD` | Sold to `winner` / 成交 |
| `NO_BIDS` | No valid bids; returned to the seller / 流標 |
| `DEFAULTED` | `winner` won but did not pay or claim in time; returned to the seller / 得標者逾期未領 |
| `CANCELLED` | Cancelled by the admin after bidding started / 管理者取消 |
| `MANUAL_REVIEW` | Settled by the admin outside the normal flow / 人工處理 |

For price statistics you probably want only `SOLD`. / 做價格統計時通常只取 `SOLD`。

### About the price / 關於價格

Bids are sealed in every session: the highest bid wins, and on a tie the earlier bid wins. What the winner pays
depends on the session's `pricing_mode`:

| `pricing_mode` | Winner pays | `winning_price` |
| :--- | :--- | :--- |
| `FIRST_PRICE` | Its own bid, **never disclosed**. The winner paid **at least** `second_price` (equal on a tie), or **at least** `start_price` when there was only one valid bid (`second_price: null`) | always `null` |
| `SECOND_PRICE` | The 2nd-highest valid bid (`second_price`); `start_price` when it was the only valid bid | the price paid |
| `FIRST_PRICE_DISCLOSED` | Its own bid, disclosed after settlement | the price paid |

每一期都是密封出價：出價最高者得標，同價時先出價者得標。得標者付多少依該期的 `pricing_mode`：
`FIRST_PRICE`（第一價格）付自己的出價、**得標金額不公開**，得標者付出的金額**不低於** `second_price`
（只有一筆有效出價時 `second_price` 為 `null`，得標者付出不低於起標價 `start_price`）；
`SECOND_PRICE`（第二價格）付第二高的有效出價，只有一筆有效出價時付起標價；`FIRST_PRICE_DISCLOSED`
（第一價格、決標後公開）付自己的出價，結算後公開。後兩者的成交價寫在 `winning_price`。

Not published / 不公開：any bid times, the winner's own bid in `FIRST_PRICE` and `SECOND_PRICE` sessions, the 3rd
bid and the identity of any bidder other than the winner.
所有出價時間、第一價格與第二價格期次中得標者自己的出價、第 3 名的金額、出價者中除得標者外的任何身分。

## Example / 範例

```json
{
  "item_id": "P001One04",
  "equip_id": "123456789",
  "equip_url": "https://hentaiverse.org/equip/123456789/0123456789",
  "equip_name": "Exquisite Rapier of Slaughter",
  "category": "One-handed",
  "quality": "Exquisite",
  "level": 430,
  "pab": "DA",
  "base_average": 144.67,
  "base_percentage": 61.67,
  "seller": "SellerName",
  "start_price": 1000,
  "valid_bids": 2,
  "outcome": "SOLD",
  "winner": "WinnerName",
  "second_price": 5000,
  "winning_price": null
}
```

## Format version / 格式版本

`schema_version` is currently `1`. New fields may be added without changing it; it is increased only when the
meaning of an existing field changes. Ignore fields you do not know.

目前為 `1`。新增欄位不會改版本號；既有欄位的意義改變時才加一。讀取時請忽略不認得的欄位。

## Contact / 聯絡

Questions or corrections: send a forum PM to `ericeric91` on the E-Hentai forums.
有疑問或發現錯誤，請在 E-Hentai 論壇私訊 `ericeric91`。

License: see [LICENSE](LICENSE).
