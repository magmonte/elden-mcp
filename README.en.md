# Elden — Brazilian Legal MCP Server (Verified Case Law & Legislation for Claude and ChatGPT)

**Elden** is a remote Model Context Protocol (MCP) connector for Brazilian legislation and case law. It searches official DJEN and court publications and federal legislation from Planalto. The public endpoint is `https://elden.com.br/mcp`.

[Versão em Português (README.md)](./README.md)

## Elden 1.2

Elden has assembled a collection of **more than 50 million records**. Preparing the remaining records for semantic search is still underway.

- **Normal (`modo="normal"`)** is the default in `pesquisa_juridica` and `buscar_fundamentacao`. Searches that rerank results use a second relevance-scoring step.
- **Flash (`modo="flash"`)** skips that step for initial triage.
- **Legal research overview** brings together legislation, court summaries, leading decisions and precedents, with local and contrary precedents highlighted where available.

See the [changelog](./CHANGELOG.md) and the [repository's release history](https://github.com/magmonte/elden-mcp/releases). Security and data handling are documented in [SECURITY.md](./SECURITY.md) and [PRIVACIDADE-LGPD.md](./PRIVACIDADE-LGPD.md).

- **Permanent Free Tier:** Not a limited-time trial. Usage quotas reset in **5-hour rolling windows and weekly cycles** (with up to 3 results per search, standard read-only briefing style, and 2 uses per 5h of the unified `buscar_fundamentacao` tool; the AI notifies the user upon hitting the cap). Paid plans — **Essencial** (R$ 29.90/month: 5 custom writing styles (including from your PDFs), strategy/verification tools, limit advances, up to 8 results/search, and **100 cross-conversation memory notes**) and **Profissional** (R$ 69.90/month: 5x quota, 20 custom styles (including from your PDFs), up to 15 results/search, and up to **5,000 memory notes**) — unlock full customization and deeper retrieval.

---

## Compatibility

| AI Platform | Supported Plans | Connection |
| :--- | :--- | :--- |
| **Claude** (Anthropic) | **All plans (including Free)** | 1-click OAuth at [elden.com.br/criar-conta](https://elden.com.br/criar-conta) or `claude mcp add --transport http elden https://elden.com.br/mcp` |
| **ChatGPT** (OpenAI) | **Pro, Business, Enterprise & Edu** (web) | Custom connectors on ChatGPT web *(OpenAI restricts custom MCPs on Free/Plus and mobile apps)* |
| **Other MCP Clients** | Perplexity, Cursor, Mistral, Ollama | Remote `streamable-http` MCP at `https://elden.com.br/mcp` (see [`mcp.json`](./mcp.json)) |

---

## Official Pages, Benchmark & Blog Articles (`elden.com.br`)

Curated public links for evaluating Elden's legal MCP server, pricing, past evaluations, and regulatory guidance in Brazil (Portuguese):

- **Core Pages:** [Plans & Pricing](https://elden.com.br/planos) · [Historical legal AI benchmark](https://elden.com.br/benchmark) · [Elden Legal & Technical Blog](https://elden.com.br/blog/)
- **Published Blog Articles:**
  - [GPT-6.2 Astra and GPT-6.2 Sol: Pricing, Performance, Astra for Law, and Brazilian Legal Practice](https://elden.com.br/blog/gpt-6-2-astra-e-sol-lancamento-advocacia-brasileira/)
  - [Brazilian Case Law MCP for Claude and ChatGPT: Practical Guide for Lawyers](https://elden.com.br/blog/mcp-jurisprudencia-brasileira-para-claude-e-chatgpt/)
  - [How to Verify Court Ruling Citations with AI Without Hallucinations](https://elden.com.br/blog/como-conferir-citacao-de-acordao-com-ia-sem-alucinacao/)
  - [How to Research STJ and STF Case Law in Free Claude with Official Sources](https://elden.com.br/blog/como-pesquisar-jurisprudencia-stj-stf-claude-gratis/)
  - [AI Model Families in November 2026: Technical Map by Provider & Legal Projections](https://elden.com.br/blog/familias-de-modelos-ia-novembro-2026/)
  - [Google Gemini 4 in Legal Practice: Carbon, Hydrogen, Argon & 3.8 Flash](https://elden.com.br/blog/gemini-4-na-advocacia-carbon-hydrogen-argon-flash/)
  - [Anthropic Claude 5 in Legal Practice: Fable 5.2, Opus 5.5, Sonnet 5.5 & Haiku 5.5](https://elden.com.br/blog/claude-5-na-advocacia-fable-opus-sonnet-haiku/)
  - [OpenAI GPT-6 in Legal Practice: Astra, Sol, Terra, Luna & GPT-5.5](https://elden.com.br/blog/gpt-6-na-advocacia-astra-sol-terra-luna/)
  - [Meta Muse in Legal Practice: Wonder, Spark 1.3, Ember & Spark Open 816B](https://elden.com.br/blog/meta-muse-na-advocacia-wonder-spark-ember/)
  - [Asian & Open-Weights AI Models in Legal Practice: DeepSeek V4.1, Kimi K3.1, GLM-5.3 & MiniMax M3](https://elden.com.br/blog/ias-asiaticas-pesos-abertos-advocacia-deepseek-kimi-glm-minimax/)
  - [Qwen 4 Is Here: What Changes in Legal AI and Future Outlook](https://elden.com.br/blog/qwen-4-e-futuras-projecoes-ia-juridica/)
  - [Best AI Models for Legal Practice in November 2026 (Verified Data)](https://elden.com.br/blog/melhores-modelos-ia-para-advocacia-2026/)
  - [Elden on GitHub: How the Permanent Free Tier Works and Why It Is Not a Trial](https://elden.com.br/blog/elden-no-github-e-plano-gratis-permanente/)
  - [Beyond Citing Rulings: Connecting Your AI to Brazilian Law via MCP](https://elden.com.br/blog/como-deixar-ia-mais-inteligente-em-direito-brasileiro/)
  - [AI-Fabricated Case Law: What Brazilian Courts Have Decided](https://elden.com.br/blog/tribunais-e-citacoes-inventadas-por-ia/)
  - [OAB Recommendation No. 001/2024 on Generative AI in Legal Practice](https://elden.com.br/blog/oab-recomendacoes-para-uso-de-ia/)
  - [CNJ Resolution No. 615/2025: AI in the Brazilian Judiciary](https://elden.com.br/blog/cnj-resolucao-615-ia-no-judiciario/)

---

Full Portuguese documentation: [README.md](./README.md) · [PLANOS.md](./PLANOS.md) · [CONECTAR.md](./CONECTAR.md) · [PRIVACIDADE-LGPD.md](./PRIVACIDADE-LGPD.md).

---

*If Elden helped you catch a fabricated citation or speed up legal research, consider leaving a ⭐ Star on this repository so more lawyers can find it.*
