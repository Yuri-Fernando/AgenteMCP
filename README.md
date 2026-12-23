# 🧰 AgenteMCP — agente de IA em n8n que escolhe ferramentas dinamicamente entre múltiplos MCP Servers

### n8n · Model Context Protocol (MCP) · OpenAI GPT-4o-mini · Brave Search · Airbnb · Apify · AI Agents · Tool Orchestration · Automation · SaaS Research

![plataforma](https://img.shields.io/badge/plataforma-n8n-4a5563) ![protocolo](https://img.shields.io/badge/protocolo-MCP-2a78d6) ![licen%C3%A7a](https://img.shields.io/badge/licen%C3%A7a-n%C3%A3o%20definida-4a5563)

## Status

🔵 **Pesquisa / P&D — Projeto experimental de pesquisa aplicada**

Projeto desenvolvido como parte de uma linha contínua de **Pesquisa e Desenvolvimento em n8n, IA agentiva, automação, SaaS e integração de ferramentas**, explorando a aplicação do **Model Context Protocol (MCP)** em workflows de agentes de IA.

O projeto investiga como agentes podem utilizar múltiplos **MCP Servers** para interpretar a intenção do usuário, selecionar dinamicamente ferramentas e executar ações sem depender de integrações rigidamente definidas no fluxo.

A proposta também faz parte da pesquisa contínua sobre como transformar workflows n8n em **infraestrutura reutilizável para agentes, automação inteligente e futuras soluções SaaS**.

---

## Descrição / Contexto

O **AgenteMCP** demonstra a integração entre:

```mermaid
flowchart TB
    subgraph R1[" "]
        direction LR
        n1["Usuário"] --> n2["n8n"] --> n3["AI Agent"] --> n4["Interpretação de intenção"]
    end
    subgraph R2[" "]
        direction LR
        n5["Seleção de MCP Server"] --> n6["Execução da ferramenta"] --> n7["Resultado estruturado"]
    end
    R1 --> R2
    style R1 fill:none,stroke:none
    style R2 fill:none,stroke:none
```

O princípio central do projeto é:

> **O agente decide a ferramenta, não o fluxo.**

Em vez de codificar uma integração específica para cada caso, o agente recebe uma intenção aberta, interpreta o contexto e decide qual ferramenta disponível deve ser utilizada.

---

## 🎯 Objetivo

Demonstrar, de forma prática, como MCP pode ser utilizado com n8n para:

- Conectar agentes de IA a múltiplas ferramentas externas;
- Centralizar contexto, decisão e execução;
- Selecionar ferramentas dinamicamente;
- Construir workflows orientados à intenção;
- Criar integrações reutilizáveis;
- Explorar arquiteturas de AI Tooling Orchestration;
- Investigar aplicações de MCP em automação e SaaS.

---

## 🔬 Linha de Pesquisa — Conceito Central

O fluxo tradicional pode ser representado como:

```mermaid
flowchart LR
    n1["Entrada"]
    n2["Fluxo pré-definido"]
    n3["Integração específica"]
    n4["Resultado"]
    n1 --> n2 --> n3 --> n4
```

No modelo explorado pelo AgenteMCP:

```mermaid
flowchart TB
    subgraph R1[" "]
        direction LR
        n1["Intenção do usuário"] --> n2["AI Agent"] --> n3["Interpretação do contexto"] --> n4["Escolha da ferramenta"]
    end
    subgraph R2[" "]
        direction LR
        n5["MCP Server"] --> n6["Execução"] --> n7["Resultado"]
    end
    R1 --> R2
    style R1 fill:none,stroke:none
    style R2 fill:none,stroke:none
```

Essa abordagem permite que a lógica de seleção da ferramenta fique concentrada no agente.

---

## 🏗️ Arquitetura

```mermaid
flowchart TB
    subgraph R1["Entrada"]
        direction LR
        user["Usuário"] --> n8n["n8n"] --> agent["AI Agent<br/>GPT-4o-mini"]
    end
    subgraph mcp["MCP Servers"]
        direction LR
        brave["Brave Search MCP"] ~~~ airbnb["Airbnb MCP"] ~~~ apify["Apify MCP"]
    end
    subgraph R3["Saída"]
        direction LR
        exec["Tool Execution"] --> out["Structured Output"]
    end
    R1 -->|"Intent / Context"| mcp
    mcp --> R3
```

---

## 🧩 Fluxos Implementados

O projeto possui dois workflows principais.

---

## Fluxo 1 — `mcp testes.json`

#### Laboratório MCP / Playground

Este workflow funciona como um ambiente de experimentação para testar diferentes integrações MCP dentro do n8n.

### Objetivos

- Criar múltiplos AI Agents;
- Conectar agentes a diferentes MCP Servers;
- Testar descoberta de ferramentas;
- Testar execução de ferramentas;
- Comparar diferentes integrações.

Todos os agentes utilizam:

```text
GPT-4o-mini
```

---

## MCP Servers Integrados

### Brave Search

Utilizado para:

- Pesquisa na web;
- Notícias;
- Informações atualizadas.

Ferramentas:

```text
braveSearchListTools
braveExecuteListTools
```

---

### Apify

Utilizado para acesso a:

- Scrapers;
- Actors;
- Coleta automatizada de informações.

---

### Airbnb

Utilizado para:

- Busca de acomodações;
- Informações sobre hospedagens;
- Reviews;
- Dados relacionados a viagens.

Ferramentas:

```text
airbnbListTools
airbnbExecuteTools
```

---

### 21st Dev

Integração experimental com ferramentas relacionadas a:

- Desenvolvimento;
- Design;
- Recursos auxiliares para criação de aplicações.

---

### Outras Integrações

O playground também contempla integrações experimentais envolvendo:

- DeepSeek;
- Discord;
- Outras ferramentas MCP em avaliação.

---

## Fluxo 2 — `agente com mcp server.json`

#### Assistente Full — Pesquisas Brave e Airbnb

Esse workflow representa uma versão mais refinada do experimento, concentrada em um agente capaz de selecionar entre ferramentas de pesquisa e hospedagem.

---

## ⚙️ Funcionamento

```mermaid
flowchart TB
    subgraph R1[" "]
        direction LR
        n1["Usuário"] --> n2["Entrada de pesquisa"] --> n3["setarPesquisa"] --> n4["AI Agent"]
    end
    subgraph R2[" "]
        direction LR
        n5["Interpretação da intenção"] --> n6["Seleção do MCP Server"] --> n7["Execução da ferramenta"] --> n8["Resposta"]
    end
    R1 --> R2
    style R1 fill:none,stroke:none
    style R2 fill:none,stroke:none
```

---

## Lógica do Agente

O agente recebe uma solicitação aberta e decide qual ferramenta utilizar de acordo com o contexto.

### Pesquisa na Internet

Quando o assunto está relacionado a:

- Internet;
- Notícias;
- Informações recentes;

o agente utiliza:

```text
Brave Search
```

A lógica foi estruturada para dividir o assunto em tópicos e buscar as informações relevantes.

---

### Hospedagem e Viagens

Quando o contexto envolve:

- Hospedagem;
- Viagens;
- Acomodações;

o agente utiliza:

```text
Airbnb
```

A lógica busca as acomodações relevantes para a solicitação.

---

## MCP Tools

### Airbnb

```text
airbnbListTools
airbnbExecuteTools
```

### Brave Search

```text
braveSearchListTools
braveExecuteListTools
```

---

## Funcionalidades

- Integração do MCP com n8n;
- AI Agents conectados a múltiplas ferramentas;
- Descoberta dinâmica de tools;
- Execução de tools;
- Seleção de ferramentas baseada em intenção;
- Integração com Brave Search;
- Integração com Airbnb;
- Integração experimental com Apify;
- Playground para avaliação de MCP Servers;
- Arquitetura orientada a ferramentas;
- Separação entre agente e implementação das integrações.

---

## Pipeline de Tool Orchestration

```mermaid
flowchart TB
    subgraph R1[" "]
        direction LR
        n1["User Intent"] --> n2["Context Interpretation"] --> n3["Tool Discovery"] --> n4["Tool Selection"]
    end
    subgraph R2[" "]
        direction LR
        n5["MCP Server"] --> n6["Tool Execution"] --> n7["Result Processing"] --> n8["Final Answer"]
    end
    R1 --> R2
    style R1 fill:none,stroke:none
    style R2 fill:none,stroke:none
```

A proposta é transformar a seleção de ferramentas em uma decisão realizada pelo agente.

---

## 🛠️ Tecnologias

| Categoria | Tecnologias |
|---|---|
| Orquestração | **n8n** |
| Agent | **AI Agent** |
| LLM | **GPT-4o-mini** |
| Protocol | **MCP — Model Context Protocol** |
| Search | **Brave Search** |
| Travel / Hospitality | **Airbnb MCP** |
| Scraping | **Apify** |
| APIs / Tools | MCP Servers |
| Automação | Webhooks / n8n Workflows |

---

## 🖼️ Evidências

<p align="center"><a href="sad.png"><img src="sad.png" width="100%" alt="Execução no chat do n8n: resultados do Airbnb e notícias via Brave Search, com o agente e as ferramentas MCP no editor"></a><br><sub>Execução no chat do n8n: resultados do Airbnb e notícias via Brave Search, com o agente e as ferramentas MCP no editor</sub></p>
<p align="center"><a href="foto%20config%20tools.png"><img src="foto%20config%20tools.png" width="100%" alt="Configuração das ferramentas MCP no n8n"></a><br><sub>Configuração das ferramentas MCP no n8n</sub></p>

---

## 🚀 Aplicações — Casos de Uso

### Pesquisa Inteligente

Permitir que o usuário faça uma pergunta aberta e o agente selecione automaticamente uma ferramenta de busca.

### Travel Assistant

Utilizar agentes conectados a ferramentas de hospedagem para responder consultas relacionadas a viagens.

### Tool Discovery

Experimentar mecanismos para descoberta de ferramentas disponíveis dentro de um ecossistema MCP.

### AI Automation

Integrar múltiplos serviços em workflows orientados à intenção.

### SaaS

A arquitetura pode servir como base experimental para futuros produtos SaaS baseados em:

- AI Agents;
- Tool orchestration;
- MCP;
- Automação;
- Busca inteligente;
- Integrações externas.

---

## 🎓 O que este projeto demonstra

- Integração de MCP com n8n;
- Desenvolvimento de AI Agents;
- Tool Orchestration;
- Tool Discovery;
- Seleção dinâmica de ferramentas;
- Integração com APIs externas;
- Engenharia de workflows;
- Arquitetura orientada a intenção;
- Automação no-code / low-code;
- Experimentação com agentes multi-ferramenta;
- Pesquisa aplicada em Agentic AI;
- Exploração de arquitetura para SaaS.

---

## 🔭 Visão de Longo Prazo — Pesquisa em n8n, MCP e SaaS

Este projeto faz parte de uma linha contínua de **Pesquisa e Desenvolvimento em automação inteligente**, especialmente voltada a:

```text
n8n
 +
MCP
 +
AI Agents
 +
Tool Orchestration
 +
SaaS
 +
Automation
```

A investigação busca entender como o MCP pode funcionar como uma camada padronizada para conectar agentes de IA a múltiplas capacidades externas.

A intenção é evoluir de:

```text
Workflow + Integração Hardcoded
```

para:

```mermaid
flowchart LR
    n1["Agent"]
    n2["Context"]
    n3["Tool Discovery"]
    n4["Tool Selection"]
    n5["Execution"]
    n1 --> n2 --> n3 --> n4 --> n5
```

Esse modelo permite criar componentes mais reutilizáveis e independentes de uma única integração.

---

## 🗺️ Roadmap

**F1 — Playground MCP** ✅ Concluída — `mcp testes.json` com MCP Servers de teste (Brave Search, Apify, Airbnb, 21st Dev).

**F2 — Assistente com MCP** ✅ Concluída — `agente com mcp server.json`: agente GPT-4o-mini que escolhe entre Brave Search e Airbnb.

**F3 — Registro e roteamento de ferramentas** ⏳ Planejada — tool registry, discovery automático, scoring e fallback entre MCP Servers (itens de Próximos Passos).

**F4 — Produto** ⏳ Planejada — API própria, interface web e multi-tenant (itens de Próximos Passos).

---

## 🔮 Próximos Passos — Melhorias Futuras

- Registro centralizado de MCP Servers;
- Tool Registry próprio;
- Discovery automático de novos MCP Servers;
- Roteamento inteligente entre múltiplos agentes;
- Memória persistente;
- Observabilidade;
- Avaliação automática das ferramentas escolhidas;
- Scoring de ferramentas;
- Fallback automático entre MCP Servers;
- Integração com novos provedores;
- API própria;
- Interface web;
- Multi-tenant;
- Transformação em infraestrutura SaaS;
- Integração com outros workflows n8n;
- Agent-to-Agent orchestration.

---

## ▶️ Como rodar

### Requisitos

- Instância do n8n;
- Credenciais do provedor LLM;
- MCP Servers configurados;
- Credenciais específicas das ferramentas que exigirem autenticação.

### Importar o playground

Importe o workflow:

```text
mcp testes.json
```

Depois configure os MCP Servers e credenciais correspondentes.

---

### Importar o assistente

Importe:

```text
agente com mcp server.json
```

Configure as credenciais necessárias para:

```text
OpenAI
Brave Search
Airbnb
```

Ative o workflow e envie uma consulta para o agente.

---

## 📁 Estrutura do repositório

```text
AgenteMCP/
├── mcp testes.json             # Fluxo 1 — laboratório / playground MCP
├── agente com mcp server.json  # Fluxo 2 — assistente com Brave Search e Airbnb
├── prompt agente.rtf           # prompt do agente
├── foto config tools.png       # captura da configuração das ferramentas
├── sad.png                     # captura de execução no chat do n8n
└── LICENSE · README.md
```

Não versionado: credenciais do n8n, OpenAI, Brave Search, Apify e demais servidores MCP — os workflows referenciam credenciais pelo nome, sem valores.

Estrutura conceitual do agente:

```mermaid
flowchart LR
    agent["AI Agent<br/>GPT-4o-mini"] -->|"User Intent"| disc["Tool Discovery"]
    subgraph mcp["MCP Servers"]
        airbnb["Airbnb MCP"]
        brave["Brave MCP"]
        apify["Apify MCP"]
    end
    disc --> mcp
    mcp --> exec["Tool Execution"]
    exec --> resp["Agent Response"]
```

---

## ⚠️ Limitações

- O projeto depende da disponibilidade dos MCP Servers utilizados;
- Algumas ferramentas podem exigir autenticação própria;
- O resultado depende da capacidade do agente de interpretar corretamente a intenção;
- Integrações externas podem alterar suas APIs ou ferramentas disponíveis;
- O projeto é experimental e não representa uma plataforma comercial SaaS completa;
- Nem todos os MCP Servers do playground precisam estar ativos simultaneamente;
- Alguns componentes são exploratórios e podem evoluir conforme novas ferramentas sejam avaliadas.

---

## Status

🔵 **Pesquisa / P&D — Projeto experimental de pesquisa aplicada**

O projeto possui os principais experimentos implementados, incluindo:

- ✅ MCP integrado ao n8n;
- ✅ AI Agents;
- ✅ Múltiplos MCP Servers;
- ✅ Tool Discovery;
- ✅ Tool Execution;
- ✅ Seleção baseada em intenção;
- ✅ Brave Search;
- ✅ Airbnb;
- ✅ Apify;
- ✅ Playground multi-ferramenta;
- ✅ Workflow refinado de pesquisa;
- ✅ Arquitetura orientada a Tool Orchestration.

O projeto permanece como parte da linha contínua de pesquisa em **n8n, MCP, Agentic AI, automação e SaaS**, servindo como laboratório para experimentação e desenvolvimento de novas arquiteturas de agentes.

---

## 🤖 Autor

**Yuri Fernando Dubbern**

Engenharia Elétrica · Ciência da Computação · Inteligência Artificial ·
Sistemas Embarcados · Projeto de Hardware · Pesquisa e Desenvolvimento

[LinkedIn](https://www.linkedin.com/in/yuridubbern) · [GitHub](https://github.com/Yuri-Fernando) · [Lattes](http://lattes.cnpq.br/7151392692642166) · [Linktree](https://linktr.ee/yuri.f.dubbern)

---

## Licença

MIT — ver [LICENSE](LICENSE).
