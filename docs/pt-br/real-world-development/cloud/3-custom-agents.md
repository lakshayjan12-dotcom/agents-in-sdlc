---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] no GitHub Copilot permitem criar assistentes de IA especializados para tarefas ou áreas específicas do fluxo de desenvolvimento. Ao definir agentes por meio de arquivos Markdown na pasta `.github/agents` do repositório, você pode fornecer ao Copilot instruções focadas, melhores práticas, padrões de código e conhecimento específico do domínio que o orientam a executar determinados tipos de trabalho com mais eficácia. As equipes podem incorporar sua experiência em agentes reutilizáveis — um agente de acessibilidade que aplica os requisitos do [WCAG][wcag], um agente de segurança que segue práticas de programação segura ou um agente de testes que mantém padrões de teste consistentes.

Os agentes personalizados são definidos por arquivos Markdown na pasta `.github/agents` do projeto ou globalmente em `~/.copilot/agents`. Cada arquivo tem frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que define o comportamento, a experiência e as instruções do agente.

### Agentes personalizados comparados com skills de agentes

Há alguma sobreposição lógica entre agentes personalizados e [skills de agentes][agent-skills-concept]. Ambos são definidos principalmente por arquivos Markdown e instruem uma IA sobre como realizar operações. A separação mais clara é: um **agente personalizado** é o trabalhador, e as **skills** são as ferramentas.

Os agentes personalizados têm sua própria janela de contexto e foram criados para orquestrar skills — e até outros agentes — como parte do trabalho. Neste laboratório, o agente personalizado de acessibilidade revisa e atualiza o site conforme as diretrizes de acessibilidade; como parte desse trabalho, ele pode chamar skills, como uma skill de fluxo de pull request ou outra que executa e gerencia testes.

> [!NOTE]
> Não existe uma única maneira “certa” de criar um agente personalizado. Como em qualquer área de IA, teste e iteres para encontrar o que funciona em seus ambientes e cenários.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

Você explorará os seguintes conceitos com agentes personalizados:

- como agentes personalizados são definidos;
- como atribuir uma tarefa a um agente personalizado.

## Cenário

A Tailspin Toys está comprometida em garantir que sua plataforma de crowdfunding seja acessível a todos os usuários, independentemente de suas capacidades ou preferências visuais. Comentários recentes de usuários destacaram que alguns usuários consideram difícil ler o tema escuro atual devido ao contraste insuficiente entre texto e fundo. Para resolver essa questão de acessibilidade, a equipe de design solicitou a implementação de um modo de alto contraste que o usuário possa ativar e desativar.

Como a acessibilidade é crítica, você quer garantir que ela seja implementada o mais rápido possível. Você usará um agente personalizado para gerar a funcionalidade.

## Revisar o agente personalizado de acessibilidade

Um agente personalizado de acessibilidade já foi criado para você. Vamos revisar seu conteúdo para entender como ele orientará o Copilot.

Volte ao codespace e revise o arquivo do agente personalizado de acessibilidade:

1. Abra `.github/agents/accessibility.md`.
2. Observe o frontmatter YAML com os campos `name` e `description`.

> [!CAUTION]
> O frontmatter com `name` e `description` é obrigatório para agentes personalizados.

3. Em seguida, examine e revise as seções seguintes, que destacam:
   - Responsabilidades principais ao gerar código para um site acessível.
   - Melhores práticas de acessibilidade.
   - Exemplos de código em HTML, CSS e JavaScript.
   - Uma lista de armadilhas e erros comuns.

## Criar e atribuir uma issue

Mission control é o local central para trabalhar com todos os agentes do ambiente. Você pode atribuir tarefas ao Copilot cloud agent, monitorá-las e até redirecioná-las ou fornecer orientação adicional. Vamos começar atribuindo uma tarefa para criar o modo de alto contraste.

1. Acesse seu repositório.
2. Selecione a aba Issues.
3. Selecione **New issue** para abrir a caixa de diálogo.
4. Selecione **Blank issue** para criar a nova issue.
5. Defina o **Title** como `Add high contrast mode to website`.
6. Defina a **Description** como:

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. Selecione **Create** para criar a issue.
8. À direita, selecione **Assign to Copilot** para abrir a caixa de diálogo de atribuição.
9. Selecione **Accessibility agent** na lista de agentes personalizados.

    ![Captura de tela da atribuição do cloud agent, com agente personalizado e Accessibility destacados](../../../_images/ex5-select-custom-agent.png)

10. Selecione **Assign**.
11. O Copilot começa a trabalhar na tarefa em segundo plano!

## Resumo e próximos passos

Esta lição explorou os [agentes personalizados][custom-agents] no GitHub Copilot: assistentes de IA especializados adaptados a tarefas e áreas específicas. Com agentes personalizados, você pode incorporar a experiência e os padrões da equipe em agentes reutilizáveis que orientam o Copilot a executar determinados tipos de trabalho com mais eficácia.

Você explorou estes conceitos:

- como agentes personalizados são definidos;
- como atribuir uma tarefa a um agente personalizado.

Com o Copilot trabalhando na implementação do modo de alto contraste, agora podemos [monitorar e orientar a sessão do agente][next-lesson] a partir do mission control.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Preparar o uso de agentes personalizados em sua organização][org-custom-agents]
- [Preparar o uso de agentes personalizados em sua empresa][enterprise-custom-agents]

---

| [← Lição anterior: GitHub Copilot cloud agent][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
