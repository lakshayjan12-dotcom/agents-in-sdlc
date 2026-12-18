---
slug: pt-br/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O **[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** permite que o GitHub Copilot trabalhe de forma assíncrona na nuvem. Você atribui trabalho no GitHub, e o cloud agent o executa em segundo plano — explorando o repositório, fazendo alterações e abrindo um pull request — enquanto você fica livre para realizar outras tarefas.

Nestes exercícios, você adicionará instruções personalizadas que o cloud agent seguirá, atribuirá uma issue do GitHub e permitirá que ele implemente o trabalho. Você revisará o trabalho, usará agentes personalizados para orientar sua abordagem, monitorará e direcionará sessões no painel de agentes e encerrará revisando seus pull requests e iterando sobre os resultados.

## Exercícios

| Exercício | Tema | Descrição |
|----------|-------|-------------|
| [0. Pré-requisitos][ex0] | Configuração | Criar seu repositório e codespace |
| [1. Instruções personalizadas][ex1] | Contexto | Adicionar instruções personalizadas que o cloud agent seguirá |
| [2. Cloud Agent][ex2] | Agente assíncrono | Atribuir issues ao GitHub Copilot cloud agent |
| [3. Agentes personalizados][ex3] | Agentes especializados | Revisar e usar agentes personalizados |
| [4. Gerenciar agentes][ex4] | Monitoramento | Monitorar e orientar sessões de agentes |
| [5. Iteração][ex5] | Revisão | Revisar PRs, iterar sobre o trabalho do Copilot e escolher próximos passos |

## Pré-requisitos

Antes de participar deste workshop, confirme que você tem:

- [ ] Uma conta do GitHub com um plano ativo **Copilot Student, Pro, Pro+, Business ou Enterprise**
- [ ] O GitHub Copilot cloud agent habilitado para sua conta ou organização

> [!TIP]
> Não tem um plano pago? Estudantes verificados podem obter o GitHub Copilot gratuitamente pelo [GitHub Education][callout-student-plan-education]. O plano **Copilot Student** inclui os recursos de agente, MCP, revisão de código e Copilot CLI usados neste workshop — permitindo concluir todos os módulos com ele.

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> O cloud agent está disponível nos planos **Copilot Student, Pro, Pro+, Business e Enterprise** — todos, exceto Copilot Free. Nos planos Copilot Business ou Enterprise, um administrador deve habilitá-lo para sua organização.

> [!NOTE]
> MCP não é abordado neste módulo. Para explorar servidores MCP com o Copilot, consulte o [módulo do CLI](../cli/) ou o [módulo do VS Code](../vscode/).

## Começar

**[Começar pelo Exercício 0: Pré-requisitos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
