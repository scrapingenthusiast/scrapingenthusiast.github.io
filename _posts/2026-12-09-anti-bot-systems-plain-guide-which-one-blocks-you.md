---
layout: post
title: "Cloudflare, DataDome, Akamai and Six More: A Plain Guide to the Anti-Bot Systems That Block Your Scraper"
date: 2026-12-09 10:00:00 +0700
permalink: /web-scraping/anti-bot-systems-plain-guide-which-one-blocks-you/
categories: [Web Scraping, Anti-Bot, Automation]
tags: [Anti-Bot, Cloudflare, DataDome, AWS WAF, Akamai, No-Code, Apify]
author: Scraping Enthusiast
description: "What Cloudflare, DataDome, Akamai, PerimeterX, Kasada, Imperva, F5, Arkose Labs and AWS WAF each look for, how to tell which one a site uses from your browser, and when to stop fighting it."
---

Your price tracker worked on Monday. On Tuesday the spreadsheet is full of empty rows, and the run log says "403" or shows a page asking you to press and hold a button. The website didn't break. Something between you and the website decided your requests came from a bot.

That something is usually one of about nine commercial products. [Web Scraping FYI](https://webscraping.fyi/overview/anti-bot-protections/) keeps an overview of them [1], and it is a good map once you know how to read it. This guide translates it for people who run scraping tools without writing much code: what each system checks, how to see which one a site uses, and what that means for your next step.

## What these systems look at

They all ask the same question: does this visitor behave like a person using a normal browser? The overview page lists the clues they check [1]. In plain terms:

- How your connection introduces itself. Before any page loads, your browser and the server agree on encryption. Chrome does this in a recognizable way, and a simple script does it differently, even if the script claims to be Chrome.
- Whether you run their JavaScript. Many sites send a small hidden puzzle that only a real browser solves automatically.
- What your device looks like. Screen size, fonts, graphics card output and similar details form a fingerprint.
- How you move. Mouse paths, scrolling and the time between clicks. People are messy and bots tend to be regular.
- Where you come from. Addresses from cloud servers and known proxy lists get less trust than home connections.
- And when in doubt, a CAPTCHA.

No product uses only one of these. The difference between them is how much weight each clue gets and how early they act.

## The nine systems, briefly

The overview ranks them from easiest to hardest to deal with [1]. I kept that order.

| System | What it is known for | Who uses it (per the overview) |
|---|---|---|
| AWS WAF | Amazon's firewall. A basic level catches bots that announce themselves, and a paid "Targeted" level uses machine learning | Sites hosted on AWS |
| Imperva (Incapsula) | Collects "180+ encrypted values" from your browser to score trust, then usually answers bots with a 403 | Many enterprise sites |
| Cloudflare | The most widely deployed. Checks your connection fingerprint, runs JavaScript challenges and shows Turnstile checkboxes | Indeed and "hundreds of thousands" of other sites |
| PerimeterX (HUMAN) | Focuses on behavior. Known for the "Press & Hold" button | Zillow, StockX, Wayfair, Booking.com, Craigslist |
| Kasada | Makes your browser do a small computing task before letting it in | Realtor.com |
| Arkose Labs | Game-like CAPTCHAs, such as rotating a 3D object | LinkedIn, Adobe, Roblox, Microsoft, OpenAI |
| Akamai Bot Manager | Runs at the network edge and blocks you before the request reaches the website | Not named on the page. In my test below, its cookies showed up on Amazon, Best Buy and Walmart |
| DataDome | Trains a separate model for each customer, watches mouse and keyboard, shows a slider puzzle | Etsy, TripAdvisor, Foot Locker, SoundCloud |
| F5 Shape | Hides its checks inside a constantly changing scrambled program | Airlines and banks |

Treat the ranking as rough. The page has no date, and its success-rate numbers come from one commercial scraping service, so they read more like advertising than measurement [1].

## How to see which one a site uses

You don't need code for this. Open the site in Chrome, press F12, and look in two places.

Go to Application, then Cookies, and pick the site. The cookie names are the giveaway:

| Cookie you see | Likely system |
|---|---|
| `__cf_bm`, `cf_clearance` | Cloudflare |
| `datadome` | DataDome |
| `_abck`, `bm_sz`, `ak_bmsc` | Akamai |
| `_px3`, `_pxhd`, `_pxvid` | PerimeterX / HUMAN |
| `incap_ses_…`, `visid_incap_…`, `reese84` | Imperva |
| `TS01…` | F5 |
| `aws-waf-token` | AWS WAF |

Then open the Network tab, reload, click the first request and look at Response Headers. `cf-ray` points to Cloudflare, `x-datadome` to DataDome, `x-kpsdk-…` to Kasada and `x-amzn-waf-action` to AWS WAF [2].

I checked 16 popular sites this way on December 2, 2026, using a short script that sends one plain request to each. Indeed answered with a Cloudflare block. Etsy and TripAdvisor answered with DataDome blocks. Realtor.com sent a Kasada "too many requests" reply, and IMDb and Booking.com sent an AWS WAF challenge page. Walmart's homepage loaded fine but set cookies from three different systems at once. Big sites often stack them.

One thing caught me out. Booking.com's AWS challenge came back with a "202 Accepted" status, which most tools count as a success. If your scraper exports whatever comes back, you can end up with a spreadsheet full of challenge pages and think the run worked. Spot-check a few rows after every run.

## What to do about it

The overview page closes with a simple decision table [1]. Here is my version of it for someone running ready-made tools:

1. No system detected and you still get blocked: slow down. Fewer requests per minute fixes more problems than any setting.
2. Cloudflare or AWS WAF challenge pages: use a tool that runs a real browser, or one that already handles these sites.
3. PerimeterX "Press & Hold", DataDome sliders, Arkose puzzles: these are built to stop automation at the behavior level. Switching to a faster tool won't help. Look for an official API or a maintained scraper for that site.
4. Akamai or F5 on a login, checkout or booking page: the overview page itself says a scraping service is "almost always the right approach" for F5 [1]. Don't try to build this yourself.

For AWS WAF, the amount of traffic matters more than anything else. Amazon's documentation says the Targeted level challenges a visitor who makes five or more requests in five minutes without a valid token, and flags a token that shows up from more than two different internet addresses within five minutes [3]. Rotating proxies too aggressively can get you flagged faster than staying on one address.

Also check the site's terms of service and whether the data you want is public before going further. The blocking system is there because the site owner asked for it.

## When to use a maintained scraper instead

For social platforms, someone else has usually already done the work. These Apify actors run from a web form and export to CSV, Excel or Google Sheets:

- [Ultimate TikTok Scraper](https://apify.com/novi/tiktok-scraper-ultimate?fpr=7hce1m) collects videos, profiles, hashtags, comments and transcripts from one input form.
- [X.com Twitter API Scraper](https://apify.com/xtdata/twitter-x-scraper?fpr=7hce1m) pulls tweets from searches, profiles and reply threads without X API keys.
- [TikTok Comment Scraper](https://apify.com/xtdata/tiktok-comment-scraper?fpr=7hce1m) exports comments and replies for a list of video URLs.
- [YouTube Transcript API](https://apify.com/novi/youtube-transcript-api?fpr=7hce1m) returns subtitles with timestamps.

You can try them on the free monthly credit of an [Apify](https://apify.com/?fpr=7hce1m) account before scheduling anything.

## References

1. [Web Scraping FYI: Anti-Bot Protections overview](https://webscraping.fyi/overview/anti-bot-protections/)
2. [AWS WAF Developer Guide: CAPTCHA and Challenge action behavior](https://docs.aws.amazon.com/waf/latest/developerguide/waf-captcha-and-challenge-actions.html)
3. [AWS WAF Developer Guide: Bot Control rule group](https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups-bot.html)
