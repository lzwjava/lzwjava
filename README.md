# Hi, I'm Zhiwei Li 👋

📍 **China** | 💻 **Full-Stack & AI Engineer** | ✍️ **Blogger & Lifelong Learner** | 🌐 **[Website](https://lzwjava.com)** | 📋 **[Portfolio](https://lzwjava.com/portfolio-en)**

> AI scientist exploring LLMs, code, and life—chasing truth, freedom, and the joy of building.

## Links & Online Demos

Live demos and profiles you can open and explore right now — the projects I significantly participated in:

**Live online demos**

- 🚀 **[freechat.truthailabs.com](https://freechat.truthailabs.com)** - Registration-free chat with Qwen 35B-A3B on a single RTX PRO 6000 (NVFP4 experts, FP8 KV cache) at 233–269 tok/s
- 💬 **[chat.lzwjava.com](https://chat.lzwjava.com)** - Self-hosted `llama.cpp` serving Qwen2.5-7B-Instruct Q4_K_M on a single GTX 1080 (~38 tok/s), with web UI and OpenAI-compatible `/v1` API
- ⚡ **[vllm.lzwjava.com](https://vllm.lzwjava.com)** - **micro-vllm** served on a single GTX 1080: PagedAttention, continuous batching, prefill/decode split, SSE streaming, single-file chat UI
- 🧩 **[sglang.lzwjava.com](https://sglang.lzwjava.com)** - **micro-sglang**: RadixAttention prefix caching, cache-aware scheduling, continuous batching, OpenAI-compatible `/v1` plus native `/generate` and `/stats`
- 🎙️ **[whisper.lzwjava.com](https://whisper.lzwjava.com)** - **micro-whisper**: OpenAI Whisper (tiny, multilingual) rebuilt from scratch in readable PyTorch and served on CPU — drop in an MP3/M4A/WAV, read the transcript in English or Chinese
- 🎬 **[flux.lzwjava.com](https://flux.lzwjava.com)** - **FluxReel**: one line of topic → 15-second vertical video (1080×1920) in ~5 minutes on a single GTX 1080 — `llama.cpp` writes the script, FLUX.1-schnell draws the scenes, ffmpeg assembles the MP4
- 🎨 **[diffusion.lzwjava.com](https://diffusion.lzwjava.com)** - **micro-diffusion**: text-to-image diffusion rebuilt from scratch in ~1,500 lines of plain PyTorch — no `diffusers`, no CLIP, no pretrained checkpoint; type a word and watch DDIM denoise noise into a 32×32 picture, streamed live
- 🔍 **[reviewcode.lzwjava.com](https://reviewcode.lzwjava.com)** - CodeReview, the code review platform I co-founded in 2016 (~3,000 users), PHP 8 + CodeIgniter 4 + MySQL + Vue
- 📺 **[FunLive](https://funlive.io/#/)** - The live-streaming platform I founded at 21 and ran for 4 years — 30,000 users

**Sites, profiles & writing**

- 🏢 **[truthailabs.com](https://truthailabs.com)** - TruthAI company site: model training & inference, AI transformation consulting, agents, and software (~50 projects delivered)
- ✍️ **[Blog (lzwjava.com)](https://lzwjava.com)** - 9.8K+ AI notes in English and Chinese with LLM translation, TTS audio, and PDF/EPUB output
- 🤖 **[AI Portfolio](https://lzwjava.com/ai-portfolio-en)** · **[Software Portfolio](https://lzwjava.com/portfolio-en)** - Curated summaries of my AI/LLM work and software engineering projects
- 🐙 **[GitHub](https://github.com/lzwjava)** - 10 maintained open-source projects: nanoGPT fork, zz, FluxReel, iclaw, ww, jekyll-ai-blog, and more
- 🤗 **[Hugging Face](https://huggingface.co/lzwjava)** - Published datasets and models, including zz dataset tooling and sec-edgar-gpt-124m
- 💼 **[LinkedIn](https://www.linkedin.com/in/lzwjava)** - Professional profile and notes
- 🧮 **[Codeforces](https://codeforces.com/profile/lzwjava)** *(419 solved)* · **[UVa](https://uhunt.onlinejudge.org/id/113519)** *(568 solved)* - Competitive programming profiles
- 📊 **[Kaggle](https://www.kaggle.com/lzwjava)** - Machine learning competitions and datasets profile

## Projects

I've been shipping software since 2013 — a couple hundred repos, most of them living in `~/projects`. The timeline splits cleanly in two: **after AI** (LLMs from scratch, inference/serving systems, agents, and a one-person research lab) and everything **before AI** (mobile apps, SDK demos, live-streaming platforms, developer tools).

★ is the GitHub star count, shown only where there are stars to show.

### 🚀 After AI (2023 – Now)

Everything is now about models, kernels, and agents: pretraining small LLMs from scratch, rebuilding inference engines to understand them, and building tools I actually use every day.

**LLMs from scratch & systems**

- 📊 **[sec-edgar-gpt](https://github.com/lzwjava/sec-edgar-gpt)** *(1★)* - GPT-2 124M trained from scratch on 1.55B tokens of SEC EDGAR filings (10-K, 10-Q, 8-K)
- 🧪 **[nanoGPT](https://github.com/lzwjava/nanoGPT)** *(fork · playground)* - Extended nanoGPT with extra dataset pipelines, scaled training configs, and inline shape annotations
- 🔬 **[igpt](https://github.com/lzwjava/igpt)** *(2★)* - A minimal, single-file GPT training script in the spirit of nanoGPT
- 🌏 **[bilingual-gpt](https://github.com/lzwjava/bilingual-gpt)** *(1★)* - EN/ZH corpus prep with a tunable language ratio and a language knob at generation time
- 🧮 **[mlkit](https://github.com/lzwjava/mlkit)** - ML / deep learning / LLM algorithms from scratch in NumPy
- 🔥 **[itorch](https://github.com/lzwjava/itorch)** - Minimal PyTorch-like autograd library with the whole engine in one file (numpy only)
- ⚡ **[minispeed](https://github.com/lzwjava/minispeed)** *(1★)* - Mini DeepSpeed: a readable GPU distributed-training framework
- 🎛️ **[muda](https://github.com/lzwjava/muda)** - Self-contained CUDA-compatible runtime that runs kernels on a second-hand Tesla M40
- 🚀 **[micro-vllm](https://github.com/lzwjava/micro-vllm)** *(1★)* - From-scratch re-implementation of vLLM's core ideas in one sitting of reading
- 🧩 **[micro-sglang](https://github.com/lzwjava/micro-sglang)** - SGLang's core rebuilt from scratch: RadixAttention prefix cache and cache-aware scheduling
- 🎙️ **[micro-whisper](https://github.com/lzwjava/micro-whisper)** - OpenAI Whisper (tiny, multilingual) rebuilt from scratch in readable PyTorch, served on CPU
- 🎨 **[micro-diffusion](https://github.com/lzwjava/micro-diffusion)** - Text-to-image diffusion from scratch: cosine β schedule, ε-prediction UNet, CFG, DDIM in 32 steps, OpenAI-compatible images API
- 🧠 **[mini-llama.cpp](https://github.com/lzwjava/mini-llama.cpp)** - Write-your-own minimal llama.cpp for CPU inference
- 🖥️ **[aic8000](https://github.com/lzwjava/aic8000)** *(3★)* - AIC8800 Wi-Fi Linux driver, ported to kernel 7.0
- 🎬 **[flux-reel](https://github.com/lzwjava/flux-reel)** *(2★)* - AMD hackathon studio: one topic → a 15-second vertical short video on a Radeon GPU (ROCm)
- 🎤 **[amd-ai-devday-hk](https://github.com/lzwjava/amd-ai-devday-hk)** *(1★)* - Bilingual photo-led story page for AMD AI DevDay Hong Kong

**Agents, tools & languages**

- 🤖 **[iclaw](https://github.com/lzwjava/iclaw)** *(2★)* - Terminal AI agent that codes, searches, and runs commands — works on locked-down enterprise machines
- 🛠️ **[ww](https://github.com/lzwjava/ww)** *(1★)* - Cross-platform CLI toolkit: git workflows, notes, image/PDF, web search, LLM helpers
- 🗄️ **[zz](https://github.com/lzwjava/zz)** *(1★)* - Dataset processing and training utilities for ML projects
- 🗃️ **[isql](https://github.com/lzwjava/isql)** *(1★)* - Minimal embedded database in C where the LLM is the SQL parser
- 🧩 **[wei](https://github.com/lzwjava/wei)** *(1★)* - A small Python-alike programming language compiled with LLVM
- 📝 **[jepyll](https://github.com/lzwjava/jepyll)** *(1★)* - Small static site generator that speaks enough Jekyll to run a real blog, in Python
- 🔭 **[ll](https://github.com/lzwjava/ll)** *(1★)* - Rust-powered platform for Arduino + Raspberry Pi experiments with a real-time world model
- 📰 **[news-agent](https://github.com/lzwjava/news-agent)** - News-gathering agent
- 🌐 **[mihomo-crossborder-proxy](https://github.com/lzwjava/mihomo-crossborder-proxy)** *(2★)* - One machine, two egress policies: direct in Hong Kong, proxy on the mainland
- 🧰 **[projects](https://github.com/lzwjava/projects)** *(1★)* - Monorepo of small experiments across Zig and other runtimes

**Research, finance & writing**

- 🏛️ **[truth-lab](https://github.com/lzwjava/truth-lab)** - A one-person AI research lab: pretraining small LLMs from scratch, serving open models, resurrecting second-hand GPUs
- 📄 **[truth-consulting](https://github.com/lzwjava/truth-consulting)** *(1★)* · **truth-software** - Applied-AI consulting sites, portfolio, and talk materials
- 🏢 **[zhiwei-deepcompute](https://github.com/lzwjava/zhiwei-deepcompute)** *(1★)* - Bilingual company site for Guangzhou Zhiwei DeepCompute / Hong Kong entity
- 💹 **[finance-agent](https://github.com/lzwjava/finance-agent)** - FinanceIQ, a LlamaIndex agent turning daily financial news into grounded investment ideas
- ✍️ **[blog-server](https://github.com/lzwjava/blog-server)** · **[lzwjava_blog](https://github.com/lzwjava/lzwjava_blog)** *(1★)* - Java note server plus a Flutter uploader that turns notes into AI-formatted posts
- 🎥 **[video-factory](https://github.com/lzwjava/video-factory)** *(1★)* - Code-built bilingual announcement assets, no CapCut
- 🪧 **[vibe-moments](https://github.com/lzwjava/vibe-moments)** *(1★)* - Small daily photo-and-words sites, one folder per day

### 🕰️ Before AI (2013 – 2022)

Hand-written UIKit, PHP, Vue, Clojure, and a lot of production lessons.

- 🌸 **[flower-recognition](https://github.com/lzwjava/flower-recognition)** *(2014 · 4★)* - Android app that identifies flowers from captured and annotated photos
- 🎓 **[EmptyClass](https://github.com/lzwjava/EmptyClass)** *(2014 · 3★)* - Empty-classroom finder for Beijing Forestry University
- 💬 **[leanchat-android](https://github.com/lzwjava/leanchat-android)** *(2014 · 91★)* - Android demo app showcasing LeanCloud real-time messaging
- 📖 **[paul-graham-essays-cn](https://github.com/lzwjava/paul-graham-essays-cn)** *(2014 · 14★)* - Chinese translation of Paul Graham's essays
- 🧵 **[url-shortener](https://github.com/lzwjava/url-shortener)** *(6★)* · **[clj-slack](https://github.com/lzwjava/clj-slack)** *(2★)* · **[two-web](https://github.com/lzwjava/two-web)** *(2014)* - Clojure experiments: Korma-backed URL shortener, Slack notifier, web app
- 🖼️ **[LZAlbum](https://github.com/lzwjava/LZAlbum)** *(2015 · 423★)* - iOS Moments-like app demonstrating LeanCloud one-to-many relationships
- 🔗 **[Reveal-In-GitHub](https://github.com/lzwjava/Reveal-In-GitHub)** *(2015 · 256★)* - Xcode plugin for jumping straight to GitHub History, Blame, PRs, and Issues
- 🎤 **[keynotes](https://github.com/lzwjava/keynotes)** *(2015 · 233★)* - Tech talk slides on Git internals, WebSocket, UnitTest, and live streaming
- 💬 **[WeShare](https://github.com/lzwjava/WeShare)** *(2015 · 24★)* - Simple social sharing app built on LeanCloud
- 🗂️ **[tab-killer](https://github.com/lzwjava/tab-killer)** *(2015 · 6★)* - Chrome & Safari extension that auto-closes your oldest tabs
- 🕸️ **[Creak](https://github.com/lzwjava/Creak)** *(2016 · 2★)* - A simple and elegant HTML parser written in Swift
- 📚 **[OpenSourceNotes](https://github.com/lzwjava/OpenSourceNotes)** *(2016 · 128★)* - Notes from reading open-source codebases
- 🖼️ **[weimg-server](https://github.com/lzwjava/weimg-server)** · **[weimg-ios](https://github.com/lzwjava/weimg-ios)** *(2016)* - PHP backend and iOS app for an image discovery community
- 🪧 **[lvchensign](https://github.com/lzwjava/lvchensign)** *(2020)* - Website for LvchenSign, an advertising signage company
- 🧮 **[algorithm-solutions](https://github.com/lzwjava/algorithm-solutions)** *(2021 · 6★)* - Solutions to 1000+ problems from UVa, Codeforces, LeetCode, and HackerRank
- 📚 **[curiosity-courses](https://github.com/lzwjava/curiosity-courses)** *(2021 · 3★)* - Chinese programming courses built around curiosity-driven learning
- 🇯🇵 **[LearnJapanese](https://github.com/lzwjava/LearnJapanese)** *(2021 · 2★)* - Japanese learning app
- 📖 **[feynman-lectures-mobi](https://github.com/lzwjava/feynman-lectures-mobi)** *(2021 · 2★)* - Pipeline that turns the Feynman Lectures HTML into a MOBI e-book
- 🧵 **[user-service](https://github.com/lzwjava/user-service)** *(2022 · 1★)* - REST service for users, roles, and their relationships

More experiments and forks live in my [repo list](https://github.com/lzwjava?tab=repositories) — LLM serving papers, CUDA kernels, and whatever the weekend's question is.
