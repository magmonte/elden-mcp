# Elden — Brazilian Legal MCP Server (Verified Case Law & Legislation for Claude and ChatGPT)

**Elden** is a remote Model Context Protocol (MCP) connector for Brazilian legislation and case law. It searches official DJEN and court publications and federal legislation from Planalto. The public endpoint is `https://elden.com.br/mcp`.

[Versão em Português (README.md)](./README.md)

## Elden 1.2

Elden has assembled a collection of **more than 50 million records**. Preparing the remaining records for intelligent search is still underway.

- **Elden 1.2 — Normal (`modo="normal"`)** delivers maximum precision for building legal arguments and is exclusive to paid plans (**Essencial**, **Profissional**, and **Escritório**).
- **Elden 1.2 Flash (`modo="flash"`)** is the fast option for initial triage across large collections, available on every plan (including the **Free** tier and unauthenticated public access) while consuming **half the quota (`0.5×`)** on paid plans.
- **Legal research overview** brings together legislation, court summaries, leading decisions and precedents, with local and contrary precedents highlighted where available.

See the [changelog](./CHANGELOG.md) and the [repository's release history](https://github.com/magmonte/elden-mcp/releases). Security and data handling are documented in [SECURITY.md](./SECURITY.md) and [PRIVACIDADE-LGPD.md](./PRIVACIDADE-LGPD.md).

## Legal Benchmark (Elden 1.2 & Elden 1.2 Flash)

Blind head-to-head evaluation on the same queries and documents (**tens of thousands of court rulings, statutes, and legal queries**), plus wall-clock speed on a frozen batch (**thousands of court rulings and hundreds of legal queries**):

| Model | Overall Precision (MRR@10) | Top-10 Hit Rate | Speed (same batch) |
| :--- | :---: | :---: | :---: |
| **Elden 1.2** | **64.63%** | **79.20%** | 582.4 s |
| **Elden 1.2 Flash** | **62.39%** | **78.17%** | **200.2 s** (`6.6×` vs Qwen3-4B) |
| `Qwen3-Embedding-4B` | 52.05% | 69.72% | 1,312.8 s |
| `pplx-embed-v1-0.6b` | 51.99% | 71.04% | 754.6 s |
| `Qwen3-Embedding-8B` | 50.47% | 69.10% | — |
| `BAAI/bge-m3` | 46.16% | 63.65% | 125.2 s |
| `multilingual-e5-large` | 44.36% | 60.70% | 113.2 s |
| `Amazon Titan v2` | 42.40% | 60.58% | 62.5 s (API) |

Elden and open models evaluated in the same environment; Amazon Titan v2 evaluated via official API on the same batch. Full per-category breakdown (Case Law, Legal Areas, Federal Statutes) at [elden.com.br/benchmark](https://elden.com.br/benchmark).

---

- **Permanent Free Tier:** Not a limited-time trial. Runs on **Elden 1.2 Flash**, with quotas resetting in **5-hour rolling windows and weekly cycles** (up to 3 results per search, standard read-only briefing style, and 2 uses per 5h of the unified `buscar_fundamentacao` tool; the AI notifies the user upon hitting the cap). Paid plans — **Essencial** (R$ 29.90/month: **Elden 1.2 Normal + Flash** with Flash at half quota, 5 custom writing styles including from your PDFs, strategy/verification tools, limit advances, up to 8 results/search, and **100 cross-conversation memory notes**) and **Profissional** (R$ 69.90/month: **Elden 1.2 Normal + Flash** with Flash at half quota, 5x quota, 20 custom styles including from your PDFs, up to 15 results/search, and up to **5,000 memory notes**) — include self-serve online cancellation at [elden.com.br/conta](https://elden.com.br/conta).

---

## Compatibility

| AI Platform | Supported Plans | Connection |
| :--- | :--- | :--- |
| **Claude** (Anthropic) | **All plans (including Free)** | 1-click OAuth at [elden.com.br/criar-conta](https://elden.com.br/criar-conta) or `claude mcp add --transport http elden https://elden.com.br/mcp` |
| **ChatGPT** (OpenAI) | **Pro, Business, Enterprise & Edu** (web) | Custom connectors on ChatGPT web *(OpenAI restricts custom MCPs on Free/Plus and mobile apps)* |
| **Other MCP Clients** | Perplexity, Cursor, Mistral, Ollama | Remote `streamable-http` MCP at `https://elden.com.br/mcp` (see [`mcp.json`](./mcp.json)) |

---

## Official Pages, Benchmark & Blog Articles (`elden.com.br`)

Curated public links for evaluating Elden's legal MCP server, pricing, benchmark results, and regulatory guidance in Brazil (Portuguese):

- **Core Pages:** [Plans & Pricing](https://elden.com.br/planos) · [Elden 1.2 legal benchmark](https://elden.com.br/benchmark) · [Elden Legal & Technical Blog](https://elden.com.br/blog/)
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
