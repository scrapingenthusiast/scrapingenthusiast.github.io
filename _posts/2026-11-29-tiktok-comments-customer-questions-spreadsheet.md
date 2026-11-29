---
layout: post
title: "Find What Customers Ask in TikTok Comments: One Scraper Run and a Spreadsheet"
date: 2026-11-29 09:00:00 +0700
permalink: /apify/tiktok-comments-customer-questions-spreadsheet/
categories: [Social Media, Marketing Analytics]
tags: [TikTok, Apify, Comments, Customer Research, Google Sheets, Excel]
author: Scraping Enthusiast
description: "A no-code guide for marketers: export the comments from any TikTok video with TikTok Comment Scraper, then use four spreadsheet passes to find customer questions, debates and demand in other languages."
---

A TikTok video with a few thousand comments holds useful information, but nobody reads that many comments. People ask where to buy, how much it costs, whether it works for them. Others argue with each other, and those arguments show you what's unclear about the product. The problem is getting all of it into a form you can sort.

This guide uses [TikTok Comment Scraper](https://apify.com/xtdata/tiktok-comment-scraper?fpr=7hce1m) to export the comments from a video into a spreadsheet, and then four filters that turn the pile into a short list. You don't need code, only the filter and sort buttons in Excel or Google Sheets.

## What you get from one run

Each comment becomes one row. The columns I use most:

- `text`: the comment itself.
- `digg_count`: the number of likes.
- `reply_comment_total`: how many replies it received.
- `create_time`: when it was posted, as a Unix timestamp (a long number; a formula below turns it into a date).
- `comment_language`: a language code such as `en`, `es` or `pt`.
- `user.unique_id` and `user.nickname`: the commenter's handle and display name.
- `share_info.url`: a link to the video.

The `cid` column is the comment's own ID, and `aweme_id` is the video's ID. The raw output has many more columns than these, mostly technical ones you can ignore. In the Apify Console table view the actor shows a ready-made selection of the useful ones.

## Run it in the Apify Console

1. Open the [actor page](https://apify.com/xtdata/tiktok-comment-scraper?fpr=7hce1m) and click **Try for free**.
2. In **urls**, paste one or more video links, one per line. A bare video ID works too.
3. Set **maxItems**, the number of comments to collect per video. The default is 50.
4. Leave **shouldScrapeReplies** off for your first run. Turn it on when you want replies as well (more on that below).
5. Click **Start**, then open the **Storage** tab and export the dataset as CSV or Excel.

The actor doesn't need a TikTok login, and you don't supply a proxy.

In my test, 30 comments from one video came back in about 6 seconds. That was a small run, so don't extrapolate it to thousands of comments. The Pricing tab on the actor page (checked 29 Nov 2026) lists $0.0003 per comment on the Free plan, $0.00025 on Gold and above, plus a $0.0001 start charge per run. At the Free price, 1,000 comments cost about $0.30.

## Four passes in the spreadsheet

Import the CSV into Google Sheets or Excel, and put the headers in row 1. I'll assume `text` is in column A, `digg_count` in B, `create_time` in C and `comment_language` in D. Adjust the letters to your layout.

### Pass 1: sort by likes

The most-liked comments show what resonates, and they're the ones other viewers read first. Sort column B from largest to smallest and read the top 20.

### Pass 2: find the questions

Add a helper column with:

```
=ISNUMBER(FIND("?", A2))
```

Filter it to `TRUE`. Use `FIND`, not `SEARCH`. In Excel and Sheets, `SEARCH` treats `?` as a wildcard that matches any single character, so it flags nearly every row.

### Pass 3: find buying and help words

Many questions have no question mark ("link pls", "price"). A second helper column catches those:

```
=SUMPRODUCT(--ISNUMBER(SEARCH({"price","how much","where","link","ship","size","works"}, A2)))>0
```

Replace the words with the ones your customers use. `SEARCH` ignores capitalization, which is what you want here.

### Pass 4: split by language

Filter column D. If 20% of the comments on an English-language video are in Spanish or Portuguese, that tells you something about who's watching and whether a translated page or video would help. Rows with the code `un` have no detected language. In my test, the one such row had an empty `text`, so you can ignore those.

To turn the timestamp into a date, put this beside column C:

```
=C2/86400+DATE(1970,1,1)
```

Format the result as a date. It's useful for noticing when a spike of comments came in, for example after a creator reposted the video.

## Replies

With **shouldScrapeReplies** on, replies appear as extra rows in the same table. The `reply_id` column tells them apart. A top-level comment has `reply_id` equal to `0`. A reply has the `cid` of the comment it answers.

So to read only the top-level comments, filter `reply_id` to `0`. To read a debate, filter `reply_id` to one comment's `cid`. In my test with replies on, a 10-comment run returned 24 rows (8 top-level comments and 16 replies), so check the row count if you set `maxItems` and want to know what it limits.

## What my test showed

I ran the actor on a music video from a pop star, because I wanted a public video with many comments. Of 30 comments, only 2 contained a question mark: one joke, and one about the choreography. 26 were in English, and the rest were in Spanish, Portuguese, Indonesian and one with no detected language. The most-liked comment had about 36,000 likes.

A big entertainment video is a poor source of customer questions, because the audience is there for the artist and not the product. Passes 2 and 3 only pay off on videos where people are shopping or comparing, such as a product demo, a competitor's launch, a review, or your own brand's posts. Pick those first.

To find them, use a search or profile scraper to list videos for a keyword or an account, then paste the links into the comment scraper. [Ultimate TikTok Scraper](https://apify.com/novi/tiktok-scraper-ultimate?fpr=7hce1m) handles keyword and profile pages in one actor. My earlier post on [checking TikTok brand mentions on demand](/apify/tiktok-brand-mention-checks-server-mode/) covers the search side.

## What to do with the list

- **FAQ page.** Group the questions from Pass 2 and 3 into themes and answer the top five on your product page.
- **Content ideas.** Each popular question is the title of your next video.
- **Competitor gaps.** Run the same passes on a competitor's launch video and read what people complain about or ask for.

## Things to keep in mind

Comments are public, but the usernames are still personal data. Report themes and counts, and don't paste a named person's comment into a slide or a post without a reason. Also remember that a sample of the newest or most-liked comments isn't everyone who watched, so treat the percentages as hints and not measurements.

Which words do your customers use when they ask about price or where to buy? Those make the best list for Pass 3, and I'd like to see what you find.
