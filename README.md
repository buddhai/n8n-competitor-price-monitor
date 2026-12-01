# Competitor Price & Stock Monitor — free n8n workflow

One n8n workflow that visits your competitors' product pages and tells you **only when something actually moved**: price up, price down, out of stock, back in stock.

No AI tokens. No scraping API subscription. No Amazon/Shopify developer-app approval. One public HTTP request per product URL per run, parsed with plain code.

This is the `01 · Competitor Price & Stock Monitor` workflow from the **E-Commerce Growth Pack**, published here for free so you can import it, read every node, and judge the quality of the rest of the pack before spending anything. The full pack — price monitor + Amazon/Shopify listing copy + support ticket replies — is at **[opsforgeai.gumroad.com](https://opsforgeai.gumroad.com)**.

---

## What it does

You keep a list of competitor product URLs in a Google Sheet. Every 6 hours the workflow:

1. reads the `Competitors` tab,
2. fetches each product page (up to 25 URLs per run, one at a time),
3. extracts the price — JSON-LD → schema.org microdata → OpenGraph → `data-*` attribute → currency symbol, in that order — and the stock status — schema.org `availability` → page copy ("sold out", "품절", "currently unavailable", …),
4. compares both to the last value it stored,
5. **if nothing changed, it does nothing at all** — no log line, no message, no noise,
6. if something changed past your per-row threshold, it appends a row to `Price History`, updates the baseline in `Competitors`, and posts one short Slack alert.

The first run is a baseline pass: every row is recorded once, then it stays quiet until reality moves.

## Requirements

| What | Why | Cost |
|---|---|---|
| n8n **1.40+** (Cloud or self-hosted) | the workflow uses the current Google Sheets node (v4.5) | — |
| Google account + Google Sheets OAuth2 credential | the three `Competitors` / `Price History` operations | free |
| Slack (optional) | the alert messages. Delete the node and everything still lands in the sheet — see [No Slack?](#no-slack-swap-or-drop-the-last-node) | free |

No OpenAI key, no API key of any kind. The parsing is deterministic JavaScript, which is why a wrong price is less likely than with an LLM reading the page.

## Setup (~10 minutes)

1. **Create a Google Sheet** with two tabs, named exactly `Competitors` and `Price History`.
   Copy the headers from the CSVs in [`sheet-templates/`](sheet-templates/):
   `File → Import → Upload` the CSV into a new sheet, or paste row 1 by hand.

   `Competitors`

   ```
   product_key, product, competitor, url, my_price, currency, last_price, last_stock, alert_threshold_pct, notes, last_checked, last_change
   ```

   `Price History`

   ```
   checked_at, product_key, product, competitor, currency, old_price, new_price, change_pct, old_stock, new_stock, reasons, url
   ```

2. **Add at least one real competitor row.** `product_key` is the row's identity — keep it stable and unique (a SKU or `myproduct-rivalstore`). Put a real product URL in `url`; the sample row in the CSV points at `rivalstore.example`, which will not fetch. Leave `last_price` and `last_stock` empty for the first run. `alert_threshold_pct` is your noise floor: `1` means "tell me about any change of 1% or more".

3. **Import the workflow.** In n8n: `Workflows → Add workflow → ⋯ → Import from file` → `01-competitor-price-stock-monitor.json`.

4. **Connect credentials.** Three Google Sheets nodes (`Read Competitors`, `Log Price Change`, `Update Competitor Row`) need one *Google Sheets OAuth2 API* credential. Then open each of those three nodes and replace `YOUR_GOOGLE_SHEET_ID` with the ID from your sheet's URL (`docs.google.com/spreadsheets/d/`**`this part`**`/edit`). `Sheet name` is already set.

5. **Optional — Slack.** `Post To Slack` needs a *Slack OAuth2* credential with `chat:write`, and a channel whose name is in the node (`ecom-alerts`). Point it at your own channel, or delete the node.

6. **Run it once manually** with `Execute workflow`. You should see every row come back with `baseline captured` and a first history row. Nothing goes to Slack on this run — that is correct.

7. **Check the timezone**, then activate. `Workflow settings → Timezone` is set to `America/New_York` in the file; change it to yours so every-6-hours lands in your working day.

To verify the alert path itself: change a `last_price` in the `Competitors` tab by ~10%, run again, and you should get exactly one alert and one new history row.

## Example output

What lands in Slack (format, not real data):

```
📉 *Competitor change* - Arc floor lamp
*Rival Store* · price drop 7.4%, went out of stock
price: USD 149 → *USD 138* (-7.38%)
stock: in → out
your price: USD 149

<https://rivalstore.example/products/arc-floor-lamp|open product page>
_Arc Floor Lamp — was $149.00, now $138.00. Currently out of stock…_
```

What a history row looks like:

| checked_at | product_key | old_price | new_price | change_pct | old_stock | new_stock | reasons |
|---|---|---|---|---|---|---|---|
| 2026‑11‑29T06:00:12.004Z | lamp-01-rival | 149 | 138 | ‑7.38 | in | out | price drop 7.4%, went out of stock |

## Tuning

- **`alert_threshold_pct` is per row, not global.** 3% on a €9 item is noise; on a laptop it is a decision. Set it per product.
- **25 URLs per run** is the cap (`MAX_PER_RUN` in the `Prepare Checks` code node). Hundred-product catalogues need either a longer interval or a second copy of the workflow on a different schedule.
- **Quiet hours:** competitor pages change at 3am. Either move the schedule to your market's waking hours or accept a morning digest.
- **The baseline always updates after an alert**, so you are never told twice about the same move. A $10 drop that stays a $10 drop is one message, not one every six hours.

## Limits — read before you trust it

This is a *page scraper*, and being honest about where that breaks is the whole point:

- **Pages that block bots return `fetch_ok: false`, never a guessed price.** Amazon (A9 layout changes constantly), some big-box retailers and anything behind Cloudflare will fail often or always. The workflow reports "page could not be fetched" instead of inventing a number — that is deliberate.
- **No JavaScript rendering.** If the price is injected client-side after load, the raw HTML has no price to read. Use a rendering service or a scraping API for those; the HTTP node is the single place to swap in ScrapingBee / Bright Data / Apify.
- **Heuristic parsing.** When a page has several prices (variant swatches, "was/now", cross-sells), the first match wins. Sanity-check the first few history rows against the live page before you rely on it.
- **Stock detection is a text signal.** If no schema.org availability exists, a page that happens to contain "out of stock" anywhere (a related-products carousel, a blog sidebar) can read as out of stock. `stock_source` in the extracted data tells you which signal was used, so you can tell a schema-backed answer from a copy-based guess.
- **Currency** comes from the page; mixed-currency competitor lists compare numbers, not converted values.
- **Scraping is your responsibility.** Public price pages, one request per URL every six hours, no personal data — normal competitive monitoring in most jurisdictions. Respect each site's terms and `robots` rules; do not point this at sites that forbid it.
- **No multi-store tenancy.** One sheet, one workflow. Duplicate it per store.

## No Slack? Swap or drop the last node

`Post To Slack` sits inside the loop and is marked *continue on error*, so a missing or misnamed channel will not stop the remaining URL checks — the history row is already written before the alert is built.

If you do not use Slack, open `Post To Slack` and change the node to whatever you do use (Gmail, Telegram, Discord, Notion, a webhook). The message body is already prepared as `{{ $json.text }}` with Slack's `*bold*` and `<url|label>` syntax; strip those two if your target does not render them.

If you want no notification at all, delete the node — the sheet still becomes a complete price history you can chart.

## Files

| File | What it is |
|---|---|
| `01-competitor-price-stock-monitor.json` | the workflow. Import as-is. |
| `sheet-templates/competitors.csv` | `Competitors` tab headers + one sample row |
| `sheet-templates/price-history.csv` | `Price History` tab headers |
| `README.md` | this file |

The canvas carries a yellow overview note (how it works, setup, customization), white section notes labeling each stage, and a red warning over the two values you must replace before the first run — the same note structure n8n asks for in its template library, so this file is ready to submit there too.

## Free workflow vs. the paid pack

This one workflow is free and complete — nothing is crippled, no watermark, no "upgrade to unlock". The paid **E-Commerce Growth Pack** ($69) adds two more workflows that *do* use an LLM:

- `02 · Product SEO Copy Generator` — a new row in a sheet becomes an Amazon listing (200-char title, 5 labelled bullets, 900–1,400 chars of clean HTML) **and** the Shopify version of the same product, so the facts cannot drift between channels.
- `03 · CS Ticket Triage & Reply Drafter` — classifies incoming support mail, decides what your written policy actually says, and writes the reply in the right voice as a Gmail draft in the customer's original thread. Legal threats and chargebacks escalate instead of getting a draft.

All packs: **[opsforgeai.gumroad.com](https://opsforgeai.gumroad.com)** — E-Commerce Growth Pack $69, B2B Cold Outreach Pack $79, Restaurant AI Ops Pack $59, Weekend Launch Kit $9.

## License

Free to use, modify and deploy inside your own business or for a client's store. Please do not resell it, bundle it into your own paid template pack, or republish it as your own product. No warranty — it reads public pages, and pages change.

Questions or a bug: open an issue here.

---

*n8n is a trademark of n8n GmbH. This workflow is not affiliated with or endorsed by n8n.*
