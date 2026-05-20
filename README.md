[4imprint Scraper](https://apify.com/dtrungtin/4imprint-scraper?fpr=data)

4imprint Scraper extracts all and any items from any category page on eBay or by the specific keyword, provided you copy&paste the search URL. Download your data as HTML or Excel table, as well as in JSON, CSV or XML format.

**How to use the data extracted from 4imprint:**

- **Establish automated price and bidding monitoring** -  scan dozens e-commerce items and products  in real-timeto adjust your own buying or pricing strategies.
- **Track competitors' prices** - track listings, product, and sales data from various online stores to compare with competitor's and bidder's prices, and back up your decision-making process with real data.
- **Facilitate market analysis** - scan and analyze eBay for images, products, related keywords, whole new categories and more to stay ahead of emerging trends and consumer habits.
- **Optimize performance and implement lightweight automation** - collect data about products easily, non-manually, be it for market research, machine learning or new product development.

For more ideas on how to use data extracted from eBay, check out our  [industries pages](https://apify.com/industries) which describe **at least 12 ways** of how web scraping data is used across the projects and businesses of various scale and direction, specifically in the area of [retail and e-commerce](https://apify.com/industries/ecommerce-and-retail).

## Tutorial

If you want to know more about how the 4imprint Scraper works, here's a detailed explanation and [step-by-step guide](https://blog.apify.com/how-to-scrape-ebay-and-extract-listings-data/) with screenshots and examples.

## Cost of usage

Keep in mind that it is much more efficient to run one longer scrape (at least one minute) than a few shorter ones.  because of the startup time. In average, this scraper will cost you around **0.63 USD** per 1000 items. For more details, see the [platform pricing page](https://apify.com/pricing/actors).
If you’re not sure how much CUs you have left on your plan and whether you might need to upgrade, you can always check your limits in the *Settings -> Usage and Billing* tab in  [your Console](https://console.apify.com/). The easiest way to know how many CUs you will need is to *perform a test run.*

## Input Parameters

This actor will need only two settings from you - **a link** and a **proxy**:

- **startUrls** *(required)*: List of [Request objects](https://sdk.apify.com/docs/api/request#docsNav), specifying the search queries/categories you want to scrape. The URL can be any search/category page on DeepDiscount.
- **proxyConfiguration** *(required)*: Specifies the proxy settings used while running the actor. When running this actor on the platform, the proxy setting must always be set on. The default value is  `{ "useApifyProxy": true }`

### Example

```
{
  "startUrls": [
    {
      "url": "https://www.deepdiscount.com/search?q=Magnificent&mod=AP"
    }
  ],
  "maxItems": 10,
  "proxyConfig": {
    "useApifyProxy": true
  }
}
```

## Output

After the 4imprint actor finishes the scraping run, it will store the scraped results in a dataset and show them to you as output results. The results can be downloaded in various formats.

### Output example:

```
[{
	"url": "https://www.4imprint.com/product/122089-L/Storm-Creek-Quilted-Performance-Vest-Ladies",
	"name": "Storm Creek Quilted Performance Vest - Ladies&#039;",
	"image": "https://cdna.4imprint.com/prod/150/436914.jpg",
	"description": "There’s no way you’ll regret this customized investment! This ultra-breathable vest will be your go-to for everyday wearing. Made with a 60/40 polyester/recycled polyester shell, and 65/35 polyester/recycled polyester insulation. A chin guard, drawcord hem and full storm flap braces you against the wind. Features zipper closure on the right chest and handwarmer pockets which create secure storage for small items. The full zip vest is available in a variety of sporty colors with a horizontal quilt design, giving it a cozy look and feel. Vest also features a reflective Storm Creek® logo is featured on the back, below the collar. For the coordinating men’s vest, see #122089-M. Sizes: S-3XL. No charge for upsizing! Your price includes embroidery on the left chest. One-time tape charge: add $35 for fewer than 24 pieces; FREE for 24 or more! Imported, logo applied in USA.",
	"sku": "122089-L",
	"price": "45.50",
	"priceCurrency": "USD",
	"priceValidUntil": "1/5/2035",
	"availability": "InStock"
}]
```

Note that the search results may vary if you're executing scraping from different locations. We recommend to use the proxies for the best scraping results from the same location.

## Proxy usage

This actor, as many scrapers in the [retail industry](https://apify.com/industries/ecommerce-and-retail), will require you to use **Proxy servers** to function properly.
We don't recommend running it on a free account for more complicated tasks than getting a sample of results. If you are planning to run this scraper for getting more than a few results, subscribing to the [Apify platform](https://console.apify.com/sign-up) will provide you with access to a large pool of proxies.

## Other e-commerce scrapers

We have many more e-commerce and retail scrapers in stock for you; to see the list of those, check out the [E-commerce Category in Apify Store](https://apify.com/store?category=ECOMMERCE).

## Need to find product pairs between eBay and another online shop?

Use the [AI Product Matcher](https://apify.com/equidem/ai-product-matcher). This AI model allows you to compare items from different web stores, identifying exact matches and comparing real-time data obtained via web scraping. With the AI Product Matcher, you can use scraped product data to monitor product matches across the industry, implement dynamic pricing for your website, replace or complement manual mapping, and obtain realistic estimates against your competition for upcoming promo campaigns.

Most importantly, it is relatively easy to get started with (just follow [this guide](https://blog.apify.com/product-matching-ai-pricing-intelligence-web-scraping/)) and is able to match thousands of product pairs.

### Epilogue

Thank you for trying my actor. I will be very glad for a feedback that you can send to my email `dtrungtin@gmail.com`.