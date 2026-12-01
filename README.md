# 🦄 AI Agents for Digital Coaches

A free, open library of ready-to-use AI agents for coaches, course creators and consultants. Use them to find your niche, build your offer, write your funnels and launch your programs, without writing any code.

Built and maintained by **Santhosh Govind** ([VisualMarketer](https://visualmarketer.com)) · Unicorn Coach International.

---

## 📚 Agents in this library

| # | Agent | What it does | Folder |
|---|-------|--------------|--------|
| 1 | Unicorn Business Brain | Captures your coach profile and business context so every other agent knows who you are | [`agents/unicorn-business-brain`](agents/unicorn-business-brain) |
| 2 | Premium Niche Finder | Locks a premium, payable niche and a sharp client avatar | [`agents/premium-niche-finder`](agents/premium-niche-finder) |
| 3 | WhatsApp Lifeboat Offer | Builds a quick-cash offer you can sell over a WhatsApp class | [`agents/whatsapp-lifeboat-offer`](agents/whatsapp-lifeboat-offer) |
| 4 | Lite AI Agent Launcher | Helps you package and launch your own AI agent for your audience | [`agents/lite-ai-agent-launcher`](agents/lite-ai-agent-launcher) |
| 5 | Binge Marketing Funnel Agent | Plans a 5-step Binge Marketing funnel: problem → offer → WhatsApp class → ask → first 10 clients | [`agents/binge-marketing-funnel`](agents/binge-marketing-funnel) |

> More agents are coming. ⭐ Star this repo to get updates.

---

## 🚀 How to use an agent (no coding needed)

1. Open the agent's folder (for example `agents/premium-niche-finder`).
2. Open **`system-prompt.md`** and copy everything in it.
3. Paste it into the AI tool you use:
   - **Claude** → create a *Project* → paste into *Project instructions*
   - **ChatGPT** → *Explore GPTs* → *Create* → paste into *Instructions*
   - **Gemini** → create a *Gem* → paste into *Instructions*
4. Upload the files from the agent's **`knowledge-base/`** folder (if any) as knowledge files.
5. Start chatting. Each agent will ask you questions step by step.

Full walkthrough: [`docs/how-to-use.md`](docs/how-to-use.md)

### 🔗 Agents work together
Start with **Unicorn Business Brain**. Save its output and paste it into the other agents when they ask for your "Coach Profile". That way every agent builds on the same foundation.

---

## 📁 Folder structure

```
ai-agents-for-coaches/
├── agents/
│   ├── _template/                 ← copy this to create a new agent
│   ├── unicorn-business-brain/
│   │   ├── README.md              ← what the agent does + how to use it
│   │   ├── system-prompt.md       ← the instructions you paste into your AI tool
│   │   ├── knowledge-base/        ← optional reference files to upload
│   │   └── example-output.md      ← a sample of what you'll get
│   └── ...
├── docs/
│   └── how-to-use.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

---

## 🤝 Contributing
Have an agent that helps coaches? Read [`CONTRIBUTING.md`](CONTRIBUTING.md).

## 📜 License
Released under the [MIT License](LICENSE). You're free to use, adapt and share these agents. Please keep the credit line.

## 📬 Contact
Questions or want the full premium agent suite? Email **hello@visualmarketer.com**
