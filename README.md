# TikTok Trending Songs Scraper

![banner](https://lexis-solutions-apify.fra1.cdn.digitaloceanspaces.com/banners/tiktok-trends.png)

Discover what resonates on TikTok and enhance your engagement with your audience.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/974kKHLNFU8EbMrrJ/hBjqWpY6BzkWcG0Lk-songs.png" alt="Tiktok Trending Songs Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/tiktok-trending-songs-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


## What is TikTok Trending Songs Scraper?

## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.0.12` |
| **Last Update** | Dec 1, 2025 |

---



TikTok Trending Songs Scraper is a powerful tool that allows you to extract data from trending TikTok songs. To get that data, just insert the URL of the TikTok page or profile and click the "Save & Start" button.


## 💻 Integration Examples

This repository includes example code showing how to integrate the `tiktok-trending-songs-scraper` actor into your projects.

You can find example implementations in the [`examples/`](./examples) folder:
- **TypeScript/JavaScript**: See [`examples/typescript/`](./examples/typescript) for a complete TypeScript example
- **Python**: See [`examples/python/`](./examples/python) for a complete Python example

Each example includes:
- Ready-to-use code templates
- Setup instructions
- Documentation links

---


## What TikTok songs data can I extract?

With this TikTok API, you will be able to extract the following data from TikTok songs:

- **Item ID:** Unique ID of the song.
- **Cover Image:** Image of the song.
- **Link to the Song:** URL of the song.
- **Duration:** Duration of the song.
- **Region:** Country where the song is trending.
- **Title:** Title of the song.

and more!

## Why scrape TikTok songs?

- **Competition Monitoring:** Identify what successful songs are doing right, or wrong, and how you can improve your content strategy.

- **Market Research:** Analyze popular trends and content within your niche and country

- **Data-Driven Strategy:** Use the extracted data to inform your content and marketing strategy.

- **Trend Analysis:** Monitor trends and brand sentiment, using the data to make informed decisions.

## How do I use TikTok Trending Songs Scraper?

TikTok Trending Songs Scraper is designed to be user-friendly, even if you've never extracted data from the web before. Here's how you can scrape TikTok data with this tool:

1. **Create a free Apify account** using your email.
2. **Open TikTok Trending Songs Scraper**.
3. **Choose the input parameters** you want to use.
4. **Click "Start"** and wait for the data to be extracted.
5. **Download your data** in JSON, XML, CSV, Excel, or HTML format.

## 📥 Input

The input for TikTok Trending Songs Scraper should be URLs of TikTok profiles you want to scrape data from. Here's a sample input in JSON format:

```json
{
  "countryCode": "TR",
  "maxItems": 100,
  "period": "7"
}
```

## 📤 Output

The results will be wrapped into a dataset which you can find in the Storage tab. Here's an excerpt from the dataset you'd get if you apply the input parameters above:

```json
[
  {
    "author": "Nahide Babashlı",
    "clip_id": "7385177080269129745",
    "country_code": "TR",
    "cover": "https://p16-sg.tiktokcdn.com/aweme/720x720/tos-alisg-v-2774/ocFIiAWmhCnHBSnAEhgECZQBQdEfEmyAtPfgED.jpeg",
    "duration": 60,
    "if_cml": false,
    "is_search": false,
    "link": "https://www.tiktok.com/music/x-7385177080269129745",
    "on_list_times": null,
    "promoted": false,
    "rank": 1,
    "rank_diff": null,
    "rank_diff_type": 4,
    "song_id": "7385176448313214977",
    "title": "Söz Verdim",
    "url_title": "Söz-Verdim"
  }
]
```

You can choose in which format to download your TikTok data: CSV, Excel spreadsheet, JSON, JSONL, HTML table, or XML.

---

For further assistance, feel free to reach out to our support team or consult the [documentation](#). Happy scraping!

## Why use the TikTok Ads Scraper?

- ⚡️ **Fast** - The scraper is fast and efficient, allowing you to scrape ads in a programmatic way.

- 🤙 **Easy to use** - The scraper is easy to use and requires no coding knowledge. All you need to do is input the query you want to scrape and the scraper will do the rest.

- ☑️ **Well-Maintained** - The scraper is maintained by the Lexis Solutions team, ensuring that it is always up-to-date and working properly.

## FAQ

- **How to find trending songs on TikTok?**

  To find trending songs on TikTok, you can use the TikTok Trending Songs Scraper. This tool allows you to search for songs by country, follower count, and more.

- **Is there a trending songs API for TikTok?**

  Currently, there is no official API for TikTok trending songs. However, you can use the TikTok Trending Songs Scraper to extract data from trending songs on TikTok.

- **How to scrape TikTok songs data?**

  To scrape TikTok songs data, you can use the TikTok Trending Songs Scraper on Apify. Simply input the TikTok profile URL you want to scrape and the scraper will do the rest.

- **Is scraping TikTok data legal?**

  Scraping TikTok data is legal as long as you comply with TikTok's terms of service. Make sure to read and understand TikTok's terms of service before scraping any data.

- **How much does it cost?**
  The cost for using the TikTok Trending Songs Scraper is shown on the top of this page. You can also check the Apify Store page for more information.

## Need to scrape more trends on TikTok?

👉 [TikTok Trending Creators API/Scraper](https://apify.com/lexis-solutions/tiktok-trending-creators-scraper)

👉 [TikTok Trending Videos API/Scraper](https://apify.com/lexis-solutions/tiktok-trending-videos-scraper)

👉 [TikTok Trending Hashtags API/Scraper](https://apify.com/lexis-solutions/tiktok-trending-hashtags-scraper)

---

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!
