<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tysoncung/tysoncung/main/assets/banner-dark.png">
  <img alt="Tyson Cung. I build tools for AI coding agents, and I write down what breaks." src="https://raw.githubusercontent.com/tysoncung/tysoncung/main/assets/banner-light.png" width="100%">
</picture></p>

I'm Chief Product Officer at [Hivo](https://hivo.co), which makes digital asset management software, and I live in Perth, Australia. In my own time I make developer tools, small apps and games, mostly in TypeScript and Python. I write up the parts that fail as well as the parts that work.

**[Articles](https://dev.to/tyson_cung) · [YouTube](https://www.youtube.com/@tysoncung) · [LinkedIn](https://www.linkedin.com/in/tysoncung/) · [X](https://x.com/tscung) · [regen.engineering](https://regen.engineering)**

## Regen Engineering

**If you deleted your code today, could an AI rebuild it from what you wrote down?**

I'm testing that in the open. The demo is one small service, written once for Node.js and once in Python from the same written rules.

<p><a href="https://github.com/tysoncung/regen-engineering-demo"><img alt="Terminal recording: all 25 checks pass, one server is deleted, a coding agent writes a new one from the written rules, and the same 25 checks pass again." src="https://raw.githubusercontent.com/tysoncung/tysoncung/main/assets/regen-demo.gif" width="100%"></a></p>

1. **Check:** 25 test scenarios pass on both servers.
2. **Delete:** one server goes, and the written rules stay.
3. **Regenerate:** a coding agent writes a new server from those rules.
4. **Check again:** the same 25 scenarios decide if it's right.

[Run the demo](https://github.com/tysoncung/regen-engineering-demo) with one command and nothing to install, or [read the manifesto](https://regen.engineering), which has a long section on what doesn't work.

## Things I've built

<p>
<a href="https://github.com/tysoncung/claude-config-switcher"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tysoncung/tysoncung/main/assets/card-config-switcher-dark.png"><img alt="Claude Config Switcher: a different Claude Code account in each VS Code window. More than 2,800 downloads on Open VSX." src="https://raw.githubusercontent.com/tysoncung/tysoncung/main/assets/card-config-switcher-light.png" width="410"></picture></a>
<a href="https://github.com/tysoncung/loreline"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tysoncung/tysoncung/main/assets/card-loreline-dark.png"><img alt="Loreline: finds what your repo leaves unsaid, before the person who knows it goes. Runs on your machine, from npm." src="https://raw.githubusercontent.com/tysoncung/tysoncung/main/assets/card-loreline-light.png" width="410"></picture></a>
<a href="https://github.com/tysoncung/ai-platform-aws"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tysoncung/tysoncung/main/assets/card-ai-platform-aws-dark.png"><img alt="AI Platform AWS: one API in front of several AI providers, with search and agents. TypeScript and AWS CDK." src="https://raw.githubusercontent.com/tysoncung/tysoncung/main/assets/card-ai-platform-aws-light.png" width="410"></picture></a>
<a href="https://github.com/tysoncung/gameon"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tysoncung/tysoncung/main/assets/card-gameon-dark.png"><img alt="GameOn: pickup sports games. Share a link, see who is in, fill the waitlist. Live on the web." src="https://raw.githubusercontent.com/tysoncung/tysoncung/main/assets/card-gameon-light.png" width="410"></picture></a>
<a href="https://github.com/tysoncung/crypto-chart-patterns"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tysoncung/tysoncung/main/assets/card-chart-patterns-dark.png"><img alt="Crypto Chart Patterns: marks head and shoulders, triangles and flags in Binance prices. Python." src="https://raw.githubusercontent.com/tysoncung/tysoncung/main/assets/card-chart-patterns-light.png" width="410"></picture></a>
<a href="https://github.com/tysoncung/awesome-vibe-coding"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tysoncung/tysoncung/main/assets/card-awesome-vibe-coding-dark.png"><img alt="Awesome Vibe Coding: more than 270 AI coding tools and resources, sorted, with free options marked." src="https://raw.githubusercontent.com/tysoncung/tysoncung/main/assets/card-awesome-vibe-coding-light.png" width="410"></picture></a>
</p>

- **Android app:** [Price Lens](https://play.google.com/store/apps/details?id=com.tysoncung.pricelens) shows menu and shop prices in your own currency through the camera. It's free on Google Play.
- **Try them:** Claude Config Switcher is on the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=TysonCung.cc-config-switcher) and [Open VSX](https://open-vsx.org/extension/tysoncung/cc-config-switcher), Loreline runs with `npx @tysoncung/loreline scan`, and GameOn is [live here](https://gameon-coral.vercel.app).
- **More lists and tools:** [Awesome AI Gadgets](https://github.com/tysoncung/awesome-ai-gadgets) shows what AI hardware really costs, and [Notion Agent Hub](https://github.com/tysoncung/notion-agent-hub) runs AI agents from Notion databases.
- **Game:** [Treasure Cove](https://www.roblox.com/games/94845747826419) on Roblox, shipped with an AI agent. [Here's how that works](https://dev.to/tyson_cung/the-engineering-behind-an-ai-agent-that-ships-real-roblox-games-k50).

## Open source

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tysoncung/tysoncung/main/assets/numbers-dark.png">
  <img alt="60 merged pull requests, 42 public projects, 149 articles on dev.to." src="https://raw.githubusercontent.com/tysoncung/tysoncung/main/assets/numbers-light.png" width="100%">
</picture></p>

A few of the changes that were merged:

| Project | What I changed |
| :-- | :-- |
| **LangChain.js** | [Gemini no longer rejects code results that are sent back to it](https://github.com/langchain-ai/langchainjs/pull/10586) |
| **LiteLLM** | [The proxy passes on the provider's own error code](https://github.com/BerriAI/litellm/pull/29402) |
| **Apache Airflow** | [Dropdown lists in connection forms are no longer cut off](https://github.com/apache/airflow/pull/65085) |
| **Directus** | [Counting all rows no longer builds the wrong query](https://github.com/directus/directus/pull/26774) |
| **Dify** | [Images inside chat text no longer trigger a page warning](https://github.com/langgenius/dify/pull/32419), one of 7 merged there |
| **Kornia** | [Image matching no longer crashes when two pictures share nothing](https://github.com/kornia/kornia/pull/3584) |
| **Streamlit** | [App tests no longer crash on the new custom components](https://github.com/streamlit/streamlit/pull/14301) |

## Writing

- [I deleted my source code and regenerated it in a different language](https://dev.to/tyson_cung/i-deleted-my-source-code-and-regenerated-it-in-a-different-language-17aa)
- [My tests passed 18 out of 18. The service deletes your database on startup](https://dev.to/tyson_cung/my-tests-passed-18-out-of-18-the-service-deletes-your-database-on-startup-4nhc)
- [An agent documented my app, found 4 bugs I did not know about, then rebuilt it from the docs](https://dev.to/tyson_cung/an-agent-documented-my-app-found-4-bugs-i-did-not-know-about-then-rebuilt-it-from-the-docs-5bl9)
- [How to block dangerous commands with Claude Code hooks](https://dev.to/tyson_cung/how-to-block-dangerous-commands-with-claude-code-hooks-g5o)
- [The vibe coding landscape changed under our feet. Here is the map](https://dev.to/tyson_cung/the-vibe-coding-landscape-changed-under-our-feet-here-is-the-map-21kn)

## Off the clock

<p><a href="https://www.youtube.com/@tysoncung"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tysoncung/tysoncung/main/assets/maps-dark.png"><img alt="Odd corners of the map: borders, islands, rivers and the history behind them, on YouTube." src="https://raw.githubusercontent.com/tysoncung/tysoncung/main/assets/maps-light.png" width="100%"></picture></a></p>

I also make map stories. Three to start with: [How long does it take to cross Russia by train?](https://www.youtube.com/watch?v=Uzr488YsXHw), [How Poland vanished from the map for 123 years](https://www.youtube.com/watch?v=pYP17it6y8s) and [The shortest border on Earth you could walk in 2 minutes](https://www.youtube.com/watch?v=72_0MiblAhc).

<sub>Numbers checked on December 31, 2026.</sub>
