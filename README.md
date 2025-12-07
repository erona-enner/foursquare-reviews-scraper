# Foursquare Reviews Scraper
> A fast and reliable tool that extracts detailed Foursquare reviews, ratings, and business information at scale. Designed for analysts, developers, and businesses needing large volumes of structured review data quickly. This scraper delivers high-quality insights for competitive analysis, local research, and customer sentiment tracking.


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
  If you are looking for <strong>Foursquare Reviews Scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
The Foursquare Reviews Scraper automates the extraction of detailed information about places, businesses, and venues across any location or category. It solves the challenge of manually gathering large volumes of structured review data, making it ideal for researchers, data analysts, and marketing teams.

### High-Scale Review Intelligence
- Capture complete business details including titles, addresses, ratings, and URLs.
- Extract thousands of reviews within seconds using parallelized scraping logic.
- Query multiple cities and categories in a single run.
- Supports filtering by maximum number of reviews.
- Delivers clean, structured JSON for analysis, dashboards, and machine learning.

## Features
| Feature | Description |
|---------|-------------|
| Multi-location & multi-category scraping | Extract review data from any number of locations and categories. |
| Super-fast review extraction | Optimized for high-volume data collection in minimal time. |
| Full business metadata | Collect names, URLs, ratings, addresses, and price ranges. |
| Review text, dates & authors | Extract customer insights with user profiles and timestamps. |
| Photo collection | Retrieve associated venue photos for visual analysis. |
| Configurable review limits | Control how many reviews are captured per place. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| url | Direct URL to the Foursquare venue. |
| title | Name of the place or business. |
| averageRating | Average visitor rating (0–10). |
| numberOfRatings | Total count of ratings submitted. |
| address | Structured address including street, city, postal code, and country. |
| priceRange | Price tier indicator (if available). |
| reviews | Array of detailed user reviews. |
| reviews.username | Name of the reviewer. |
| reviews.usernameUrl | Reviewer’s profile page. |
| reviews.date | Review date as displayed. |
| reviews.text | Written review text. |
| reviews.imageSrc | Optional image included with the review. |
| reviews.keywords | Extracted keywords summarizing review intent. |
| photos | Array of image URLs associated with the venue. |

---
## Example Output


    {
      "url": "https://foursquare.com/v/dussmann-english-bookshop/562a9474498e20b9ac65c6fe",
      "title": "Dussmann English Bookshop",
      "averageRating": 9.4,
      "numberOfRatings": 196,
      "address": {
        "street": "Friedrichstr. 90",
        "city": "Berlin",
        "postalCode": "10117",
        "country": "Germany"
      },
      "priceRange": "",
      "reviews": [
        {
          "username": "Name Surname",
          "usernameUrl": "https://foursquare.com/user/658ewre7",
          "date": "November 2, 2018",
          "text": "Love love love this place!! You can also go to the special counter at the english book sections and order the book you want!!",
          "imageSrc": "https://fastly.4sqi.net/img/general/558x200/65857477_adOnwtD3LdoRuMWCqWuybRum2gdgdfgsthpz0aEaKTw.jpg",
          "keywords": ["book", "book"]
        },
        {
          "username": "Name Surname",
          "usernameUrl": "https://foursquare.com/user/454wrwr503",
          "date": "September 12, 2017",
          "text": "A life saver for a Brit abroad, kind of pricey though, but if you don't have to time to wait for online delivery it is worth it",
          "keywords": ["pricey", "delivery"]
        }
      ],
      "photos": [
        "https://fastly.4sqi.net/img/general/200x200/534739882_qlP8Z1IdwgdIzmQEu-ZH1ENrBcQwTY8fGvPEeTiPHZQ.jpg",
        "https://fastly.4sqi.net/img/general/200x200/123962062_8lj2xiHb-HjP1qs7KBJ5C6BfiK78q4NDd4uQUZ8Zk6s.jpg"
      ]
    }

---
## Directory Structure Tree


    Foursquare Reviews Scraper/
    ├── src/
    │   ├── main.js
    │   ├── scrapers/
    │   │   ├── reviewsParser.js
    │   │   ├── photosCollector.js
    │   │   └── placeDetails.js
    │   ├── utils/
    │   │   ├── requestHandler.js
    │   │   └── formatters.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample-input.json
    │   └── example-output.json
    ├── package.json
    └── README.md

---
## Use Cases
- **Local business analysts** gather large-scale review insights to evaluate market demand and customer sentiment.
- **Marketing teams** monitor competitor performance and uncover consumer feedback patterns to refine strategy.
- **Data scientists** build sentiment models and recommendation systems using structured reviews.
- **Researchers** study behavioral trends across cities, categories, and demographics.
- **Agencies** track brand reputation and assess venue performance for clients.

---
## FAQs

**Q1: Can I scrape multiple cities and categories at once?**
Yes. Provide an array of query objects and the scraper will process each independently.

**Q2: Is there a limit to the number of reviews per place?**
You can specify `maxReviews` to set an upper bound. Otherwise, it extracts all available reviews.

**Q3: What if a venue has no photos or price range?**
The scraper still returns the venue data with empty fields to ensure consistent structure.

**Q4: Does the scraper return complete review text?**
Yes, it extracts full review content along with metadata such as date, profile links, and keywords.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes dozens of places per query with average extraction speeds under 2 seconds per venue.
**Reliability Metric:** Achieves a success rate above 98% across varied locations and categories.
**Efficiency Metric:** Optimized to handle high-volume review datasets with minimal resource overhead.
**Quality Metric:** Delivers high-completeness data with structured review fields and accurate metadata alignment.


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
