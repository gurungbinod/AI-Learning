# AI Learning Path for Developers

A short path through what developers need to know about AI today: how models work, how to use them well, how coding agents work, and how to use them safely.

**How to use this path**

- Each concept has a short brief and **one focused resource** that covers just that concept. Watch or read it before moving on.
- 🧪 marks a hands-on exercise, 💳 a paid option. Everything else is free.
- For animations and more detail, open the **[interactive guide](https://gurungbinod.github.io/AI-Learning/)**. Each stage below ends with a link to the matching stage there.
- Go in order. Stages 6 and 8 are optional.

| Stage | You'll be able to… |
|---|---|
| 1 · AI and ML foundations | Explain AI vs ML vs deep learning vs LLMs, and training vs using a model |
| 2 · Inside an LLM | Explain tokens, embeddings, attention, layers and next-token prediction |
| 3 · Working with LLMs | Write good prompts; explain the harness, context windows, cost, hallucination, RAG, reasoning |
| 4 · AI-assisted coding | Use a coding agent with a workflow that keeps you in control |
| 5 · Extending agents | Explain model vs harness vs agent, subagents, MCP, skills, hooks, plugins |
| 6 · Building with LLMs *(optional)* | Call the API, use tools in code, build RAG, write evals |
| 7 · Safe and responsible use | Spot prompt injection; keep secrets and customer data out |
| 8 · Certification *(optional)* | Pick one exam that fits your team's cloud |

---

## Stage 1 · AI and ML foundations

**AI, ML, deep learning, GenAI, LLMs.** They nest: AI ⊃ ML ⊃ deep learning ⊃ generative AI ⊃ LLMs. AI is any software doing tasks that need intelligence, including hand-written rules. Machine learning learns patterns from examples instead of rules. Models learn from labelled examples (supervised), find structure on their own (unsupervised), learn from raw text (self-supervised) or learn from rewards (reinforcement learning).
→ 📖 [Google ML Crash Course: Introduction to ML](https://developers.google.com/machine-learning/intro-to-ml) · [Google: Introduction to Generative AI](https://www.cloudskillsboost.google/paths/118)

**Deep learning.** Many layers of neurons, each learning more complex patterns than the one before it, with features the model works out itself instead of ones engineers hand-pick.
→ 🎥 [3Blue1Brown: But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk)

**Training vs using a model.** Training adjusts the model's numbers (weights) again and again until its guesses get good. Then the weights are frozen. Using the model never changes them: it doesn't learn from your chats.
→ 🎥 [Andrej Karpathy: Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g) (first 15 minutes)

🧪 [Google Teachable Machine](https://teachablemachine.withgoogle.com/): train an image classifier in your browser in 5 minutes.

📘 **More detail and animations:** [Guide · Stage 1](https://gurungbinod.github.io/AI-Learning/#s1)

---

## Stage 2 · Inside an LLM

**Tokens.** Text is split into chunks, often parts of words. Models read, write and bill in tokens.
→ 🧪 [Tiktokenizer](https://tiktokenizer.vercel.app/): paste some code and watch it split into tokens.

**Embeddings.** Each token becomes a list of numbers: a position in a "meaning space" where similar words sit close together.
→ 📖 [Google ML Crash Course: Embeddings](https://developers.google.com/machine-learning/crash-course/embeddings)

**Attention.** Each token looks back at the earlier tokens and updates its meaning ("bank" next to "river" vs next to "account").
→ 🎥 [3Blue1Brown: Attention in transformers, step by step](https://www.youtube.com/watch?v=eMlx5fFNoYc)

**Layers.** Dozens of layers of attention plus neuron blocks refine every token's vector a little at a time.
→ 🎥 [3Blue1Brown: Transformers, the tech behind LLMs](https://www.3blue1brown.com/lessons/gpt)

**Next-token prediction and temperature.** The last token's final vector is scored against the whole vocabulary. One token is picked (temperature controls how adventurous the pick is) and added, and the whole process repeats: one pass per token.
→ 🎥 [3Blue1Brown: Large Language Models explained briefly](https://www.youtube.com/watch?v=LPZh9BOjkQs) (8 min)

**How a model becomes an assistant.** Pretraining on huge amounts of text → fine-tuning on worked examples → feedback on which answers people prefer. Its knowledge stops at a **cutoff date**.
→ 🎥 [Andrej Karpathy: Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI) (watch by chapter)

📘 **More detail and animations:** [Guide · Stage 2](https://gurungbinod.github.io/AI-Learning/#s2)

---

## Stage 3 · Working with LLMs

**The app around the model (the harness).** The model only turns text into text. Apps like Claude, ChatGPT, Gemini or Claude Code add a system prompt, your history, files and search results, run tools, and show you the result. Much of the progress since 2022 came from better harnesses, not only better models.
→ 📖 [Claude docs: System prompts](https://platform.claude.com/docs/en/release-notes/system-prompts/overview) (the real instructions the Claude apps add to every chat)

**Prompting.** State the goal, give context (stack, constraints), show an example, and name the output format. Every piece removes a guess.
→ 📖 [Anthropic: Prompt engineering best practices](https://claude.com/blog/best-practices-for-prompt-engineering)

**Context window.** Everything the model sees in one request, with a fixed size. The model remembers nothing between requests; long sessions fill up and old parts get summarized. Start a fresh session for a new task.
→ 📖 [Claude docs: Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows)

**Tokens and cost.** You pay per token, in and out; output costs more. Each turn resends the whole conversation, so long chats get expensive. Prompt caching helps.
→ 📖 [OpenAI: What are tokens and how to count them](https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them)

**Hallucination.** When the model doesn't know, it still picks likely words, and sounds just as sure. Give it the source, allow "I don't know", and verify.
→ 📖 [OpenAI: Why language models hallucinate](https://openai.com/index/why-language-models-hallucinate/)

**RAG (retrieval-augmented generation).** Search your documents first, paste the best chunks into the prompt, then answer. Vector databases live in the app, not in the model.
→ 🎥 [IBM: What is Retrieval-Augmented Generation?](https://www.ibm.com/think/videos/rag) (~7 min)

**Reasoning models.** They write out thinking tokens before answering: slower and pricier, but better on multi-step problems.
→ 📖 [Sebastian Raschka: Understanding Reasoning LLMs](https://magazine.sebastianraschka.com/p/understanding-reasoning-llms) (first sections)

🧪 Ask your assistant about a library that doesn't exist. Then ask again, adding "If you don't know, say so."

📘 **More detail and animations:** [Guide · Stage 3](https://gurungbinod.github.io/AI-Learning/#s3)

---

## Stage 4 · AI-assisted coding

**Three kinds of help.** Autocomplete finishes your line; chat writes snippets you paste in; an **agent** reads your repo, edits files and runs tests itself. More help means less typing and more reviewing.
→ 🎓 [Anthropic Academy: Claude Code 101](https://anthropic.skilljar.com/claude-code-101) (free course)

**The agent loop.** Gather context → take an action → verify the result → repeat until done. A failing test is just more text for the next turn.
→ 📖 [Claude Code docs: How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) (the agentic loop section)

**Workflow: Spec → Plan → Generate → Inspect → Test → Checkpoint.** You decide what to build and check the result; the agent writes the code in between. Commit before each big agent step.
→ 📖 [Claude Code docs: Best practices](https://code.claude.com/docs/en/best-practices) ("Explore first, then plan, then code")

**Project context files.** `CLAUDE.md` (or Cursor rules, `AGENTS.md`) tells the agent your stack, conventions and commands. Keep it short and specific.
→ 📖 [Claude Code docs: CLAUDE.md and memory](https://code.claude.com/docs/en/memory) · [Cursor docs: Rules](https://cursor.com/help/customization/rules)

**Reviewing AI code.** You own what you merge. Read the whole diff, check every import exists, and look for logged personal data, secrets and changes nobody asked for.
→ 📖 [Simon Willison: Here's how I use LLMs to help me write code](https://simonwillison.net/2025/Mar/11/using-llms-for-code/)

💳 [Udemy: AI Coder (Ed Donner)](https://www.udemy.com/course/ai-coder-from-vibe-coder-to-agentic-engineer/) covers Stages 4 and 5 in depth.
🧪 Give an agent a small bug in a side project, watch the loop, then read the diff before accepting it.

📘 **More detail and animations:** [Guide · Stage 4](https://gurungbinod.github.io/AI-Learning/#s4)

---

## Stage 5 · Extending agents

**Model vs harness vs agent.** The LLM *decides* the next step; the harness *does* it and decides what's allowed; an agent is the two running together in a loop. If your code fixes the steps, it's a workflow; if the model chooses them, it's an agent.
→ 📖 [Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (up to "workflows")

**Agents and subagents.** An agent is a recipe: model + instructions + tools + loop. A subagent is a helper the main agent starts for a side task, with its own context window. Only the brief goes in and only a summary comes back. Contexts are separate, but **token usage adds up**.
→ 📖 [Claude Code docs: Subagents](https://code.claude.com/docs/en/sub-agents)

**MCP (Model Context Protocol).** A standard plug for connecting outside systems (Jira, GitHub, Figma, databases) as tools. The harness is the MCP *client*; each system runs an MCP *server*, locally or hosted. A server works in any harness that supports MCP. Treat what it returns as untrusted text.
→ 📖 [Claude Code docs: Connect to tools via MCP](https://code.claude.com/docs/en/mcp) · 🎓 [Anthropic Academy: Introduction to MCP](https://anthropic.skilljar.com/introduction-to-model-context-protocol)

**Skills.** A folder of instructions (plus optional scripts) for one kind of job. Only a one-line description sits in context; the full steps load when a task needs them.
→ 🎓 [Anthropic Academy: Introduction to agent skills](https://anthropic.skilljar.com/introduction-to-agent-skills)

**Hooks.** Your scripts that the harness runs at set moments: before a tool runs (they can block it), after an edit, or when the agent stops. They're enforced; CLAUDE.md is only advice.
→ 📖 [Claude Code docs: Automate actions with hooks](https://code.claude.com/docs/en/hooks-guide)

**Plugins.** A package of skills, subagents, hooks and MCP servers installed with one command, so the whole team shares one setup.
→ 📖 [Claude Code docs: Plugins](https://code.claude.com/docs/en/plugins)

| You want to… | Use |
|---|---|
| Set rules that always apply | CLAUDE.md |
| Teach a how-to you need sometimes | Skill |
| Hand off a big side task | Subagent |
| Guarantee something always or never happens | Hook |
| Connect an outside system | MCP server |
| Share a whole setup with the team | Plugin |

→ 📖 [Claude Code docs: Features overview](https://code.claude.com/docs/en/features-overview) (all of the above on one page)

📘 **More detail and animations:** [Guide · Stage 5](https://gurungbinod.github.io/AI-Learning/#s5)

---

## Stage 6 · Building with LLMs *(optional)*

**Calling the API.** Stateless: send the model name, instructions and messages; get text and token usage back. You resend the history yourself. **Keep the API key on your backend**, never in the frontend.
→ 🎓 [Anthropic Academy: Claude Platform 101](https://anthropic.skilljar.com/claude-platform-101) (covers this whole stage)

**Tool use in code.** You describe tools; the model replies with a tool request; your code runs it and sends back the result. That loop is a harness.
→ 📖 [Claude docs: Tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)

**A RAG pipeline.** Index documents once (chunk, embed, store); for each question, search, add the best chunks and generate. Most RAG problems are search problems.
→ 📖 [Anthropic: Introducing Contextual Retrieval](https://www.anthropic.com/engineering/contextual-retrieval) (the RAG primer at the top)

**Evals.** A test suite for an LLM feature: inputs, checks, and a score you re-run on every prompt or model change. Keep examples you never tune on, to avoid overfitting.
→ 📖 [Hamel Husain: Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/)

📘 **More detail and animations:** [Guide · Stage 6](https://gurungbinod.github.io/AI-Learning/#s6)

---

## Stage 7 · Safe and responsible use

**Prompt injection and the lethal trifecta.** Text the agent reads (tickets, web pages, MCP results) can contain instructions. Private data + untrusted content + a way to send data out, together, let an attacker steal data. Remove any one of the three.
→ 📖 [Simon Willison: The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)

**Secrets and customer data.** Whatever is in the context leaves your machine. Never paste secrets or real customer data. Block `.env` with deny rules, and use company-approved tools and accounts only.
→ 📖 [Claude Code docs: Configure permissions](https://code.claude.com/docs/en/permissions) (deny rules)

**AI-suggested packages.** Models invent package names, and attackers register them ("slopsquatting"). Check that a package exists, who maintains it, and its license before installing.
→ 📖 [TechTarget: Slopsquatting explained](https://www.techtarget.com/it-strategy/feature/Slopsquatting-explained-When-AI-code-turns-malicious)

**How much freedom to give an agent.** Plan mode → ask → allow-listed → skip all prompts. More freedom means a bigger blast radius. Skip prompts only inside a sandbox, and never with production credentials.
→ 📖 [Claude Code docs: Permission modes](https://code.claude.com/docs/en/permissions)

📄 Read our company's AI usage policy.

📘 **More detail and animations:** [Guide · Stage 7](https://gurungbinod.github.io/AI-Learning/#s7)

---

## Stage 8 · Certification *(optional)*

**Start with free badges.** The Anthropic Academy courses above, plus [Hugging Face: AI Agents course](https://huggingface.co/learn/agents-course).

**One proctored exam, matched to the cloud your team uses:**
- AWS → [AWS Certified AI Practitioner](https://aws.amazon.com/certification/certified-ai-practitioner/)
- Azure → [Azure AI Fundamentals (AI-901)](https://learn.microsoft.com/en-us/credentials/certifications/exams/ai-901)
- Google Cloud → [Generative AI Leader](https://cloud.google.com/learn/certification/generative-ai-leader)

**Claude certifications** exist but are currently open only to companies in the [Claude Partner Network](https://anthropic-partners.skilljar.com/page/faq-certifications).

📘 **More detail and animations:** [Guide · Stage 8](https://gurungbinod.github.io/AI-Learning/#s8)

---

*Links, tools and exams checked December 2026. AI tools change quickly; check the official pages before relying on a detail.*
