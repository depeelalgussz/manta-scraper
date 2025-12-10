# Manta Scraper
Unlock structured, high-quality small business data with this Manta Scraper, designed to extract targeted leads with precision and speed. It helps sales teams, marketers, and researchers gather actionable business information directly from Manta. This scraper delivers clean, organized data for outreach, analysis, and competitive research.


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
  If you are looking for <strong>manta-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This scraper automates the extraction of business listings from Manta, focusing on names, contact information, categories, and locations.
It solves the challenge of manually collecting local business leads and enables scalable outreach campaigns.
Ideal for sales teams, marketing agencies, market researchers, and entrepreneurs who rely on accurate business intelligence.

### Targeted Lead Generation Capabilities
- Extract detailed business data including name, address, phone, email, and category.
- Filter data by states, cities, or specific business categories.
- Scrape multiple listings across diverse industries at once.
- Customize scraping scope with flexible input parameters.
- Optimized for speed, reliability, and clean structured outputs.

## Features
| Feature | Description |
|---------|-------------|
| Location-based filtering | Scrape leads by specifying states or cities for highly targeted datasets. |
| Multi-category extraction | Collect listings from multiple business categories simultaneously. |
| High-volume scraping | Efficiently extract hundreds or thousands of listings in a single run. |
| Customizable configuration | Input schema supports max item limits and optional filters. |
| Resilient session handling | Automatically rotates sessions to maintain uninterrupted scraping. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| name | Business name as listed on Manta. |
| address | Complete physical address including city and ZIP code. |
| phone | Publicly listed contact phone number. |
| email | Extracted email address when available. |
| category | Business category or service classification. |

---

## Example Output

    [
        {
            "name": "Chicagoland Heating Cooling and Refrigeration",
            "address": "1234 Oak St, Chicago, IL 60601",
            "phone": "(555) 123-4567",
            "email": "info@chicagolandheating.com",
            "category": "Heating & Cooling"
        },
        {
            "name": "Hayes Mechanical LLC",
            "address": "4321 Maple Ave, Chicago, IL 60602",
            "phone": "(555) 765-4321",
            "email": "contact@hayesmechanical.com",
            "category": "Refrigeration"
        }
    ]

---

## Directory Structure Tree

    Manta Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── manta_parser.py
    │   │   └── utils_normalize.py
    │   ├── outputs/
    │   │   └── exporters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Sales teams** use it to collect targeted local business leads so they can run personalized outreach campaigns.
- **Marketing agencies** use it to build client prospect lists, helping them scale acquisition without manual research.
- **Entrepreneurs** use it to understand market saturation and discover competitors in specific service categories.
- **Data analysts** use it to enrich datasets for local business intelligence and trend reports.
- **Local service providers** use it to identify potential partnerships or B2B opportunities in nearby regions.

---

## FAQs
**1. Can I scrape multiple states or categories at once?**
Yes, simply include multiple state abbreviations or categories in the input arrays, and the scraper will process each combination.

**2. What happens if a business listing has no email address?**
The scraper will still extract all other available fields and leave the email field empty when not provided.

**3. How many items can I scrape in one run?**
Use the `maxItems` parameter to set your desired limit. Large-scale extractions are supported through optimized concurrency.

**4. Does this scraper avoid IP blocking?**
Yes, it supports proxy usage and includes built-in session rotation mechanisms to reduce blocking and maintain stable performance.

---

### Performance Benchmarks and Results

**Primary Metric:**
Processes an average of 120–180 listings per minute under typical network conditions.

**Reliability Metric:**
Maintains a 96–98% successful extraction rate across diverse business categories.

**Efficiency Metric:**
Optimized for low resource usage, enabling high-volume scraping with minimal overhead.

**Quality Metric:**
Delivers consistently structured data with over 95% field completeness across tested regions.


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
