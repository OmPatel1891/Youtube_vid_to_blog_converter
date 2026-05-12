# YouTube → Blog Post Converter

Paste a YouTube URL, get a clean Markdown blog post. Built with Groq (free tier) + LLaMA 3.3 70B.

![Python](https://img.shields.io/badge/Python-3.8+-blue) ![Groq](https://img.shields.io/badge/LLM-Groq%20%2F%20LLaMA%203.3-orange) ![License](https://img.shields.io/badge/License-MIT-green)

---

## What it does

Extracts the transcript from any YouTube video and converts it into a structured blog post using an LLM — complete with an intro, section headers, and a key takeaways section. Output is saved as a `.md` file ready to publish.

```
YouTube URL → Transcript → LLM → Markdown Blog Post
```

## Demo

**Input:** https://www.youtube.com/watch?v=VMj-3S1tku0 (Karpathy — Neural Networks: Zero to Hero)

**Output:**
```markdown
# Understanding Neural Network Training with Micrograd

Neural networks are a crucial part of modern deep learning...

## What is Micrograd?
...

## Key Takeaways
- Micrograd is a scalar-valued autograd engine...
```

---

## Setup

**1. Clone the repo**
```bash
git clone https://github.com/YOUR_USERNAME/youtube-to-blog
cd youtube-to-blog
```

**2. Create a virtual environment**
```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# Mac/Linux
source .venv/bin/activate
```

**3. Install dependencies**
```bash
pip install youtube-transcript-api groq
```

**4. Get a free Groq API key**

Sign up at [console.groq.com](https://console.groq.com) — no credit card required.

**5. Run the notebook**

Open `youtube_to_blog.ipynb` in Jupyter or VS Code. When prompted, paste your Groq API key. Or set it as an environment variable to skip the prompt:

```bash
# Windows
set GROQ_API_KEY=your_key_here

# Mac/Linux
export GROQ_API_KEY=your_key_here
```

---

## Usage

Run all cells in order. To convert a different video, change the URL in the last cell:

```python
result = youtube_to_blog("https://www.youtube.com/watch?v=YOUR_VIDEO_ID")
```

Output is saved to `output/<blog-title-slug>.md`.

---

## Limitations

- Transcripts must be available on the video (auto-generated or manual). Music videos, some non-English videos, and private videos won't work.
- Currently truncates transcripts to ~15k characters due to Groq free tier limits. For longer videos, only the first portion is summarized.

## Roadmap

- [ ] Chunk long transcripts and summarize each section (map-reduce)
- [ ] Streamlit UI for non-technical users
- [ ] Tone selector — `technical`, `beginner-friendly`, `newsletter`
- [ ] Auto-generate SEO metadata (title tag, description, tags)
- [ ] One-click publish to Ghost or Notion

---

## Tech Stack

| Component | Tool |
|---|---|
| Transcript extraction | `youtube-transcript-api` |
| LLM | LLaMA 3.3 70B via Groq |
| Output format | Markdown |

---

## License

MIT
