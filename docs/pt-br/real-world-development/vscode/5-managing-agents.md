---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Agentes personalizados][previous-lesson] |
|:--|

No modo agente, o GitHub Copilot trabalha de forma autônoma: explora o código, propõe alterações, edita arquivos e executa comandos. Como o trabalho ocorre na máquina em tempo real, o Copilot Chat no VS Code mostra cada chamada de ferramenta e cada edição. Você pode revisar cada diff, aceitar ou rejeitar alterações individuais e orientar a conversa.

Neste exercício, você vai:

- monitorar o trabalho do agente de acessibilidade em tempo real;
- revisar e aceitar as edições propostas;
- orientar o agente no meio da sessão para adicionar o modo claro junto ao modo de alto contraste.

## Cenário

O agente personalizado de acessibilidade usado no [Exercício 4][previous-lesson] está implementando o modo de alto contraste. A equipe de design pediu também um modo claro para usuários que consideram o tema padrão muito escuro. Em vez de iniciar uma conversa nova, você orientará a sessão existente.

## Monitore o progresso do Copilot

O painel do Copilot Chat mostra cada etapa: arquivos explorados, comandos executados e edições propostas.

1. Volte ao Copilot Chat do Exercício 4.
2. Observe as chamadas de ferramenta e as edições à medida que aparecem.
3. Para cada diff:
    - Selecione **Keep** para aceitar.
    - Selecione **Undo** para reverter e pedir outra versão.
4. Abra o indicador **Files changed** para ver todos os arquivos modificados.

> [!NOTE]
> Se uma ferramenta pedir permissão, o agente mostrará **Allow**. Autorize apenas comandos que você considerar seguros.

5. Aguarde o agente concluir o modo de alto contraste e mostrar o resumo das alterações.

## Oriente o agente para adicionar o modo claro

Continue na mesma conversa para adicionar o modo claro. O agente mantém o contexto anterior, incluindo componentes, estilos e padrão de armazenamento local.

1. Envie:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. O agente continuará a partir do estado atual e proporá alterações.
3. Revise cada novo diff e use **Keep** ou **Undo**.
4. Se o agente seguir uma direção indesejada, selecione **Stop** e envie uma instrução esclarecedora.

> [!TIP]
> Orientar uma sessão é mais rápido do que começar do zero. Use prompts de acompanhamento para ajustar CSS, corrigir a direção ou ampliar o escopo.

## Revise o conjunto de alterações

Antes de confirmar o trabalho:

1. Abra o painel **Source Control** no VS Code.
2. Revise todos os arquivos alterados. Você verá componentes Astro, estilos e testes relacionados.
3. Abra alguns arquivos e percorra os diffs. Confirme atributos ARIA, navegação pelo teclado, HTML semântico e persistência em armazenamento local.
4. Quando estiver satisfeito, prepare e confirme as alterações no painel **Source Control**.

## Resumo e próximos passos

Você usou o modo agente do Copilot Chat para monitorar e orientar uma sessão em andamento, revisar edições, aceitar ou rejeitar alterações e enviar prompts de acompanhamento sem perder contexto.

Nesta lição, você:

- monitorou o trabalho do agente em tempo real;
- aceitou ou rejeitou edições individuais;
- orientou uma sessão ativa com prompts de acompanhamento.

Na [próxima lição][next-lesson], você publicará o trabalho de acessibilidade como pull request e revisará as alterações do agente personalizado.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo agente][agent-mode]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
