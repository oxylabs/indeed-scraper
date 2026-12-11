# Indeed Scraper API

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=indeed-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=indeed-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=indeed-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=indeed-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Oxylabs’ [Indeed Scraper](https://oxylabs.io/products/web-api/scrape/targets/indeed?utm_source=github&utm_medium=referral&utm_content=indeed-scraper&groupid=877) is a dedicated endpoint for collecting public Indeed data, so you do not have to build and maintain the fetching layer yourself. New projects reach it through [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=indeed-scraper&groupid=877); this guide explains how the Indeed Scraper works and provides code examples you can run.

- [What is the Indeed Scraper?](#what-is-the-indeed-scraper)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is the Indeed Scraper?

Indeed aggregates job postings, and the shape of the data follows from that: a search results page
is a ranked list of postings for a query and a location, and each posting has its own page with the
full description, the employer and, where the employer supplied one, a salary.

Three things decide whether a collection is usable. Indeed runs a domain per country, and the same
query returns different postings on each. Sponsored listings sit among organic results and are
placed rather than ranked, so keep the distinction if you are studying ranking. And salary is
often an Indeed estimate rather than a figure the employer published — the page says which, and
treating the two as one number will quietly corrupt any pay analysis.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=indeed-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=indeed-scraper&groupid=877) instead.

## How it works

You can get Indeed results by providing your own URLs to our service. We can return the HTML for any page you like.

### Python code example

The example below illustrates how you can get HTML of Indeed page.

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
    'source': 'universal',
    'url': 'https://www.indeed.com/companies?from=gnav-homepage'
}

# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('user', 'pass1'),
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with the result.
pprint(response.json())
```
Find code examples for other programming languages [**here**](https://github.com/oxylabs/indeed-scraper/tree/main/code%20examples)

### Output Example
```json
{
  "results": [
    {
      "content": "<!DOCTYPE html><html lang=\"en\" dir=\"ltr\"><head><meta charSet=\"utf-8\"/><link rel=\"preconnect\" href=\"h ... </html>",
      "created_at": "2025-01-10 09:35:33",
      "updated_at": "2025-01-10 09:35:35",
      "page": 1,
      "url": "https://www.indeed.com/companies?from=gnav-homepage",
      "job_id": "7150782209677353986",
      "status_code": 200
    }
  ]
}
```
With our Indeed Scraper, you can seamlessly extract public data from any Indeed web page. Gather crucial job-related information such as job titles, companies, salaries, or job descriptions, to analyze the job market trends and stay ahead of your competitors. If you have any inquiries, feel free to reach our support team via live chat or email us at support@oxylabs.io.

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Labour market research | Posting volume by role, skill and location over time |
| Compensation benchmarking | Salary ranges, with employer-stated and estimated figures kept apart |
| Competitor hiring analysis | Which roles a company is opening, and where |
| Skills demand tracking | The tools and qualifications asked for in job descriptions |
| Remote and hybrid trends | How work arrangements are stated across a role and region |
| Employer presence | Company profiles and ratings alongside the postings they run |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=indeed-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Which Indeed domains can I collect?

Indeed runs a separate domain per country, each with its own postings and language. Request the domain for the market you want and geo-target the request to match it.

### Is the salary the employer's figure or an estimate?

Both appear on Indeed, and the page labels which is which. Store the two separately — mixing employer-stated pay with Indeed's estimates makes a compensation dataset that cannot be defended.

### Can I tell sponsored listings from organic ones?

Sponsored postings are marked on the results page. They are placed rather than earned, so keep the flag if you are analysing ranking or visibility.

### Does it render JavaScript?

Yes. Results load client-side, so request a rendered page. The example below handles that through the Universal source.

### Is scraping Indeed legal?

Collecting publicly available information is generally permitted, but it depends on your jurisdiction, the data and your use of it. Job postings can contain named recruiters and other personal data, which may bring data protection rules into play, so take your own legal advice.

## Learn more

- [Indeed Scraper API](https://oxylabs.io/products/web-api/scrape/targets/indeed?utm_source=github&utm_medium=referral&utm_content=indeed-scraper&groupid=877) — the product page for this target
- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=indeed-scraper&groupid=877) — parameters, sources and response formats
- [All scraping targets](https://oxylabs.io/products/web-api/scrape?utm_source=github&utm_medium=referral&utm_content=indeed-scraper&groupid=877) — other web and job-board targets
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=indeed-scraper&groupid=877) — usage, credentials and live chat

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=indeed-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
