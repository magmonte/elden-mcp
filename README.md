# Elden — Conector MCP Jurídico Brasileiro (Jurisprudência Real no Claude e ChatGPT)

O **Elden** é um conector remoto para pesquisar legislação e jurisprudência brasileira em assistentes compatíveis com o Model Context Protocol (MCP). A pesquisa consulta publicações do DJEN, fontes oficiais dos tribunais e legislação do Planalto. O endpoint público é `https://elden.com.br/mcp`. Também há um [plano gratuito permanente, sem cartão](https://elden.com.br/planos).

[![Website](https://img.shields.io/badge/Site-elden.com.br-111827)](https://elden.com.br)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Remote%20OAuth-2563EB)](https://elden.com.br/mcp)
[![Plano Grátis](https://img.shields.io/badge/Plano%20Gr%C3%A1tis-R%24%200%20Permanente-16A34A)](./PLANOS.md)
[![Criptografia](https://img.shields.io/badge/Criptografia-TLS%20%2B%20Repouso-0284C7)](./SECURITY.md)
[![LGPD](https://img.shields.io/badge/LGPD-Zero%20Venda%20de%20Dados-0F766E)](./PRIVACIDADE-LGPD.md)
[![English](https://img.shields.io/badge/Docs-English-4B5563)](./README.en.md)

---

## Elden 1.2

O acervo reunido pelo Elden passa de **50 milhões de registros**. A preparação do acervo para busca inteligente segue em andamento para parte da coleção.

- **Elden 1.2 — Normal (`modo="normal"`)** entrega precisão máxima para fundamentar teses e é exclusivo dos planos pagos (**Essencial**, **Profissional** e **Escritório**).
- **Elden 1.2 Flash (`modo="flash"`)** é a opção rápida para triagem inicial em grandes acervos, disponível em todos os planos (inclusive **Grátis** e acesso sem cadastro) e consumindo **metade da cota (`0,5×`)** nos planos pagos.
- **Fundamentação jurídica** reúne legislação, súmulas, temas e precedentes verificados. Quando disponíveis, o panorama destaca julgados locais e contrários.

As novidades desta etapa estão no [changelog](./CHANGELOG.md). Para ver o histórico de releases do repositório público, consulte [Releases](https://github.com/magmonte/elden-mcp/releases).

---

## Benchmark jurídico (Elden 1.2 e Elden 1.2 Flash)

Comparação cega usando exatamente as mesmas consultas e documentos (**dezenas de milhares de acórdãos, leis e consultas jurídicas brasileiras**), com medição de velocidade em lote congelado (**milhares de acórdãos e centenas de consultas jurídicas**):

| Modelo | Precisão Geral (MRR@10) | Acerto no Top 10 | Velocidade (mesmo lote) |
| :--- | :---: | :---: | :---: |
| **Elden 1.2** | **64,63%** | **79,20%** | 582,4 s |
| **Elden 1.2 Flash** | **62,39%** | **78,17%** | **200,2 s** (`6,6×` vs Qwen3-4B) |
| `Qwen3-Embedding-4B` | 52,05% | 69,72% | 1.312,8 s |
| `pplx-embed-v1-0.6b` | 51,99% | 71,04% | 754,6 s |
| `Qwen3-Embedding-8B` | 50,47% | 69,10% | — |
| `BAAI/bge-m3` | 46,16% | 63,65% | 125,2 s |
| `multilingual-e5-large` | 44,36% | 60,70% | 113,2 s |
| `Amazon Titan v2` | 42,40% | 60,58% | 62,5 s (API) |

Elden e modelos abertos avaliados no mesmo ambiente; Amazon Titan v2 avaliado via API oficial no mesmo lote. Veja os detalhes por categoria (Acórdãos, Áreas do Direito e Legislação) em [elden.com.br/benchmark](https://elden.com.br/benchmark).

---

## O plano gratuito do Elden é um teste temporário?

**Não. O plano Grátis do Elden (R$ 0, sem cartão de crédito) não é um *trial* e não expira nunca.** Ele foi estruturado para uso real contínuo no dia a dia da advocacia, com busca via **Elden 1.2 Flash** e franquia renovada automaticamente em **janelas de 5 horas e limite semanal**.

Se o advogado quiser permanecer indefinidamente no plano gratuito para consultar leis, súmulas, temas e ementas dos acórdãos (até 3 resultados por busca e degustação de 2 usos de `buscar_fundamentacao` a cada 5 horas) usando o estilo forense padrão de peça, ele pode fazê-lo sem cobrança e sem prazo de validade (cada ementa já traz o **link oficial do tribunal** para consulta direta ao inteiro teor na fonte antes de protocolar). Os planos pagos liberam o **Elden 1.2 Normal** (precisão máxima), o **Flash consumindo metade da cota**, o **inteiro teor das decisões e conferência literal de citações (`conferir_transcricao`, `dossie_precedente`, `pesquisar_questao`)**, **criação e edição de estilos próprios de escrita**, **busca profunda (8 a 15 resultados por eixo)**, **adiantamento de limite** em picos de demanda e **memória processual entre conversas**, com cancelamento online em [elden.com.br/conta](https://elden.com.br/conta).

| Plano | Preço | Expiração / Cartão | Principais entregas |
| :--- | :--- | :--- | :--- |
| **Grátis** | **R$ 0 / mês** | **Não expira nunca** · Sem cartão | **Elden 1.2 Flash**; até **3 resultados por busca**; degustação de **`buscar_fundamentacao` (2 usos / 5h)**; estilo forense padrão (somente leitura); histórico de **7 dias**; janelas de 5h e semanais (a própria IA avisa ao bater o limite). |
| **Essencial** | **R$ 29,90 / mês** | Mensal · Garantia de 7 dias (CDC) | **Elden 1.2 Normal + Flash** (Flash gasta metade da cota); **`buscar_fundamentacao` liberado**, `dossie_precedente`, `pesquisar_questao` e `conferir_transcricao`; até **8 resultados/busca**; adiantamento de limite; **5 estilos de escrita próprios** (criar/editar, inclusive a partir de PDF seu); **memória entre conversas (até 100 anotações)**; histórico de **30 dias**. |
| **Profissional** | **R$ 69,90 / mês** | Mensal · Garantia de 7 dias (CDC) | **Elden 1.2 Normal + Flash** (Flash gasta metade da cota); todas as ferramentas sem trava e até **15 resultados/busca**; **5× o uso do Essencial**; adiantamento de limite e prioridade máxima; **memória ampla (até 5.000 anotações)**; **20 estilos de escrita próprios** (inclusive a partir de PDF seu); histórico de **12 meses**. |
| **Escritório** | Sob consulta | B2B · Gestão por administrador | **Elden 1.2 Normal + Flash** (Flash gasta metade da cota); memória compartilhada (até 20.000 anotações), até 50 estilos da banca e gerenciamento de membros pelo administrador. |

> Veja o comparativo completo frente ao Jusbrasil (Jus IA), Jurídico AI, JurisHand e Turivius em [PLANOS.md](./PLANOS.md).

---

## Como conectar o Elden no Claude, ChatGPT e outras IAs?

Você pode começar **imediatamente sem login ou cadastro** apontando seu cliente MCP para `https://elden.com.br/mcp` (pesquisa jurídica pública com **Elden 1.2 Flash** liberada até **1.000 consultas/dia por IP**, `30/min` e `1/s`), ou criar uma conta e conectar por **OAuth** (Google ou e-mail). Estilos próprios, **Elden 1.2 Normal** e memória entre conversas estão nos planos pagos.

| Plataforma de IA | Planos compatíveis com o Elden | Como conectar | Observação transparente |
| :--- | :--- | :--- | :--- |
| **Claude** (Anthropic) | **Todos os planos (inclusive Grátis)** | Botão de 1 clique em [elden.com.br/criar-conta](https://elden.com.br/criar-conta) ou `/mcp` no Claude Code | **Caminho recomendado:** funciona imediatamente mesmo na conta gratuita do Claude. |
| **ChatGPT** (OpenAI) | **Pro, Business, Enterprise e Edu** (web) | Conectores personalizados na versão web do ChatGPT | **Restrição da OpenAI:** não funciona em contas pessoais (Free/Plus) nem no aplicativo móvel. |
| **Gemini** (Google) | Versão web (em testes) | Conectores personalizados na web | Recurso recente do Google; caso ocorra instabilidade, utilize o Claude. |
| **Outros clientes MCP** | Perplexity, Cursor, Mistral, Ollama | Configuração MCP remota (`https://elden.com.br/mcp`) | Compatível com qualquer cliente que suporte MCP remoto com OAuth. |

Consulte o passo a passo completo em [CONECTAR.md](./CONECTAR.md) e o manifesto técnico em [mcp.json](./mcp.json).

---

## Segurança, Criptografia e Privacidade (LGPD e Sigilo Profissional)

O Elden foi projetado para que **advogados e escritórios possam utilizar a plataforma sem medo**, unindo minimização estrita de dados, criptografia e compromisso absoluto de confidencialidade ([Política de Privacidade v1.0](https://elden.com.br/privacidade)):

* **Criptografia em trânsito e em repouso:** toda comunicação com `https://elden.com.br/mcp` usa **HTTPS/TLS**; anotações de memória contextual e cópias de segurança são armazenadas de forma **cifrada e isoladas por conta**; chaves de acesso e tokens OAuth são protegidos por **hash irreversível**, com **revogação em tempo real** pelo usuário.
* **Não é necessário enviar dados sensíveis:** **você não precisa enviar autos integrais, contratos, nomes de partes, CPF/RG ou anexos sigilosos** ao Elden. O servidor recebe apenas os parâmetros objetivos da pesquisa em **tese jurídica**, mantendo autos e documentos exclusivamente no provedor de IA de sua escolha.
* **Tratamento e segurança específicos + zero comercialização de dados:** todo dado que chega ao serviço recebe tratamento dedicado de segurança e isolamento por conta; mesmo que o usuário inclua alguma informação sensível em uma busca ou anotação, **nós nunca vendemos, alugamos, cedemos para publicidade ou comercializamos nenhum dado**. Suas memórias e preferências são isoladas por conta, sem rastreadores publicitários, e podem ser apagadas diretamente por você a qualquer momento.

Mais detalhes técnicos e regulatórios (OAB / CNJ / LGPD) em [SECURITY.md](./SECURITY.md) e [PRIVACIDADE-LGPD.md](./PRIVACIDADE-LGPD.md).

---

## Documentação e Recursos do Repositório

* [PLANOS.md](./PLANOS.md) — Planos, limites em janelas de 5 horas e semanais, garantia de 7 dias e comparativo de preços no mercado brasileiro.
* [CONECTAR.md](./CONECTAR.md) — Guia de ativação no Claude (grátis), ChatGPT (Pro/Business/Enterprise/Edu), Gemini e Claude Code.
* [SECURITY.md](./SECURITY.md) — Princípios de segurança, criptografia e canal oficial para relato de vulnerabilidades.
* [PRIVACIDADE-LGPD.md](./PRIVACIDADE-LGPD.md) — Fluxo de dados, zero comercialização, LGPD, sigilo advocatício e diretrizes da OAB/CNJ.
* [datajud-local/](./datajud-local/README.md) — Conector MCP local em Python puro para consultar andamentos processuais na API pública do DataJud (CNJ) com a sua própria chave.
* [CHANGELOG.md](./CHANGELOG.md) — Histórico público de atualizações do acervo, modelos próprios e integrações.
* [server.json](./server.json) e [mcp.json](./mcp.json) — Manifestos de especificação MCP para diretórios e clientes compatíveis.
* [README.en.md](./README.en.md) — English overview for international MCP directories and legal ops teams.

---

## Guias, Benchmark e Artigos Oficiais (`elden.com.br`)

Recursos públicos curados para avaliar o conector MCP do Elden, comparar planos e consultar guias técnicos e regulatórios sobre IA jurídica no Brasil:

* **Páginas principais:** [Planos e Preços](https://elden.com.br/planos) · [Benchmark jurídico Elden 1.2](https://elden.com.br/benchmark) · [Blog Técnico e Jurídico](https://elden.com.br/blog/)
* **Artigos publicados:**
  * [Gemini 4 Neon no Direito e na advocacia: preços, desempenho e comparativo com GPT-6.2 e Claude 5](https://elden.com.br/blog/gemini-4-neon-no-direito-e-na-advocacia/)
  * [GPT-6.2 Astra e GPT-6.2 Sol: o que muda no preço, no desempenho e no uso pela advocacia brasileira](https://elden.com.br/blog/gpt-6-2-astra-e-sol-lancamento-advocacia-brasileira/)
  * [MCP de jurisprudência brasileira para Claude e ChatGPT: guia prático para advogados](https://elden.com.br/blog/mcp-jurisprudencia-brasileira-para-claude-e-chatgpt/)
  * [Como conferir citação de acórdão com IA sem alucinação antes de protocolar](https://elden.com.br/blog/como-conferir-citacao-de-acordao-com-ia-sem-alucinacao/)
  * [Como pesquisar jurisprudência do STJ e STF no Claude grátis com fonte oficial](https://elden.com.br/blog/como-pesquisar-jurisprudencia-stj-stf-claude-gratis/)
  * [Famílias de IA em novembro de 2026: mapa técnico completo por provedor e projeções para a advocacia](https://elden.com.br/blog/familias-de-modelos-ia-novembro-2026/)
  * [Gemini 4 na advocacia: Carbon, Hydrogen, Argon e 3.8 Flash antes e depois do reajuste](https://elden.com.br/blog/gemini-4-na-advocacia-carbon-hydrogen-argon-flash/)
  * [Claude 5 na advocacia: Fable 5.2, Opus 5.5, Sonnet 5.5 e Haiku 5.5 comparados para o escritório](https://elden.com.br/blog/claude-5-na-advocacia-fable-opus-sonnet-haiku/)
  * [GPT-6 na advocacia: Astra, Sol, Terra, Luna e GPT-5.5 comparados em preço, contexto e uso no escritório](https://elden.com.br/blog/gpt-6-na-advocacia-astra-sol-terra-luna/)
  * [Meta Muse na advocacia: Wonder, Wonder Full, Spark 1.3, Ember e Spark Open em detalhe](https://elden.com.br/blog/meta-muse-na-advocacia-wonder-spark-ember/)
  * [DeepSeek, Kimi, GLM e MiniMax na advocacia: guia das IAs asiáticas de pesos abertos em novembro de 2026](https://elden.com.br/blog/ias-asiaticas-pesos-abertos-advocacia-deepseek-kimi-glm-minimax/)
  * [Qwen 4 chegou: o que muda na IA jurídica e o que esperar dos próximos anos](https://elden.com.br/blog/qwen-4-e-futuras-projecoes-ia-juridica/)
  * [Melhores modelos de IA para advocacia em novembro de 2026: Gemini 4, Muse Wonder, Claude 5.5, GPT-6, Kimi e DeepSeek com dados conferidos](https://elden.com.br/blog/melhores-modelos-ia-para-advocacia-2026/)
  * [Elden no GitHub: como funciona o plano gratuito permanente e por que ele não é um teste](https://elden.com.br/blog/elden-no-github-e-plano-gratis-permanente/)
  * [Além de citar acórdãos: como conectar sua IA ao ordenamento jurídico brasileiro](https://elden.com.br/blog/como-deixar-ia-mais-inteligente-em-direito-brasileiro/)
  * [Jurisprudência inventada por IA: o que os tribunais têm decidido](https://elden.com.br/blog/tribunais-e-citacoes-inventadas-por-ia/)
  * [OAB aprova recomendações sobre IA generativa na advocacia](https://elden.com.br/blog/oab-recomendacoes-para-uso-de-ia/)
  * [Resolução CNJ n. 615: IA no Judiciário e advocacia](https://elden.com.br/blog/cnj-resolucao-615-ia-no-judiciario/)

---

**Links oficiais:** [Site](https://elden.com.br) · [Planos](https://elden.com.br/planos) · [Benchmark](https://elden.com.br/benchmark) · [Criar conta grátis](https://elden.com.br/criar-conta) · [Blog](https://elden.com.br/blog/) · [Termos de Uso](https://elden.com.br/termos) · [Privacidade](https://elden.com.br/privacidade)

> Se o Elden ajudou você a evitar uma citação inventada ou economizar tempo na pesquisa de jurisprudência, deixe uma ⭐ **Star** neste repositório para ajudar outros advogados a encontrarem o projeto.
