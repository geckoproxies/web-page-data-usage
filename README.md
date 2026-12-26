# How much data does a web page use?

Data for 60 pages on well-known websites, measured on 24 December 2026: the home pages of 42 sites and 18 pages deeper inside them. Each page was opened through a proxy that counts every byte in both directions, encryption included.

**File:** [`web-page-data-usage.csv`](web-page-data-usage.csv)

## The short answer

Medians for one visit, in MB:

| How the page was fetched | Home pages | Inner pages |
|---|---|---|
| Normal browser | 5.95 (42 pages) | 4.84 (18 pages) |
| Browser without pictures, video and fonts | 3.05 (38 pages) | 3.18 (17 pages) |
| HTML only | 0.09 (30 pages) | not measured |

The range is wide: from 0.07 MB for the Python docs to 32 MB for AP News.

## Columns

| Column | Meaning |
|---|---|
| `page` | Short name |
| `url` | Address that was opened |
| `kind` | Home page, product page, news section and so on |
| `normal_browser_mb` | Data for one visit in Chrome |
| `without_pictures_video_fonts_mb` | The same visit with pictures, video and fonts blocked |
| `html_only_mb` | The HTML alone, fetched with a plain request |
| `requests_normal_browser` | Number of requests in the normal visit |

1 MB is 1,000,000 bytes. An empty field means that there is no number: the site turned that kind of visit away, or, for `html_only_mb` on inner pages, we didn't measure it.

## How it was measured

- Chrome 159 on Windows 11, driven by Playwright 1.66, through one US IP address.
- Every visit started with an empty browser, in English, in a window of 1366 × 768. No scrolling, and cookie banners were left alone.
- Counting stopped once the page was quiet, or 15 seconds after it had loaded.
- The list started with 60 sites whose robots.txt allows the home page. 18 of them showed a robot check or a login page, or didn't load, and were left out.

## Limits

- **One visit per page.** Ads and videos change all the time, so another visit gives other numbers.
- **Blocking isn't always smaller.** On a few pages the visit without pictures used as much or more, because scripts load the content.
- The sites are well-known ones, not a random sample of the web.

## Use it

License: [CC BY 4.0](LICENSE). You can use the data for anything, also commercially, if you name the source:

> GeckoProxies, How much data does a web page use?, 2026. https://geckoproxies.com/blog/web-page-data-usage

That page has the full write-up, with the share of scripts, pictures and video, and ways to use less.

Collected by [GeckoProxies](https://geckoproxies.com), a proxy provider. The measurements and this text were made with the help of an AI assistant. Found a mistake? Please open an issue.
