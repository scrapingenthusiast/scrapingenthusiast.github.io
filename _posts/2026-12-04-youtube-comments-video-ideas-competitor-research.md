---
layout: post
title: "Find Your Next Video Ideas in a Competitor's YouTube Comments"
date: 2026-12-04 09:00:00 +0700
permalink: /apify/youtube-comments-video-ideas-competitor-research/
categories: [Social Media, Marketing Analytics]
tags: [YouTube, Apify, Comments, Content Research, Google Sheets, Excel]
author: Scraping Enthusiast
description: "A no-code workflow for creators and marketers: export the comments from a few competitor videos with YouTube Comments Scraper, then use four spreadsheet passes to find the questions and requests viewers keep repeating."
---

Viewers tell creators what they want next all the time. They ask how something works, what tool was used, whether there will be a part two. The catch is that these requests are scattered across thousands of comments on videos that aren't yours, and YouTube only shows you a few dozen at a time.

This guide exports those comments into a spreadsheet with [YouTube Comments Scraper](https://apify.com/novi/youtube-comments-scraper?fpr=7hce1m), then narrows them down to a short list of video ideas. You don't need to code or have a YouTube API key. A spreadsheet's filter and sort buttons are enough.

I tested the workflow on two well-known explainer videos from the 3Blue1Brown channel (the first two chapters of the neural network series). The examples below come from that run.

## Step 1: Pick the videos

Choose 3 to 5 videos that sit close to your own topic:

- your competitors' most-viewed videos on the subject,
- their newest video, which still has an active comment section,
- one video that flopped, if you can find one. The comments often say why.

Copy the links. Any common format works: `youtube.com/watch?v=...`, `youtu.be/...`, Shorts links and live links.

## Step 2: Run the scraper

1. Open the [actor page](https://apify.com/novi/youtube-comments-scraper?fpr=7hce1m) and click **Try for free**.
2. Paste the links into **Video URLs**, one per line.
3. Set **Max comments per video**. 300 is a good start. This counts top-level comments only.
4. Leave **Sort comments by** on **Top comments**. These are the comments YouTube shows first, and they carry most of the likes.
5. Leave **Include replies** off for now.
6. Click **Start**. When the run finishes, open the **Storage** tab and export the dataset as CSV or Excel.

If you'd rather watch the run first, this short walkthrough goes through the same input form and the exported dataset:

<div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;margin:1.5em 0;">
<iframe src="https://www.youtube-nocookie.com/embed/Nifsz9oibdo?rel=0" title="Export YouTube Comments &amp; Replies, No Code | YouTube Comments Scraper" style="position:absolute;top:0;left:0;width:100%;height:100%;border:0;" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

My two-video test with 300 comments each finished in under 20 seconds. If a link points to a private or deleted video, you get one row with an `error` message for it, and the other videos still come through.

## What's in each row

Every comment is one row. The columns that matter for this job:

- `text`: the comment.
- `likeCount`: likes. YouTube rounds big numbers, so 3.1K becomes `3100`.
- `replyCount`: how many people answered it.
- `isHeartedByCreator`: `TRUE` if the channel owner gave it a heart.
- `isPinned`: the comment the creator pinned to the top.
- `videoTitle`: which video it came from, useful when you scrape several.
- `commentUrl`: a link that opens the video with this comment highlighted.

Delete the other columns to keep the sheet readable. Below I'll assume `text` is in column A, `likeCount` in B and `replyCount` in C. Change the letters if your layout differs.

## Step 3: Four passes in the spreadsheet

### Pass 1: sort by likes

Sort by `likeCount`, largest first, and read the top 20. These comments have the most agreement behind them, and they set the tone for everyone who scrolls down. On the 3Blue1Brown videos the top of the list is mostly jokes, which is normal. Skim past them. You're looking for the serious comments that still got hundreds of likes.

### Pass 2: find the questions

Add a helper column:

```
=ISNUMBER(FIND("?", A2))
```

Filter it to `TRUE`, then sort by likes. Use `FIND` here, not `SEARCH`: in Sheets and Excel, `SEARCH` treats `?` as a wildcard and matches almost every row.

In my test, about 50 of the 300 top comments on the gradient descent video contained a question mark. (Two runs a few minutes apart gave 46 and 50, because the "top" list shifts a little between requests.) Some are rhetorical ("how can anyone dislike these videos?"), and the rest are real questions.

### Pass 3: find requests

Requests often have no question mark. Look for phrases like "please", "can you", "next video" or "tutorial on".

Google Sheets:

```
=REGEXMATCH(LOWER(A2), "please|can you|could you|next video|make a video|tutorial on|part 2")
```

Excel:

```
=SUM(--ISNUMBER(SEARCH({"please","can you","could you","next video","make a video","tutorial on","part 2"}, A2)))>0
```

Expect some noise. On the gradient descent video, "Me in part 2: Nevermind..." matched because of "part 2", and it's a joke, not a request. Read each match before you count it.

### Pass 4: see what the creator responds to

Filter `isHeartedByCreator` to `TRUE`. These are the comments the channel owner noticed and liked. Look for questions among them that the video itself doesn't answer: the creator saw the question and still hasn't covered it, so you can.

To also catch comments the creator replied to, rerun the scraper with **Include replies** on, then filter for rows where `type` is `reply` and `authorIsChannelOwner` is `TRUE`. The `parentCommentId` column tells you which comment each reply answers.

## Step 4: Turn the matches into an idea list

Put the questions and requests from all videos into one tab and group them by hand. Paraphrase each into a working title and count how often it comes up.

The strongest signal is a question that repeats across videos. In my test, the same question showed up under both videos in different words:

- "How do you do your amazing graphics? What kind of software do you use?" (39 likes, gradient descent video)
- "What software / workflow do you use for your presentations / animations?" (40 likes, chapter 1)

Viewers want a "how I make these videos" episode, and the channel hasn't made one in this series. Another comment asked for an explanation of training sets versus test sets, a natural beginner follow-up to the series.

Rank your list by three things: how many times an idea appears, how many likes those comments have together, and whether the creator has already covered it. Skip the ideas they've covered unless you can do them much better.

If you also want to know what the video actually said about a topic before you plan a response, [YouTube Transcript API](https://apify.com/novi/youtube-transcript-api?fpr=7hce1m) exports the timestamped transcript. A question asked under a video that already answers it at minute 7 means the explanation didn't land, which is an idea too.

## What it costs

You pay per comment you get. The actor page lists $0.30 per 1,000 comments on the Free plan, and each reply counts as a comment. Five videos at 300 comments each is 1,500 comments, about $0.45. Rows for unavailable videos are free. The Apify Free plan includes a monthly credit that covers this kind of project several times over. Prices were checked on 3 December 2026, so look at the actor's pricing tab for the current numbers.

## Things to keep in mind

- Top comments lean older. On a nine-year-old video in a later test, 268 of the top 500 comments were posted years ago. If you care about what viewers ask today, switch **Sort comments by** to **Newest first**.
- You won't get every comment. The total YouTube shows includes replies and comments it holds for review. A scraped list is a sample, so treat counts as rough.
- Comments contain personal data. Usernames and avatars come with each row. Use them for research and keep them out of anything you publish.

## Wrap-up

A few hundred comments from the right videos give you a list of questions viewers are already asking, ranked by how many people agree. Run [YouTube Comments Scraper](https://apify.com/novi/youtube-comments-scraper?fpr=7hce1m) on three competitor videos this week and see how many ideas repeat.

If you work on TikTok too, the same spreadsheet passes work on TikTok comments. See [Find What Customers Ask in TikTok Comments](/apify/tiktok-comments-customer-questions-spreadsheet/).
