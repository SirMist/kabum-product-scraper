[Kabum Product Scraper](https://apify.com/trantorsoftware/kabum-product-scraper?fpr=data)

Scrape product listings from [KaBuM!](https://www.kabum.com.br) search results. Returns structured product data including name, price, URL, seller, availability, and image.

KaBuM! is Brazil's largest online electronics and technology retailer, specializing in computers, hardware, gaming peripherals, and consumer electronics.

## Features

- Searches KaBuM!'s product catalog by keyword
- Extracts structured product data (name, price, URL, seller, availability, image)
- Handles Brazilian price format (R$ 1.299,90) automatically
- Prioritizes JSON-LD structured data extraction for reliability
- Falls back to DOM scraping when structured data is unavailable
- Uses residential proxies (Brazil) to bypass anti-bot protection
- Saves a debug screenshot to key-value store when scraping is blocked

## Input

| Field | Type | Description | Default |
| --- | --- | --- | --- |
| `search` | string | Product search query (e.g. "notebook", "placa de video") | (required) |
| `maxItems` | integer | Maximum number of products to return (1-100) | 5 |

## Output

Each item in the dataset contains:

```
{
  "name": "Notebook Gamer Acer Nitro V 15 Intel Core i5 8GB 512GB SSD",
  "price": 3799.99,
  "url": "https://www.kabum.com.br/produto/123456/notebook-gamer-acer",
  "seller": "KaBuM!",
  "available": true,
  "image": "https://images.kabum.com.br/produtos/fotosG/123456/1.jpg"
}
```

| Field | Type | Description |
| --- | --- | --- |
| `name` | string | Product title |
| `price` | number | Price in BRL (e.g. `3799.99`) |
| `url` | string | Direct link to the product page |
| `seller` | string or null | Seller name (when available) |
| `available` | boolean | Whether the product is in stock |
| `image` | string or null | Product image URL |

## How much will it cost?

The Actor uses Apify's **residential proxies** (Brazil) to reliably bypass anti-bot protection. Residential proxy usage is the main cost driver.

A typical run scraping 50 products takes ~30 seconds and consumes approximately **0.05-0.10 USD** in platform credits (compute + residential proxy traffic).

## Limitations

- The scraper returns products from search result pages only (not individual product detail pages).
- Anti-bot systems may occasionally block a run. When this happens, a debug screenshot is saved to the key-value store under the key `debug-screenshot`.
- Residential proxies are recommended for reliable results.