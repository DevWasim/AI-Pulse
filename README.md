```
╔══════════════════════════════════════════════════════════════════════════════╗
║                                                                              ║
║      █████╗ ██╗    ██████╗ ██╗   ██╗██╗     ███████╗███████╗                ║
║     ██╔══██╗██║    ██╔══██╗██║   ██║██║     ██╔════╝██╔════╝                ║
║     ███████║██║    ██████╔╝██║   ██║██║     ███████╗█████╗                  ║
║     ██╔══██║██║    ██╔═══╝ ██║   ██║██║     ╚════██║██╔══╝                  ║
║     ██║  ██║██║    ██║     ╚██████╔╝███████╗███████║███████╗                ║
║     ╚═╝  ╚═╝╚═╝    ╚═╝      ╚═════╝ ╚══════╝╚══════╝╚══════╝                ║
║                                                                              ║
║              ⚡ LIVE AI NEWS & SOCIAL POST CREATOR ⚡                        ║
║                                                                              ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

```
 ____________________________________________________________________________
|                                                                            |
|   "The future is already here — it's just not evenly distributed."         |
|                                           — William Gibson                 |
|____________________________________________________________________________|
```

---

## ☞ WHAT IS THIS THING?

```
 ┌─────────────────────────────────────────────────────────────────┐
 │                                                                 │
 │   AI Pulse is a REAL-TIME AI news aggregator that fetches       │
 │   ACTUAL headlines from multiple live sources — not generic     │
 │   LLM-generated fluff. Every refresh = fresh news of the day.  │
 │                                                                 │
 │   ✦ Hacker News Algolia API (sorted by date)                   │
 │   ✦ TechCrunch AI (RSS)                                        │
 │   ✦ The Verge AI (RSS)                                         │
 │   ✦ Ars Technica (RSS)                                         │
 │   ✦ VentureBeat AI (RSS)                                       │
 │                                                                 │
 │   Plus a built-in Social Media Post Creator for Instagram,      │
 │   LinkedIn, and Twitter — with templates, color themes,         │
 │   brand customization, and PNG export.                          │
 │                                                                 │
 └─────────────────────────────────────────────────────────────────┘
```

---

## ☞ FEATURES AT A GLANCE

```
 ╔═══════════════════════════════╦═══════════════════════════════════╗
 ║  ● LIVE NEWS FEED             ║  ● POST CREATOR                  ║
 ╠═══════════════════════════════╬═══════════════════════════════════╣
 ║  Real headlines, not AI slop  ║  Instagram / LinkedIn / Twitter   ║
 ║  Multiple RSS + API sources   ║  4 templates (Minimal/Bold/etc)   ║
 ║  Topic filtering (7 topics)   ║  6 color themes                   ║
 ║  Search & category pills      ║  Custom brand name + logo         ║
 ║  Source attribution per card  ║  PNG download (html2canvas)        ║
 ║  Auto-dedup & date sorting    ║  Auto-generated captions           ║
 ║  LIVE badge + timestamp       ║  Quick Copy to clipboard           ║
 ╠═══════════════════════════════╬═══════════════════════════════════╣
 ║  ● DESIGN                     ║  ● TECH                          ║
 ╠═══════════════════════════════╬═══════════════════════════════════╣
 ║  Dark mode by default         ║  Single HTML file (zero build)    ║
 ║  Light mode toggle            ║  Vanilla JS — no frameworks       ║
 ║  Glassmorphic nav bar         ║  Groq API (Llama 3.3 70B)         ║
 ║  Smooth hover animations      ║  HN Algolia API (free, no key)    ║
 ║  Responsive (mobile-ready)    ║  rss2json.com (free RSS proxy)    ║
 ║  Inter font from Google       ║  LocalStorage persistence          ║
 ╚═══════════════════════════════╩═══════════════════════════════════╝
```

---

## ☞ HOW IT WORKS (THE PIPELINE)

```
    ┌──────────────┐     ┌──────────────┐     ┌──────────────────┐
    │  Hacker News │     │   RSS Feeds  │     │   rss2json.com   │
    │  Algolia API │     │  (4 sources) │────▶│   (RSS → JSON)   │
    └──────┬───────┘     └──────────────┘     └────────┬─────────┘
           │                                           │
           ▼                                           ▼
    ┌──────────────────────────────────────────────────────────┐
    │              fetchRealHeadlines()                         │
    │   ▸ Collects 15+ real headlines                          │
    │   ▸ Deduplicates by title hash                           │
    │   ▸ Sorts by publication date (newest first)             │
    └─────────────────────┬────────────────────────────────────┘
                          │
                          ▼
    ┌──────────────────────────────────────────────────────────┐
    │              Groq API (Llama 3.3 70B)                    │
    │   ▸ Receives REAL headlines (not inventing anything)     │
    │   ▸ Formats them into structured card JSON               │
    │   ▸ Extracts company, category, tags, summary            │
    └─────────────────────┬────────────────────────────────────┘
                          │
                          ▼
    ┌──────────────────────────────────────────────────────────┐
    │              renderCards()                                │
    │   ▸ Beautiful card grid with source attribution          │
    │   ▸ Category pills + search filter                       │
    │   ▸ Create Post / Quick Copy buttons                     │
    └──────────────────────────────────────────────────────────┘
```

---

## ☞ GETTING STARTED

```
 ╔══════════════════════════════════════════════════════════════════╗
 ║                                                                  ║
 ║   STEP 1 ──── Get a FREE Groq API Key                          ║
 ║                                                                  ║
 ║      Go to:  https://console.groq.com/keys                     ║
 ║      Sign up (free). Create a key. Copy it.                     ║
 ║                                                                  ║
 ║   STEP 2 ──── Clone this repo                                   ║
 ║                                                                  ║
 ║      $ git clone https://github.com/DevWasim/AI-Pulse.git      ║
 ║      $ cd AI-Pulse                                               ║
 ║                                                                  ║
 ║   STEP 3 ──── Open it (pick one)                                ║
 ║                                                                  ║
 ║      Option A:  Double-click index.html (simplest)              ║
 ║      Option B:  python -m http.server 8000                      ║
 ║      Option C:  npx serve .                                     ║
 ║                                                                  ║
 ║   STEP 4 ──── Paste your API key                                ║
 ║                                                                  ║
 ║      Click the ⚙ gear icon → paste your Groq key → Save        ║
 ║      (A default key is included but may hit rate limits)        ║
 ║                                                                  ║
 ║   STEP 5 ──── Enjoy real AI news 🎉                             ║
 ║                                                                  ║
 ╚══════════════════════════════════════════════════════════════════╝
```

---

## ☞ TOPIC CATEGORIES

```
 ┌────┬──────────────────────────┬──────────────────────────────┐
 │ ## │ TOPIC                    │ SEARCHES FOR                 │
 ├────┼──────────────────────────┼──────────────────────────────┤
 │ 01 │ Latest AI Tools          │ AI tool launch               │
 │ 02 │ AI Image Generation      │ AI image generation          │
 │ 03 │ AI Video Tools           │ AI video generation sora     │
 │ 04 │ AI Coding Assistants     │ AI coding copilot            │
 │ 05 │ AI Voice and Audio       │ AI voice audio music         │
 │ 06 │ AI for Productivity      │ AI productivity agent        │
 │ 07 │ AI Research Breakthroughs│ AI research breakthrough     │
 └────┴──────────────────────────┴──────────────────────────────┘
```

---

## ☞ POST CREATOR TEMPLATES

```
  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
  │              │  │              │  │   ▓▓▓▓▓▓▓▓   │  │  ░░░░░░░░░░  │
  │   MINIMAL    │  │    BOLD      │  │   GRADIENT   │  │    LIGHT     │
  │   ────────   │  │   ────────   │  │   ────────   │  │   ────────   │
  │  Dark #111   │  │  Navy #1a1a  │  │  Purple→Teal │  │  White #f8f8 │
  │  Clean look  │  │  Strong text │  │  Eye-catching│  │  Classic     │
  │              │  │              │  │              │  │              │
  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘

  Color Swatches:   🟣 #6C63FF   🟢 #00D4AA   🟠 #FF6B35
                    🔴 #FF2D78   🔵 #4A9EFF   🟡 #FFB800
```

---

## ☞ FILE STRUCTURE

```
  AI-Pulse/
  │
  ├── index.html ─────── The entire application (single file)
  │                       HTML + CSS + JavaScript, all-in-one
  │                       ~590 lines, ~36KB
  │
  └── README.md ──────── You are here, friend
```

```
 ┌──────────────────────────────────────────────────────────────┐
 │                                                              │
 │   That's it. One file. No node_modules. No webpack.          │
 │   No package.json. No build step. No dependencies.           │
 │   Just pure, unadulterated HTML.                             │
 │                                                              │
 │   Open it. It works. ™                                       │
 │                                                              │
 └──────────────────────────────────────────────────────────────┘
```

---

## ☞ APIs USED (ALL FREE)

```
 ┌─────────────────────┬────────────────────┬──────────────────────┐
 │ SERVICE             │ PURPOSE            │ KEY REQUIRED?        │
 ├─────────────────────┼────────────────────┼──────────────────────┤
 │ HN Algolia API      │ Real-time AI news  │ ✗ No (public)        │
 │ rss2json.com        │ RSS → JSON proxy   │ ✗ No (free tier)     │
 │ Groq API            │ Format headlines   │ ✓ Yes (free signup)  │
 │ Google Fonts CDN    │ Inter typeface     │ ✗ No                 │
 │ html2canvas CDN     │ PNG export         │ ✗ No                 │
 └─────────────────────┴────────────────────┴──────────────────────┘
```

---

## ☞ KEYBOARD & INTERACTION GUIDE

```
 ┌──────────────────────────────┬───────────────────────────────────┐
 │ ACTION                       │ HOW                               │
 ├──────────────────────────────┼───────────────────────────────────┤
 │ Refresh news                 │ Click 🔄 button (top-right)       │
 │ Change topic                 │ Use dropdown in nav center        │
 │ Search news                  │ Type in search bar                │
 │ Filter by category           │ Click pill buttons                │
 │ Toggle dark/light mode       │ Click ☀/🌙 button                │
 │ Change API key               │ Click ⚙ gear button              │
 │ Create social post           │ Click "Create Post" on any card   │
 │ Copy news text               │ Click "Quick Copy" on any card    │
 │ Download post as PNG         │ Click "Download PNG" in creator   │
 │ Copy auto-caption            │ Click "Copy Caption" in creator   │
 └──────────────────────────────┴───────────────────────────────────┘
```

---

## ☞ BROWSER SUPPORT

```
 ┌──────────────────┬──────────┐
 │ BROWSER          │ STATUS   │
 ├──────────────────┼──────────┤
 │ Chrome 90+       │ ✓ YES    │
 │ Firefox 88+      │ ✓ YES    │
 │ Safari 15+       │ ✓ YES    │
 │ Edge 90+         │ ✓ YES    │
 │ Opera 76+        │ ✓ YES    │
 │ Internet Explorer│ ✗ NO     │
 └──────────────────┴──────────┘
```

---

## ☞ LICENSE

```
 ╔══════════════════════════════════════════════════════════════════╗
 ║                                                                  ║
 ║   MIT License — Do whatever you want with it.                   ║
 ║   Just don't blame me if it becomes sentient.                   ║
 ║                                                                  ║
 ╚══════════════════════════════════════════════════════════════════╝
```

---

## ☞ AUTHOR

```
 ┌──────────────────────────────────────────────────────────────┐
 │                                                              │
 │   Made with ⚡ by DevWasim                                   │
 │   https://github.com/DevWasim                               │
 │                                                              │
 │   Star ⭐ this repo if you dig it.                           │
 │                                                              │
 └──────────────────────────────────────────────────────────────┘
```

```
 ____________________________________________________________________________
|                                                                            |
|                    <<<  END OF LINE  >>>                                    |
|                                                                            |
|   "Any sufficiently advanced technology is indistinguishable from magic."  |
|                                           — Arthur C. Clarke               |
|____________________________________________________________________________|
```
