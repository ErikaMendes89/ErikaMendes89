<div align="center">

![Erika Mendes, engenharia de software, backend, cloud e IA](https://capsule-render.vercel.app/api?type=venom\&color=0:1a0011,50:2d0a3e,100:1a0028\&height=200\&section=header\&text=Erika%20Mendes\&fontSize=70\&fontColor=ff69b4\&fontAlignY=55\&desc=Software%20Engineer%20%7C%20Backend%20%7C%20Cloud%20%7C%20Generative%20AI\&descAlignY=75\&descSize=18\&descColor=da70d6\&animation=twinkling\&stroke=ff69b4\&strokeWidth=2)

</div>

## `whoami`

Sou Erika Mendes, desenvolvedora de software com atuação em **backend e full stack**. Trabalho com APIs, integrações e aplicações em nuvem, principalmente com Python, Django, FastAPI e React. Nos meus projetos de **IA aplicada**, exploro como agentes usam ferramentas e como gerar respostas com fontes para revisão humana.

Sou formada em **Tecnologia em Jogos Digitais**, concluí a pós-graduação em **Engenharia de Software com IA Aplicada** e já ensinei programação para crianças e adolescentes. Aqui, compartilho exemplos para você rodar, caminhos para ler o código e as decisões por trás dos projetos.

## Projetos em destaque

### 🛡️ [Mendes Shield — open source de segurança](https://github.com/ErikaMendes89/mendes-shield)

Projeto de pesquisa e engenharia de cibersegurança mantido pela **Mendes Tech**, com código aberto sob licença **AGPL-3.0-only**. Exploro detecção explicável de anomalias comportamentais em aplicações HTTP e APIs, com atenção à privacidade e à revisão humana.

**Implementado:** API FastAPI com endpoints de saúde e prontidão, documentação OpenAPI, ambiente Docker e verificações de CI (integração contínua). Detecção de anomalias, ingestão de telemetria e integração com WAF estão no roadmap; o projeto está na fase de fundação.

[Explorar o código](https://github.com/ErikaMendes89/mendes-shield) · [Arquitetura](https://github.com/ErikaMendes89/mendes-shield/tree/main/docs/architecture) · [Roadmap](https://github.com/ErikaMendes89/mendes-shield/blob/main/docs/roadmap.md)

### 💬 [Customer Support Resolution Agent — suporte com RAG](https://github.com/ErikaMendes89/customer-support-resolution-agent-)

Aplicação de portfólio para acompanhar casos de suporte e gerar rascunhos de resolução com **RAG (geração aumentada por recuperação)**. A busca recupera trechos de documentos e apresenta fontes para o atendente aprovar, editar ou rejeitar a proposta.

**Implementado:** casos e histórico, ingestão de documentos, busca vetorial, rascunhos com fontes, revisão humana e isolamento por organização. Inclui avaliação sintética na CI e demonstração interativa com dados fictícios; a publicação da demonstração está pendente de configuração.

**Stack:** Java · Spring Boot · Angular · PostgreSQL/pgvector · Ollama.

[Explorar o código](https://github.com/ErikaMendes89/customer-support-resolution-agent-) · [Primeiro caso guiado](https://github.com/ErikaMendes89/customer-support-resolution-agent-/blob/main/docs/first-case.md) · [Avaliação](https://github.com/ErikaMendes89/customer-support-resolution-agent-/blob/main/docs/evaluation.md)

### 🔗 [LangGraph Agent Lab — agentes com LangChain e LangGraph](https://github.com/ErikaMendes89/langgraph-agent-lab)

Laboratório educacional para construir um agente de investigação de incidentes com **LangChain**, **LangGraph** e modelos locais via **Ollama**. Uso LangChain na integração com o modelo e nas mensagens e ferramentas; LangGraph organiza o fluxo com estado e as decisões do agente.

**Implementado:** tool calling (chamada de ferramentas), roteamento condicional, validações e limites de execução, RAG local com PostgreSQL/pgvector, checkpoints (pontos de retomada) e aprovação humana. Os experimentos usam logs fictícios e testes com respostas controladas.

**Stack:** Python · LangChain · LangGraph · Ollama · PostgreSQL/pgvector · pytest.

[Explorar o código](https://github.com/ErikaMendes89/langgraph-agent-lab) · [Experimentos guiados](https://github.com/ErikaMendes89/langgraph-agent-lab/blob/main/docs/first-experiments.md) · [RAG local](https://github.com/ErikaMendes89/langgraph-agent-lab/blob/main/docs/rag.md)

## Outros projetos e caminhos de leitura

**Sua primeira API?** Abra [o arquivo `API/index.js` da Mensagem do Dia](https://github.com/ErikaMendes89/projeto-mensagem-do-dia-api/blob/main/API/index.js) e siga a rota `GET /` até a resposta JSON. Para testar localmente, rode `npm install` e `node index.js` **dentro de `API/`**, depois abra `http://localhost:8080/`. Um exercício: descubra em que momento a data é calculada e o que acontece se o servidor continuar ligado no dia seguinte.

| Se você quer entender... | Abra este projeto | Um bom ponto de partida |
| --- | --- | --- |
| Como uma aplicação full stack é organizada | [MovieMatch](https://github.com/ErikaMendes89/projeto-buscador-filmes-react) | Rode com o catálogo de demonstração e acompanhe o caminho entre React, a API e o banco. |
| Como uma IA se conecta a ferramentas | [Developer Toolbox MCP](https://github.com/ErikaMendes89/developer-toolbox-mcp) | Veja como o servidor define ferramentas de leitura e restringe o acesso à pasta de trabalho configurada. |
| Como um agente decide o próximo passo | [LangGraph Agent Lab](https://github.com/ErikaMendes89/langgraph-agent-lab) | Comece pelo modo `demo`, com um nó e sem modelo, e compare com o fluxo que consulta logs fictícios. |
| Como uma IA responde com fontes e revisão humana | [Customer Support Resolution Agent](https://github.com/ErikaMendes89/customer-support-resolution-agent-) | Siga um caso de suporte da busca em documentos à decisão do atendente. |
| Como pensar sobre riscos de um sistema | [Miniguia de Cibersegurança](https://github.com/ErikaMendes89/miniguia-estudos-ciberseguranca) | Comece pelo glossário e pela modelagem de ameaças com STRIDE. |

## Formação e estudos

- Pós-graduação concluída em Engenharia de Software com IA Aplicada.
- Graduação em Tecnologia em Jogos Digitais.
- Temas que estudo nos projetos: arquitetura de software, sistemas distribuídos, avaliação de agentes, testes e observabilidade.

<details>
<summary>Stack e ferramentas</summary>

**Backend**

![Python](https://img.shields.io/badge/Python-0d0221?style=for-the-badge\&logo=python\&logoColor=00f5ff)
![Django](https://img.shields.io/badge/Django-0d0221?style=for-the-badge\&logo=django\&logoColor=00f5ff)
![FastAPI](https://img.shields.io/badge/FastAPI-0d0221?style=for-the-badge\&logo=fastapi\&logoColor=00f5ff)
![Flask](https://img.shields.io/badge/Flask-0d0221?style=for-the-badge\&logo=flask\&logoColor=00f5ff)
![REST API](https://img.shields.io/badge/REST_APIs-0d0221?style=for-the-badge\&logo=fastapi\&logoColor=bf5fff)

**Frontend**

![TypeScript](https://img.shields.io/badge/TypeScript-0d0221?style=for-the-badge\&logo=typescript\&logoColor=00f5ff)
![JavaScript](https://img.shields.io/badge/JavaScript-0d0221?style=for-the-badge\&logo=javascript\&logoColor=00f5ff)
![React](https://img.shields.io/badge/React-0d0221?style=for-the-badge\&logo=react\&logoColor=00f5ff)

**Data**

![MySQL](https://img.shields.io/badge/MySQL-0d0221?style=for-the-badge\&logo=mysql\&logoColor=00f5ff)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0d0221?style=for-the-badge\&logo=postgresql\&logoColor=bf5fff)

**Cloud & Engineering**

![GCP](https://img.shields.io/badge/Google_Cloud-0d0221?style=for-the-badge\&logo=googlecloud\&logoColor=00f5ff)
![Docker](https://img.shields.io/badge/Docker-0d0221?style=for-the-badge\&logo=docker\&logoColor=00f5ff)
![Git](https://img.shields.io/badge/Git-0d0221?style=for-the-badge\&logo=git\&logoColor=00f5ff)
![GitHub](https://img.shields.io/badge/GitHub-0d0221?style=for-the-badge\&logo=github\&logoColor=bf5fff)

**Generative AI**

![LangChain](https://img.shields.io/badge/LangChain-0d0221?style=for-the-badge&logo=langchain&logoColor=39ff14)
![LangGraph](https://img.shields.io/badge/LangGraph-0d0221?style=for-the-badge&logo=langgraph&logoColor=39ff14)

![MCP](https://img.shields.io/badge/Model_Context_Protocol-0d0221?style=for-the-badge\&logo=anthropic\&logoColor=39ff14)
![RAG](https://img.shields.io/badge/RAG-0d0221?style=for-the-badge\&logo=databricks\&logoColor=39ff14)
![AI Agents](https://img.shields.io/badge/AI_Agents-0d0221?style=for-the-badge\&logo=openai\&logoColor=39ff14)
![LLM](https://img.shields.io/badge/LLM_Applications-0d0221?style=for-the-badge\&logo=openai\&logoColor=39ff14)

</details>

<details>
<summary>Atividade no GitHub</summary>

<div align="center">

<img alt="Estatísticas do GitHub de Erika Mendes" width="49%" src="https://github-readme-stats.vercel.app/api?username=ErikaMendes89&show_icons=true&count_private=true&hide_border=true&title_color=00f5ff&icon_color=bf5fff&text_color=c9d1d9&bg_color=0d0221&ring_color=00f5ff" />
<img alt="Linguagens nos repositórios de Erika Mendes" width="41%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ErikaMendes89&layout=compact&hide_border=true&title_color=00f5ff&text_color=00f5ff&bg_color=0d0221" />

<br/><br/>

[![GitHub Streak](https://streak-stats.demolab.com?user=ErikaMendes89&theme=radical&hide_border=true&background=0d0221&ring=00f5ff&fire=bf5fff&currStreakLabel=00f5ff)](https://git.io/streak-stats)

</div>

</details>

## `contato.connect()`

[Portfólio](https://erikamendes.dev/) · [LinkedIn](https://www.linkedin.com/in/erikamendes89/) · [TikTok](https://www.tiktok.com/@mendescoder89) · [Instagram](https://www.instagram.com/mendes.indexof)

> “A combinação perfeita entre arte, design e programação é o que me move.” — Erika Mendes

<div align="center">

### `while(alive) { learn(); build(); improve(); }`

[![Pac-Man](https://readme-typing-svg.demolab.com?font=Press+Start+2P&size=12&pause=1000&color=FF69B4&center=true&width=600&lines=GAME+OVER%3F+NAO...+CONTINUA+CODING+%3AD)](https://github.com/ErikaMendes89)

</div>
