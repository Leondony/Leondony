# Léon DONY

**AI Product Builder · AI Automation · Agentic AI**

Based in France (Strasbourg). Open to a permanent role in Paris, Strasbourg or remote from France.

[Portfolio (EN)](https://leondony.vercel.app/en/portfolio) · [Portfolio (FR)](https://leondony.vercel.app/portfolio) · [LinkedIn](https://www.linkedin.com/in/leondony/) · [Email](mailto:leondonypro@gmail.com)

## About

I design and ship digital products built on generative AI: framing the need, writing the PRD and user stories, prototyping, integrating APIs and data, testing, then releasing to production.

I write code with Claude Code and Codex. My job is to design, review, test and deploy what they produce, not to pose as a standalone senior engineer. My application repositories are private; this page links to the live products and to the evidence I can show in an interview.

## Featured projects

### VitalChat · AI assistant for sports nutrition and performance

[vitalchat.fr](https://vitalchat.fr)

<img src="assets/vitalchat-home.jpg" alt="vitalchat.fr home page" width="720">

- **Problem.** Amateur athletes read conflicting advice; the research exists but is long and technical.
- **My role.** Sole owner: market research, PRD, user stories, backlog, UI/UX, API integrations, database, authentication, testing, deployment.
- **What I built.** A web app (PWA) that answers in plain French with PubMed and Cochrane sources and an A to D evidence level. Emergencies are caught before the model is called; unknown references are removed before display.
- **Stack.** React, TypeScript, Vite, Supabase (Auth, MFA, PostgreSQL), OpenAI API, Stripe, Vercel, Vitest.
- **Evidence.** 40-case evaluation bench, three full runs: 91.7% expected behaviour against a 90% threshold; emergencies caught 4 out of 4; 1 invented PubMed ID in 105 calls, removed by the server. 46 automated test files.
- **Status.** Live. Beta test with 20 participants and a pilot with a sports facility. No paying customers claimed. VitalChat does not replace a health professional.

### VCOS · AI agent platform with human approval

[vcos.fr](https://www.vcos.fr)

<img src="assets/vcos-home.jpg" alt="vcos.fr home page" width="720">

<img src="assets/vcos-journey.gif" alt="Walkthrough of the public vcos.fr journey: goal, illustrative example, four steps, approval, result" width="720">

*Public journey on vcos.fr. The demo card is labelled as an illustrative example: its figures are not measured client results.*

- **Problem.** Business owners want AI agents to do real work, without giving them unchecked access to their inbox or CRM.
- **My role.** Product and journey design, architecture, role and plan model, AI-assisted development, access security, deployment, beta.
- **What I built.** A multi-client web app: a goal becomes a mission split across specialised agents; external emails, CRM updates and publications wait in an approval center; every run leaves a trace. Each client uses their own AI provider key, with no fallback to an admin key.
- **Stack.** Next.js, React, TypeScript, Supabase (PostgreSQL, RLS, Auth with TOTP), Node.js, Anthropic API, Stripe, Vercel.
- **Evidence.** 158 test files on the web app and 44 on the agent runtime. Internal security review on 21 September 2026, aligned with OWASP practices, no certification claimed.
- **Status.** Live. Private beta with 5 testers. Commercial adoption not demonstrated.

### AEGIS · Personal AI assistant (progressive web app)

<img src="assets/aegis-home.jpg" alt="AEGIS public home page" width="720">

- **Problem.** Too many tools and repeated actions; I wanted an assistant that acts for me with no unwanted sending, publishing or spending.
- **My role.** Vision, PRD, 12 epics and 60 user stories, architecture, AI-assisted development, testing, deployment.
- **What I built.** A private, single-user PWA with six surfaces (Chat, Memory with provenance, Tools, Activity, Revenue, Settings). Safe, reversible work runs on its own; sensitive actions are previewed and approved; every run keeps evidence.
- **Stack.** Next.js, TypeScript, Node.js, Supabase, LLM APIs, MCP.
- **Evidence.** 60 of 60 stories delivered on the technical side; authenticated pages checked in production on 21 October 2026, including approving and refusing an action; 318 automated test files.
- **Status.** In daily personal use. Some connectors need re-authorisation; phone rendering still to validate on a real device.

## Automation and integrations

- **n8n.** 65 workflows validated by a real end-to-end run in a review completed on 9 September 2026. Examples: a conversational agent behind a webhook (memory, model, document search as a tool); a router that matches requests to specialised agents and refuses unknown cases with explicit codes; a SQL approval layer that holds agent actions until a human approves them.
- **Make.** 12 scenarios built, 1 still active, 11 inactive.
- **Skills.** REST APIs, webhooks, AI agents with tool calling, orchestration, data transformation, error handling, human approval.

## Skills and tools

- **Product.** Product Discovery, market research, PRD, user stories, backlog, MVP, UI/UX prototyping.
- **AI.** LLMs, prompt engineering, RAG, evaluation benches, AI agents, tool calling, MCP.
- **Data and backend.** Supabase, PostgreSQL, SQL, RLS, authentication and MFA, Node.js.
- **AI-assisted development.** Claude Code, Codex, Gemini CLI, VS Code, Next.js, React, TypeScript.
- **No-code / low-code.** n8n, Make, Airtable, Bubble, Lovable, Notion.
- **Delivery.** Git, GitHub, Vercel, automated tests.

## Background and certifications

- **Product Builder No-Code, École Cube**, French national qualification RNCP39108, level 6 (bachelor equivalent), July 2026, grade 18.6/20.
- **Anthropic certifications** (November 2026, Claude Academy): Claude 101, Claude Code 101, Claude Code in Action, Introduction to Model Context Protocol, Model Context Protocol: Advanced topics, Building effective human-agent teams (beta).
- **Make certifications** (November 2025, verifiable on Credly): Make Basics, Make Foundation, AI Automation Explorer.
- **Founder, Vitality Academy** (2023 to August 2026): nutrition coaching, then design and sale of AI solutions, until the company was deregistered in August 2026. VitalChat, VCOS and AEGIS were built in this context.
- **Earlier roles.** Customer relations advisor at CRM 67 / BMW France (since January 2024); head of a case management team of about 10 people at MYDEV Formation; sales roles.
- **Languages.** French (native), English (professional).

## Contact

The quickest way to reach me is by [email](mailto:leondonypro@gmail.com) or on [LinkedIn](https://www.linkedin.com/in/leondony/). Full details, case studies and my resume are on the [portfolio](https://leondony.vercel.app/en/portfolio).
