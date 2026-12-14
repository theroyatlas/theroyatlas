## Hi, I'm Roy Wang

I build and test LLM agents: the model proposes, deterministic code validates, and every outcome can be traced back to its cause.
Applied AI engineer based in Taipei (UTC+8), open to remote work. Current focus: agent testing and evaluation.

### Featured work

**[VIRAL — one whisper, a living town](https://github.com/theroyatlas/viral-town)** · [live demo](https://viral-town.vercel.app) (no API key needed: press 📼 Recorded runs)\
Whisper one sentence to a resident and watch a town react. Gemma 4 31B on AMD decides how each resident reacts; a deterministic engine validates every action and records why it happened.\
Two-person hackathon team: I did the AI agent testing and iteration; my teammate did the competition materials, interface and visual design; we shared the concept and gameplay.
- 157 tests that need no model calls: validators, engine invariants, moderation, the API guard, and model failures replayed with a scripted fake model.
- A/B on 24 first reactions: the model's reaction matched the sentence's meaning 21/24 times vs 11/24 for a keyword-rule baseline; commands like "cancel the festival now!" were obeyed 0 times.
- Two tuning waves raised dramatic stories that reach a public moment from about 33% to 10 of 16.
- Median platform-reported cost: US$0.0013 per story across 92 full stories.

**[Market Sentiment × TAIEX](https://github.com/theroyatlas/ptt-sentiment-stock-analysis)**\
A three-person NTNU event study of PTT Stock sentiment around the April 2025 US tariff shock. I did the crawling, BERT training, coding and statistical analysis.
- Fine-tuned multilingual BERT on PTT Stock comments: 3,878 posts and 408,435 comments from 27 Mar to 16 Apr 2025.
- I re-checked our thesis and published an [ERRATA](https://github.com/theroyatlas/ptt-sentiment-stock-analysis/blob/main/ERRATA.md): the reported 0.683 macro-F1 used a test set that overlapped training and tuning; on a 45-item holdout labelled by three-annotator consensus the model scores 0.580. All market correlations are same-day, so none of it shows prediction.

**[Is my major worth it?](https://github.com/theroyatlas/taiwan-uni-cp-value)**\
My NTNU course project: a dashboard comparing admission scores with graduate salaries across 1,787 Taiwan university programs. Across 25 fields the admission threshold explains about R² = 0.22 of the gap in median pay; salary is a field-level proxy, and the data checks are documented in the repo.

**[NUCLEUS.IO](https://github.com/theroyatlas/nucleus-io)** · [live demo](https://nucleus-io.vercel.app)\
My flyable 3D portfolio: Three.js, custom GLSL post-processing, procedural audio and interactive project orbs.

### Hackathons
- AMD Developer Hackathon ACT III · Track 4 (Create a New Kind of Experience), October 2026: submitted VIRAL with my teammate.

### Stack
Python · PyTorch · Hugging Face Transformers · TypeScript · Next.js · React · Node.js · Three.js / WebGL · Streamlit · Git / GitHub

### Contact
[Portfolio](https://theroyatlas.github.io/portfolio-astro/) · jg971402@gmail.com
