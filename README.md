# 🤖 News Feed Automation

## 📖 Description

This Make.com automation fetches RSS feeds from multiple sources,
processes their content using OpenAI models for summarization or
transformation, searches for related images, and stores enriched data
into Supabase.\
It's designed to automatically generate AI-enhanced content for blogs,
newsletters, or social media from live RSS sources.

## 🧩 Workflow

![Workflow](news_feed_automation_workflow.png)

**Workflow Overview:** - **Router:** Splits workflow paths to handle
multiple RSS feeds simultaneously.\
- **RSS Modules:** Retrieve items from different RSS sources (e.g., tech
and news feeds).\
- **Array Aggregator / Iterator:** Groups and loops through each feed
item for processing.\
- **HTTP & Text Parser:** Extracts full article content and converts
HTML to clean text.\
- **OpenAI (ChatGPT, Sora, DALL·E, Whisper):** Generates AI summaries or
creative text for each article.\
- **Image Search Data:** Finds relevant images based on AI-generated
content.\
- **Router (Final):** Directs output for image generation, text
transformation, or data storage.\
- **Supabase:** Stores processed results (text + image links) into a
database.

## ⚙️ Setup Instructions

1.  Create a new scenario in [Make.com](https://www.make.com).\
2.  Add modules in this order:
    -   **Router → RSS → Array Aggregator → Tools → Iterator → HTTP →
        Text Parser → OpenAI → HTTP → Image Search → Router → Supabase**
3.  Connect your accounts:
    -   **OpenAI API** for text and image generation.\
    -   **Supabase** for data storage.\
4.  Map all input/output fields according to your database schema.\
5.  Set your scenario to run on schedule (e.g., every 2 hours).

## 🚀 Usage

-   Automatically fetches new RSS feed items.\
-   AI summarizes, enriches, and searches for related media.\
-   Enriched content is then pushed to Supabase.

## 📝 Notes

-   Ensure your OpenAI API key and Supabase credentials are active.\
-   For best results, use OpenAI GPT-4 or higher for summaries.\
-   Add error-handling routes in Make.com to manage feed parsing errors.
