---
title: 'Video in your product: store it on S3 or buy a video API?'
slug: in-app-video-build-or-buy
date: '2026-12-02T03:00:58.216Z'
category: Decisions
excerpt: >-
  Storing a video is easy. Playing it well everywhere is not. When plain storage
  works, when to buy a video API, and when to build.
description: >-
  Adding video to your product? When plain storage is enough, when a video API
  or managed cloud pipeline wins, and how to keep an exit open.
author: The founder of Fraction
readTime: 6
draft: false
---

Your product needs video. Maybe users upload walkthroughs, coaches post lessons, or sellers add product clips. An engineer says "we already have S3, we just store the file and play it". Another says "use a video API". Both are partly right, and the wrong pick costs months.

The short answer: if video is a supporting feature, buy a video API or use your cloud's managed video pipeline. If users only upload short clips that a few people watch, plain storage plus a player can be enough for a while. Build your own pipeline only when video is the product and your volume makes the vendor bill a top-three cost line.

## Why "just put it in S3" stops working

Storing a video file is easy. Playing it well for everyone is the hard part, and it hides in four places.

### Formats

Users upload whatever their phone or editor produced. Different codecs, frame rates, rotations and sizes. Some will not play in some browsers. Somebody has to convert every upload into formats that play everywhere. That step is called transcoding, and it is CPU-heavy and slow.

### Adaptive streaming

A single large file plays fine on office Wi-Fi and stalls on a train. Real video products cut each video into short segments at several quality levels and let the player switch as the connection changes. That is adaptive bitrate streaming, usually HLS. Apple's [HLS authoring specification](https://developer.apple.com/documentation/http-live-streaming/hls-authoring-specification-for-apple-devices) lists a full ladder of recommended renditions and tells you to tune it to your content. Nobody gets that right on the first try.

### Delivery cost

Video is heavy. Every view sends megabytes out of your cloud, and outbound data transfer is billed. A file served straight from a storage bucket with no CDN in front is the most expensive way to deliver it, and the slowest for users far from your region.

### Everything around playback

Thumbnails, captions, signed URLs so paid content is not shared, deleting renditions when a user deletes a video, and handling uploads that fail halfway. Each one is small. Together they are a part-time job. We covered the upload half in [file uploads: build or buy](/post-file-uploads-build-or-buy).

## The three real options

| Option | What you do | Good when | Watch out for |
|---|---|---|---|
| Storage plus a player | Store the upload, play the original file | Short clips, low views, controlled formats | Playback failures, stalling on slow networks, rising egress |
| Managed cloud pipeline | Your cloud's transcoding service plus its CDN | You have cloud skills and want control | You still build the job glue, status tracking and cleanup |
| Video API | Upload to a vendor, get back a playback ID | Video supports the product, small team | Per-minute pricing, lock-in to their player and IDs |

### Storage plus a player

This is fine for an MVP where users record short clips on modern phones and the audience is small, such as an internal review tool. Put a CDN in front from day one. Put a hard limit on upload length and size. Expect to move off it once views grow or support tickets say "video will not play".

### Managed cloud pipeline

AWS, Google Cloud and Azure all sell transcoding and CDN services. You pay per minute of output and per gigabyte delivered, and you keep your files in your own account. The catch is the glue: a job queue, webhooks when transcoding finishes, retries, a status field in your database, and cleanup. Budget an engineer for two to four weeks to make it solid, as a rule of thumb, plus ongoing care.

### Video API

Vendors in this space take an upload, transcode it, store the renditions, serve them over a CDN, and hand you a player and an ID. Most charge by minutes encoded, stored and streamed. A competent engineer can usually ship working video in days. You are paying them to own every problem in the section above.

## How to choose

Ask four questions in this order.

1. **Is video the product, or a feature of it?** A course platform or a video-review tool lives on playback quality. A CRM that lets reps attach a clip does not. Features should be bought.
2. **How many minutes get watched per month, roughly?** Estimate uploads times average length times views per video. Put that number into the vendor's pricing page and into your cloud's pricing calculator. Do this before deciding, not after.
3. **Who will own it?** If nobody on the team has shipped video before, the managed pipeline will take longer than they think. A vendor turns an unknown into a line item.
4. **What does leaving look like?** Keep the original uploads in storage you control, even if a vendor serves playback. Then moving later means re-transcoding, not asking users to upload again.

### A worked example

This is an illustrative composite, not a single client.

A seed-stage coaching marketplace let coaches upload lesson videos. The first version stored originals in a bucket and played them directly. Within months, support tickets about videos that would not play on certain phones were a steady share of the queue, and the egress line on the cloud bill had grown faster than revenue.

The team priced two paths. Building a managed pipeline on their cloud was cheaper per minute but needed an engineer for about a month plus ongoing ownership, and they had two engineers. A video API cost more per minute at their volume but shipped in a week. They chose the API, kept every original in their own bucket, and wrote down the monthly minutes at which they would re-run the math. That is the decision we usually recommend: buy now, keep the exit open, and set the trigger to revisit.

## The cost question founders skip

Founders compare the vendor's per-minute price with "free, because we have S3". That compares a bill with a guess. The honest comparison is the vendor bill against your cloud's transcoding and delivery costs, plus the engineering weeks, plus the cost of a playback bug in front of paying users. We walk through this kind of math in [self-host or managed](/post-self-host-or-managed).

The opposite mistake also happens. A team on a video API grows until video is most of their infrastructure spend, and nobody re-checks. Once a vendor line is in your top three costs, it is worth pricing the managed pipeline again.

If you are about to commit to a video approach and want a second opinion on the numbers, that fits a [technical teardown](/teardown). Our [pricing](/pricing) page shows how that kind of review is scoped, or you can [book a call](/book-a-call).

## FAQ

### Can we just serve the original video file from storage?

For short clips with a small audience, yes, with a CDN in front. Expect playback problems on some devices and slow networks, and rising transfer costs as views grow.

### What is transcoding and why does it matter?

It converts each upload into standard formats and several quality levels. Without it, some videos will not play on some devices, and slow connections stall instead of dropping quality.

### When does building our own pipeline make sense?

When video is the core product, you have engineers who have run media pipelines, and the vendor bill is one of your largest costs. Before that, buying is usually cheaper once engineering time is counted.

### How do we avoid lock-in with a video API?

Keep every original upload in storage you control, store the vendor's IDs alongside your own, and avoid building features that only work in their player.
