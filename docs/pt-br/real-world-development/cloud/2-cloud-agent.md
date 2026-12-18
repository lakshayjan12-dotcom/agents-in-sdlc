---
title: "Exercício 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Provavelmente, poucas organizações — se houver alguma — não têm problemas com dívida técnica. Isso pode incluir problemas de segurança não resolvidos, código legado que precisa ser atualizado ou solicitações de recursos que ficaram no backlog por falta de tempo para implementá-las. O GitHub Copilot cloud agent foi criado para executar tarefas como atualizar código e adicionar funcionalidades de forma totalmente autônoma. Depois que o agente conclui o trabalho, ele gera um PR em rascunho pronto para revisão por um desenvolvedor humano. Isso permite delegar tarefas tediosas, acelerar o processo de desenvolvimento e liberar desenvolvedores para se concentrar em questões mais amplas.

Você explorará os seguintes conceitos com o Copilot cloud agent:

- personalizar o ambiente de geração de código;
- garantir que as operações sejam executadas com segurança;
- entender a importância de issues claramente delimitadas;
- atribuir issues ao Copilot.

## Cenários

A Tailspin Toys deseja resolver parte de sua dívida técnica. Os contratados inicialmente responsáveis pela primeira versão do site deixaram a documentação em condições inadequadas — na verdade, ela está completamente ausente. Como primeiro passo, a equipe deseja que comentários TSDoc sejam adicionados a todas as funções exportadas do aplicativo.

Além disso, a equipe de design está pronta para melhorar a descoberta de jogos. Eles querem que a página de detalhes de cada jogo mostre jogos relacionados — outros títulos da mesma categoria — para que as pessoas possam continuar navegando. Não precisam de uma implementação finalizada, apenas de algo utilizável para testes de aceitação da experiência. Isso é um bloqueio no momento, mas há issues de prioridade mais alta no backlog.

Esses são exemplos de tarefas que podem ser facilmente adiadas e são excelentes candidatos para atribuição ao Copilot cloud agent. Ele pode trabalhar nelas de forma assíncrona, permitindo que o desenvolvedor se concentre em outras tarefas e depois retorne para revisar o trabalho do Copilot e garantir que tudo esteja correto.

## Apresentando o GitHub Copilot cloud agent

O [GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) pode executar tarefas em segundo plano, da mesma forma que um desenvolvedor humano. Assim como no trabalho com uma pessoa, isso pode ser feito de várias maneiras, inclusive [atribuindo uma issue do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Depois da atribuição, o Copilot cria um pull request em rascunho para acompanhar o progresso, configura um ambiente e começa a trabalhar na tarefa. Você pode acompanhar a sessão do Copilot enquanto ela está em andamento ou depois de concluída. Quando estiver pronto para revisar a solução proposta, o Copilot mencionará você no pull request!

## A importância de instruções bem delimitadas

Não há mágica no GitHub Copilot — você não pode dispensar o planejamento. Até operações aparentemente simples ganham complexidade quando seus detalhes são examinados, por isso [delimite cuidadosamente as tarefas do Copilot cloud agent][cloud-agent-best-practices]. Trate-o como um pair programmer de IA: trabalhe em etapas, aprenda, experimente e adapte conforme avança. Os fundamentos do desenvolvimento de software não mudam com a IA generativa.

## Instruções personalizadas neste repositório

Exercícios anteriores apresentaram instruções personalizadas e como elas orientam o Copilot. Se você já concluiu o exercício prático de instruções personalizadas, viu `.github/copilot-instructions.md` em ação; caso não tenha, este é um bom momento para dar uma rápida olhada. Antes de atribuir trabalho ao Copilot cloud agent, examine os arquivos de instruções já incluídos no repositório para identificar seus efeitos posteriormente.

Abra os arquivos a seguir na interface web do GitHub do seu repositório ou em um codespace, caso já tenha um em execução:

- `.github/copilot-instructions.md` - Revise a seção **Code standards**, especialmente as expectativas para convenções TypeScript e comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md` - Observe o frontmatter `applyTo`, que direciona essas instruções aos arquivos `**/*.test.ts`.

Quando você atribuir a issue `Code lacks documentation` ao cloud agent na próxima seção, observe no pull request resultante os comentários TSDoc, as convenções TypeScript e os cabeçalhos de comentário — todos provenientes desses arquivos de instruções. Voltaremos a esse ponto ao revisar PRs em um exercício posterior.

## Configure o ambiente de desenvolvimento para o Copilot cloud agent

Criar código, independentemente de quem esteja envolvido, geralmente exige um ambiente específico e scripts de configuração para garantir que tudo esteja em bom estado. Isso também vale ao atribuir tarefas ao Copilot, que executa tarefas de maneira semelhante à de um engenheiro de software.

O cloud agent usa o [GitHub Actions][github-actions] como ambiente. Você pode personalizá-lo criando um [fluxo de trabalho de configuração especial][setup-workflow], definido em `.github/workflows/copilot-setup-steps.yml`, para ser executado antes que o agente comece. Isso permite que ele tenha acesso às ferramentas e dependências necessárias. O arquivo já foi pré-configurado para o laboratório, facilitando o fluxo e a aprendizagem. Ele garante acesso ao Node.js, às dependências do projeto, aos binários de navegador para testes ponta a ponta e ao banco SQLite migrado e populado do aplicativo Astro único:

```yaml
name: "Copilot Setup Steps"

# Permite testar as etapas de configuração pela aba "Actions" do repositório
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Define as permissões mínimas necessárias para suas etapas. O Copilot receberá seu próprio token para as operações.
    permissions:
      # Se quiser clonar o repositório nas etapas de configuração, por exemplo para instalar dependências, será necessário o acesso `contents: read`. Caso não clone o repositório, o Copilot fará isso automaticamente depois das etapas.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app setup - Node.js (the whole app is now Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migrate + seed the local SQLite database so builds and tests have data.
      - name: Set up the database
        run: npm run db:setup
```

O arquivo parece qualquer outro fluxo de trabalho do GitHub, mas possui alguns pontos-chave:

- Contém um único job chamado `copilot-setup-steps`. Esse job é executado no GitHub Actions antes que o Copilot comece a trabalhar no pull request.
- Observe o gatilho `workflow_dispatch`, que permite executar o fluxo manualmente pela aba **Actions** do repositório. Isso é útil para testar se o fluxo é executado corretamente, em vez de esperar que o Copilot o execute.

## Adicione documentação

Embora todos compreendam a importância da documentação, muitos projetos têm informações desatualizadas ou simplesmente não têm documentação. Esse tipo de dívida técnica frequentemente não é resolvido, reduz a produtividade e dificulta a manutenção do código ou a integração de novos desenvolvedores. Felizmente, o Copilot se destaca na criação de documentação, e esta é uma issue perfeita para atribuir ao Copilot cloud agent. Ele trabalhará em segundo plano para gerar a documentação necessária. Em um exercício futuro, você retornará para revisar o trabalho.

1. Acesse seu repositório no github.com em uma nova aba.
2. Selecione a aba **Issues**.
3. Selecione **New issue** para abrir a caixa de diálogo.
4. Selecione **Blank issue** para criar a nova issue.
5. Defina o **Title** como `Code lacks documentation`.
6. Defina a **Description** como:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. Selecione **Create** para criar a issue.
8. À direita, selecione **Assign to Copilot** para abrir a caixa de diálogo de atribuição.

  ![Atribuição do Copilot a uma issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

  ![Detalhes da atribuição ao Copilot](../../../_images/ex4-assign-copilot-details.png)

10. Selecione a aba **Pull Requests**.
11. Abra o pull request recém-gerado (PR), cujo título será semelhante a `[WIP]: Code lacks documentation`. Se o PR não aparecer imediatamente na lista, aguarde alguns minutos e atualize a página.
12. Depois de alguns minutos, o Copilot terá criado uma lista de tarefas.

> [!NOTE]
> Pode levar vários minutos para a lista de tarefas do Copilot aparecer no PR. O Copilot está criando o ambiente (executando o fluxo destacado anteriormente), analisando o projeto e determinando a melhor abordagem para resolver o problema.

13. Revise a lista e as tarefas que serão concluídas.
14. Role pela linha do tempo do pull request até ver que o Copilot começou a trabalhar na issue.
15. Selecione o botão **View session**.

  ![Visualização da sessão do Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Talvez seja necessário atualizar a janela para ver o indicador atualizado.

16. Observe que você pode percorrer a sessão ativa e acompanhar como o Copilot resolve o problema, incluindo a exploração do código, a compreensão do estado, os momentos de pausa para planejamento e a criação do código.

Isso pode levar vários minutos. Um dos principais objetivos do Copilot cloud agent é permitir que ele execute tarefas de forma assíncrona, liberando você para se concentrar em outras coisas. Vamos aproveitar esse recurso atribuindo outra tarefa ao cloud agent e, ao mesmo tempo, criando recursos para o aplicativo.

## Adicione uma seção de jogos relacionados à página de detalhes

Como destacado, uma das grandes vantagens do Copilot cloud agent é dividir o trabalho: você pode se concentrar em um conjunto de tarefas enquanto ele trabalha em outro. Embora adicionar uma seção de jogos relacionados para a equipe de design talvez não leve muito tempo, esse tempo pode ser usado em outras atividades. Vamos atribuí-la ao Copilot cloud agent!

1. Volte ao seu repositório no github.com.
2. Selecione a aba **Issues**.
3. Selecione **New issue** para abrir a caixa de diálogo.
4. Selecione **Blank issue** para usar o template em branco.
5. Defina o **Title** como `Show related games on the game details page`.
6. Defina a **Description** como:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. Selecione **Create** para criar a issue.
8. À direita, selecione **Assign to Copilot** para abrir a caixa de diálogo de atribuição.

  ![Atribuição do Copilot a uma issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

Pouco depois, você verá 👀 no primeiro comentário da issue, indicando que o Copilot está trabalhando!

![O Copilot usa o emoji de olhos para indicar que está trabalhando na issue](../../../_images/ex4-issue-eyes-emoji.png)

O Copilot agora trabalha diligentemente na segunda solicitação! O Copilot cloud agent funciona de maneira semelhante à de um engenheiro de software, portanto não é necessário monitorá-lo continuamente; basta revisar o resultado quando ele concluir. Vamos agora criar e usar agentes personalizados.

## Resumo e próximos passos

Esta lição explorou o [GitHub Copilot cloud agent][copilot-agents]. Com o cloud agent, você pode atribuir issues ao Copilot para execução assíncrona. Use-o para resolver dívida técnica, criar novos recursos ou migrar código de um framework para outro.

Você explorou os conceitos:

- personalizar o ambiente de geração de código;
- garantir que as operações sejam executadas com segurança;
- entender a importância de issues claramente delimitadas;
- atribuir issues ao Copilot.

Com o cloud agent trabalhando em segundo plano, agora podemos criar e usar agentes personalizados. O [Copilot cloud agent também pode usar servidores MCP][cloud-agent-mcp] e possui instruções personalizadas disponíveis, que exploramos nos módulos anteriores.

## Recursos

- [Sobre o Copilot cloud agent][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Melhores práticas para configurar o ambiente do Copilot cloud agent][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
