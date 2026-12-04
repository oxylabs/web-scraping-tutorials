[![Oxylabs promo code](https://github.com/oxylabs/web-scraping-tutorials/blob/main/17-web-scraping-tutorials.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=web-scraping-tutorials&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-tutorials&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-tutorials&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-tutorials&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

# Web Scraping Tutorials

This repository is the index to Oxylabs' open-source web scraping tutorials: step-by-step guides
with runnable code, one repository per topic. Start with a language, a library or a target site and
follow the link.

- [What you'll find here](#what-youll-find-here)
- [Python tutorials](#python-tutorials)
- [Browser automation and JavaScript-heavy pages](#browser-automation-and-javascript-heavy-pages)
- [Other languages](#other-languages)
- [Parsing and data handling](#parsing-and-data-handling)
- [Proxies and avoiding blocks](#proxies-and-avoiding-blocks)
- [Project walkthroughs](#project-walkthroughs)
- [Site-specific scrapers](#site-specific-scrapers)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What you'll find here

Web scraping is collecting data from web pages automatically instead of copying it by hand: request
the page, parse the HTML, store the fields you need. The guides below cover that path in several
languages, the libraries that make each step easier, and the two problems every scraper eventually
runs into — pages built with JavaScript, and sites that block automated requests.

Every repository has working code you can clone and run.

## Python tutorials

| Tutorial | What it covers |
| --- | --- |
| [Python Web Scraping Tutorial](https://github.com/oxylabs/Python-Web-Scraping-Tutorial) | The full path with Requests and Beautiful Soup, exporting to CSV |
| [Beautiful Soup Parsing Tutorial](https://github.com/oxylabs/beautiful-soup-parsing-tutorial) | Finding and extracting elements from HTML |
| [Scrapy Web Scraping](https://github.com/oxylabs/scrapy-web-scraping) | Crawling at scale with the Scrapy framework |
| [Asynchronous Web Scraping in Python](https://github.com/oxylabs/asynchronous-web-scraping-python) | Async vs sync, and when the difference shows |
| [How to Make Web Scraping Faster](https://github.com/oxylabs/how-to-make-web-scraping-faster) | Concurrency, sessions and the usual bottlenecks |
| [Pagination With Python](https://github.com/oxylabs/Pagination-With-Python) | Walking through paged result sets |
| [Python Cache Tutorial](https://github.com/oxylabs/python-cache-tutorial) | Caching responses so you don't refetch |
| [Python Syntax Errors](https://github.com/oxylabs/python-syntax-errors) | Reading and fixing the errors beginners hit |

## Browser automation and JavaScript-heavy pages

| Tutorial | What it covers |
| --- | --- |
| [Web Scraping With Selenium](https://github.com/oxylabs/Web-Scraping-With-Selenium) | Driving a real browser from Python |
| [Puppeteer Tutorial](https://github.com/oxylabs/puppeteer-tutorial) | Headless Chrome with Node.js |
| [Scraping Dynamic JavaScript/Ajax Websites With Beautiful Soup](https://github.com/oxylabs/Scraping-Dynamic-JavaScript-Ajax-Websites-With-BeautifulSoup) | Getting at data loaded after page load |
| [Crawlee Web Scraping Tutorial](https://github.com/oxylabs/crawlee-web-scraping-tutorial) | Crawling with Crawlee |
| [Bypass CAPTCHA With Puppeteer](https://github.com/oxylabs/bypass-captcha-puppeteer) | Why CAPTCHAs appear and how to stop triggering them |
| [Handle CAPTCHA With Selenium](https://github.com/oxylabs/selenium-handle-captcha) | The same problem from Selenium |
| [Playwright CAPTCHA](https://github.com/oxylabs/playwright-captcha) | And from Playwright |
| [Puppeteer on AWS Lambda](https://github.com/oxylabs/puppeteer-on-aws-lambda) | Running headless Chrome serverless |

## Other languages

| Tutorial | Language |
| --- | --- |
| [JavaScript Web Scraping](https://github.com/oxylabs/javascript-web-scraping) | JavaScript |
| [Node.js Fetch API](https://github.com/oxylabs/node-js-fetch-api) | Node.js |
| [Web Scraping With Java](https://github.com/oxylabs/web-scraping-with-java) | Java |
| [Web Scraping With C#](https://github.com/oxylabs/csharp-web-scraping) | C# |
| [Web Scraping With PHP](https://github.com/oxylabs/web-scraping-php) | PHP |
| [Web Scraping With Ruby](https://github.com/oxylabs/webscraping-with-ruby) | Ruby |
| [Web Scraping With Rust](https://github.com/oxylabs/web-scraping-with-rust) | Rust |
| [Web Scraping With R](https://github.com/oxylabs/web-scraping-r) | R |
| [Web Scraping With PowerShell](https://github.com/oxylabs/web-scraping-powershell) | PowerShell |

## Parsing and data handling

| Tutorial | What it covers |
| --- | --- |
| [lxml Tutorial](https://github.com/oxylabs/lxml-tutorial) | Fast HTML and XML parsing |
| [Parse HTML With PyQuery](https://github.com/oxylabs/parse-html-pyquery) | jQuery-style selectors in Python |
| [How to Parse XML in Python](https://github.com/oxylabs/how-to-parse-xml-in-python) | Working with XML documents and feeds |
| [Parse JSON With Python](https://github.com/oxylabs/python-parse-json) | Handling JSON responses |
| [Pandas read_html Tables](https://github.com/oxylabs/pandas-read-html-tables) | Pulling HTML tables straight into a DataFrame |
| [Web Scraping With RegEx](https://github.com/oxylabs/regex-web-scraping) | When a regular expression is the right tool, and when it isn't |
| [Price Parsing Tutorial](https://github.com/oxylabs/Price-Parsing-Tutorial) | Currencies, separators and the edge cases |
| [Date Parser Tutorial](https://github.com/oxylabs/Date-Parser-Tutorial) | Parsing the date formats pages actually use |
| [Google Sheets for Basic Web Scraping](https://github.com/oxylabs/web-scraping-google-sheets) | Scraping with spreadsheet formulas, no code |

## Proxies and avoiding blocks

| Tutorial | What it covers |
| --- | --- |
| [Rotating Proxies With Python](https://github.com/oxylabs/Rotating-Proxies-With-Python) | Spreading requests across many IPs |
| [Rotating Proxies With JavaScript](https://github.com/oxylabs/rotating-proxies-javascript) | The same in JavaScript |
| [Proxy Integration With Python Requests](https://github.com/oxylabs/integration-python-requests) | Wiring proxies into Requests |
| [Proxies With Node-Fetch](https://github.com/oxylabs/proxies-with-node-fetch) | Proxies from Node.js |
| [cURL With Proxy](https://github.com/oxylabs/curl-with-proxy) | Proxies from the command line |
| [Proxy Integrations](https://github.com/oxylabs/proxy-integrations) | Setup guides for Selenium, Playwright and more |
| [Free Proxy List](https://github.com/oxylabs/free-proxy-list) | Free datacenter IPs to test an integration with |

## Project walkthroughs

| Tutorial | What you build |
| --- | --- |
| [How to Build a Web Scraper](https://github.com/oxylabs/how-to-build-web-scraper) | A scraper from scratch, step by step |
| [How to Build a Price Tracker](https://github.com/oxylabs/how-to-build-a-price-tracker) | Price tracking with Python |
| [Best Buy Price Tracker](https://github.com/oxylabs/best-buy-price-tracker) | A scalable tracker for one retailer |
| [Walmart Price Tracker](https://github.com/oxylabs/walmart-price-tracker) | The same idea for Walmart |
| [SEO Monitoring](https://github.com/oxylabs/seo-monitoring) | A rank and visibility monitor |
| [Scraping Real Estate Data](https://github.com/oxylabs/scraping-real-estate-data-with-python) | Property listings with Python |
| [Scraping Pipeline With Apache Airflow](https://github.com/oxylabs/building-scraping-pipeline-apache-airflow) | Scheduling and orchestrating scrapes |
| [Scrape Images From a Website](https://github.com/oxylabs/scrape-images-from-website) | Collecting and saving images |
| [Web Scraping for Machine Learning](https://github.com/oxylabs/web-scraping-machine-learning) | Building a dataset to train on |

## Site-specific scrapers

| Tutorial | Target |
| --- | --- |
| [Amazon Scraper](https://github.com/oxylabs/amazon-scraper) | Amazon products, search and best sellers |
| [Scrape Google Search Results](https://github.com/oxylabs/scrape-google-python) | Google SERPs |
| [Google News Scraper](https://github.com/oxylabs/google-news-scraper) | News articles by topic |
| [How to Scrape Google Flights](https://github.com/oxylabs/how-to-scrape-google-flights) | Flight prices and routes |
| [How to Scrape Google Trends](https://github.com/oxylabs/how-to-scrape-google-trends) | Search interest over time |
| [How To Scrape Google Jobs](https://github.com/oxylabs/how-to-scrape-google-jobs) | Job postings |
| [eBay Scraper](https://github.com/oxylabs/ebay-scraper) | eBay listings |
| [Etsy Scraper](https://github.com/oxylabs/etsy-scraper) | Etsy shops and listings |
| [Shein Scraper](https://github.com/oxylabs/shein-scraper) | Shein product data |
| [Google Play Scraper](https://github.com/oxylabs/google-play-scraper) | App store listings |
| [How to Scrape Indeed](https://github.com/oxylabs/how-to-scrape-indeed) | Job postings from Indeed |
| [How to Scrape IMDb](https://github.com/oxylabs/how-to-scrape-imdb) | Film and series data |

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Price monitoring | Competitor prices and stock status, refreshed on a schedule |
| Market and product research | Listings, categories and rankings for the terms you care about |
| SEO and content research | Rankings, titles, headings and metadata across a set of pages |
| Lead generation | Public company details from directories and listing sites |
| News and brand monitoring | Articles mentioning a company, with dates and sources |
| Training data for AI | Text and structured records gathered at scale |

## Why choose Oxylabs?

- **Skip the blocking problem:** CAPTCHA handling, JavaScript rendering and retries are part of the API, so your scraper keeps running.
- **Built-in proxy management:** a 177M+ rotating proxy pool across 195 countries, so you don't manage IPs yourself.
- **Structured output on demand:** results as clean JSON, HTML or Markdown, instead of parsing raw pages yourself.
- **Reliable success rates:** built to keep working as the target site's markup and anti-bot defenses change.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=web-scraping-tutorials&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Where should I start if I've never scraped before?

[Python Web Scraping Tutorial](https://github.com/oxylabs/Python-Web-Scraping-Tutorial). It covers
the whole path — request, parse, export — with Requests and Beautiful Soup, and the code runs as
written.

### Is web scraping legal?

Scraping publicly available data is generally allowed, but it depends on your jurisdiction, the data
you collect and how you use it. Respect each site's terms, avoid personal data and get legal advice
for your specific project.

### Which language should I use for web scraping?

Python has the largest set of scraping libraries and most of these tutorials use it. JavaScript is
a good fit when the page needs a browser anyway, and the other guides above cover Java, C#, PHP,
Ruby, Rust, R and PowerShell if that is what your stack already uses.

### Why does my scraper return nothing when the browser shows data?

The page builds its content with JavaScript, so it is not in the HTML your script downloads. Render
the page with Selenium, Puppeteer or Playwright, or use an API that renders it for you.

### How do I stop getting blocked?

Pace requests, send realistic browser headers, and rotate IP addresses. The proxy guides above cover
the practical setup.

### Do I need a paid service to follow these tutorials?

No. Every tutorial runs on its own. The Oxylabs API appears as the option for when a site blocks you
or the volume outgrows a single machine.

## Learn more

- [Oxylabs Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-tutorials&groupid=877) — parameters, endpoints and request samples.
- [What is web scraping](https://oxylabs.io/blog/what-is-web-scraping?utm_source=github&utm_medium=referral&utm_content=web-scraping-tutorials&groupid=877)
- [Web API pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=web-scraping-tutorials&groupid=877)
- [All Oxylabs integrations](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=web-scraping-tutorials&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-tutorials&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
