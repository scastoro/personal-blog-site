---
title: 'Building Session Scribe: Turning D&D Recordings Into Recaps I Can Check'
description: 'How I built a local app that transcribes our D&D sessions, and why a recap I could check mattered more than one that sounded right.'
pubDate: 2026-12-15T12:00:00-06:00
author: 'Sal Castoro'
tags: ['Personal Projects', 'D&D', 'Transcription', 'AI Agents']
draft: false
featured: false
twitterCard: 'summary_large_image'
---

Recording a D&D session is easy compared with remembering what happened in it.

My group plays over Discord, usually with about six people and sessions lasting four to six hours. A recording preserves the evening, including the rules discussions, interruptions, jokes, abandoned plans, and conversations about entirely different games.

I wanted a useful account of our adventure before the next session. Who did what? What did we learn? Where did we leave off?

That became Session Scribe, a local web app that transcribes recordings, lets me review the dialogue, and generates recaps with links back to the source audio. I built it with help from Codex and Claude, first on Windows and then in WSL.

Getting a transcript onto a screen happened fairly quickly. Getting a recap I could trust took much longer.

![Session Scribe's recap view, showing an overview, a detailed event, and timestamped evidence links.](../../assets/images/session-scribe-recap-evidence.jpg)

*The current recap view, with links back to the transcript. This scripted demo uses invented dialogue; it illustrates the interface rather than model accuracy.*

## Building Around the PC I Already Had

My Windows PC has an RTX 5070 Ti with 16 GB of video memory. That made local transcription worth trying before paying to process hours of audio.

The app uses React and TypeScript, a Node.js backend, and SQLite. FFmpeg prepares the recordings, and Python workers run faster-whisper for transcription. For mixed recordings, a separate model tries to distinguish the voices.

I originally tried both local Ollama and hosted OpenAI models for recaps. In an October 4 comparison, the local Qwen3 8B model got two of four key events right; OpenAI got all four. I removed local recaps on November 16. Recaps now always use OpenAI, while transcription still runs on my GPU. Only the text goes to the hosted model, but that still means the transcript leaves my computer.

One early test processed a recording just over three hours long in about 37 minutes, including audio preparation, speaker separation, and transcription. That showed the PC could handle the workload. It didn't tell me how accurately every word or speaker had been recognized.

Long recordings also made saved progress essential. Completed chunks and recap steps can be reused after a failure. When two recordings became one six-hour-and-49-minute session, timestamps still needed to play the correct position in each original file. Recovery and playback quickly became as valuable as generation.

## The Recap Finished. It Still Failed.

D&D dialogue is awkward material for a summary. The DM speaks as several characters. A player announces an attack, changes targets, rolls, asks a rules question, and eventually gets an outcome. Saying someone *might* do something is different from saying they did it.

The first full local recap produced 48 claims. Forty-three were filed under “Where play stopped,” and the citations reached only into the first 58 minutes of the three-hour recording.

The processing completed. The interface worked. The links pointed to real passages. The recap still failed at its purpose.

Later results exposed a subtler problem: a statement could cite a passage containing “12 HP” without that passage establishing who recovered those hit points or which ability they used.

I had to distinguish a valid citation from evidence that supported the whole statement. Checking that an ID exists is straightforward. Deciding whether the dialogue establishes an action, its actor, and its outcome takes more judgment.

That distinction changed how I evaluated the project. A successful request and a convincing paragraph were no longer enough.

## When More Checking Made Things Worse

Codex helped assess the failures and develop a more disciplined comparison process. It found real defects, including truncated context and discarded details.

But I also felt we were going in circles.

The pipeline accumulated stages for classification, extraction, verification, repair, and reconciliation. Each sounded useful. Together, they created more places to lose a fact or produce another review task.

On October 11, I reviewed a ten-minute combat excerpt and confirmed the displayed transcript and summary without corrections. That gave us a baseline, limited to that sample.

The next comparison checked more elaborate outputs against six confirmed statements containing fifteen required details. One hosted model retained six of those details; another retained five. A later repair did worse. The software tests passed while the generated recaps dropped things I had already confirmed.

The review interface added friction too. One experimental draft had 58 distinct source-warning groups for that ten-minute sample. Some concerned uncertain speaker labels rather than a demonstrated mistake in the recap.

I wanted help finding errors. Working through a growing list of warnings was becoming another project.

## Asking Another Agent to Review the Plan

I brought the repository, experiment reports, and Codex history to Claude for a second look.

Its most useful contribution was questioning the direction. We had a simple draft I had reviewed successfully, yet we were spending days making more complicated versions recover the same details.

I asked Claude to restore the compact approach as the default and prepare a capped full-session run.

The simpler route sends short speaker-turn lines with IDs that map back to the original passages. It extracts events from larger transcript windows, checks their evidence in batches, and writes an overview from the retained details. I removed the older multi-stage route on November 16. I hadn't used it since the compact approach became the default.

![The transcript after following the recap's 00:13 evidence link, with the supporting dialogue highlighted.](../../assets/images/session-scribe-transcript-source.jpg)

*Following a citation highlights the supporting turn and starts audio playback. This capture uses the same invented dialogue and generated speech.*

The first full compact run on the six-hour-and-49-minute session took about twelve and a half minutes, with an estimated API cost of $1.44 from reported usage. A later overview refresh added about two cents, reusing saved responses.

Those figures describe these particular runs, and the results were still drafts. But I finally had a full-session recap to read before the next game, instead of another proposed improvement to the same short test.

## Fixing the Input Helped Too

For the October 18 game, we used Craig to record separate Discord participant tracks, with an OBS mix as a backup. Session Scribe imported five files, most about four hours and sixteen minutes long, and associated them with their players.

With a mixed recording, the software has to guess which voice belongs to whom. With a participant track, I can assign its owner directly. The DM can still speak as several NPCs, and names can still be transcribed incorrectly, but one substantial source of uncertainty is removed.

There is a tradeoff: those five tracks amount to roughly 21 hours of audio to transcribe.

The recap run also hit output-limit problems. Smaller verification batches and splitting failed batches helped it finish, while saved steps avoided repeating completed work.

The final draft contained 105 detailed claims and six overview paragraphs. Passing the model's evidence check didn't make them independently verified, but it gave me a substantial account to work with. I then asked for a version in our Notion campaign space, with campaign spellings corrected.

That was much closer to what I had wanted from the beginning.

## Building With AI, Checking Against the Game

Codex and Claude helped with planning, implementation, debugging, and reviewing each other's work. The strongest checks still came from the recording and the draft I had listened through myself.

Session Scribe preserves original transcript text, corrections, citations, and drafts. Changes to the source make earlier recaps stale, and acceptance into campaign history is a separate action. By mid-November, I had accepted the final recaps for both full sessions (the combined October 3 session and the October 18 game) into campaign history.

I haven't demonstrated a reliable “fix any full-session recap in under ten minutes” workflow. Speaker uncertainty, campaign vocabulary, duplicated details, and review effort remain work to do.

But I have a working path from a long Discord recording to a searchable transcript and a recap I can use before the next game.

I started by asking an AI to summarize D&D. The feature I value most now is being able to click a statement and hear the conversation behind it.
