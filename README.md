# Magalu Scraper - Price, Coupons, Cheapest Seller, Cart Saver

Magalu (magazineluiza.com.br) without login: keyword or photo search, product price (Pix and installments), other sellers, the coupon code a seller shows with the price after it, the same product for less, coupon codes seen on products and a cart saver for several links.

**[Run it on Apify](https://apify.com/pomlabs/magalu-scraper?utm_source=github&utm_medium=readme&utm_campaign=magalu-scraper)**: no install, free credit on a new Apify account.

Get data from **Magalu** (magazineluiza.com.br) **without login or cookies**: search by **keyword or photo**, any **product page** with the Pix and installment price, list price, seller, the **other sellers of the same product** and the **coupon code the seller shows** with the price after it, the **same product for less**, the **coupon codes seen on products right now**, and a **cart saver** that takes several links and ranks the coupons for your whole cart.

## Why this one

- **One field for everything:** keywords, product links (`magazineluiza.com.br/.../p/<code>/...`) and product codes in the same list; auto mode picks the right action for each.
- **Pix and installment prices:** `price` is the Pix (cash) price, `priceInstallments` the card price, with the list price and the discount.
- **Seller coupons:** the coupon code each seller shows on the product (fixed R$ or %), with the saving and the price after the coupon.
- **Coupon list:** every coupon code seen on Magalu products for your keywords, with the sellers and the products it shows on.
- **Cart saver:** up to 30 links; for each item the cheapest same product and the best rated, the coupons ranked by saving over the whole cart, and the final total.
- **Same product for less:** other listings and sellers of the same product, checked title by title (brand, model, capacity), with saving in R$ and %.
- **Photo search:** send a product photo and get the matching products.
- Clean fields in English, prices as numbers in R$. Failed lookups are free.

## Input

| Field | What it does |
|---|---|
| `queries` | Keywords, product links or product codes, one per line. Add ` x2` after a cart item for a quantity. |
| `mode` | `auto` (default), `search`, `image`, `product`, `cheaper`, `cart`, `coupons`. |
| `imageUrl` | Photo mode: a public image link or a `data:image/...;base64` string. |
| `maxResults` | Products per keyword, listings in cheaper, products per coupon. |
| `ai` | Cheaper and cart: check the matches with AI (default on). |

## Output

Product row (part):

```json
{"type": "product", "id": "cb167fbh9g", "title": "Console Sony PlayStation 5 Slim Digital 825 GB Branco", "price": 8799.12, "priceInstallments": 9999.0, "listPrice": 10000.0, "priceWithCoupon": 8769.12, "seller": "Mcs Comercio de Variedades", "coupons": [{"code": "PRESENTE30", "amount": 30.0, "saving": 30.0, "priceWithCoupon": 8769.12}]}
```

Cart row (part): `items[]` with `product`, `choice`, `cheapest`, `bestRated` and `options`, then `coupons[]` (each code with its saving over the cart), `currentTotal`, `newTotal`, `bestCoupon`, `couponSaving`, `totalWithCoupons` and `saving`.

Coupon row: `code`, `percent` or `amount`, `text`, `sellers`, `itemCount` and `items[]` with prices.

## Pricing

Pay per event: each product, comparison, cart, coupon or photo row is one event. Failed lookups are not charged.

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **support@trawlyard.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~magalu-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"queries": ["air fryer"]}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/magalu-scraper").call(run_input={"queries": ["air fryer"]})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add magalu-scraper "https://mcp.apify.com?tools=pomlabs/magalu-scraper" -t http
```

## More Actors by Trawlyard

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=magalu-scraper)
