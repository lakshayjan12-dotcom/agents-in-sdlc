---
title: "Exercício 2 - Adicionar novas funcionalidades com o modo agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até mesmo pequenas atualizações em um aplicativo normalmente exigem alterações em vários arquivos e operações como testes. Como desenvolvedor, seu fluxo costuma envolver localizar todos os arquivos necessários, fazer alterações, executar testes, depurar, descobrir qual arquivo ficou faltando, fazer outra atualização... Essa lista continua.

É aqui que entra o modo agente do Copilot.

O modo agente foi criado para agir de forma mais autônoma na IDE. Ele se comporta como um desenvolvedor: começa explorando a estrutura do projeto, faz as alterações necessárias, executa tarefas como testes e corrige automaticamente erros encontrados. Vamos explorar como usar o modo agente para introduzir novas funcionalidades no site.

> [!NOTE]
> Embora os nomes sejam semelhantes, o modo agente e o cloud agent foram criados para experiências diferentes. O modo agente executa tarefas na IDE, permitindo ciclos rápidos de feedback e interação. O cloud agent atua como pair programmer assíncrono, trabalhando como membro da equipe e interagindo por issues e pull requests.

Neste exercício, você aprenderá como:

- o modo agente do Copilot pode explorar o projeto, identificar arquivos relevantes e fazer alterações coordenadas;
- o modo agente pode implementar novos recursos na interface e na camada de dados;
- revisar alterações e testes gerados pelo modo agente antes da mesclagem.

## Cenário

À medida que a lista de jogos cresce, você deseja permitir que usuários filtrem por categoria e editora. Você já adicionou um helper de editoras no exercício anterior e agora concluirá a camada de dados, a interface e os testes restantes com o modo agente.

## Execute o site da Tailspin Toys

Antes de fazer alterações, explore o site da Tailspin Toys para entender sua funcionalidade atual.

O site é uma plataforma de crowdfunding para jogos de tabuleiro com temática de desenvolvimento. Permite listar jogos e mostrar detalhes. Ele é um único aplicativo Astro que gera páginas como HTML estático no momento da compilação. As páginas consultam diretamente um banco SQLite local pelo frontmatter, usando Drizzle ORM — não há API de backend separada nem framework de interface no cliente. Helpers reutilizáveis ficam em `src/lib/`, e qualquer interatividade é adicionada por um pequeno `<script>` Astro limitado, usando APIs DOM padrão.

### Inicie o site

1. Volte ao codespace. Você deve estar em `main` depois do exercício anterior.
2. Abra um novo terminal pressionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie e selecione uma branch para o trabalho de filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Execute:

   ```bash
   npm run dev
   ```

   Quando o servidor Astro estiver pronto, você verá um banner semelhante a:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Se aparecer uma caixa solicitando a abertura de `http://localhost:4321`, feche-a selecionando **x**.

5. Abra o site mantendo <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) e selecionando o endereço `http://localhost:4321` no terminal.

> [!NOTE]
> Em um codespace, selecionar o link local no terminal redireciona automaticamente para `https://<your-codespace-name>-4321.app.github.dev/`, um túnel privado para seu codespace.

### Explore o site

- **Página inicial**: mostra uma lista de jogos de tabuleiro com títulos, imagens e descrições.
- **Página de detalhes**: ao selecionar um jogo, mostra título, descrição, editora e categoria.

## Explore o backlog com o Copilot

> [!TIP]
> **Abra o Copilot Chat**
>
> Abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa.

A implementação inicial funciona, mas queremos adicionar novos recursos. Vamos revisar o backlog. Ao configurar o projeto a partir do template, uma lista de issues foi criada automaticamente; peça ao GitHub Copilot que mostre esses itens.

1. Selecione **Agent** no seletor de agentes do painel Chat.

   ![Captura de tela mostrando o seletor de modo no painel Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecione **Claude Sonnet 4.5**.

> [!CAUTION]
> Os autores deste workshop não indicam preferência por um modelo específico. Usamos Claude Sonnet 4.5 durante a criação e o incluímos nas instruções para ajudar a manter resultados consistentes. Como modelos de linguagem podem variar, suas sugestões podem diferir do workshop.

3. Envie:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para executar o comando.
5. Revise a lista gerada. Observe que o Copilot também pode ordenar os itens por provável utilidade ao usuário.

## Revise os arquivos de instruções

Antes de iniciar o agente, revise o arquivo de instruções que fornecerá contexto ao Copilot. Você usará o arquivo de [interface do usuário (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md).

1. Abra `.github/instructions/ui.instructions.md`.
2. Observe a orientação geral, incluindo arquitetura, princípios de design e testabilidade e links para instruções específicas de Astro, Tailwind CSS e Drizzle.

> [!TIP]
> Arquivos de instruções podem referenciar outros arquivos e arquivos do projeto. Os caminhos são relativos ao arquivo de instruções, permitindo reutilização e divisão de orientações complexas em partes menores.

## Implemente a filtragem

Você precisará fazer pelo menos três grupos de alterações:

- adicionar ou aprimorar a lógica de filtragem na camada de dados (`src/lib/`);
- adicionar ou atualizar testes;
- atualizar a página da lista de jogos para incluir a interface.

Os testes precisam ser aprovados antes da mesclagem. Vamos pedir ao modo agente que faça isso.

1. Continue na conversa atual ou selecione **New Chat**.
2. Selecione **Add Context**, **Instructions** e o arquivo **ui**.

   ![Exemplo de seleção do arquivo de instruções de UI](../../../_images/ex3-select-instructions-file.png)

3. Confirme que **Agent** está selecionado.
4. Confirme que **Claude Sonnet 4.5** está selecionado.
5. Envie:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observe o Copilot localizar arquivos da camada de dados, da interface e dos testes, modificar o código e executar testes.

   ![Captura de tela mostrando o Copilot explorando arquivos](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> O Copilot pode executar várias tarefas e levar alguns minutos. O editor exibirá opções **Keep** e **Undo** para as alterações.

7. Se solicitado, selecione **Continue** para executar os testes.
8. Alguns testes podem falhar no processo. Isso é normal; o Copilot alterna entre geração de código e testes até concluir sem erros.
9. Explore o código gerado e procure problemas.

> [!CAUTION]
> Sempre revise o código gerado pelo Copilot ou por outra ferramenta de IA.

10. Volte ao navegador e explore o novo recurso.
11. Depois de confirmar o funcionamento e revisar o código, selecione **Keep** no painel do Copilot Chat.

## Resumo e próximos passos

Parabéns! Neste exercício, você viu como o modo agente adiciona recursos ao site da Tailspin Toys:

- implementa alterações coordenadas na interface e na camada de dados;
- identifica arquivos relevantes e executa testes;
- permite revisar alterações antes da mesclagem.

Agora [teste o recurso com o servidor Playwright MCP][next-lesson] e abra um pull request.

## Exercício bônus — Implementar paginação

Quando a lista de jogos crescer, será necessário adicionar paginação. Use as habilidades aprendidas aqui para pedir ao Copilot que implemente paginação, considerando a seleção ou fixação do tamanho da página e as melhores práticas existentes.

## Recursos

- [Modos ask, edit e agent do Copilot: diferenças e usos][choose-mode]
- [Modo agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
