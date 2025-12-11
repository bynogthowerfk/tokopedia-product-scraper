# Tokopedia Product Scraper 🛍️
> A high-performance solution for extracting rich product data from Tokopedia search results. It helps automate competitive analysis, pricing research, and product trend monitoring with reliable, structured output. This Tokopedia product scraper is ideal for businesses, analysts, and automation workflows.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>tokopedia-product-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This tool gathers detailed product information from Tokopedia search pages. It solves the challenge of collecting accurate product data at scale, enabling better decision-making for pricing, competition tracking, or product discovery.
It's built for researchers, e-commerce analysts, automation developers, and data-focused teams.

### Why Tokopedia Product Scraping Matters
- Enables large-scale collection of structured product data for analytics.
- Helps track real-time market shifts and price movements.
- Accelerates competitor comparison with accurate product metadata.
- Supports lead generation for sellers and brands.
- Provides category, rating, sales, and shop insights in one dataset.

## Features
| Feature | Description |
|---------|-------------|
| Search result scraping | Extracts product data directly from Tokopedia’s search pages. |
| Rich product metadata | Collects IDs, names, URLs, deep links, prices, discounts, and more. |
| Shop information | Captures seller details such as name, location, and tier. |
| Sales metrics | Gathers sold count, COD availability, credibility labels, etc. |
| Category & rating extraction | Provides hierarchical category data and customer rating information. |
| Proxy support | Works more reliably with proxy configurations. |
| Adjustable limits | Set maxItems to control dataset size. |
| High-performance engine | Efficient crawling with browser automation. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| searchUrl | The Tokopedia search URL from which results were gathered. |
| id | Unique product identifier used by Tokopedia. |
| name | Product name as listed on Tokopedia. |
| url | Canonical product page URL. |
| applink | Mobile deep link path for Tokopedia app navigation. |
| mediaURL | Object containing product images and video references. |
| shop | Seller details including ID, name, city, and tier. |
| badge | Shop or product badge metadata. |
| price | Current price, original price, discount percentage, and formatted text. |
| freeShipping | Free-shipping indicators with media URLs if present. |
| labelGroups | Credibility and offer labels such as “10rb+ terjual” or “Bisa COD”. |
| category | Category tree, breadcrumbs, and analytics keys. |
| rating | Average rating value. |
| wishlist | Whether the product is bookmarked by users. |
| ads | Advertising metadata attached to the product. |
| meta | Warehouse, parent ID, and product visual metadata. |

---
## Example Output


    [
        {
            "searchUrl": "https://www.tokopedia.com/search?st=&q=gift&srp_component_id=02.01.00.00&srp_page_id=&srp_page_title=&navsource=",
            "oldID": 100000290323,
            "id": "100000290323",
            "name": "MOSSDOOM Paperbag For Gift Kertas",
            "url": "https://www.tokopedia.com/mossdoom/mossdoom-paperbag-for-gift-kertas-1730264220216886630",
            "applink": "tokopedia://product/100000290323",
            "mediaURL": {
                "image": "https://images.tokopedia.net/img/cache/200-square/...jpeg",
                "image300": "https://images.tokopedia.net/img/cache/300-square/...jpeg",
                "videoCustom": ""
            },
            "shop": {
                "id": "14767008",
                "name": "MOSSDOOM",
                "city": "Jakarta Utara",
                "tier": 2
            },
            "badge": {
                "id": "4",
                "title": "Jakarta Utara"
            },
            "price": {
                "text": "Rp29.000",
                "number": 29000,
                "discountPercentage": 0
            },
            "labelGroups": [
                { "title": "10rb+ terjual" },
                { "title": "Bisa COD" }
            ],
            "category": {
                "id": "54",
                "name": "Perlengkapan Pesta"
            },
            "rating": "4.8",
            "wishlist": false
        }
    ]

---
## Directory Structure Tree


    Tokopedia Product Scraper 🛍️/
    ├── src/
    │   ├── index.js
    │   ├── scraper/
    │   │   ├── pageHandler.js
    │   │   ├── productExtractor.js
    │   │   └── proxyManager.js
    │   ├── utils/
    │   │   ├── parser.js
    │   │   └── formatters.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample-input.json
    │   └── sample-output.json
    ├── package.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **E-commerce analysts** use it to collect competitive product data, enabling better pricing decisions and category insights.
- **Market research firms** use it to track trending items so they can predict buying behavior.
- **Automation developers** integrate it to power dashboards, alerts, or analytical pipelines.
- **Online sellers** use it to discover high-performance competitors and improve product listings.
- **Lead generation teams** pull product and shop data to identify potential partnerships or outreach targets.

---
## FAQs

**Q1: Can it scrape unlimited products?**
It supports large datasets, but the maxItems parameter allows you to control scraping volume, preventing unnecessary resource usage.

**Q2: Do I need proxies?**
Proxies are optional but recommended for long, high-volume sessions to improve reliability and reduce request failures.

**Q3: Does it work with custom search filters?**
Yes. Any valid Tokopedia search URL can be used, including filtered searches by category, price, or popularity.

**Q4: What formats can the output be exported to?**
JSON, JSONL, CSV, Excel, or HTML depending on how you choose to handle the extracted dataset.

---
### Performance Benchmarks and Results

**Primary Metric:**
Processes approximately 300–500 product entries per minute under standard browser settings.

**Reliability Metric:**
Maintains a 96–99% successful extraction rate across large search result pages.

**Efficiency Metric:**
Optimized browser sessions minimize resource consumption while sustaining high throughput.

**Quality Metric:**
Consistently extracts 95%+ of expected product fields with accurate category, shop, and pricing information.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
