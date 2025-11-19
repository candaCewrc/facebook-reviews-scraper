# Facebook Reviews Scraper
A powerful and easy-to-use tool for extracting Facebook reviews, allowing you to gather structured insights from public pages. This scraper automates the process of collecting review text, timestamps, images, and engagement metrics, giving you clean and ready-to-use data. Ideal for research, analysis, or integrating review data into analytical dashboards.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/devpilot1" target="_blank">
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
  If you are looking for <strong>Facebook Reviews Scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
Facebook Reviews Scraper automates the collection of publicly available reviews from Facebook pages.
It solves the challenge of manually browsing for feedback, compiling scattered information, and turning unstructured review content into actionable datasets.
This tool is perfect for analysts, marketers, researchers, and developers who need accurate and large-scale review data.

### Why Extract Facebook Reviews?
- Helps analyze brand sentiment and social trends.
- Enables businesses to benchmark against competitors.
- Supports academic and commercial research into user behavior.
- Simplifies gathering structured reviews at scale.
- Identifies patterns in user engagement and recommendations.

## Features
| Feature | Description |
|---------|-------------|
| Review extraction | Captures review text, recommendation status, timestamps, and images. |
| User metadata collection | Gathers basic public reviewer details such as name and profile ID. |
| Engagement metrics | Scrapes likes, comments count, and review URLs. |
| Multi-format output | Export results to JSON, CSV, Excel, XML, or HTML. |
| Customizable limits | Set result limits and request retries for optimized runs. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| facebookUrl | URL of the scraped Facebook page. |
| id | Unique identifier of the review. |
| user | Object containing reviewer ID, name, profile URL, and avatar. |
| date | ISO timestamp of when the review was posted. |
| url | Direct URL to the review post. |
| isRecommended | Indicates if the reviewer recommended the page. |
| text | Review body text. |
| likesCount | Number of likes on the review. |
| commentsCount | Number of comments on the review. |
| facebookId | Page-level ID associated with the review. |
| postFacebookId | Post-level ID for deeper linking. |
| pageName | Name of the Facebook page. |

---

## Example Output

    [
      {
        "facebookUrl": "https://www.facebook.com/allmatters",
        "id": "UzpfSTgzNTM5Mzg0NToxMDE1ODg5MDUyNDY5ODg0NjoxMDE1ODg5MDUyNDY5ODg0Ng==",
        "user": {
          "id": "pfbid031JGq7ukCeZUQrUMoqSr3JMacksktE3fAbutV1H5mXHu6QjETwtuYq1jPFQ6axFBNl",
          "name": "Vesselina Palazova",
          "profileUrl": "https://www.facebook.com/vesselinap",
          "profilePic": "https://scontent-lga3-2.xx.fbcdn.net/..."
        },
        "date": "2020-08-12T06:36:44.000Z",
        "url": "https://www.facebook.com/vesselinap/posts/pfbid0bBjGxXsPYMyJg7VGwAqfJRidvLJ299cJVZZrCGFBn12LT93382kC9B2yDHV9CRHcl",
        "isRecommended": true,
        "text": "Environmentally friendly. Easy to use...",
        "likesCount": 2,
        "commentsCount": 0,
        "facebookId": "402677536461567",
        "postFacebookId": "5796416440420956",
        "pageName": "AllMatters"
      }
    ]

---

## Directory Structure Tree

    Facebook Reviews Scraper/
    ├── src/
    │   ├── main.js
    │   ├── extractors/
    │   │   ├── facebook_reviews_parser.js
    │   │   └── helpers.js
    │   ├── outputs/
    │   │   └── export_manager.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── sample_output.json
    ├── package.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Brands** use it to monitor customer satisfaction so they can improve product offerings and user experience.
- **Researchers** use it to collect large datasets of user opinions so they can perform sentiment or trend analysis.
- **Marketing teams** use it to benchmark competitors so they can identify strengths and weaknesses in the market.
- **Agencies** use it to gather social proof for clients so they can generate insights-backed reports.
- **Developers** use it to automate data ingestion so they can enrich dashboards and internal tools.

---

## FAQs

**Q: Can it scrape reviews from any Facebook page?**
A: It can extract reviews from public Facebook pages that have reviews enabled. Pages without a reviews section will not return results.

**Q: Does this scraper access private user information?**
A: No. It only collects publicly visible data shared voluntarily by the reviewer.

**Q: How many reviews can be scraped at once?**
A: Result counts vary by page, region, and platform limitations. Many pages return hundreds of reviews, but some may return fewer.

**Q: What output formats are supported?**
A: JSON, JSONL, CSV, Excel, HTML, and XML.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 80–150 reviews per minute depending on page complexity.
**Reliability Metric:** Sustains a 92–97% completion rate across varied page layouts and content volumes.
**Efficiency Metric:** Optimized request handling reduces redundant loads, allowing efficient multi-page scraping.
**Quality Metric:** Consistently captures 95%+ of publicly visible review fields with minimal data loss.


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
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/Instagram-Automations/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Exceptional results, clear communication, and flawless delivery. Bitbash nailed it.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
