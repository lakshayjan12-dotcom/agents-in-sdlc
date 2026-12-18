---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos últimos exercícios, você pediu ao Copilot cloud agent que assumisse três tarefas separadas voltadas à melhoria da experiência do usuário e à adição de funcionalidades. Embora o cloud agent tenha sido criado para operar de forma assíncrona e autônoma, a capacidade de monitorar essas tarefas continua importante.

Há várias ferramentas disponíveis para gerenciar tarefas atribuídas ao cloud agent, incluindo a [página de agentes][agents-page] no GitHub.com. A partir desse mission control, você pode ver todas as tarefas de agentes com pull requests (PRs) abertos, explorar as operações realizadas e até orientar uma sessão em andamento.

Nesta lição, você vai:

- explorar a página de agentes para monitorar tarefas do cloud agent;
- orientar uma sessão em andamento para solicitar funcionalidades adicionais.

## Cenário

Depois de atribuir ao agente a tarefa de criar um modo de alto contraste, a equipe percebeu que seria interessante adicionar também um modo claro. Como o trabalho já envolvia atualizar o estilo do site e adicionar controles de alternância, parecia lógico incluir essa funcionalidade. Você quer orientar o trabalho do agente para que ele adicione o modo claro junto ao modo de alto contraste.

## Revisar as tarefas do Copilot cloud agent

Vamos verificar o status atual de todas as tarefas atribuídas ao Copilot cloud agent.

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas no painel principal e no painel esquerdo. Você verá as tarefas atribuídas ao Copilot, incluindo:
    - Atualização da documentação do código.
    - Geração de APIs para modificar jogos.
    - Adição de um modo de alto contraste ao site.
3. Selecione uma das tarefas em execução. Revise as ações realizadas pelo Copilot, que podem incluir:
    - Fazer checkout do código do repositório.
    - Criar o ambiente de trabalho do Copilot.
    - Configurar servidores MCP.
    - Executar várias etapas para concluir a tarefa atribuída.

> [!NOTE]
> Os passos exatos variam conforme o estado do trabalho do Copilot e a abordagem utilizada.

4. Observe também o painel de pull requests (PR) à direita. Ele permite visualizar o PR e os arquivos alterados para monitoramento adicional.

## Orientar o cloud agent

Agora que você viu as tarefas ativas, vamos pedir ao Copilot que inclua a alternância de modo claro enquanto ele trabalha no modo de alto contraste.

1. Selecione a sessão relacionada à adição do modo de alto contraste. O título exato varia conforme o nome escolhido pelo Copilot e o estado atual do trabalho.

    ![Sessão de acessibilidade no mission control](../../../_images/ex6-accessibility-session.png)

2. Observe a sessão por alguns minutos, até ela indicar que terminou a configuração e iniciou o trabalho.
3. Na caixa de diálogo **Steer active session while Copilot is working**, adicione este prompt:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Captura de tela da tarefa do cloud agent na página de agentes com a caixa de diálogo destacada](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe como o Copilot reconhece o prompt e o incorpora ao fluxo.

## Deixe o Copilot trabalhar

Como antes, o Copilot trabalhará na tarefa atualizada! Ele incorporará a nova solicitação ao fluxo depois de concluir a etapa específica em que estava trabalhando quando você enviou a mensagem.

Como anteriormente, isso levará alguns minutos. Aproveite o tempo para refletir sobre tudo o que aprendeu e explorou até agora.

## Resumo e próximos passos

Esta lição explorou a página de agentes do Copilot, seu central de monitoramento e orientação das tarefas do GitHub Copilot cloud agent. Com esse mission control, você pode acompanhar todas as tarefas ativas e concluídas, revisar o trabalho realizado e até redirecionar tarefas em andamento para ajustar o escopo ou fornecer orientação adicional.

Você explorou estes conceitos:

- explorou o mission control e a página de agentes para monitorar tarefas do cloud agent;
- redirecionou uma sessão em andamento para solicitar funcionalidades adicionais.

Com o Copilot concluindo o trabalho nos recursos de acessibilidade, agora podemos [iterar nos pull requests criados pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
