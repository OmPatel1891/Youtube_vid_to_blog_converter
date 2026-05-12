# YouTube → Blog Post Converter

Most good YouTube videos — lectures, talks, tutorials — contain genuinely useful knowledge that's locked behind a 2-hour watch time. This project unlocks that. Paste a YouTube URL, get a clean, structured blog post in seconds.

---

## The Problem

Video is a terrible format for reference material. You can't skim it, search it, or share a specific insight from it. But a huge amount of the best technical content — conference talks, university lectures, expert interviews — only exists as video. This tool bridges that gap.

## How It Works

The pipeline has three stages.

**Transcript Extraction**
YouTube auto-generates transcripts for most videos. The tool fetches this raw transcript — a stream of timestamped text — and cleans it into a single readable string, stripping timestamps and filler artifacts.

**Prompt Engineering**
The transcript is passed to an LLM with a carefully designed prompt that instructs it to act as a technical writer. The prompt specifies structure (intro, sections, takeaways), tone (professional but conversational), and constraints (no filler phrases, no timestamps, Markdown output). The transcript is passed inside XML-style delimiters — a best practice for separating instructions from data in LLM prompts.

**Blog Post Generation**
The LLM returns a fully structured Markdown blog post with a title, section headers, and a key takeaways section. The output is saved as a `.md` file ready to publish anywhere — Ghost, Notion, Substack, or a personal site.

## What I Learned

- How to design prompts that produce consistent, structured output rather than freeform text
- The difference between system prompts (persona and behavior) and user prompts (task and data) in chat-based LLM APIs
- Why input delimiting matters when mixing instructions and large data payloads in a single prompt
- Practical constraints of free-tier LLM APIs — context window limits, rate limits, and how to work around them
- The map-reduce summarization pattern for handling documents longer than a model's context window

## Tech Stack

- Transcript extraction via `youtube-transcript-api`
- LLaMA 3.3 70B served via Groq (free tier)
- Output in Markdown

## What's Next

The current version truncates long transcripts to fit within API limits, which means it only captures part of a long video. The next version will implement map-reduce summarization — splitting the transcript into chunks, summarizing each independently, then synthesizing them into a final cohesive post. This is a standard pattern for handling long documents with LLMs.

Beyond that: a simple web UI so anyone can use it without touching a notebook, and a tone selector so the same video can be converted into a technical deep-dive or a beginner-friendly explainer depending on the audience.

---

*Part of a series of projects I'm building while learning AI engineering.*
