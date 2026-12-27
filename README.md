<p align="center"><a href="https://celine1515.github.io/instagram-comments-scraper/"><img src="assets/banner.jpg" alt="Instagram Comments Scraper for Posts and Reels" width="100%"></a></p>

# Instagram Comments Scraper for Posts and Reels

Pull the comments from Instagram posts and reels into a spreadsheet.

[![Apify](https://img.shields.io/badge/Apify-Run%20scraper-246DFF?style=for-the-badge)](https://apify.com/social_developer/instagram-comments-scraper) [![Website](https://img.shields.io/badge/Website-Live%20guide-111827?style=for-the-badge)](https://celine1515.github.io/instagram-comments-scraper/) [![Price](https://img.shields.io/badge/Price-%242.00%20per%201K-0F9D58?style=for-the-badge)](https://apify.com/social_developer/instagram-comments-scraper/pricing) [![Login](https://img.shields.io/badge/Login-Not%20required-6B7280?style=for-the-badge)](https://celine1515.github.io/instagram-comments-scraper/#faq) [![MCP](https://img.shields.io/badge/MCP-Ready-7C3AED?style=for-the-badge)](https://celine1515.github.io/instagram-comments-scraper/#api)

**[Try the Instagram Comments Scraper free on Apify](https://apify.com/social_developer/instagram-comments-scraper)** or **[open the interactive website](https://celine1515.github.io/instagram-comments-scraper/)**.


## Contents

* [What is the Instagram Comments Scraper?](#what-is-the-instagram-comments-scraper)
* [Why use this Instagram comments scraper](#why-use-this-instagram-comments-scraper)
* [What data the Instagram comments scraper extracts](#what-data-the-instagram-comments-scraper-extracts)
* [How to scrape Instagram comments](#how-to-scrape-instagram-comments)
* [Input options](#input-options)
* [Ready to use examples](#ready-to-use-examples)
* [Instagram Comments Scraper use cases](#instagram-comments-scraper-use-cases)
* [Instagram comments scraper API for Python, JavaScript and cURL](#instagram-comments-scraper-api-for-python-javascript-and-curl)
* [Use the Instagram comments scraper with ChatGPT, Claude, Cursor and Codex](#use-the-instagram-comments-scraper-with-chatgpt-claude-cursor-and-codex)
* [Automation with n8n, Make, Zapier and Google Sheets](#automation-with-n8n-make-zapier-and-google-sheets)
* [Instagram comments scraper pricing](#instagram-comments-scraper-pricing)
* [Instagram comment scraper online or a Chrome extension](#instagram-comment-scraper-online-or-a-chrome-extension)
* [Scraping Instagram comments by username](#scraping-instagram-comments-by-username)
* [Scraping Instagram comments with Python](#scraping-instagram-comments-with-python)
* [Limitations](#limitations)
* [Instagram comments scraper FAQ](#instagram-comments-scraper-faq)
* [More scrapers by Celine](#more-scrapers-by-celine)
* [Related searches](#related-searches)
* [Contact](#contact)


## What is the Instagram Comments Scraper?

> The Instagram Comments Scraper by Celine is an Instagram comment scraper on Apify that collects public comments from Instagram posts and reels. Each row includes the comment text, date, likes, hashtags, mentions and the commenter's username. It needs no Instagram login and costs 2 dollars per 1,000 results plus platform usage.

Likes tell you that a post landed. Comments tell you why. This Instagram comments scraper takes a list of post or reel links and returns every available comment as its own row, ready for a spreadsheet or a language model.

It is built for bulk work. Paste many links at once and up to 20 posts are processed in parallel. You can cap the comments per post and for the whole run, so a busy reel never blows through your budget.

There is no Instagram login, no cookie and no proxy setting to manage. The same post entered twice is only scraped once.

| Quick facts | |
| --- | --- |
| Platform | Instagram |
| Runs on | Apify cloud |
| Actor name | `social_developer/instagram-comments-scraper` |
| Actor ID | `BXstiE96KzubAbVe1` |
| Price | $2.00 per 1,000 results plus platform usage |
| Free trial | Yes, with the free Apify plan |
| Instagram login | Not required |
| Export formats | JSON, CSV, Excel, XML, HTML |
| Integrations | API, Python, JavaScript, MCP, n8n, Make, Zapier, Google Sheets |
| Publisher | [Celine on Apify](https://apify.com/social_developer) |

## Why use this Instagram comments scraper

| Feature | What it means for you |
| --- | --- |
| **Posts and reels** | Post links, reel links and bare shortcodes all work. |
| **Bulk scraping** | Up to 20 posts are scraped at the same time. |
| **Commenter details** | Username, user ID, profile link, profile picture and verified status. |
| **Hashtags and mentions** | Tags are already pulled out of the comment text. |
| **Clear limits** | Cap comments per post, for the whole run or both. |
| **No login** | Public comments are read without your Instagram account. |

## What data the Instagram comments scraper extracts

Every result is one row in an Apify dataset. These are the main fields you will work with.

| Field | Description |
| --- | --- |
| `text` | Comment text |
| `ownerUsername` | Username of the commenter |
| `timestamp` | When the comment was posted |
| `likesCount` | Likes on the comment |
| `id` | Unique ID of the comment |
| `createdAt` | Post time in Unix seconds |
| `repliesCount` | Reply count when Instagram shows it |
| `hashtags` | Hashtags in the comment |
| `mentions` | Usernames mentioned in the comment |
| `gifUrl` | GIF link for GIF comments |
| `isCovered` | Whether Instagram hides the comment behind a warning |
| `ownerId` | Commenter user ID |
| `ownerProfileUrl` | Link to the commenter's profile |
| `ownerProfilePicUrl` | Commenter profile picture |
| `ownerIsVerified` | Whether the commenter is verified |
| `ownerIsUnpublished` | Whether the commenter's account is unpublished |
| `postUrl` | Link to the post |
| `postShortCode` | Shortcode of the post |
| `postId` | ID of the post |
| `inputUrl` | The input line that produced this row |

### Sample output

This sample shows the shape of a result. The values are illustrative.

```json
{
  "text": "Love this! @friend check it out #travel",
  "ownerUsername": "example_user",
  "timestamp": "2026-12-20T09:15:00Z",
  "likesCount": 42,
  "hashtags": [
    "travel"
  ],
  "mentions": [
    "friend"
  ],
  "ownerIsVerified": false,
  "postUrl": "https://www.instagram.com/p/DhUoi6mj21P/",
  "postShortCode": "DhUoi6mj21P"
}
```

## How to scrape Instagram comments

1. **Copy the links.** Copy the link of each public Instagram post or reel.
2. **Open the scraper.** Open the Instagram Comments Scraper on Apify.
3. **Paste and start.** Add one link per line, set a limit and press Start.
4. **Export the comments.** Download the results as Excel, CSV or JSON.

Open the scraper here: [https://apify.com/social_developer/instagram-comments-scraper](https://apify.com/social_developer/instagram-comments-scraper)

## Input options

| Option | Type | Description |
| --- | --- | --- |
| `postUrls` | Text | One post link, reel link or shortcode per line. Required. |
| `maxCommentsPerPost` | Number | Maximum comments per post. 0 collects all available comments. |
| `maxCommentsPerRun` | Number | Maximum comments for the whole run. 0 means no cap. |
| `maxConcurrency` | Number | Posts scraped at the same time, from 1 to 20. |

### Example input

```json
{
  "postUrls": "https://www.instagram.com/p/DhUoi6mj21P/",
  "maxCommentsPerPost": 100
}
```

## Ready to use examples

### Several posts

Takes up to 200 comments from each post or reel.

```json
{
  "postUrls": "https://www.instagram.com/p/DhUoi6mj21P/\nhttps://www.instagram.com/reel/DhV5dIqT0eC/",
  "maxCommentsPerPost": 200
}
```

### Capped batch

Stops the whole run at 5,000 comments.

```json
{
  "postUrls": "https://www.instagram.com/p/DhUoi6mj21P/\nhttps://www.instagram.com/reel/DhV5dIqT0eC/",
  "maxCommentsPerRun": 5000,
  "maxConcurrency": 10
}
```

### Shortcodes

Uses only the code from each link.

```json
{
  "postUrls": "DhUoi6mj21P\nDhV5dIqT0eC",
  "maxCommentsPerPost": 50
}
```


## Instagram Comments Scraper use cases

### Audience research

See how followers react to each post and reel.

### Influencer checks

Read the comments on a creator's posts to judge whether the audience is genuinely engaged.

### Giveaway exports

Export Instagram comments to Excel with usernames and tagged friends to choose a winner.

### Sentiment analysis

Feed clean comment text into sentiment tools and AI summaries.


## Instagram comments scraper API for Python, JavaScript and cURL

You can run the Instagram Comments Scraper from your own code with the Apify API. Create a token in your Apify account settings and keep it in an environment variable called `APIFY_TOKEN`.

### Python

Install the client with `pip install apify-client`.

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("social_developer/instagram-comments-scraper").call(run_input={
    "postUrls": "https://www.instagram.com/p/DhUoi6mj21P/",
    "maxCommentsPerPost": 100
})

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item)
```

### JavaScript and Node.js

Install the client with `npm install apify-client`.

```javascript
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor("social_developer/instagram-comments-scraper").call({
  "postUrls": "https://www.instagram.com/p/DhUoi6mj21P/",
  "maxCommentsPerPost": 100
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### cURL

This request runs the scraper and returns the results in one response. It suits smaller jobs.

```bash
curl -X POST "https://api.apify.com/v2/actors/social_developer~instagram-comments-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"postUrls": "https://www.instagram.com/p/DhUoi6mj21P/", "maxCommentsPerPost": 100}'
```

## Use the Instagram comments scraper with ChatGPT, Claude, Cursor and Codex

The Instagram Comments Scraper is available as a tool through the Apify MCP server. Add the address below to any client that supports remote MCP servers and sign in with your Apify account when asked.

```json
{
  "mcpServers": {
    "instagram-comments-scraper": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=social_developer/instagram-comments-scraper"
    }
  }
}
```

Then ask your assistant in plain language. For example:

```text
Use the Apify Actor social_developer/instagram-comments-scraper with this input and summarise the results in a table: {"postUrls": "https://www.instagram.com/p/DhUoi6mj21P/", "maxCommentsPerPost": 100}
```

Coding agents such as Codex, Claude Code and Cursor can also call it from a script with the Python or JavaScript examples above. The exact Actor name to give an agent is `social_developer/instagram-comments-scraper`.

## Automation with n8n, Make, Zapier and Google Sheets

Apify has ready integrations for n8n, Make and Zapier, so you can add this Instagram comments scraper to a workflow without writing code. A common setup is a scheduled run that appends new rows to Google Sheets and posts a short summary to Slack or email. Inside Apify you can also save tasks, set schedules and attach webhooks that fire when a run finishes.

## Instagram comments scraper pricing

It costs $2.00 per 1,000 results, plus the Apify platform usage of the run. A very small start fee also applies to each run. You can start for free with the monthly credit included in the free Apify plan, and there is no subscription for this scraper.

| Results | Cost |
| --- | --- |
| 100 | $0.20 |
| 1,000 | $2.00 |
| 10,000 | $20.00 |
| 100,000 | $200.00 |

Platform usage is added on top of these figures and depends on how long the run takes.

Prices were checked on December 27, 2026. The [pricing tab on Apify](https://apify.com/social_developer/instagram-comments-scraper/pricing) always shows the current rate.

## Instagram comment scraper online or a Chrome extension

An Instagram comment scraper extension runs in your browser and often relies on your logged in account. This scraper runs on Apify without your login, works on many posts at once and can run on a schedule.

## Scraping Instagram comments by username

This tool works from post links. To get comments from an entire account, first collect that account's post links with the Instagram Profile Posts Scraper and then paste those links here.

## Scraping Instagram comments with Python

You can call this scraper from Python with the Apify client. Your script sends the links and receives the comments as structured data, which you can load into pandas or a database. Paid Apify plans get a lower rate per result.

## Limitations

* Public posts and reels only.
* Top level comments only. Instagram does not show reply threads to logged out visitors.
* Commenters' full names and follower counts are not included.
* Comments come back in the order Instagram returns them.

## Instagram comments scraper FAQ

### How do I export Instagram comments to Excel?

Run the Instagram Comments Scraper on Apify with your post link and download the dataset as Excel or CSV.

### Is there a free Instagram comments scraper?

You can try this one free with the monthly credit on a free Apify account. After that it costs 2 dollars per 1,000 results plus platform usage.

### Do I need an Instagram login?

No. The scraper works as a logged out visitor.

### Can I scrape Instagram reel comments?

Yes. Paste reel links the same way as post links.

### Does it include replies to Instagram comments?

No. Only top level comments are collected because Instagram hides replies from logged out visitors.

### Why do I get fewer comments than Instagram shows?

Instagram's count includes replies and comments that logged out visitors cannot see.

### Is there an Instagram comments API?

Yes. Call social_developer/instagram-comments-scraper through the Apify API from Python, JavaScript or any HTTP client.

### How many Instagram comments can I scrape?

Leave maxCommentsPerPost at 0 to collect every comment Instagram makes available for each post.

### Can I schedule the Instagram comments scraper to run automatically?

Yes. Save your input as a task in Apify and add a schedule, for example every morning or once a week. Each run creates a new dataset that you can download or send on to another app.

### Which file formats can I export?

Apify datasets can be downloaded as JSON, CSV, Excel, XML, HTML or RSS. You can also send them to Google Sheets, a database or a webhook.

### Does this GitHub repository contain the scraper code?

No. This repository is the documentation and guide for the Instagram Comments Scraper. The scraper itself is hosted and maintained on Apify, where you can run it in your browser or through the API.

### Is it legal to scrape Instagram data?

The scraper only collects publicly available data. Public data can still include personal information, which is protected by laws such as the GDPR. Make sure you have a legitimate reason to collect it, respect the terms of Instagram and ask a lawyer if you are unsure.


## More scrapers by Celine

| Scraper | Guide | Run |
| --- | --- | --- |
| Instagram Reels Scraper | [Website](https://celine1515.github.io/instagram-reels-scraper/) and [GitHub](https://github.com/Celine1515/instagram-reels-scraper) | [Apify](https://apify.com/social_developer/instagram-reels-scraper) |
| Instagram Post Scraper | [Website](https://celine1515.github.io/instagram-post-scraper/) and [GitHub](https://github.com/Celine1515/instagram-post-scraper) | [Apify](https://apify.com/social_developer/instagram-post-link-scraper) |
| Instagram Follower Count Scraper | [Website](https://celine1515.github.io/instagram-follower-count-scraper/) and [GitHub](https://github.com/Celine1515/instagram-follower-count-scraper) | [Apify](https://apify.com/social_developer/instagram-follower-count-scraper) |
| Instagram Profile Posts Scraper | [Website](https://celine1515.github.io/instagram-profile-scraper/) and [GitHub](https://github.com/Celine1515/instagram-profile-scraper) | [Apify](https://apify.com/social_developer/instagram-profile-posts-scraper) |
| Facebook Reels Play Count Scraper | [Website](https://celine1515.github.io/facebook-reels-play-count-scraper/) and [GitHub](https://github.com/Celine1515/facebook-reels-play-count-scraper) | [Apify](https://apify.com/social_developer/facebook-playcount-scraper) |
| Facebook Posts and Reels Scraper | [Website](https://celine1515.github.io/facebook-post-scraper/) and [GitHub](https://github.com/Celine1515/facebook-post-scraper) | [Apify](https://apify.com/social_developer/facebook-posts-links-scraper) |
| Facebook Profile and Page Scraper | [Website](https://celine1515.github.io/facebook-page-scraper/) and [GitHub](https://github.com/Celine1515/facebook-page-scraper) | [Apify](https://apify.com/social_developer/facebook-profile-page-scraper) |
| X Scraper Studio | [Website](https://celine1515.github.io/twitter-x-scraper/) and [GitHub](https://github.com/Celine1515/twitter-x-scraper) | [Apify](https://apify.com/social_developer/x-scraper-studio) |
| X Twitter Profile Timeline Scraper | [Website](https://celine1515.github.io/twitter-profile-scraper/) and [GitHub](https://github.com/Celine1515/twitter-profile-scraper) | [Apify](https://apify.com/social_developer/x-twitter-profile-timeline-scraper) |
| Reddit Scraper | [Website](https://celine1515.github.io/reddit-scraper/) and [GitHub](https://github.com/Celine1515/reddit-scraper) | [Apify](https://apify.com/social_developer/reddit-scraper) |
| Reddit Post and Comment Scraper | [Website](https://celine1515.github.io/reddit-comment-scraper/) and [GitHub](https://github.com/Celine1515/reddit-comment-scraper) | [Apify](https://apify.com/social_developer/reddit-post-scraper) |
| Facebook Comments Scraper | [Website](https://celine1515.github.io/facebook-comments-scraper/) and [GitHub](https://github.com/Celine1515/facebook-comments-scraper) | [Apify](https://apify.com/social_developer/facebook-comments-scraper) |
| India Instagram Influencer Scraper | Search Indian Instagram creators | [Apify](https://apify.com/social_developer/india-instagram-influencer-scraper-modashs) |

## Related searches

People find this page when they look for instagram comments scraper, instagram comment scraper, scrape instagram comments, export instagram comments, export instagram comments to excel, export instagram comments to csv, instagram comment extractor, instagram comment scraper api, instagram comments scraper python, instagram comments scraper apify, instagram comments scraper github, instagram comment scraper free, scrape instagram reel comments, scrape instagram post comments or instagram comment scraper online.

## Contact

Questions, custom scrapers and partnerships are welcome at [socialdeveloperx@gmail.com](mailto:socialdeveloperx@gmail.com). For a problem with a specific run, open an issue on the [Apify page](https://apify.com/social_developer/instagram-comments-scraper/issues) and include the run link.

<sub>This is an independent tool built by Celine. It is not affiliated with or endorsed by Instagram. Last updated December 27, 2026.</sub>
