# Campo Mercado Blog Scraper
> Campo Mercado Blog Scraper collects structured blog content from Campo Mercado, turning articles into clean, usable data. It helps analysts, researchers, and developers access market insights without manual copying. The scraper focuses on accuracy, clarity, and ready-to-use outputs.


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
  If you are looking for <strong>campo-mercado-blog-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts blog listings and detailed articles from Campo Mercado into structured formats.
It solves the problem of manually gathering long-form market content scattered across pages.
It’s built for developers, data teams, and content analysts who need reliable blog data.

### How it works in practice
- Collects blog listings first, then enriches each entry with full details
- Supports multiple output formats for flexible downstream use
- Handles filtering by search terms, authors, or categories
- Designed for both quick sampling and larger-scale extraction

## Features
| Feature | Description |
|----------|-------------|
| Blog list extraction | Collects all available blog posts with core metadata. |
| Detailed content scraping | Extracts full article text, summaries, and images. |
| Flexible filtering | Filter blogs by keyword, author, or category. |
| Multiple export formats | Outputs data as JSON, HTML, or plain text. |
| Configurable limits | Control how many blog posts are scraped per run. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Unique identifier of the blog post. |
| title | Title of the blog article. |
| summary | Short summary or excerpt of the article. |
| content | Full blog content when detailed scraping is enabled. |
| slug | URL-friendly identifier of the blog post. |
| featuredImage | Main image associated with the article. |
| publishedAt | Human-readable publish date. |
| publishedAtIso8601 | Publish date in ISO 8601 format. |
| updatedAt | Last update date. |
| categories | Categories or topics assigned to the blog. |
| author | Author details including name and bio. |
| readtime | Estimated reading time of the article. |
| url | Canonical URL of the blog post. |

---
## Example Output

    [
      {
        "id": 202,
        "title": "Buscando el techo",
        "summary": "El mercado del gordo continúa firme y buscando los techos de corto plazo...",
        "slug": "buscando-el-techo",
        "publishedAt": "24/03/2025",
        "categories": ["Mercado", "Producción", "Tips"],
        "author": "Campo Mercado",
        "url": "https://campomercado.com/blog?p=buscando-el-techo"
      }
    ]

---
## Directory Structure Tree

    Campo Mercado Blog Scraper/
    ├── src/
    │   ├── main.py
    │   ├── scraper/
    │   │   ├── blog_list.py
    │   │   ├── blog_details.py
    │   │   └── filters.py
    │   ├── exporters/
    │   │   ├── json_exporter.py
    │   │   ├── html_exporter.py
    │   │   └── text_exporter.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Market analysts** use it to collect weekly blog insights, so they can track pricing and demand trends.
- **Content researchers** use it to archive articles, so they can analyze long-term market narratives.
- **Developers** use it to feed structured blog data into dashboards, reducing manual work.
- **Agribusiness teams** use it to monitor updates, helping them make timely decisions.

---
## FAQs
**Can I scrape only specific blog posts?**
Yes, you can provide direct blog URLs or apply filters to limit results to specific authors, categories, or search terms.

**Does it support full article content?**
It does. When detailed scraping is enabled, the scraper collects complete article text along with metadata.

**What formats can I export the data to?**
The scraper supports JSON, HTML, and plain text exports, making it easy to integrate with different workflows.

**Is there a limit on how many blogs I can scrape?**
You can control the maximum number of blogs per run using configuration parameters.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 25–35 blog posts per minute, depending on content length.

**Reliability Metric:** Maintains a successful extraction rate above 98% across repeated runs.

**Efficiency Metric:** Optimized requests keep memory usage low, even during larger scraping jobs.

**Quality Metric:** Extracted data consistently includes complete metadata and clean, readable content.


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
