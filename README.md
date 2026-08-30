# 🛠️ Developer Tools Collection

A curated list of useful tools for developers with links and short use-cases.

---

- **LangChain**  
  Used to build LLM-powered applications with memory, agents, and tool integrations  
  https://www.langchain.com/  
  https://github.com/langchain-ai/langchain

- **Composio**  
  Used to connect AI agents with apps like GitHub, Slack, and Gmail for automation  
  https://composio.dev/  
  https://github.com/composiohq/composio

- **MinIO**  
  Used for storing files as S3-compatible object storage  
  https://min.io/  
  https://github.com/minio/minio

- **Redis**  
  Used for caching data, managing sessions, and handling real-time data  
  https://redis.io/  
  https://github.com/redis/redis

- **Docker**  
  Used to containerize applications for consistent development and deployment  
  https://www.docker.com/  
  https://github.com/docker

- **Coolify**  
  Used to deploy and manage applications on your own server (self-hosted Heroku alternative)  
  https://coolify.io/  
  https://github.com/coollabsio/coolify

- **Browser Automation MCP (Playwright)**  
  It has list of mcp servers. Used to automate browser actions like navigation, scraping, and testing  
  https://www.pulsemcp.com/servers/playwright

- **OpenClaw**  
  Used to create and run autonomous AI agents that can automate tasks, interact with apps, and perform real-world actions  
  https://openclaw.ai/  
  https://github.com/openclaw/openclaw

- **Tool name: Camoufox (Custom Automation Browser)**  
  - Browser - Highly edited version of camoufox browser + AutoCaptcha solver + custom browser OS fingerprint script + Proxy + Live preview panel with controlling  
  - Withou human intervention we can operate and automate anything we want. like can operate browser with command. used in pushable ai.  
  - What it is used for: Used to automate web actions with stealth features like CAPTCHA solving, fingerprint spoofing, proxy support, and live control panel   
  - Official link: https://github.com/camoufox/camoufox  
  - GitHub repo: https://github.com/camoufox/camoufox
 
- **Postgres Vector Knowledge Base**  
  - Used to store and search data using embeddings for semantic search in AI applications  
  - Example: You store “Refund policy is 7 days” in the database, and when you ask “Can I return my order?”, it returns “Refund policy is 7 days” as the most relevant result  
  - How to implement: Generate embeddings using a model, store them in PostgreSQL (pgvector), and query using similarity search (<-> operator)
  - “Tech stack” line (Node.js + OpenAI + Postgres) for each tool
 
- **MCP (Model Context Protocol)**  
  - Used to connect AI agents with external tools, APIs, databases, and systems in a standardized way
  - AI Agent → MCP → Tool (Email / slack / Github / Browser / API)
  - Examplple -> User says: "Check my GitHub issues", Flow -> AI understands intent - Uses MCP tool - Calls GitHub server - Returns result
 
- **LM Studio**
  - Used to run large language models (LLMs) locally on your computer, enabling private, offline AI usage and allowing developers to build AI apps without relying on cloud APIs  
  - https://lmstudio.ai/  
  - https://github.com/lmstudio-ai

- **Browser use**
  - Used to automate broswer by instruction example -   `Go to this webiste and login using this credential`  
  - https://cloud.browser-use.com/  
  - https://github.com/browser-use/browser-use
 
- **Browser use**
  - It is browser that focused to perform like human is operating so catcha would not come and if come can solve it.  
  - https://cloakbrowser.dev/  
  - https://github.com/CloakHQ/cloakbrowser

- **Agent QA**
  - Used to run natural-language regression tests against web and mobile apps through a CLI or MCP, with execution evidence available for review.
  - Source-available under FSL-1.1-ALv2; each release converts to Apache-2.0 after two years.
  - Official link: https://github.com/vostride/agent-qa
  - GitHub repo: https://github.com/vostride/agent-qa

---

## 💡 Contribute

Want to add a tool? Open a PR with:
- Tool name  
- What it is used for  
- Official link  
- GitHub repo (if open source)

## Tools to define. we have used this in pushable ai
- Langchain/LangGraph - AI Agent framework - JS SDK
- DB - Postgres
- ORM - Drizzle
- Caching - Redis
- All three panels - platform , admin , public - Next Js
- Browser - Highly edited version of camoufox browser + AutoCaptcha solver + custom browser OS fingerprint script + Proxy + Live preview panel with controlling
- Knowledge base - Postgres vector + embedd model
- Python server to communicate with Browser to Agents
- MCP for connecting everything .
- Composio for Integrations .
- Claude Code SDK for Claude models for AI Agents in testing phase
- AI Agents - Self Learning loop + Error reduction per iteration + Short Term / Long Term Memory + Notebook for LLM + Openrouter for LLM Gateway ( Anthropic - - SDK for their model + OpenAI SDK for other models ) + Inter Agent Communication
- Channels - Slack + Telegram

## Things need to check.
About Claude code setup
- https://resources.leadgenman.com/ClaudeFolderSetup?fbclid=PAT01DUARGGGRleHRuA2FlbQIxMABzcnRjBmFwcF9pZA81NjcwNjczNDMzNTI0MjcAAadsv7WE0tve1CXehDWPPfx4vu06O-DvidwKdcD18bhSmeRjEBYVbfTHKYr85Q_aem_v7a0JAI8t8bsMbvROgGDpA
