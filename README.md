# Lucas Emanuel Queiroz Brandão

Full stack developer based in Fortaleza, Brazil, focused on LLM applications and agents. I build LLM agent systems and the engineering around them: tool use, MCP, multi-agent orchestration, authority limits and tests. I have 4+ years of production banking software in Java, Spring Boot, React and TypeScript. I'm open to work.

## What I'm building

**Agent studio** is a software organization run by 80+ LLM agent roles across 6 environments, defined in a single validated manifest (model, provider, effort and permissions per role). It generates configs for Claude Code, Codex and Antigravity, and also uses Perplexity and GitHub Copilot as providers per role. A memory-and-quota gate chooses model, effort and fallback route for each role. An authority matrix sets what agents decide and what escalates to a human, and independent review plus a security sign-off gate every merge. 980+ commits. It builds real products, such as a personal-finance web app (Next.js, Supabase/PostgreSQL with row-level security) whose LLM assistant queries data through MCP under RLS, covered by 115 test files (unit, property-based, mutation and E2E). The core is public at [agent-studio](https://github.com/lucasqbrandao/agent-studio); the full repository is private.

**AI-orchestrated academic calendar automation**: a Claude Code agent orchestrates a deterministic Python collector (OIDC/Keycloak) that syncs class schedules, quizzes and exam windows to Google Calendar idempotently. 109 pytest tests. By design the agent never touches credentials. The repository is private.

## Stack

- **AI:** LLM agents, MCP, multi-agent orchestration
- **AI tools I use daily:** Claude API and Claude Code, OpenAI Codex, Google Antigravity (Gemini), GitHub Copilot, Perplexity (API and Comet), Meta Muse, Higgsfield and Google Flow (image and video generation)
- **Languages:** Python, Java, TypeScript, SQL
- **Back end:** Spring Boot 3, Spring Batch, REST APIs
- **Front end:** React, Next.js, Material-UI
- **Data:** PostgreSQL/Supabase (RLS), Microsoft SQL Server, IBM Db2
- **Quality and delivery:** JUnit, pytest, Playwright, SonarQube, Jenkins, Docker, OpenShift

## Contact

[LinkedIn](https://www.linkedin.com/in/lucasqbrand%C3%A3o) · Fortaleza, CE, Brazil

---

## Português

Desenvolvedor full stack em Fortaleza, focado em aplicações e agentes com LLM. Construo sistemas de agentes com LLM e a engenharia em volta deles: tool use, MCP, orquestração de vários agentes, limites de autoridade e testes. São 4+ anos de software bancário em produção, em Java, Spring Boot, React e TypeScript. Estou disponível para novas oportunidades.

- **Agent studio:** organização de software conduzida por 80+ papéis de agentes LLM em 6 ambientes, com manifesto único validado, configs para Claude Code, Codex e Antigravity, portão de memória e cota, matriz de alçadas, revisão independente e aprovação de segurança antes de cada merge. 980+ commits. Produz produtos reais, como um app de finanças pessoais (Next.js, Supabase/PostgreSQL com RLS) com assistente LLM via MCP e 115 arquivos de teste. O núcleo é público em [agent-studio](https://github.com/lucasqbrandao/agent-studio); o repositório completo é privado.
- **Automação do calendário acadêmico orquestrada por IA:** agente Claude Code orquestra um coletor Python determinístico (OIDC/Keycloak) que sincroniza com o Google Calendar de forma idempotente; 109 testes pytest; o agente nunca toca em credenciais. Repositório privado.
