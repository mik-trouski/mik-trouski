### Hi, I'm Mikita

Lead Frontend Engineer at a product company building a monetization platform for mobile apps.

- Own the frontend of its analytics dashboard (Vue, TypeScript) from PRD review to release, and trace production errors in Sentry to root causes.
- Wrote the plan for a phased migration from Vue 2 to Vue 3 and lead it between feature releases: dependency and security fixes first, then tests before each rewrite, then one small framework switch.
- Built and run a spec-driven agentic harness in Claude Code that takes a ticket to a merged fix: subagents for spec, code and review, Playwright checks in the browser where needed, and my approval at each gate. Only the code agent can change the source: a hook blocks the others. 70+ bug fixes shipped through it.
- Run weekly error analysis on the agents: each failure is traced to a root cause, and recurring ones become hooks and checks, not more prompt text. I measured the review agent against what happened after merge: later fixes, bugs found by others, and QA returns.

Before that, 4+ years in e-commerce: 5+ production stores on Vue Storefront and Magento 2, across three generations of the stack, from Vue 2 to Nuxt 3.

These days I'm interested in how systems, products and processes are built, and how they change around AI agents: the engineer's own work, and where humans stay in the loop. With agents, I rely on evals and error analysis: find the failure modes, fix them, measure the result.

Happy to talk — reach me on [LinkedIn](https://www.linkedin.com/in/mikpiatrouski/).

## Projects

- **[ai-research-agent](https://github.com/mik-trouski/ai-research-agent)**: a research agent on the Claude Agent SDK, tested as a single agent and as a coordinator over subagents. Every quote is checked on its page, and an LLM judge marks whether it supports the claim. The result: the coordinator finds more, but is not more accurate. It found 3× more supported claims for 5.6× the cost.

## Stack

**Frontend:** ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Vue.js](https://img.shields.io/badge/Vue.js-35495E?style=flat-square&logo=vuedotjs&logoColor=4FC08D) ![Nuxt](https://img.shields.io/badge/Nuxt-020420?style=flat-square&logo=nuxt&logoColor=00DC82) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vuex](https://img.shields.io/badge/Vuex-35495E?style=flat-square&logo=vuedotjs&logoColor=4FC08D) ![Pinia](https://img.shields.io/badge/Pinia-FFD859?style=flat-square&logo=pinia&logoColor=black) ![Redux](https://img.shields.io/badge/Redux-764ABC?style=flat-square&logo=redux&logoColor=white) ![ECharts](https://img.shields.io/badge/ECharts-AA344D?style=flat-square&logo=apacheecharts&logoColor=white) ![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white) ![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white)  
**Backend:** ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)  
**AI & tooling:** ![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white) ![Claude Agent SDK](https://img.shields.io/badge/Claude%20Agent%20SDK-191919?style=flat-square&logo=anthropic&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white) ![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
