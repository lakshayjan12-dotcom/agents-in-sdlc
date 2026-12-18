---
title: "Exercício 3 - Testar seu recurso com o servidor Playwright MCP"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Modo agente][previous-lesson] · [Próxima lição: Agentes personalizados →][next-lesson]

Você acabou de criar o recurso de filtragem no modo agente. Antes de abrir um pull request, confirme que ele funciona no navegador. Em vez de navegar pelo aplicativo manualmente, conecte o **servidor Playwright MCP** e deixe o Copilot controlar um navegador real para testar o recurso — depois publique a branch e abra o PR.

Neste exercício, você vai:

- aprender o que é o Model Context Protocol (MCP) e como servidores MCP ampliam o Copilot;
- adicionar o servidor Playwright MCP ao workspace;
- pedir ao Copilot que o use para testar manualmente a filtragem;
- publicar a branch e abrir um pull request.

## O que é Model Context Protocol (MCP)?

O modo agente fica muito mais poderoso quando pode acessar recursos fora do editor. O Model Context Protocol (MCP) é o padrão pelo qual o Copilot faz essa comunicação com ferramentas e serviços externos.

![Diagrama do modo agente e de suas interações com contexto, LLM e ferramentas, incluindo ferramentas fornecidas por servidores MCP e extensões do VS Code](../../../_images/ex1-mcp-diagram.png)

O [Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) permite que agentes de IA se comuniquem com ferramentas e serviços externos em tempo real, acessando informações atualizadas e executando ações em seu nome.

Cada servidor MCP atua como ponte entre o agente e recursos externos, gerenciando a comunicação com APIs existentes ou ferramentas locais, como pacotes npm.

- **[Servidor MCP do GitHub](https://github.com/github/github-mcp-server)**: gerencia repositórios, issues e pull requests.
- **[Servidor Playwright MCP](https://github.com/microsoft/playwright-mcp)**: fornece automação de navegador.

O GitHub também hospeda um [registro MCP](https://github.com/mcp).

> [!CAUTION]
> Trate servidores MCP como dependências. Revise o código-fonte, verifique o publicador e considere implicações de segurança antes de conceder acesso a recursos ou operações sensíveis.

## Revise a configuração do MCP

O arquivo `.vscode/mcp.json` configura os servidores MCP disponíveis neste workspace do VS Code.

1. Abra `.vscode/mcp.json`.
2. Você verá o servidor `github` já configurado:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

Essa entrada usa o [servidor remoto do GitHub MCP][remote-github-mcp-server]; não há instalação local.

## Adicione o servidor Playwright MCP

1. Adicione a entrada `playwright` ao lado de `github`:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. Salve o arquivo.

O servidor `playwright` é local: o VS Code o inicia com `npx @playwright/mcp@latest`. O sinalizador `--headless` executa o navegador sem interface visual.

> [!NOTE]
> O projeto já usa Playwright. Se o navegador estiver ausente, peça ao Copilot para executar `npx playwright install chromium`.

## Inicie e autorize o servidor

O VS Code inicia servidores MCP sob demanda e pede autorização antes de usá-los.

1. Em `.vscode/mcp.json`, selecione **Start** acima da entrada `playwright`.
2. Se solicitado, revise e confirme que confia no servidor.

## Teste a filtragem

Com o servidor conectado e o aplicativo ativo, peça ao Copilot:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

O Copilot abrirá um navegador, percorrerá as etapas e informará o que encontrou. Revise o resumo com os critérios da issue.

> [!NOTE]
> O aplicativo precisa estar em `http://localhost:4321`. Se o servidor tiver sido interrompido, reinicie-o.

## Publique a branch e crie o pull request

1. Abra o painel **Source Control** e revise as alterações.
2. Prepare as alterações selecionando o ícone **+**.
3. Gere uma mensagem de commit com o botão **Sparkle**.
4. Selecione **Publish** para enviar a branch.

   ![Painel Source Control mostrando as alterações](../../../_images/ex3-source-control-changes.png)

## Crie o pull request

1. Abra o Copilot Chat e selecione **New Chat**.
2. Confirme que **Agent** está selecionado.
3. Peça ao Copilot:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Autorize as ações necessárias. Se solicitado a autenticar no GitHub, siga as instruções.
5. Selecione o link criado pelo Copilot para revisar o PR, mas não mescle-o ainda.

## Resumo e próximos passos

Nesta lição você:

- conheceu o Model Context Protocol (MCP);
- adicionou o Playwright MCP;
- testou a filtragem em um navegador;
- publicou a branch e abriu um PR.

Em seguida, [crie um agente personalizado][next-lesson] para tarefas focadas como revisões de acessibilidade.

## Recursos

- [O que é MCP e por que todos falam dele?][mcp-blog-post]
- [Servidor Microsoft Playwright MCP][playwright-mcp-server]
- [Servidor MCP do GitHub][github-mcp-server]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
