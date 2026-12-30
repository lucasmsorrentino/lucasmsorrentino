### Hi, I'm Lucas 👋

**I build LLM agents, RAG and GraphRAG systems, and automation for document-heavy, regulated workflows.**

I hold a technologist degree in Systems Analysis and Development (UNINTER) and a postgraduate specialization in Applied Artificial Intelligence (UFPR), and I'm now pursuing a second one, in Generative AI (UFPR). At the Paraná State Court of Audit (TCE-PR), I'm an AI developer intern in CAUD, in partnership with the Innovation Studio, building generative AI tools that support audit work. I've been a public servant at the Federal University of Paraná (UFPR) since 2017, where I research AI for administrative processes. I also hold a BA in Social Sciences and spent three years on household surveys and territorial mapping at IBGE, Brazil's national statistics office.

I like systems that show where every answer came from and leave the decision with the person who is accountable for it.

Curitiba, Brazil (UTC−3) · [LinkedIn](https://www.linkedin.com/in/lucas-martins-sorrentino/)

---

#### Featured projects

| Project | What it does | Stack |
|---|---|---|
| [**UFPR GraphRAG**](https://github.com/lucasmsorrentino/ufpr_graphrag) | Search over UFPR regulations and the Graphic Design course documents with one database: Neo4j holds the graph (cites, revokes, amends, in force) and the vectors. The agent cites every source and says whether a rule is in force, but never decides requests. Page with chat and graph view, read-only API and Cypher, MCP server for agents. 1,816 documents, 53,037 chunks, 4,712 tests. [Live](https://ufpr-graphrag.tail9f5159.ts.net) | Neo4j, FastAPI, MCP, LangChain/LangGraph, embeddinggemma |
| [**AI_Personal_Trainer_App**](https://github.com/lucasmsorrentino/AI_Personal_Trainer_App) | An AI acting as a personal strength coach: an LLM plans the training, rules in code validate it, and a Flutter app (fork of wger) trains offline on Android. | Python, Flutter, PowerSync, Docker |
| [**ufpr-rag-api**](https://github.com/lucasmsorrentino/ufpr-rag-api) | Q&A over ~3,400 UFPR regulations (35k indexed chunks) with mandatory source citation. Two VMs on Oracle Cloud: the model sits on a private network with no exposed port. [Live app](https://ufpr-rag.tail9f5159.ts.net) | FastAPI, LanceDB, multilingual-e5-large, NVIDIA NIM |
| [**monitor_concursos_ti**](https://github.com/lucasmsorrentino/monitor_concursos_ti) | Hybrid deterministic + LLM monitor across three public job exam sources: deterministic parsing for high-volume listings, LLM extraction for unstructured prose, cross-source entity deduplication, per-source health diagnostics, and Telegram alerts only when the exam stage advances. 272 tests. | Python, LangChain (Ollama / LiteLLM / Claude), BeautifulSoup, SQLite, pytest |
| [**AgenteAgenda**](https://github.com/lucasmsorrentino/AgenteAgenda) | Personal Telegram agent connecting Google Calendar and the notes vault (Obsidian), with natural-language recurrence and semantic search over notes. | Python, Claude Code (headless), APScheduler |
| [**observatorio-digital-bigdata-arch**](https://github.com/lucasmsorrentino/observatorio-digital-bigdata-arch) | Lambda architecture for monitoring disinformation and bot networks on social media. | Kafka, Spark, HDFS, polyglot persistence |
| [**agente-normas-ufpr**](https://github.com/lucasmsorrentino/agente-normas-ufpr) | Agent that answers questions about UFPR regulations: it cites the rule, says whether it is in force on the date asked and never decides the request. Runs an open model on Colab, no API key. | LangChain, LangGraph, MCP, Ollama |
| [**busca-normas-ufpr**](https://github.com/lucasmsorrentino/busca-normas-ufpr) | Study: does the official one-line summary find the resolution? A ladder of retrieval methods, from TF-IDF and BM25 to vectors, fusion and LLM re-ranking. | BM25, RRF, embeddings, GitHub Actions |
| [**pklot-troca-lm-head**](https://github.com/lucasmsorrentino/pklot-troca-lm-head) | Swaps the LM head of GIT for a binary head to classify parking spots on PKLot; holds F1 0.993 when the parking lot changes, against 0.944 for a MobileNetV3. | PyTorch, Transformers |
| [**appCreche** (CMEI Conecta)](https://github.com/lucasmsorrentino/appCreche) | Digital diary between public daycare centers and families: staff post notices and log routines and health, each family sees only their own children (enforced in the API). Browser demo mode. | Flutter, FastAPI, SQLModel, JWT |

Also: [ProdGenAI](https://github.com/lucasmsorrentino/ProdGenAI) (Llama 3.3 70B chatbot in production), [visuDados-storyTelling](https://github.com/lucasmsorrentino/visuDados-storyTelling) (SUS data storytelling) and [coachman](https://github.com/lucasmsorrentino/coachman) (a maze game in Python that runs in the browser).

#### Research

**Specialization thesis** (Applied AI, UFPR, 2026): *Generative AI agents for automating bureaucratic processes: scientific foundations and a self-optimization strategy.* Advisor: Prof. Jaime Wojciechowski, PhD.

**Thesis prototype** (private code): a LangGraph multi-agent pipeline that classifies administrative requests, retrieves the applicable rules through vector RAG (34k chunks, with RAPTOR) and a Neo4j knowledge graph (1,757 nodes, tracking whether each rule is still in force), and drafts replies for human review. Nothing goes out without a person's approval. It includes a deterministic playbook for recurring cases, a memory of past mistakes and 897 automated tests.

Some projects are private because they involve institutional systems. I'm happy to walk through them in a conversation.

Interests: human-in-the-loop LLM agents, automatic prompt optimization, hybrid vector-graph RAG over regulatory documents, and computational social science (disinformation, algorithmic pricing, health inequalities).

#### Toolbox

**LLM agents:** LangGraph (multi-agent, parallel fan-out), Pydantic AI, Claude Agent SDK, Claude Code (skills, hooks, subagents, headless mode), tool calling, Microsoft Copilot Studio<br>
**Agent patterns:** RAG, GraphRAG, RAPTOR, Self-Refine, Reflexion, model cascading with fallback, human-in-the-loop review, prompt-injection guardrails<br>
**Model providers:** Anthropic, OpenAI and Azure OpenAI, Google Gemini, NVIDIA NIM, OpenRouter, DeepSeek, MiniMax and local models via Ollama, routed through LiteLLM<br>
**Data & retrieval:** Python, LangChain, LanceDB, Milvus, Pinecone, Neo4j, TensorFlow/Keras, PyTorch, pandas, R<br>
**Backend & infra:** FastAPI, Flask, SQL Server, SQLite, Docker, Oracle Cloud, Tailscale<br>
**Also:** JavaScript, Flutter, C#/.NET, Microsoft Power Platform, Playwright, browser-use, Hermes and OpenCode

#### Education

- Postgraduate Specialization in Generative AI, UFPR (2026–2027, in progress)
- Postgraduate Specialization in Applied Artificial Intelligence, UFPR (2025–2026)
- Technologist degree in Systems Analysis and Development, UNINTER (2023–2025)
- BA in Social Sciences, UFPR (2006–2012)

<details>
<summary><b>Versão em português</b></summary>

<br>

**Construo agentes de LLM, sistemas de RAG e automações para processos regulados e cheios de documentos.**

Sou tecnólogo em Análise e Desenvolvimento de Sistemas (UNINTER) e especialista em Inteligência Artificial Aplicada (UFPR), e curso uma segunda especialização, em IA Generativa (UFPR). No Tribunal de Contas do Estado do Paraná (TCE-PR), sou estagiário de desenvolvimento de IA na CAUD, em parceria com o Estúdio de Inovação, e desenvolvo ferramentas de IA generativa de apoio à auditoria. Sou servidor da Universidade Federal do Paraná (UFPR) desde 2017, onde pesquiso IA para processos administrativos. Também sou bacharel em Ciências Sociais e trabalhei três anos no IBGE, com pesquisas domiciliares e base territorial.

Gosto de sistemas que mostram de onde tiraram cada resposta e que deixam a decisão com quem é responsável por ela.

Curitiba, Brasil · [LinkedIn](https://www.linkedin.com/in/lucas-martins-sorrentino/)

#### Projetos em destaque

| Projeto | O que faz | Stack |
|---|---|---|
| [**UFPR GraphRAG**](https://github.com/lucasmsorrentino/ufpr_graphrag) | Consulta às normas da UFPR e aos documentos do curso de Design Gráfico com um banco só: o Neo4j guarda o grafo (cita, revoga, altera, vigência) e os vetores. O agente cita a fonte de cada afirmação e diz se a norma vale, mas não decide pedidos. Página com chat e visualização do grafo, API e Cypher só de leitura, servidor MCP para agentes. 1.816 documentos, 53.037 trechos, 4.712 testes. [No ar](https://ufpr-graphrag.tail9f5159.ts.net) | Neo4j, FastAPI, MCP, LangChain/LangGraph, embeddinggemma |
| [**AI_Personal_Trainer_App**](https://github.com/lucasmsorrentino/AI_Personal_Trainer_App) | Uma IA no papel de treinador pessoal de força: o LLM planeja o treino, regras em código validam e um app Flutter (fork do wger) treina offline no Android. | Python, Flutter, PowerSync, Docker |
| [**ufpr-rag-api**](https://github.com/lucasmsorrentino/ufpr-rag-api) | Perguntas e respostas sobre ~3.400 normas da UFPR (35 mil trechos indexados), com citação obrigatória da fonte. Duas VMs na Oracle Cloud: o modelo fica numa rede privada, sem porta exposta. [App no ar](https://ufpr-rag.tail9f5159.ts.net) | FastAPI, LanceDB, multilingual-e5-large, NVIDIA NIM |
| [**monitor_concursos_ti**](https://github.com/lucasmsorrentino/monitor_concursos_ti) | Monitor híbrido (determinístico + LLM) em três fontes de concursos públicos: parsing determinístico para listagens de alto volume, extração via LLM para prosa livre, deduplicação de órgãos entre fontes, diagnóstico de saúde por fonte e alertas no Telegram só quando a fase avança. 272 testes. | Python, LangChain (Ollama / LiteLLM / Claude), BeautifulSoup, SQLite, pytest |
| [**AgenteAgenda**](https://github.com/lucasmsorrentino/AgenteAgenda) | Agente pessoal no Telegram que liga Google Calendar e a base de notas (Obsidian), com recorrência em linguagem natural e busca semântica nas notas. | Python, Claude Code (headless), APScheduler |
| [**observatorio-digital-bigdata-arch**](https://github.com/lucasmsorrentino/observatorio-digital-bigdata-arch) | Arquitetura Lambda para monitorar desinformação e redes de bots em mídias sociais. | Kafka, Spark, HDFS, persistência poliglota |
| [**agente-normas-ufpr**](https://github.com/lucasmsorrentino/agente-normas-ufpr) | Agente que responde sobre as normas da UFPR: cita a norma, diz se ela vale na data da consulta e nunca decide o pedido. Modelo aberto no Colab, sem chave de API. | LangChain, LangGraph, MCP, Ollama |
| [**busca-normas-ufpr**](https://github.com/lucasmsorrentino/busca-normas-ufpr) | Estudo: a ementa oficial acha a resolução? Uma escada de métodos de busca, do TF-IDF e BM25 aos vetores, fusões e reordenamento por LLM. | BM25, RRF, embeddings, GitHub Actions |
| [**pklot-troca-lm-head**](https://github.com/lucasmsorrentino/pklot-troca-lm-head) | Troca a LM Head do GIT por uma cabeça binária para classificar vagas do PKLot; mantém F1 de 0,993 ao trocar de estacionamento, contra 0,944 de uma MobileNetV3. | PyTorch, Transformers |
| [**appCreche** (CMEI Conecta)](https://github.com/lucasmsorrentino/appCreche) | Agenda digital entre creche pública e famílias: a equipe publica avisos e registra rotina e saúde, e cada família vê só os próprios filhos (regra garantida na API). Modo demonstração no navegador. | Flutter, FastAPI, SQLModel, JWT |

Também: [ProdGenAI](https://github.com/lucasmsorrentino/ProdGenAI) (chatbot com Llama 3.3 70B em produção), [visuDados-storyTelling](https://github.com/lucasmsorrentino/visuDados-storyTelling) (storytelling com dados do SUS) e [coachman](https://github.com/lucasmsorrentino/coachman) (jogo de labirinto em Python que roda no navegador).

#### Pesquisa

**TCC da especialização** (IA Aplicada, UFPR, 2026): *Agentes de IA generativa para automação de processos burocráticos: fundamentos científicos e estratégia de auto-otimização.* Orientador: Prof. Dr. Jaime Wojciechowski.

**Protótipo do TCC** (código privado): pipeline multiagente em LangGraph que classifica demandas administrativas, busca as normas aplicáveis por RAG vetorial (34 mil trechos, com RAPTOR) e por um grafo de conhecimento em Neo4j (1.757 nós, com a vigência de cada norma) e prepara rascunhos de resposta para revisão humana. Nada sai sem uma pessoa aprovar. Inclui playbook determinístico para casos recorrentes, memória de erros passados e 897 testes automatizados.

Alguns projetos são privados porque envolvem sistemas institucionais. Posso apresentá-los em conversa.

Interesses: agentes de LLM com supervisão humana, otimização automática de prompts, RAG híbrido (vetor + grafo) para documentos normativos e ciência social computacional (desinformação, precificação algorítmica, desigualdades em saúde).

#### Ferramentas

**Agentes de LLM:** LangGraph (multiagente, execução em paralelo), Pydantic AI, Claude Agent SDK, Claude Code (skills, hooks, subagentes, modo headless), tool calling, Microsoft Copilot Studio<br>
**Padrões de agentes:** RAG, GraphRAG, RAPTOR, Self-Refine, Reflexion, cascata de modelos com fallback, revisão humana, proteção contra prompt injection<br>
**Provedores de modelos:** Anthropic, OpenAI e Azure OpenAI, Google Gemini, NVIDIA NIM, OpenRouter, DeepSeek, MiniMax e modelos locais via Ollama, roteados pelo LiteLLM<br>
**Dados e busca:** Python, LangChain, LanceDB, Milvus, Pinecone, Neo4j, TensorFlow/Keras, pandas, R<br>
**Back-end e infraestrutura:** FastAPI, Flask, SQL Server, SQLite, Docker, Oracle Cloud, Tailscale<br>
**Também:** JavaScript, Flutter, C#/.NET, Microsoft Power Platform, Playwright, browser-use, Hermes, OpenCode, LLMs chineses e de código aberto e harnesses para agentes

#### Formação

- Especialização em IA Generativa, UFPR (2026–2027, em andamento)
- Especialização em Inteligência Artificial Aplicada, UFPR (2025–2026)
- Tecnologia em Análise e Desenvolvimento de Sistemas, UNINTER (2023–2025)
- Bacharelado em Ciências Sociais, UFPR (2006–2012)

</details>
