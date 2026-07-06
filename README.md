[Amazon Seller Products Scraper](https://apify.com/igview-owner/amazon-seller-products-scraper?fpr=data)

# 🏪 Amazon Seller Products Scraper

**🚀 Extract all products from any Amazon seller. Get product titles, prices, ratings, images, sales volume, delivery info, and more. Supports pagination and multiple marketplaces with flexible sorting options. Built with Apify best practices for reliability and speed.**

## 📋 Table of Contents

- ✨ Features
- 🎯 Use Cases
- ⚡ Quick Start
- 📊 Input Parameters
- 📤 Output Format
- 🌐 Marketplaces & Languages
- ❓ FAQ
- 🛠️ Troubleshooting
- 🏷️ Tags

---

## ✨ Features

- **🏪 Seller Product Extraction** – Get all products from any Amazon seller by Seller ID
- **📄 Pagination Support** – Scrape multiple pages of seller products
- **🔢 Flexible Sorting** – Sort by relevance, price, reviews, newest, or best sellers
- **💰 Comprehensive Pricing** – Current price, unit price, original price, and minimum offers
- **⭐ Rich Metadata** – Ratings, reviews, sales volume, delivery info, badges
- **🌍 Multi-Marketplace** – Works across 20+ Amazon marketplaces
- **🛡️ Resilient** – Retries, rate-limit handling, and clear error messages

---

## 🎯 Use Cases

| Use Case | Description | Key Benefits |
| --- | --- | --- |
| 🏪 Competitor Analysis | Monitor competitor seller catalogs and pricing | Track product additions, pricing changes |
| 📊 Market Research | Analyze seller product portfolios and strategies | Identify best sellers, pricing patterns |
| 💰 Price Monitoring | Track pricing across seller's entire catalog | Competitive intelligence, pricing optimization |
| 📦 Inventory Tracking | Monitor seller product availability and stock | Supply chain insights, demand forecasting |
| 🔍 Brand Monitoring | Track authorized/unauthorized sellers | Brand protection, MAP compliance |

---

## ⚡ Quick Start

### 1️⃣ Basic – Single Page

```
{
  "seller_id": "A2EJCTH67GJMT3",
  "country": "US",
  "sort_by": "BEST_SELLERS",
  "max_pages": 1
}
```

### 2️⃣ Multi-Page – Comprehensive Scrape

```
{
  "seller_id": "A2EJCTH67GJMT3",
  "country": "US",
  "sort_by": "BEST_SELLERS",
  "max_pages": 5,
  "language": "en_US"
}
```

### 3️⃣ Price Analysis – Lowest to Highest

```
{
  "seller_id": "A2EJCTH67GJMT3",
  "country": "US",
  "sort_by": "LOWEST_PRICE",
  "max_pages": 3
}
```

---

## 📊 Input Parameters

| Parameter | Type | Required | Description | Default | Example |
| --- | --- | --- | --- | --- | --- |
| `seller_id` | String | ✅ Yes | Amazon Seller ID | - | `A2EJCTH67GJMT3` |
| `country` | String | ❌ No | Amazon marketplace | `US` | `US`, `GB`, `DE`, `IN`, `JP`, ... |
| `sort_by` | String | ❌ No | Sort order for products | `RELEVANCE` | `BEST_SELLERS`, `LOWEST_PRICE`, `HIGHEST_PRICE`, `REVIEWS`, `NEWEST` |
| `max_pages` | Integer | ❌ No | Maximum pages to scrape | `1` | `1` to `100` |
| `language` | String | ❌ No | Result language/locale | Marketplace default | `en_US`, `fr_FR`, `de_DE` |

### 🔍 How to Find Seller ID

1. Go to any product page sold by the seller
2. Click on the seller's name
3. Look at the URL: `amazon.com/sp?seller=A2EJCTH67GJMT3`
4. The Seller ID is the alphanumeric code after `seller=`

---

## 📤 Output Format

### 🧾 Product Data Structure

```
{
  "seller_id": "A2EJCTH67GJMT3",
  "asin": "B07P5K7DQP",
  "product_title": "Pure Encapsulations Magnesium (Glycinate)...",
  "product_price": "$26.00",
  "unit_price": "$0.29",
  "unit_count": 90,
  "product_original_price": null,
  "currency": "USD",
  "product_star_rating": "4.6",
  "product_num_ratings": 42186,
  "product_url": "https://www.amazon.com/dp/B07P5K7DQP",
  "product_photo": "https://m.media-amazon.com/images/I/71xzWlvjHAL._AC_UY654_FMwebp_QL65_.jpg",
  "product_num_offers": 1,
  "product_minimum_offer_price": "$26.00",
  "is_best_seller": false,
  "is_amazon_choice": false,
  "is_prime": false,
  "climate_pledge_friendly": false,
  "sales_volume": "100K+ bought in past month",
  "delivery": "FREE delivery Tue, Dec 9 on $35 of items shipped by Amazon",
  "coupon_text": "Extra 10% off when you subscribe",
  "has_variations": false,
  "product_badge": null,
  "product_byline": "Unflavored90 Count (Pack of 1)",
  "country": "US",
  "page": 1,
  "sort_by": "BEST_SELLERS"
}
```

### 📋 Output Fields Explained

| Field | Type | Description |
| --- | --- | --- |
| `seller_id` | String | Amazon Seller ID |
| `asin` | String | Product ASIN |
| `product_title` | String | Product name/title |
| `product_price` | String | Current price |
| `unit_price` | String | Price per unit |
| `unit_count` | Integer | Number of units in package |
| `product_original_price` | String | Original/list price (if available) |
| `currency` | String | Currency code (USD, EUR, etc.) |
| `product_star_rating` | String | Average rating (1-5) |
| `product_num_ratings` | Integer | Total number of ratings |
| `product_url` | String | Direct product URL |
| `product_photo` | String | Main product image URL |
| `product_num_offers` | Integer | Number of buying options |
| `product_minimum_offer_price` | String | Lowest offer price |
| `is_best_seller` | Boolean | Best Seller badge |
| `is_amazon_choice` | Boolean | Amazon's Choice badge |
| `is_prime` | Boolean | Prime eligible |
| `climate_pledge_friendly` | Boolean | Climate Pledge Friendly badge |
| `sales_volume` | String | Sales volume text (e.g., "100K+ bought") |
| `delivery` | String | Delivery information |
| `coupon_text` | String | Available coupon/discount text |
| `has_variations` | Boolean | Product has variations |
| `product_badge` | String | Special badge text |
| `product_byline` | String | Product variant/size info |
| `country` | String | Marketplace country code |
| `page` | Integer | Page number where product was found |
| `sort_by` | String | Sort order used |

---

## 🌐 Marketplaces & Languages

| Region | Code | Region | Code | Region | Code |
| --- | --- | --- | --- | --- | --- |
| 🇺🇸 United States | `US` | 🇬🇧 United Kingdom | `GB` | 🇩🇪 Germany | `DE` |
| 🇯🇵 Japan | `JP` | 🇮🇳 India | `IN` | 🇫🇷 France | `FR` |
| 🇮🇹 Italy | `IT` | 🇪🇸 Spain | `ES` | 🇨🇦 Canada | `CA` |
| 🇧🇷 Brazil | `BR` | 🇦🇺 Australia | `AU` | 🇲🇽 Mexico | `MX` |
| 🇳🇱 Netherlands | `NL` | 🇸🇪 Sweden | `SE` | 🇵🇱 Poland | `PL` |
| 🇧🇪 Belgium | `BE` | 🇸🇦 Saudi Arabia | `SA` | 🇦🇪 UAE | `AE` |

Common languages include `en_US`, `en_GB`, `de_DE`, `fr_FR`, `it_IT`, `es_ES`, `ja_JP`, `pt_BR`, `nl_NL`, `pl_PL`, `sv_SE`, `ar_AE`.

---

## ❓ FAQ

- **Q: What input do I need?**

- An Amazon Seller ID. You can find it on any product page sold by that seller.
- **Q: How do I find a Seller ID?**

- Visit any product page, click the seller name, and look for the ID in the URL after `seller=`.
- **Q: Which marketplaces are supported?**

- 20+ major marketplaces including US, GB, DE, JP, IN, FR, IT, ES, CA, BR, AU, MX, NL, SE, PL, BE, SA, AE, ZA, IE.
- **Q: How many products can I scrape?**

- You can scrape up to 100 pages. Each page typically contains 15-20 products.
- **Q: What sorting options are available?**

- RELEVANCE, LOWEST_PRICE, HIGHEST_PRICE, REVIEWS, NEWEST, BEST_SELLERS.
- **Q: Do I need to set language?**

- Optional. If not provided, the marketplace default language is used.

---

## 🛠️ Troubleshooting

| Issue | Cause | Solution |
| --- | --- | --- |
| ❌ "No Seller ID provided" | Missing `seller_id` | Add a valid Amazon Seller ID |
| ❌ "Invalid Seller ID format" | Wrong format | Seller ID should be 10+ alphanumeric characters |
| ⚠️ "Seller not found" | Wrong Seller ID or marketplace | Verify Seller ID and `country` match |
| ⏱️ Slow runs | Many pages | Reduce `max_pages` or schedule runs |
| 📄 No products found | Empty seller catalog | Verify seller has products in selected marketplace |

---

## 🏷️ Tags

`amazon seller scraper`, `amazon seller products`, `amazon seller catalog`, `seller product extractor`, `amazon seller data`, `seller inventory scraper`, `amazon marketplace scraper`, `seller price monitoring`, `competitor analysis`, `amazon seller analytics`, `seller product tracking`, `amazon seller research`, `brand monitoring`, `seller catalog scraper`, `amazon seller api`, `apify actor`, `amazon data extraction`, `seller product list`, `amazon seller intelligence`, `marketplace analytics`

---

## 🚀 Get Started Now

**Ready to scrape Amazon seller products?**

1. 🆔 Enter the **Amazon Seller ID** (e.g., `A2EJCTH67GJMT3`)
2. 🌍 Select the **Amazon marketplace** (e.g., `US`, `GB`, `DE`)
3. 📊 Choose your **sort order** (Best Sellers, Lowest Price, etc.)
4. 📄 Set **max pages** to scrape (1-100)
5. ▶️ Click **Start** to run the actor
6. 📥 Download your data in **JSON, CSV, Excel, or HTML** format
7. Click ["Try for free"](https://apify.com/?fpr=ykgg9c) to test the actor

**⭐ If this actor helps your workflow, please give it a star!**

---

## 📚 Related Actors

Looking for more Amazon data? Check out these complementary actors:

- **[Amazon Search Scraper](https://apify.com/igview-owner/amazon-search-scraper)**
- **[Amazon Product Review Extractor](https://apify.com/igview-owner/amazon-review-scraper)**
- **[Amazon Seller Review Scraper](https://apify.com/igview-owner/amazon-seller-review-scraper)**
- **[Amazon Product Details Scraper](https://apify.com/igview-owner/amazon-product-data-scraper)**

---

*Built with ❤️ using Apify Platform | Optimized for Performance & Reliability*