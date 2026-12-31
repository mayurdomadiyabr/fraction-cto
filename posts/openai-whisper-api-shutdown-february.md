---
title: OpenAI shuts off the Whisper API on Feb 26. Check your captions
slug: openai-whisper-api-shutdown-february
date: '2026-12-31T03:14:21.756Z'
category: Vendors
excerpt: >-
  Plain transcripts move easily. Subtitles, speaker labels and translation do
  not. Work out which group you are in now.
description: >-
  OpenAI retires whisper-1 on February 26, 2027. What replaces it, what has no
  direct replacement, and an eight-week plan.
author: The founder of Fraction
readTime: 7
draft: false
---

OpenAI will switch off `whisper-1`, its hosted speech-to-text model, on February 26, 2027. The `gpt-4o-transcribe` family and the audio translation endpoint go on the same day. If your product only turns a recording into plain text, moving is a small job. If it shows subtitles, highlights words as they are spoken, labels who said what, or translates uploaded recordings into English, the recommended replacement does not cover it, and you need to choose a different route in January.

This catches people because transcription is seldom the product. It is a feature that somebody added two years ago, and it has worked ever since.

## What stops and when

These dates come from [OpenAI's deprecations page](https://developers.openai.com/api/docs/deprecations), read on December 31, 2026.

| What | Shuts down | OpenAI's suggested replacement |
|---|---|---|
| `whisper-1` | Feb 26, 2027 | `gpt-transcribe` or `gpt-live-transcribe` |
| `gpt-4o-transcribe`, `gpt-4o-mini-transcribe` | Feb 26, 2027 | same |
| `gpt-4o-transcribe-diarize` (speaker labels) | Feb 26, 2027 | same |
| `/v1/audio/translations` | Feb 26, 2027 | `/v1/realtime/translations` |
| `gpt-4o-mini-transcribe-2025-03-20` | Jan 20, 2027 | a version that itself ends on Feb 26 |

If your product also talks, look at the same page today. The text-to-speech models `tts-1`, `tts-1-hd` and `gpt-4o-mini-tts` stop on January 6, and OpenAI says that the replacement does not run on the old speech endpoint.

One thing that is not going away: Whisper, the open source model. The hosted service and the free software share a name. The [open source version](https://github.com/openai/whisper) is under the MIT licence and runs on your own machines, so a February date on OpenAI's servers does not touch it.

## Which group are you in?

Ask your engineer or agency one question: "What do we do with the transcript after we get it?"

### Plain text only

Voice notes, meeting summaries, searchable call logs. You send a file and get words back. `gpt-transcribe` is meant for this, on the same `/v1/audio/transcriptions` address, and it accepts the same 25 MB file size.

It is still not a matter of changing one name. According to [the API reference](https://developers.openai.com/api/reference/resources/audio/subresources/transcriptions/methods/create), the new model returns `json`, while `whisper-1` could also return plain text and subtitle files. The language setting changes as well: it is now a list called `languages`, not a single `language`. Code that expects the old shape will fail or, worse, save something odd.

### Subtitles or word timing

This is where people get stuck. Subtitle files and word-by-word timing were offered by `whisper-1`. OpenAI's [speech-to-text guide](https://developers.openai.com/api/docs/guides/speech-to-text) says that the timing parameter is supported only for `whisper-1`, and the new file model does not offer the detailed format that carried it. I found no replacement from OpenAI for this in its documentation.

You are in this group if you have captions on video, a player that jumps to a sentence when it is clicked, or a transcript with times beside each line.

### Who said what

Speaker labels came from `gpt-4o-transcribe-diarize`. It closes on the same day, and the documentation lists no other OpenAI transcription model that labels speakers. Sales call tools, interview tools and medical note products often depend on this.

### Translating recordings into English

The old endpoint took a finished file and returned English text. The suggested replacement is a live service: your software opens a session and streams audio to it. That is a different kind of build. For uploaded files, transcribing first and then translating the text with an ordinary language model may be simpler. That is my suggestion and not OpenAI's, so test the quality on your own recordings.

## Your four routes

**1. Move to `gpt-transcribe`.** Right for plain text. A small change plus testing.

**2. Run open source Whisper yourself.** It writes subtitle files, can translate into English, and has word timing, which the project labels experimental. The software is free. The servers, the queue and the person who looks after them are not. It suits teams that already run their own machines or cannot send audio to a third party.

**3. Use a specialist transcription company.** Several sell timing and speaker labels as standard features. You get a new vendor, a new contract and a new place where your customers' voices are stored. If enterprise customers have a list of your subprocessors, you probably owe them [notice of the change](/post-vendor-subprocessor-change-notice), often 30 days. Count backwards from February 26 and that notice has to leave in late January.

**4. Drop the feature.** Check how many customers used it in the last 90 days. If the answer is four, a polite email may be the best engineering decision available.

## What happens to the bill

From [OpenAI's pricing page](https://developers.openai.com/api/docs/pricing), as estimated cost per minute of audio:

| Model | Per minute |
|---|---|
| Whisper | $0.006 |
| `gpt-4o-transcribe` | $0.006 |
| `gpt-4o-mini-transcribe` | $0.003 |
| `gpt-transcribe` | $0.0045 |
| `gpt-live-transcribe` | $0.017 |

Suppose you process 100,000 minutes a month. Whisper costs about $600 and the new file model about $450. Coming from the mini model, you go from $300 to $450. If somebody picks the live model for recordings that are already finished, because it was listed first, you pay about $1,700 for no benefit. Ask which one was chosen, and why.

## A plan for the next eight weeks

**This week: find the callers.** Search the code for `whisper-1`, `transcribe` and `audio/translations`. Then look beyond the code: automation tools, a support bot, a script on an old server, an agency's account that uses its own key. The usage page in your OpenAI account shows which models were called, and that catches what a search misses.

**By January 10: put each use into a group** from the list above, and choose a route for each. Different features can go different ways.

**By January 24: compare on your own audio.** Take 30 real recordings that you have permission to use, including the bad ones: accents, background noise, two people talking at once, product names. Run old and new side by side. Look at names and numbers first, because a transcript that reads smoothly with a wrong amount in it is the expensive kind of mistake. This is a small version of [checking an AI feature before you ship it](/post-ai-feature-evals).

**By February 7: switch a small share of traffic,** keep the old path ready, and watch failures and support messages.

**By February 14: everything moved.** That leaves 12 days for surprises. Do not plan to finish on the 25th.

After this date you cannot get the old results back to compare with. If you will ever need to show that quality did not fall, save the side-by-side test now.

## Do not hard-wire the next one

This model will be retired as well one day. Two inexpensive habits help. Keep the model name in a setting and in one place in the code. And store transcripts in your own format, with text, times and speakers as separate fields, instead of saving whatever a provider returned. Then the next change affects one file and not your whole history. More on this in [the AI model your product runs on will be retired](/post-ai-model-deprecation-risk).

Give one named person the job of reading provider deprecation pages each month. OpenAI announced this change on August 26, six months ahead. The notice was there. For many small teams, nobody's job was to see it.

If your transcription feature falls into one of the difficult groups and you are not sure which route fits, [book a call](/book-a-call). If you suspect there are other dated dependencies in the product, a [technical teardown](/teardown) will list them.

## FAQ

### Will our existing transcripts disappear?

No. Text that you have saved in your own database stays there. Only new requests to the retired models fail.

### What will customers see on February 26 if we do nothing?

Calls to the retired models will return errors. Whether customers see a message, an endless spinner or an empty transcript depends on how your product handles a failed request. Test that now, since it also tells you what happens during an ordinary outage.

### We use Whisper through another company. Are we affected?

Ask them. If they run the open source model on their own servers, no. If they pass your audio to OpenAI, they have to move, and you want to know when and whether their output format changes.

### Is self-hosting Whisper cheaper?

At low volume, usually not, once you count somebody's time. It begins to make sense with large and steady volume, or when the audio is not allowed to leave your systems. Get a quote for the running costs and the upkeep before deciding.
