# Wongnai Scraper: export to CSV or JSON with Python, Node.js or curl

Wongnai scraper for Thailand: restaurants, cafes, spas, hotels and shops by keyword and place, with rating, review and rating counts, price range, categories, district, province, hours and ranking, or the reviews of each business with rating, date and text. Many searches in one run.

This repository has ready scripts for the [Wongnai Scraper: Thailand Restaurants, Ratings and Reviews](https://apify.com/v0iddo/wongnai-scraper) Actor on Apify. The Actor does the
fetching, paging and cleaning; the scripts here run it with your input and save the results as a CSV or JSON file.

## Quick start

1. Create an Apify account and copy your API token from
   [Console > Settings > Integrations](https://console.apify.com/settings/integrations).
2. Install the client and run the script with the example input:

```bash
pip install "apify-client>=2"
export APIFY_TOKEN=your_token
python run.py input.json -o results.csv --max-items 50
```

Edit `input.json` for your own run. You can also run the Actor in the browser on its
[Apify page](https://apify.com/v0iddo/wongnai-scraper), schedule it there, and connect its output to Google Sheets, Slack, Zapier or Make.

## Input

The example input (`input.json`):

```json
{
  "keywords": [
    "sushi"
  ],
  "locations": [
    "Chiang Mai"
  ],
  "maxItems": 20
}
```

| Field | Type | What it does |
| --- | --- | --- |
| `keywords` | array | What to look for, in Thai or English: a cuisine, a dish, a kind of place or a name (sushi, cafe, som tam, Starbucks). |
| `locations` | array | Provinces, cities and neighbourhoods as Wongnai names them, in Thai or English (Bangkok, Chiang Mai, Phuket, Pattaya, Thonglor), or a Wongnai region id (373). |
| `businessType` | string | Which part of Wongnai the keywords search. |
| `mode` | string | Businesses: one row per business from the search lists, 50 a page. |
| `businessDetails` | boolean | Businesses: read each business's own page too, for its rating by stars, seats, parking, Wi-Fi, credit cards, alcohol and who it suits (one more request per b... |
| `fullReviewText` | boolean | Reviews: Wongnai cuts a review at 400 characters on the business page; on, the review's own page is read for its whole text (one more request per long review). |
| `startUrls` | array | Wongnai list pages (https://www.wongnai.com/restaurants?regions=373&categories=45), read page by page with their own filters, and business pages (https://www... |
| `maxResultsPerSearch` | integer | The most rows a run takes from each search, list link or business link. |
| `maxItems` | integer | The run stops after this many result rows. |

## Output

One row per result. A real row from a run of the example input (more in
[`examples/sample-output.json`](examples/sample-output.json)):

```json
{
  "businessId": "226483xQ",
  "name": "Tsubaki Japanese Maejo เชียงใหม่",
  "nameThai": "สึบากิ  แม่โจ้",
  "nameEnglish": "Tsubaki Japanese Maejo",
  "branch": "Chiangmai",
  "type": "Restaurant",
  "categories": [
    "Sushi",
    "Japanese"
  ],
  "categoriesThai": [
    "ซูชิ",
    "อาหารญี่ปุ่น"
  ],
  "rating": 4.06,
  "ratingCount": 34,
  "reviewCount": 17,
  "bookmarkCount": 100,
  "photoCount": 372,
  "ratingDistribution": null,
  "rank": null,
  "rankOf": null,
  "rankList": null,
  "priceRange": "101 - 250 บาท",
  "priceLevel": 2,
  "priceMin": 101,
  "priceMax": 250,
  "address": "555/, ซอย เทศบาล 22 หนองหาร สันทราย เชียงใหม่",
  "subDistrict": "หนองหาร",
  "district": "สันทราย",
  "province": "เชียงใหม่",
  "postalCode": "50290",
  "latitude": 18.891889351391228,
  "longitude": 99.00760084390642,
  "neighborhoods": null,
  "place": null,
  "openingHours": [
    {
      "day": "Sunday",
      "opens": "11:30",
      "closes": "21:00"
    },
    {
      "day": "Monday",
      "opens": "11:30",
      "closes": "21:00"
    },
    {
      "day": "Tuesday",
      "opens": "11:30",
      "closes": "21:00"
    },
    {
      "day": "Wednesday",
      "opens": "11:30",
      "closes": "21:00"
    },
    {
      "day": "Thursday",
      "opens": "11:30",
      "closes": "21:00"
    }
  ],
  "chain": null,
  "official": true,
  "verified": true,
  "closed": false,
  "newBusiness": false,
  "delivery": true,
  "pickup": true,
  "sponsored": false,
  "seats": null,
  "parking": null,
  "wifi": null,
  "creditCards": null,
  "alcohol": null,
  "goodForKids": null,
  "goodForGroups": null,
  "petFriendly": null,
  "photoUrl": "https://img.wongnai.com/p/_-x_/2026/07/28/8fd081587a9d45a4be445ff15c299cd1.jpg",
  "url": "https://www.wongnai.com/restaurants/226483xQ-tsubaki-japanese-maejo-%E0%B9%80%E0%B8%8A%E0%B8%B5%E0%B8%A2%E0%B8%87%E0%B9%83%E0%B8%AB%E0%B8%A1%E0%B9%88",
  "searchKeyword": "sushi",
  "searchLocation": "Chiang Mai",
  "scrapedAt": "2026-12-15T02:44:02Z"
}
```

Fields: `businessId`, `name`, `nameThai`, `nameEnglish`, `branch`, `type`, `categories`, `categoriesThai`, `rating`, `ratingCount`, `reviewCount`, `bookmarkCount`, `photoCount`, `ratingDistribution`, `rank`, `rankOf`, `rankList`, `priceRange`, `priceLevel`, `priceMin`, `priceMax`, `address`, `subDistrict`, `district`, `province`, `postalCode`, `latitude`, `longitude`, `neighborhoods`, `place`, `openingHours`, `chain`, `official`, `verified`, `closed`, `newBusiness`, `delivery`, `pickup`, `sponsored`, `seats`, `parking`, `wifi`, `creditCards`, `alcohol`, `goodForKids`, `goodForGroups`, `petFriendly`, `photoUrl`, `url`, `searchKeyword`, `searchLocation`, `scrapedAt`.

## Node.js

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('v0iddo/wongnai-scraper').call({"keywords": ["sushi"], "locations": ["Chiang Mai"], "maxItems": 20});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

Full example: [`examples/node/run.mjs`](examples/node/run.mjs).

## Any language: one HTTP request

```bash
curl -X POST "https://api.apify.com/v2/acts/v0iddo~wongnai-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"keywords": ["sushi"], "locations": ["Chiang Mai"], "maxItems": 20}'
```

The response is the JSON array of results.

## Cost

The Actor is paid per result: **$2.55 per 1,000 results**, nothing per run. `maxItems` caps the rows, and so the cost, of one run. A new Apify account gets $5 of platform credit every month.

## License

MIT for the code in this repository. Made by [vøiddo](https://voiddo.com/?src=gh).
