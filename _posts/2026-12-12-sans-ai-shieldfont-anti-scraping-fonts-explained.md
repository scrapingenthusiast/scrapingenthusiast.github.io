---
layout: post
title: "Sans AI and ShieldFont: How Anti-Scraping Fonts Work and What They Mean for Data Collection"
date: 2026-12-12 10:00:00 +0700
permalink: /web-scraping/sans-ai-shieldfont-anti-scraping-fonts-explained/
categories: [Web Scraping, News, Ethics]
tags: [Anti-Scraping, Fonts, AI Crawlers, Sans AI, ShieldFont, Data Quality]
author: Scraping Enthusiast
description: "RMIT's Sans AI scrambles the text behind every letter, and ShieldFont swaps about a quarter of the words for plausible fakes. A plain explanation of both, their limits, and how to treat them if you collect web data."
---

Two fonts released this year try to stop AI scrapers without touching the server. RMIT University launched Sans AI in Melbourne on 2 December 2026, and an Amsterdam studio published ShieldFont as open source at the end of July. A reader sees normal text in both. A program that copies the text gets something else.

If you collect web data, with your own scripts or a no-code tool, you will meet pages like this sooner or later. Here is what each font does, what it can't do, and what I think a scraper should do when it finds one.

## Every letter has two layers

What you see on screen is a glyph, the drawn shape of a letter. Underneath it is a character code, the thing that gets copied, searched, translated or saved by a scraper. Normally the two match: the code for "a" draws an "a".

A font decides which shape goes with which code. Change that mapping and the screen can show "hello" while the page source holds something completely different. Both fonts use this idea, in different ways.

## Sans AI: scramble everything

RMIT says Sans AI swaps each character "for a random, hidden code that only your document's unique copy of the font can turn back into the right shape." The how-to video adds that the code changes every time you use it. So two pages protected with Sans AI don't share a key.

You use it through a Chrome extension: write normally, highlight the text, right-click, choose "Obscure", and paste the result into your site with the Sans AI web font. There is also a PDF converter for manuscripts and screenplays. The font keeps Courier's width for all 395 characters so a screenplay's page count stays the same. It was designed by Eino Korkala and Daniel Coull of Public Letters in Helsinki, and according to RMIT everything runs on your own computer, with nothing uploaded.

Copy a protected paragraph and you get junk. One MetaFilter user reported that a 74-character test phrase turned into 32,427 characters of HTML.

## ShieldFont: lie a little

ShieldFont, made by Seneda & Abrucio with type foundry Playtype, takes the opposite approach. It uses the OpenType feature that normally builds ligatures (the one that joins "f" and "i" into "ﬁ") and stretches it to whole words. The page source says "daughter", the font draws "journalist". In The Register's test, "good luck reading this, you useless robot" became "good comfort reading this, you yellow barrier" in the HTML.

Only about a quarter of the words change, and swaps stay inside one of roughly 250 word pools (plural abstract nouns about communication swap with each other, for example). The goal is text that looks odd but sensible, so a scraper keeps it and trains on bad data. The creators said it plainly: "scrape without asking, and you can't tell if what you took was real."

## What neither font stops

Both projects are open about their limits:

| | Sans AI | ShieldFont |
|---|---|---|
| Screenshot + OCR | Reads the text fine (RMIT says so) | Reads the text fine |
| Already-scraped copies | Not affected | Not affected |
| Search engines | Likely index the scrambled text | Creators warn of an SEO penalty |
| Copy, find-in-page, translation | Broken | Broken for swapped words |
| Screen readers | One user report says broken | Built-in workaround, slow |
| Targeted decoding | Each document has its own key | Someone with the three public dictionaries can reverse it |

RMIT describes the goal as stopping "passive scraping bots on a mass scale", not a person feeding a screenshot to a chatbot. ShieldFont's team says it is meant "to slow unauthorized mass scraping by adding cost, friction and uncertainty."

## What this means if you scrape

Most scrapers read the HTML text, so on a protected page you will collect gibberish (Sans AI) or slightly wrong text (ShieldFont). The second is worse, because nothing looks broken. A sentiment model or an LLM will happily process "you yellow barrier".

My take, for anyone building datasets:

1. Check your text, not just your row count. A page that returns 500 words of random symbols still counts as a successful scrape. Add a simple check for unusual characters or words that don't exist, and flag those rows.
2. Look at the fonts. A custom `@font-face` loaded from an inline data URL, on a text-heavy page, is a hint something is going on.
3. Treat it as a "no". A writer who obscured their text with Sans AI has told you, as clearly as they can, that they don't want it copied. That's a stronger signal than a robots.txt rule. Skip the page and log it. Running OCR to get around it is possible, but it ignores a clear request.
4. Prefer sources that publish structured data. Social platforms, product pages and APIs give you JSON that doesn't depend on how text is drawn.

On that last point: most of the data people ask me about (TikTok videos, X posts, YouTube comments and transcripts) comes from platforms where the text is delivered as data, not as a styled article. Tools like [Ultimate TikTok Scraper](https://apify.com/novi/tiktok-scraper-ultimate?fpr=7hce1m), [X.com Twitter API Scraper](https://apify.com/xtdata/twitter-x-scraper?fpr=7hce1m) and [YouTube Transcript API](https://apify.com/novi/youtube-transcript-api?fpr=7hce1m) return fields like captions, post text and comments as JSON, so font tricks don't come into it. You can try them with the free monthly credit on a new [Apify](https://apify.com/?fpr=7hce1m) account.

## Will these fonts spread?

Hard to say. Both cost the writer search traffic, copy-paste and accessibility, which is a lot to give up for a blog or a news site. For screenwriters sending out PDFs, or poets who care more about control than reach, Sans AI may be worth it. For scrapers, the practical result is the same either way: validate the text you collect, and respect pages that clearly ask not to be copied.

## Sources

1. [RMIT: Sans AI, the machine resistant font](https://www.rmit.edu.au/about/schools-colleges/media-and-communication/industry/sans-ai)
2. [The Register: Open source project fools AI scrapers with poisoned font (30 July 2026)](https://www.theregister.com/a/5281303)
3. [Font Alternatives: Sans AI review](https://fontalternatives.com/blog/sans-ai-font/)
4. [Design Compass: Sans AI, a font that AI cannot scrape (3 December 2026)](https://designcompass.org/en/2026/12/03/rmit-sans-ai-machine-resistant-font/)
