[Instructure Profileinfo Scraper](https://apify.com/getdataforme/instructure-profileinfo-scraper?fpr=data)

The Instructure profileinfo Scraper is a powerful tool designed to extract detailed information from Instructure web pages. This Actor efficiently gathers metadata, titles, descriptions, and more, providing valuable insights for various applications such as market research and content aggregation.

## Features

- **Comprehensive Data Extraction**: Captures a wide range of metadata including titles, descriptions, and structured data.
- **High Data Quality**: Ensures accurate and reliable data collection from Instructure pages.
- **Efficient Performance**: Optimized for fast and efficient data scraping.
- **User-Friendly**: Easy to set up and use, with minimal configuration required.
- **Scalable**: Handles multiple URLs simultaneously, making it suitable for large-scale data collection.
- **Customizable**: Flexible input parameters allow for tailored data extraction.
- **Output Versatility**: Provides data in various formats for easy integration into your workflow.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| startUrls | array | Yes | URLs to start with. | `["https://www.instructure.com/resources/videos/canvas-career-skills-scale?gad_campaignid=22202059662"]` |

## Example Usage

### Example Input JSON

```
{
  "startUrls": [
    {
      "url": "https://www.instructure.com/resources/videos/canvas-career-skills-scale?gad_campaignid=22202059662"
    }
  ]
}
```

### Example Output JSON

```
[
  {
    "url": "https://www.instructure.com/resources/videos/canvas-career-skills-scale?gad_campaignid=22202059662",
    "nodeId": "26878",
    "title": "Canvas Career: Skills at Scale | Instructure",
    "metaDescription": "Discover Canvas Career, the workforce learning platform designed for scalable, skills-based training. Deliver role-aligned learning, track progress with insights, and build the skills that matter\u2014at scale.",
    "canonicalUrl": "https://www.instructure.com/resources/videos/canvas-career-skills-scale",
    "ogTitle": "Canvas Career: Skills at Scale",
    "ogDescription": "Discover Canvas Career, the workforce learning platform designed for scalable, skills-based training. Deliver role-aligned learning, track progress with insights, and build the skills that matter\u2014at scale.",
    "h1": "Canvas Career: Skills at Scale",
    "description": "Instructure is greater than the sum of its parts: It's where the best edtech, the best partners, and the best community unite.",
    "pdfUrl": null,
    "hasPdfViewer": false,
    "relatedContent": [],
    "topics": [],
    "structuredData": []
  }
]
```

## Use Cases

- **Market Research and Analysis**: Gather insights on educational platforms and trends.
- **Competitive Intelligence**: Monitor competitor content and strategies.
- **Content Aggregation**: Collect and organize educational resources.
- **Academic Research**: Analyze educational content for research purposes.
- **Business Automation**: Automate data collection for business intelligence.

## Installation and Usage

1. Search for "Instructure profileinfo Scraper" in the Apify Store.
2. Click "Try for free" or "Run".
3. Configure input parameters.
4. Click "Start" to begin extraction.
5. Monitor progress in the log.
6. Export results in your preferred format (JSON, CSV, Excel).

## Output Format

The output is a JSON array where each object contains:

- `url`: The URL of the scraped page.
- `nodeId`: Unique identifier for the content node.
- `title`: The page title.
- `metaDescription`: Meta description of the page.
- `canonicalUrl`: Canonical URL of the page.
- `ogTitle`: Open Graph title.
- `ogDescription`: Open Graph description.
- `h1`: Main heading of the page.
- `description`: General description of the content.
- `pdfUrl`: URL to any PDF content, if available.
- `hasPdfViewer`: Boolean indicating if a PDF viewer is present.
- `relatedContent`: Array of related content links.
- `topics`: Array of topics covered.
- `structuredData`: Array of structured data elements.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!