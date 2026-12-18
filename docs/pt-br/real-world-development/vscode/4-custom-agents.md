---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] no GitHub Copilot permitem criar assistentes de IA especializados para tarefas ou áreas específicas do fluxo de desenvolvimento. Ao definir agentes em arquivos Markdown na pasta `.github/agents` do repositório, você fornece ao Copilot instruções focadas, melhores práticas, padrões de código e conhecimento específico do domínio. As equipes podem incorporar sua experiência em agentes reutilizáveis — um agente de acessibilidade que aplica os requisitos do [WCAG][wcag], um agente de segurança que segue práticas de programação segura ou um agente de testes que mantém padrões consistentes.

Os agentes personalizados são definidos por arquivos Markdown em `.github/agents` ou globalmente em `~/.copilot/agents`. Cada arquivo contém frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que define o comportamento e as instruções do agente.

### Agentes personalizados comparados com skills de agentes

Há sobreposição entre agentes personalizados e [skills de agentes][agent-skills-concept]. Ambos são definidos principalmente por Markdown e instruem uma IA sobre como realizar operações. De modo simples: o **agente personalizado** é o trabalhador, e as **skills** são as ferramentas.

Os agentes personalizados podem orquestrar skills e outros agentes. Neste laboratório, o agente personalizado de acessibilidade revisa e atualiza o site conforme as diretrizes de acessibilidade e pode usar skills de fluxo de pull request ou execução de testes.

> [!NOTE]
> Não existe uma única maneira correta de criar um agente personalizado. Teste e iteres para encontrar o que funciona em seus ambientes e cenários.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Cenário

A Tailspin Toys quer garantir que sua plataforma de crowdfunding seja acessível a todos os usuários. Comentários recentes indicaram que alguns usuários consideram o tema escuro difícil de ler devido ao contraste insuficiente. A equipe de design solicitou um modo de alto contraste que possa ser ativado e desativado.

Neste exercício, você vai:

- revisar um agente personalizado de acessibilidade existente;
- usar o agente no Copilot Chat para implementar o modo de alto contraste.

## Revise o agente personalizado de acessibilidade

Um agente personalizado de acessibilidade já foi criado.

1. Volte ao codespace e abra um terminal.
2. Crie uma branch limpa a partir de `main`:

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

3. Abra `.github/agents/accessibility.md`.
4. Observe os campos `name` e `description` no frontmatter YAML.

> [!CAUTION]
> Os campos `name` e `description` no frontmatter são obrigatórios.

5. Examine as seções seguintes:
   - responsabilidades principais ao gerar código acessível;
   - melhores práticas;
   - exemplos de HTML, CSS e JavaScript;
   - armadilhas e erros comuns.

## Use o agente personalizado no Copilot Chat

O VS Code mostra todos os agentes definidos em `.github/agents` no seletor de agentes do painel Chat.

> [!TIP]
> **Abra o Copilot Chat**
>
> Abra o painel, selecione **New Chat** e escolha o modo necessário em cada etapa.

1. Selecione **Agent** no seletor do Chat.

   ![Captura de tela mostrando o seletor de modo no painel Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecione o dropdown de agentes na parte inferior do chat.
3. Selecione **Accessibility agent**.
4. Envie:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. O Copilot Chat explorará o código, proporá alterações e editará os arquivos.
6. À medida que as alterações forem feitas, o indicador **Files changed** será atualizado.

> [!NOTE]
> Esse processo pode levar alguns minutos. O Copilot editará componentes Astro, CSS e testes relacionados.

Você revisará e orientará esse trabalho no próximo exercício.

## Resumo e próximos passos

Esta lição explorou [agentes personalizados][custom-agents] no GitHub Copilot: assistentes especializados adaptados a tarefas e áreas específicas.

Você aprendeu:

- como agentes personalizados são definidos;
- como usar um agente personalizado no modo agente do Copilot Chat.

Em seguida, você vai [monitorar e orientar o trabalho do agente][next-lesson], revisando as alterações e adicionando o modo claro à mesma sessão.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Criar agentes personalizados na IDE][creating-custom-agents-ide]
- [Agentes personalizados no VS Code][custom-agents-vscode]
- [Configuração de agentes personalizados][custom-agents-config]

---

| [← Lição anterior: Testar o recurso com Playwright MCP][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
