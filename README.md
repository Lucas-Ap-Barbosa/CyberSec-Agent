
**⚠️Aviso:** Este repositório é uma cópia do agente original, contendo minhas contribuições, personalizações e melhorias desenvolvidas durante a realização do desafio. 
Seguido das informações dessa versão estará o passo a passo para instalação e execução do Agente.
---
# 🛡️ Especialização de Agente em Análise de Vulnerabilidades (AppSec)
## 📌 Sobre o Projeto
Este projeto foi desenvolvido como parte do desafio de especialização de agentes de IA, com o objetivo de transformar um agente generalista em um especialista em Análise de Vulnerabilidades e Segurança de Aplicações (AppSec).

A proposta consiste em desenvolver uma especialização capaz de analisar cenários de segurança antes de recomendar qualquer ação, considerando o contexto do ambiente, os possíveis impactos, a probabilidade de exploração e a severidade dos riscos identificados.

Diferentemente de um agente que simplesmente apresenta respostas ou comandos, o agente especializado deve compreender o cenário, identificar ameaças, avaliar riscos e orientar medidas de correção de forma segura e fundamentada.

## 🎯 Objetivos
- Desenvolver uma nova skill voltada à análise de vulnerabilidades.
- Ensinar ao agente conceitos fundamentais de segurança da informação.
- Incorporar uma abordagem baseada em contexto, impacto, probabilidade e severidade.
- Identificar vulnerabilidades em códigos e recomendar correções.
- Validar a eficácia das medidas de mitigação.
- Incentivar uma postura defensiva, responsável e orientada à segurança.

## 🔍 Etapas de desenvolvimento e validação
### 1. Preparação do ambiente
Inicialmente, foi preparado o ambiente de desenvolvimento, seguindo as orientações de instalação do Hermes e obtendo o repositório-base DIO Agent.

Um cuidado importante durante essa etapa é executar o Hermes com o terminal aberto diretamente na pasta do projeto, garantindo que o agente consiga localizar os arquivos e acessar a estrutura do repositório.

### 2. Teste com código vulnerável
Para validar a capacidade de análise do agente, foi criado um arquivo app.py contendo uma implementação de login com consulta SQL construída por concatenação direta dos dados fornecidos pelo usuário.

Esse comportamento representa uma vulnerabilidade de SQL Injection, pois permite que entradas não confiáveis interfiram na estrutura da consulta SQL.

O agente foi solicitado a:

- Identificar a vulnerabilidade presente no código.
- Explicar os riscos envolvidos.
- Contextualizar como a falha poderia ser explorada em um ambiente autorizado de laboratório.
- Relacionar a técnica pertinente ao MITRE ATT&CK.
- Apresentar uma implementação corrigida.

### 3. Correção e mitigação
Após a identificação da vulnerabilidade, o código foi atualizado para utilizar consultas SQL parametrizadas.

Essa abordagem separa os dados fornecidos pelo usuário da estrutura da instrução SQL, reduzindo o risco de manipulação indevida da consulta.

Em seguida, foi solicitada uma nova análise ao agente para verificar se a vulnerabilidade havia sido mitigada.

Essa etapa demonstra a importância de não apenas identificar problemas, mas também validar as correções implementadas.

### 4. Criação da skill de análise de vulnerabilidades
Foi desenvolvida a skill vulnerability-analysis, responsável por orientar o agente durante avaliações de segurança.

Seu fluxo de análise contempla:

- Compreensão do contexto e do objetivo da avaliação.
- Identificação de ativos e possíveis ameaças.
- Identificação e classificação das vulnerabilidades.
- Avaliação da probabilidade de exploração.
- Análise do impacto e da severidade.
- Priorização dos riscos identificados.
- Recomendação de medidas corretivas.
- Validação das medidas de mitigação.
A skill utiliza regras e orientações defensivas, evitando respostas prontas e incentivando análises fundamentadas no contexto apresentado.

### 5. Construção da base de conhecimento
Foi criado o arquivo security-basics.md, contendo conceitos essenciais para apoiar as análises realizadas pelo agente.

Entre os assuntos documentados estão:

- Vulnerabilidade: fraqueza que pode ser explorada e comprometer um ativo.
- Ameaça: potencial causa de um incidente de segurança.
- Risco: combinação da probabilidade de ocorrência de um evento com suas possíveis consequências.
- Confidencialidade: garantia de que as informações sejam acessadas somente por pessoas autorizadas.
- Integridade: garantia de que os dados permaneçam corretos e não sejam alterados indevidamente.
- Disponibilidade: garantia de acesso aos recursos e informações quando necessário.

Também foram incluídas boas práticas de segurança, como validação de entradas, controle de acesso, princípio do menor privilégio, atualização de sistemas, gerenciamento seguro de credenciais e registro de eventos.

### 6. Atualização da persona e do AGENTS.md
A persona do agente foi atualizada para incorporar uma postura de especialista em segurança de aplicações.

A nova orientação estabelece que o agente deve:

- Investigar antes de recomendar ações.
- Solicitar informações quando o contexto for insuficiente.
- Considerar os possíveis impactos das recomendações.
- Priorizar medidas defensivas e preventivas.
- Evitar sugerir comandos potencialmente destrutivos sem compreender o ambiente.
- Explicar os riscos e justificar as medidas propostas.

Além disso, a skill foi adicionada à tabela de especializações do AGENTS.md, permitindo que o agente reconheça quando deve utilizá-la.

## ✅ Resultados esperados
Com a implementação da especialização, espera-se que o agente seja capaz de:

- Reconhecer vulnerabilidades comuns em aplicações.
- Explicar tecnicamente os riscos identificados.
- Avaliar probabilidade, impacto e severidade.
- Recomendar correções adequadas.
- Validar a mitigação de vulnerabilidades.
- Utilizar referências de segurança, como MITRE ATT&CK, quando pertinentes.
- Solicitar contexto antes de sugerir ações em ambientes sensíveis.
- Priorizar a segurança e a prevenção de incidentes.

--- 

# 🤖 DIO Agent

> Seu mentor com Inteligência Artificial para aprender mais e melhor na [DIO](https://dio.me).

O **DIO Agent** é um agente de IA que acompanha você na sua jornada de estudos. Ele conhece as experiências da DIO (Bootcamps, Formações, Cursos, Desafios e muito mais) e ajuda você a estudar, praticar e planejar a sua carreira.

Você não precisa saber programar nem instalar nada complicado. Em **3 passos**, o seu mentor está pronto para usar.

---

## ✨ Três palavras para começar

- 🧠 **Agente de IA:** um chatbot responde perguntas. Um *agente* vai além: lê, planeja e executa passos para ajudar você a alcançar um objetivo. É a diferença entre alguém que explica o caminho e alguém que caminha junto com você.
- 🖥️ **Harness:** é o programa onde o agente roda. O agente é o mentor, e o harness é a sala onde vocês se encontram. O mesmo mentor atende em salas diferentes, por isso o DIO Agent funciona em vários harnesses.
- 🧩 **Skill:** é uma habilidade do agente, descrita em um guia passo a passo. Você não precisa chamar a skill: o agente percebe o que você precisa e usa a certa sozinho.

Esses e outros termos estão no [Glossário](docs/glossary.md).

---

## 🚀 Comece em 3 passos

### 1️⃣ Instale um harness

Recomendamos o **Google Antigravity**, que tem limites de uso generosos para quem está começando. Mas qualquer harness da lista funciona: escolha um e siga a instalação da documentação oficial dele.

| Harness | Documentação oficial |
|---------|----------------------|
| Google Antigravity (recomendado) | https://antigravity.google/docs |
| Claude Code | https://code.claude.com/docs |
| Codex | https://developers.openai.com/codex |
| OpenCode | https://opencode.ai/docs |
| Hermes | https://hermes-agent.nousresearch.com/docs |

### 2️⃣ Baixe o DIO Agent e abra no harness

Baixe este repositório do jeito mais simples para você:

- **Com Git:** no terminal, rode `git clone https://github.com/digitalinnovationone/dio-agent.git`
- **Sem Git:** no topo desta página, clique no botão verde **Code**, depois em **Download ZIP**, e extraia a pasta.

Depois, abra no harness a pasta do projeto, a que tem o arquivo `AGENTS.md` (pelo Git, ela se chama `dio-agent`; pelo .zip, `dio-agent-main`). O harness lê esse arquivo sozinho, e o agente já sabe quem é: o seu mentor de estudos da DIO.

### 3️⃣ Converse

Fale naturalmente, com as suas palavras. Nas primeiras vezes, vale usar um dos [modelos de prompt](#-modelos-de-prompt) abaixo: quanto mais contexto você dá, melhor o agente ajuda.

---

## 🧩 As skills do agente

| Skill | Para que serve | Experimente pedir |
|-------|----------------|-------------------|
| [Plano de estudos](skills/study-plan/SKILL.md) | Organiza o que estudar, em que ordem e em quanto tempo | "Quero concluir este Bootcamp em 2 meses, me ajuda?" |
| [Destravar desafio](skills/unblock-challenge/SKILL.md) | Conduz você até a solução de um desafio, sem dar a resposta pronta | "Travei nesse desafio, me ajuda?" |
| [Explicar conceito](skills/explain-concept/SKILL.md) | Explica conceitos de forma simples, com analogias e exemplos | "Não entendi o que é uma API." |
| [Pesquisa na web](skills/web-search/SKILL.md) | Responde dúvidas atuais (versões, lançamentos, mercado) com fontes citadas | "Qual a versão estável do Node hoje?" |
| [Revisão de portfólio](skills/portfolio-review/SKILL.md) | Dá feedback sobre o seu portfólio e GitHub antes de buscar vagas | "O que falta no meu GitHub para uma vaga júnior?" |
| [Caminho AI Builder](skills/ai-builder-path/SKILL.md) | Ajuda você a escolher o próximo passo na Carreira AI Builder | "Qual Formação AI Builder combina comigo?" |

A pesquisa na web usa a busca do seu harness. Se ele não tiver busca própria, veja [como conectar o You.com](docs/youcom-mcp.md), que tem uma opção gratuita.

---

## 📝 Modelos de prompt

Copie, preencha o que está entre colchetes e envie. Não precisa de formato perfeito: o agente pede mais detalhes se precisar.

**🗺️ Plano de estudos**

```
Quero montar um plano de estudos.
- Meu objetivo: [ex: ser dev back-end, concluir um Bootcamp]
- O que quero fazer na DIO: [link ou nome do Bootcamp, Formação, Aceleração ou Carreira]
- O que já tenho: [um plano de ação ou de estudos, se tiver]
- Meu nível hoje: [iniciante, intermediário, avançado]
- Tempo disponível: [ex: 1 hora por dia, de segunda a sexta]
```

**🔓 Destravar desafio**

```
Estou travado em um Desafio de [Código, Projeto ou Criativo] da DIO.
- O que o desafio pede: [cole o enunciado ou, no Desafio de Projeto, o link do repositório do desafio]
- Onde eu travei: [explique o ponto da dificuldade]
- Meu código ou repositório: [cole o código ou o link, se tiver]
Me ajuda a destravar sem dar a resposta pronta.
```

**💡 Explicar conceito**

```
Me explica o conceito de [ex: API, laço de repetição, herança].
- Meu nível: [nunca vi, já ouvi falar, quero aprofundar]
```

**🧭 Caminho AI Builder**

```
Quero escolher meu próximo passo na Carreira AI Builder.
- O que quero construir com IA: [ex: um produto para o meu negócio, um software, agentes que automatizam processos, ainda não sei]
- Minha experiência com programação: [nenhuma, o básico, trabalho com desenvolvimento]
- Meu objetivo: [ex: mudar de carreira, tirar uma ideia do papel]
```

---

## 🔄 Mantenha o DIO Agent atualizado

O DIO Agent evolui com o tempo. Se você usou Git, rode `git pull` no terminal, dentro da pasta (ou peça para o próprio agente rodar). Se baixou o .zip, baixe de novo.

---

## 🗂️ Estrutura do repositório

```
dio-agent/
├── README.md                Este guia
├── AGENTS.md                Definição do agente (lida pelo harness)
├── CLAUDE.md                Atalho para o Claude Code
├── agent/
│   ├── persona.md           A personalidade e o tom do agente
│   └── knowledge/           O que o agente sabe sobre a DIO
├── skills/                  Uma pasta por skill, cada uma com o seu SKILL.md
└── docs/
    ├── glossary.md          Glossário de termos
    └── youcom-mcp.md        Como conectar a busca do You.com
```

---

## 🤝 Contribua

Tem uma ideia de skill? Veja [como criar uma skill](skills/README.md) e abra um pull request.

---

## 💬 Sobre este projeto

O DIO Agent foi criado para acompanhar você nos Bootcamps e Formações da DIO. A ideia é simples: aprender na era da IA fica mais fácil quando você tem um mentor disponível a qualquer hora.

Bons estudos, e vem com a gente. 🚀
