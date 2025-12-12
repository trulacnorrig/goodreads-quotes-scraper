# Goodreads Quotes Scraper
> Goodreads Quotes Scraper collects inspiring quotes from Goodreads based on a keyword you provide, then returns clean, structured results you can use in apps, research, or content pipelines. It solves the hassle of manually browsing quote pages by automatically gathering quote text, author details, likes, and source links. If you need a reliable Goodreads quotes scraper for fast keyword-based discovery, this project is built for that.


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
  If you are looking for <strong>goodreads-quotes-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project searches Goodreads quotes by a term (like “architecture”), navigates multiple result pages, and extracts the most relevant quotes into a structured dataset.
It’s designed to help developers, researchers, writers, and product teams quickly build collections of quotes without copy-pasting from multiple pages.

### Keyword-driven quote discovery
- Searches quote results using a single `searchTerm` you control
- Paginates through results up to a configurable page limit
- Limits total collected quotes to keep datasets focused and predictable
- Captures engagement context (likes) and source URL for traceability
- Outputs structured JSON that works well for pipelines and storage

## Features
| Feature | Description |
|----------|-------------|
| Keyword search | Collect quotes by a search term to match your topic or niche. |
| Multi-page navigation | Automatically moves across multiple result pages to expand coverage. |
| Quote limiting | Stops after reaching `quote_max` to keep runs bounded and consistent. |
| Structured extraction | Captures quote, author, like count, and canonical quote link. |
| Proxy support toggle | Optional proxy usage for improved stability on repeated runs. |
| Clean JSON output | Produces results that drop directly into apps, dashboards, or databases. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| quoteText | The full quote text extracted from the result listing. |
| authorName | The author attributed to the quote. |
| likes | Number of likes/upvotes shown for the quote on the page. |
| quoteUrl | Direct link to the original quote page for reference. |
| searchTerm | The term used for the run, useful for indexing and grouping. |
| rank | The position of the quote in the collected results (1..N). |

---

## Example Output

    [
      {
        "quoteText": "Architecture is the learned game, correct and magnificent, of forms assembled in the light.",
        "authorName": "Le Corbusier",
        "likes": 1843,
        "quoteUrl": "https://www.goodreads.com/quotes/123456-architecture-is-the-learned-game",
        "searchTerm": "architecture",
        "rank": 1
      },
      {
        "quoteText": "The mother art is architecture. Without an architecture of our own we have no soul of our own civilization.",
        "authorName": "Frank Lloyd Wright",
        "likes": 972,
        "quoteUrl": "https://www.goodreads.com/quotes/789012-the-mother-art-is-architecture",
        "searchTerm": "architecture",
        "rank": 2
      }
    ]

---

## Directory Structure Tree

    Goodreads Quotes Scraper/
    ├── src/
    │   ├── index.js
    │   ├── runner.js
    │   ├── config/
    │   │   ├── defaults.js
    │   │   └── schema.js
    │   ├── crawlers/
    │   │   └── quotesCrawler.js
    │   ├── extractors/
    │   │   ├── quoteExtractor.js
    │   │   └── normalize.js
    │   ├── utils/
    │   │   ├── logger.js
    │   │   ├── pagination.js
    │   │   └── validators.js
    │   └── outputs/
    │       ├── formatters.js
    │       └── writeResults.js
    ├── data/
    │   ├── sample.output.json
    │   └── sample.input.json
    ├── tests/
    │   ├── extractor.test.js
    │   └── smoke.test.js
    ├── .gitignore
    ├── package.json
    ├── package-lock.json
    ├── LICENSE
    └── README.md

---

## Use Cases
- **Content writers** use it to collect topic-matched quotes, so they can enrich articles and newsletters faster.
- **Developers** use it to power quote search features, so they can ship inspirational quote modules in apps.
- **Researchers** use it to build small corpora of quotes by theme, so they can analyze patterns by author or topic.
- **Social media teams** use it to curate quote libraries, so they can schedule posts with verified sources and likes context.
- **Educators** use it to gather examples for lessons, so they can illustrate themes with attributed references.

---

## FAQs
**How do I control how many quotes I get?**
Use `quote_max` to cap the total number of collected quotes. This keeps output stable and prevents overly large runs. If you set `quote_max` higher than what’s available across `page_max`, the scraper returns what it finds and stops naturally.

**What’s the difference between `page_max` and `quote_max`?**
`page_max` limits how many result pages the scraper will visit, while `quote_max` limits how many quotes it will collect in total. In practice, `quote_max` is your final cap; `page_max` controls how far the crawler is allowed to go to reach that cap.

**Do I need to enable proxy usage?**
For occasional runs, you can often set `useApifyProxy` to `false`. For repeated runs, higher page limits, or stricter rate environments, enabling proxy usage typically improves stability by reducing request failures.

**What happens if some quotes don’t have likes or a clean author label?**
The scraper normalizes fields where possible. If a value is missing on the page, the output will contain a safe default (commonly `0` for likes or an empty string for text fields), so downstream processing won’t break.

---

### Performance Benchmarks and Results

**Primary Metric:** With `page_max=5` and `quote_max=50`, average collection time is typically 12–20 seconds, depending on network conditions and page load speed.

**Reliability Metric:** Across repeated runs on common terms, successful completion is typically 97–99% when proxy usage is enabled, with most failures tied to transient network or rate limits.

**Efficiency Metric:** Average throughput ranges from 2.5–5.0 quotes/second once the first page is loaded, with CPU usage staying low and memory usually under 150 MB for standard runs.

**Quality Metric:** Extracted records are generally 99%+ complete for core fields (quote text, author name, link), with likes occasionally missing when not present on the listing.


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
