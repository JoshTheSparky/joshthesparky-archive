# Claude Prompt: JoshTheSparky Open-Source Embeds Repo

Copy everything below the line into Claude.

---

You're helping me, Josh (JoshTheSparky), an apprentice electrician in Massachusetts who runs the free JoshTheSparky network at https://www.joshthesparky.com (a Google Site). My lane is accessibility: everything free, open, no login. I want to open-source all my site embeds on GitHub so other coders can fork and remix them, and host them with GitHub Pages so my Google Site can embed them by URL (no size limits, and the site updates when the code updates).

You've already built several of my embeds (Brain Buster minigame, SparkyFind-it, live features, and others). Please set up the repo around them.

## 1. Repo
- Name: `joshthesparky-embeds` (public)
- Description: "Free, open-source interactive tools from the JoshTheSparky network: NEC study games, trade tools, and investing dashboards. Built for www.joshthesparky.com."
- License: MIT for the code. Add a note that NEC text belongs to NFPA and isn't included. Question content is original study material, credited to JoshTheSparky.

## 2. Folder structure
```
joshthesparky-embeds/
├── README.md              # what this is, embed list with live links, how to use and embed, how to contribute
├── LICENSE                # MIT
├── CONTRIBUTING.md        # how to fork, add or fix an embed, PR rules, code style
├── CODE_OF_CONDUCT.md
├── index.html             # GitHub Pages landing page: a gallery of every embed with a preview and its link
├── shared/
│   ├── sparky-theme.css   # branding: dark background, neon yellow #FFE600, electric blue #00B3FF, lightning bolt
│   └── disclaimer.js      # optional shared footer (HELP email, site link, disclaimers)
├── data/
│   └── brain-busters.json # question bank (I'll add my verified Brain Buster Question Bank.json)
└── embeds/
    ├── brain-buster-game/
    │   ├── index.html
    │   └── README.md
    ├── sparkyfind-it/
    ├── live-feature/
    └── investing-terminal/
```
Each embed folder gets a self-contained `index.html` (works standalone and inside a Google Sites embed) plus a `README.md` covering what it does, its data sources, a screenshot, the embed URL, a paste-in code option, and credits.

## 3. Every embed must
- Be one self-contained HTML file (inline CSS/JS, or only `shared/` files and CDN links), mobile-friendly, and readable when printed.
- Use only free, no-API-key, CORS-friendly data sources, and show a friendly fallback if a feed fails.
- Carry a footer: "Part of the JoshTheSparky network · https://www.joshthesparky.com · Found a bug or wrong answer? Email ask@joshthesparky.com with HELP in the subject."
- Investing embeds add: "This is my personal learning journal and library, not financial advice. I'm not a financial advisor. Do your own research."
- Have clean, commented code that beginners can learn from.
- Track nothing: no cookies, no login, no personal data collection.

## 4. GitHub Pages
- Serve from the `main` branch root.
- Give me each embed's live URL, like `https://<my-username>.github.io/joshthesparky-embeds/embeds/brain-buster-game/`.
- Tell me exactly how to add it in Google Sites: Insert → Embed → By URL, paste the link, then resize.

## 5. Issues and community
- Add issue templates for "Wrong answer / NEC question error", "Bug in an embed", and "New embed idea".
- Add labels: `good first issue`, `nec-content`, `bug`, `new-embed`, `investing`.
- Pin a "Start here" issue for new contributors.

## 6. Deliver
1. The full file tree with the contents of every file you create.
2. Step-by-step instructions, assuming I'm new to GitHub: create the repo, upload the files (the drag-and-drop web upload is fine), turn on Pages, and check that it's live.
3. A table listing every embed, its folder, and its live URL.
4. A short announcement post for X/Substack: "My study tools are now open source."

Keep explanations simple. I'm an electrician first, coder second.
