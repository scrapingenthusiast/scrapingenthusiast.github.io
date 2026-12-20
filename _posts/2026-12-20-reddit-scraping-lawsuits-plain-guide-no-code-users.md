---
layout: post
title: "Google Dropped Its SerpApi Lawsuit, Reddit Didn't: A Plain Guide for People Who Use Scraping Tools"
date: 2026-12-20 10:00:00 +0700
permalink: /web-scraping/reddit-scraping-lawsuits-plain-guide-no-code-users/
categories: [Web Scraping, Industry News, Legal]
tags: [Reddit, Google, SerpApi, Oxylabs, Lawsuits, DMCA, Terms of Service, No-Code]
author: Scraping Enthusiast
description: "Google withdrew its scraping lawsuit against SerpApi on 17 December 2026. Two weeks earlier a New York judge let Reddit keep suing Oxylabs. Why the two cases went different ways, and a checklist for marketers and analysts."
---

Two scraping lawsuits moved in opposite directions this month. On 2 December, a judge in New York ruled that Reddit can keep suing the scraping company Oxylabs over Google results that contain Reddit posts. On 17 December, Google gave up its own case in California against SerpApi, one of the other companies Reddit is suing.

If you use a scraping tool for market research, lead lists or social listening, the gap between those two outcomes tells you something about where the legal risk sits. This is a plain-language summary and not legal advice. If your business depends on scraped data, talk to a lawyer in your country.

## Google's case: filed, dismissed twice, then withdrawn

SerpApi sells Google search results through an API. Google sued it on 19 December 2025, saying SerpApi got around SearchGuard, the system Google uses to keep automated traffic off its results pages.

| Date | What happened |
|---|---|
| 20 July 2026 | Chief Judge Yvonne Gonzalez Rogers dismisses the first complaint, partly with permission to try again |
| 10 August | Google files a new version, leaning on its content licence with Reddit |
| 9 November | The judge dismisses that one too, with one more chance to fix it |
| 10 December | Google files a third version |
| 17 December | Google withdraws the whole lawsuit |

The withdrawal is "without prejudice", which means Google can sue again over the same claims. A Google spokesperson told Search Engine Roundtable the company is "keeping our legal options open as other similar cases continue to move forward in this area." SerpApi's founder, Julien Khaleghy, said Google sued "to intimidate a smaller competitor, and when it came time to defend its claims, it walked away."

No court decided that scraping Google is legal. The judge ruled on what Google had written in its complaint, and the case ended before anyone tested the facts.

## Reddit's case: still going

Reddit sued SerpApi, Oxylabs, AWMProxy and Perplexity in New York in October 2025. It says they got past Google's defences to collect search results containing Reddit content. Its complaint puts SerpApi alone at 784 million results pages in six days of July 2025.

Oxylabs, a proxy and scraping company based in Lithuania, argued that the US law shouldn't reach what it does. On 2 December Judge Paul Engelmayer disagreed. He found that Reddit had described enough activity connected to the United States, and enough detail to infer that Oxylabs did the scraping itself and didn't only supply customers who did.

It wasn't a clean win for Reddit. The judge kept its two main claims, for getting around Google's defences and for selling technology that does. He threw out a second DMCA theory along with the unfair competition and unjust enrichment claims. That matches what he had already decided for the other defendants.

SerpApi says it is still defending its part of the case and has filed counterclaims. Nobody has been found liable.

## Why one case stalled and the other didn't

Both lawsuits use the same law. Section 1201 of the US DMCA makes it illegal to get around a technical measure that controls access to copyrighted work. The measure has to be there with the copyright owner's authority, and that requirement is where Google got stuck.

Google doesn't own most of what appears in its results. The California judge wanted facts showing that the owners had authorised SearchGuard to protect their work, and that SerpApi had scraped that particular work. She found neither in the November version.

Reddit's complaint was written differently. It described posts as creative contributions from users, and it said Reddit's user agreement gives it a licence to that content and tells users it can protect it. The New York court accepted that as enough to continue.

So blocking bots isn't automatically protected by copyright law. A site that can point to its own content behind the block is in a stronger position than one that shows other people's.

## Other arguments that have struggled

Lawyers Ari Feinstein and Cassidy McCleary at Knobbe Martens reviewed this year's scraping cases on 8 December. Two of their points matter if you aren't a lawyer.

Terms you never saw are hard to enforce. A link to the terms at the bottom of a page generally doesn't bind you unless you knew about them. Ticking "I agree" or signing up for an account generally does.

Breaking a site's terms isn't hacking by itself under the US computer fraud law. Carrying on after a cease-and-desist letter is a different matter and can create liability.

When a section 1201 claim does succeed, damages run from $200 to $2,500 per act, according to the same review. Multiply that by millions of requests and it's clear why these cases are aimed at companies selling data in bulk.

## A checklist before your next project

Most marketers and analysts collect public posts, profiles or product listings for their own research. Nothing that happened in December changes the rules for that. These questions are still worth five minutes:

- Are you logged in? If so, you almost certainly accepted the site's terms, and scraping carries more risk than collecting what a logged-out visitor sees.
- Are you getting past a login wall, a paywall or a block that was put there to stop you? That is the conduct these lawsuits are about.
- Has the site asked you to stop? If you get a cease-and-desist letter, stop and get advice.
- Is there an official route? Reddit, X and TikTok all sell or license data in some form. For a large commercial project, price that option first.
- Does the data identify people? In the EU and UK, privacy law covers public posts too. Collect only the fields you need and decide when you'll delete them.
- Do you know what your tool does? With a hosted scraper the provider sends the requests, but you choose what to collect and how to use it. Read its documentation and write down why you need the data.

If search results are part of your workflow, add one more: find out where your SEO or rank-tracking tool gets its data. SerpApi also reports that since 16 December Google asks signed-out desktop users to sign in before showing results past page three, so tools may return fewer results whatever the courts decide.

For social data, look for tools that work with public posts and profiles and never ask for your account login. [X.com Twitter API Scraper](https://apify.com/xtdata/twitter-x-scraper?fpr=7hce1m) and [Ultimate TikTok Scraper](https://apify.com/novi/tiktok-scraper-ultimate?fpr=7hce1m) on Apify are two examples. That keeps your account out of it, but you're still responsible for what you do with the data.

## What to watch next

Reddit v. SerpApi is now the one to follow. It could still end in a settlement, or with a ruling on whether beating a search engine's bot defences breaks the DMCA when the content belongs to another site. Google can also come back with a new complaint.

## Sources

1. [Search Engine Roundtable: Google abruptly drops lawsuit against SerpApi (18 December 2026)](https://www.seroundtable.com/google-drops-lawsuit-against-serpapi-42792.html)
2. [SerpApi: Google abruptly walked away (18 December 2026)](https://serpapi.com/blog/google-v-serpapi-google-drops-its-lawsuit/), written by a party to both cases
3. [PPC Land: Google faces 21-day deadline to save its DMCA case against SerpApi (November 2026)](https://ppc.land/google-faces-21-day-deadline-to-save-its-dmca-case-against-serpapi/)
4. [All About Lawyer: court lets DMCA claims against Oxylabs proceed (4 December 2026)](https://allaboutlawyer.com/reddit-ai-scraping-lawsuit/)
5. [Chat GPT Is Eating the World: Judge Engelmayer on Oxylabs and section 1201(a)(1) (3 December 2026)](https://chatgptiseatingtheworld.com/2026/12/03/judge-engelmayer-finds-sufficient-alleged-domestic-activity-of-lithuanian-company-oxylabs-for-1201a1-claim/)
6. [JD Supra / Knobbe Martens: Scrape and Punishment (8 December 2026)](https://www.jdsupra.com/legalnews/scrape-and-punishment-pleading-contract-7324707/)
