[Amazon Influencers Posts Products Scraper](https://apify.com/igview-owner/amazon-influencers-posts-products-scraper?fpr=data)

# 🛍️ Amazon Influencers Posts Products Scraper – Extract Product Details from Influencer Idea Lists

**Extract product details from Amazon Influencer idea list posts effortlessly! Get product titles, prices, ASINs, brands, delivery info, and best seller status. Perfect for product research, price monitoring, influencer marketing analysis, and competitive intelligence.**

---

## 📋 Table of Contents

- ✨ Features
- ⚡ Quick Start
- 📊 Input Parameters
- 📤 Output Format
- ❓ FAQ
- 🏷️ Tags

---

## ✨ Features

### **Comprehensive Product Data Extraction from Influencer Posts**

| Feature | Description |
| --- | --- |
| 🛍️ **Product Details** | Extract complete product information including titles, brands, and ASINs |
| 💰 **Pricing Data** | Get current product prices and delivery costs |
| 📦 **Delivery Info** | Access delivery times and shipping information |
| ⭐ **Best Seller Status** | Identify Amazon best seller products |
| 🔗 **Direct Product URLs** | Get direct links to all products on Amazon |
| 🌍 **Multi-Marketplace** | Support for 23+ Amazon marketplaces worldwide |
| 🗣️ **Multi-Language** | Support for 35+ languages across marketplaces |
| 📊 **Clean Table Views** | Organized views for products overview, pricing analysis, and best sellers |
| 🔄 **Automatic Pagination** | Seamlessly fetch all products from idea list posts |
| 📈 **Price Monitoring** | Track product prices over time for market analysis |

---

## ⚡ Quick Start

### 1️⃣ Extract Products from an Influencer Post

```
{
  "influencer_name": "interiordesignerella",
  "post_id": "38FKHAWDZN7A3",
  "country": "US",
  "maxResults": 100
}
```

### 2️⃣ Get Products with Language Preference

```
{
  "influencer_name": "interiordesignerella",
  "post_id": "38FKHAWDZN7A3",
  "country": "US",
  "language": "en_US",
  "maxResults": 50
}
```

### 3️⃣ Multi-Marketplace Example (UK)

```
{
  "influencer_name": "ukinfluencer",
  "post_id": "1N84PQ3CI4NW0",
  "country": "GB",
  "language": "en_GB",
  "maxResults": 200
}
```

### 4️⃣ Extract All Products (No Limit)

```
{
  "influencer_name": "interiordesignerella",
  "post_id": "38FKHAWDZN7A3",
  "country": "US",
  "maxResults": 500
}
```

---

## 📊 Input Parameters

### Configuration Options

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `influencer_name` | String | ✅ Yes | - | Amazon influencer username |
| `post_id` | String | ✅ Yes | - | Influencer post ID (idea list) |
| `country` | String | ❌ No | `US` | Amazon marketplace country |
| `language` | String | ❌ No | - | Result language |
| `maxResults` | Integer | ❌ No | `50` | Maximum products to fetch (10-500) |

### 📝 Parameter Details

#### **influencer_name** (Required)

- Amazon influencer username to scrape
- Found in the influencer's storefront URL: `amazon.com/shop/influencer_name`
- Examples: `"interiordesignerella"`, `"rockybarnes"`, `"thestrivetofit"`
- Case-sensitive, use exact spelling

#### **post_id** (Required)

- Unique identifier for the influencer's idea list post
- Enter only the unique part (e.g., `"38FKHAWDZN7A3"`, `"1N84PQ3CI4NW0"`)
- Only posts with `post_type=List` are supported
- Found in the post URL or via the Amazon Influencers Posts Scraper

### 🖼️ **Visual Guide: Where to Find Influencer Name & Post ID**

![How to find Influencer Name and Post ID](https://images.apifyusercontent.com/oE3WcpzQAfo6TbEXS7s9YhF8bsNnfZ1gdDbGo8NDl34/w:1800/cb:1/aHR0cHM6Ly9paWxpLmlvL2ZUQ1lDbUoucG5n.webp)

The image above shows exactly where to find:

- **Influencer Name**: In the Amazon storefront URL (`amazon.com/shop/influencer_name`)
- **Post ID**: The unique identifier in the post URL

---

#### **country** (Optional)

- Amazon marketplace country code
- Default: `"US"`
- Supported: US, AU, BR, CA, FR, DE, IN, IT, MX, NL, SG, ES, TR, AE, GB, JP, SA, PL, SE, BE, EG, ZA, IE
- Determines domain, currency, product availability, and pricing

#### **language** (Optional)

- Language for product results
- Default: Marketplace default language
- Examples: `"en_US"`, `"es_ES"`, `"de_DE"`, `"fr_FR"`, `"ja_JP"`
- Different countries support different languages
- See input schema for full list of supported languages per country

#### **maxResults** (Optional)

- Maximum number of products to scrape from the post
- Range: `10` to `500`
- Default: `50`
- Higher values collect more data but take longer
- Actor handles pagination automatically using cursors

---

## 📤 Output Format

### **Product Example 1**

```
{
  "asin": "B095YJW56C",
  "product_title": "Etekcity Smart Scale for Body Weight, FSA&HSA Eligible, Bathroom Digital Weighing Scale with BMI, Body Fat, Muscle Mass, Accurate Bluetooth Home User Health Equipment Sync Apps",
  "product_url": "https://www.amazon.com/dp/B095YJW56C",
  "product_brand": "Etekcity",
  "product_price": "$22.34",
  "delivery_price": "FREE",
  "delivery_time": "Tuesday, December 9",
  "is_best_seller": true,
  "post_id": "amzn1.ideas.38FKHAWDZN7A3",
  "influencer_name": "interiordesignerella",
  "country": "US",
  "domain": "www.amazon.com",
  "scraped_at": "2024-12-05T10:30:00.000Z"
}
```

### **Product Example 2**

```
{
  "asin": "B0C1YYR3GY",
  "product_title": "Bedsure GentleSoft Grey Fleece Twin Blanket for Couch -Cozy Soft Blankets for Women, Cute Small Throws for Girls, 60x80 Inches",
  "product_url": "https://www.amazon.com/dp/B0C1YYR3GY",
  "product_brand": "Bedsure",
  "product_price": "$29.99",
  "delivery_price": "FREE",
  "delivery_time": "Tuesday, December 9",
  "is_best_seller": true,
  "post_id": "amzn1.ideas.38FKHAWDZN7A3",
  "influencer_name": "interiordesignerella",
  "country": "US",
  "domain": "www.amazon.com",
  "scraped_at": "2024-12-05T10:30:00.000Z"
}
```

### 📊 **Output Fields Reference**

| Field | Type | Description |
| --- | --- | --- |
| `asin` | String | Amazon Standard Identification Number (unique product ID) |
| `product_title` | String | Full product title/name |
| `product_url` | String | Direct link to the product on Amazon |
| `product_brand` | String | Product brand/manufacturer name |
| `product_price` | String | Current product price (with currency symbol) |
| `delivery_price` | String | Delivery/shipping cost (e.g., "FREE", "$5.99") |
| `delivery_time` | String | Estimated delivery date/time |
| `is_best_seller` | Boolean | Whether the product is an Amazon Best Seller |
| `post_id` | String | Influencer post ID where the product was found |
| `influencer_name` | String | Amazon influencer username |
| `country` | String | Amazon marketplace country code |
| `domain` | String | Amazon domain (e.g., [www.amazon.com](http://www.amazon.com)) |
| `scraped_at` | String | Data extraction timestamp (ISO 8601) |

---

## ❓ FAQ

### **Q: Do I need an Amazon account to use this actor?**

**A:** No. The actor works without requiring any Amazon account or login credentials.

### **Q: Can I scrape private influencer posts?**

**A:** The actor only accesses publicly available Amazon Influencer posts. All data is public.

### **Q: What types of posts are supported?**

**A:** Only idea list posts (posts with `post_type=List`) are supported. These are product collection posts created by influencers.

### **Q: Can I scrape multiple posts in one run?**

**A:** Currently, the actor processes one post per run. For multiple posts, run the actor multiple times or use Apify's scheduling features.

### **Q: How many products can I fetch from a post?**

**A:** You can fetch between 10 and 500 products per run using the `maxResults` parameter. The actor handles pagination automatically.

### **Q: Which Amazon marketplaces are supported?**

**A:** 23 marketplaces: US, AU, BR, CA, FR, DE, IN, IT, MX, NL, SG, ES, TR, AE, GB, JP, SA, PL, SE, BE, EG, ZA, IE

### **Q: Is this legal and compliant?**

**A:** This tool extracts only publicly available information from Amazon. You are responsible for complying with Amazon's Terms of Service and all applicable laws. Always respect intellectual property rights.

### **Q: What product information do I get?**

**A:** You get comprehensive product data including:

- ✅ Product title and brand
- ✅ ASIN (Amazon product ID)
- ✅ Current price and delivery cost
- ✅ Delivery time estimates
- ✅ Best seller status
- ✅ Direct product URLs

### **Q: Can I track price changes over time?**

**A:** Yes! Run the actor periodically and compare the `product_price` field across different runs. The `scraped_at` timestamp helps track when prices were captured.

### **Q: How does pagination work?**

**A:** The actor automatically handles pagination using cursors from the API. It will fetch products until reaching `maxResults` or running out of available products in the post.

### **Q: What if a product has no price?**

**A:** Some products may have `null` for `product_price` if pricing is unavailable or the product is out of stock. The actor still captures all other available product information.

### **Q: Can I filter only best seller products?**

**A:** The actor captures all products with their `is_best_seller` status. You can filter best sellers in your data processing or use the "Best Sellers" view in the dataset.

---

## 🏷️ Tags

`amazon scraper`, `amazon influencer`, `amazon influencer scraper`, `influencer products`, `amazon idea lists`, `product discovery`, `amazon marketplace`, `influencer marketing`, `e-commerce scraper`, `amazon data extractor`, `product research`, `amazon api scraper`, `amazon product scraper`, `amazon storefront scraper`, `product lists`, `amazon products`, `influencer analytics`, `market research`, `competitive intelligence`, `price monitoring`, `amazon price tracker`, `amazon automation`, `product trends`, `niche research`, `amazon seller tools`, `product data`, `amazon datasets`, `apify amazon`, `best sellers`, `asin scraper`, `product pricing`

---

## 🚀 Get Started Now

**Ready to extract product details from Amazon Influencer posts and discover trending products?**

1. 👤 Enter the **influencer name** (e.g., `interiordesignerella`)
2. 📝 Enter the **post ID** (e.g., `38FKHAWDZN7A3` - just the unique part)
3. 🌍 Select the **Amazon marketplace** (US, GB, DE, etc.)
4. 📊 Set **maximum results** (10-500 products)
5. ▶️ Click **Start** to run the actor
6. 📥 Download your data in JSON, CSV, Excel, or HTML format
7. Click ["Try for free"](https://apify.com/?fpr=ykgg9c) to test the actor

**⭐ If this actor helps your workflow, please give it a star!**

---

## Related Actors 🤝

Looking for more Amazon data? Check out these complementary actors:

- **[Amazon Influencers Posts Scraper](https://apify.com/igview-owner/amazon-influencers-posts-scraper)**
- **[Amazon Search Scraper](https://apify.com/igview-owner/amazon-search-scraper)**
- **[Amazon Product Review Extractor](https://apify.com/igview-owner/amazon-review-scraper)**
- **[Amazon Seller Review Scraper](https://apify.com/igview-owner/amazon-seller-review-scraper)**
- **[Amazon Product Details Scraper](https://apify.com/igview-owner/amazon-product-data-scraper)**
- **[Amazon Sellers Products Scraper](https://apify.com/igview-owner/amazon-seller-products-scraper)**
- **[Amazon Best Sellers Products Scraper](https://apify.com/igview-owner/amazon-best-sellers-products-scraper)**
- **[Amazon Influencers Profile Scraper](https://apify.com/igview-owner/amazon-influencers-profile-scraper)**
- **[Amazon Influencers Posts Scraper](https://apify.com/igview-owner/amazon-influencers-posts-scraper)**

---

*Built with ❤️ for the Apify community | Amazon Influencers Posts Products Scraper v1.0*

---

**Happy Scraping! 🛍️✨**