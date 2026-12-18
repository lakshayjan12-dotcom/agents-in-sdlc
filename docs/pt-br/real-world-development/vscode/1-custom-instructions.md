---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Modo agente →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Quando uma tarefa deve ser feita de determinada maneira — ou há informações que o Copilot deve conhecer — você precisa garantir que esse contexto esteja acessível. Uma das principais maneiras de compartilhar contexto específico é usar [arquivos de instruções][instruction-files], que orientam a geração de código.

Neste exercício, você vai:

- explorar como contexto do projeto, diretrizes de programação e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos por caminho;
- gerar a primeira fatia de dados para filtragem (um helper de editoras) com as instruções atuais;
- adicionar um novo padrão global em `.github/copilot-instructions.md`;
- repetir o mesmo prompt e observar o novo padrão no código gerado;
- confirmar a atualização das instruções e a fatia de filtragem em `main`, para que o Copilot possa usar a orientação atualizada no próximo exercício.

> [!CAUTION]
> O código gerado pode divergir de alguns padrões definidos. O Copilot é não determinístico. O objetivo deste exercício é observar a tendência de mudança após atualizar as instruções, não reproduzir a saída caractere por caractere.

## Arquivos de instruções

### Cenário

Como toda boa empresa de desenvolvimento, a Tailspin Toys tem diretrizes e requisitos para suas práticas. Elas incluem:

- A camada de dados sempre precisa de testes unitários.
- A interface deve usar o modo escuro e uma aparência moderna.
- A documentação deve ser adicionada ao código na forma de comentários TSDoc.
- Um bloco de comentários deve ser adicionado ao início de cada arquivo, descrevendo sua finalidade.

Por meio de arquivos de instruções, você garantirá que o Copilot tenha as informações certas para executar as tarefas em conformidade com essas práticas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, para que ele compreenda melhor seu estilo de programação e seus requisitos. Esse recurso ajuda a obter sugestões e trechos de código mais relevantes. É possível especificar convenções de código, bibliotecas e tipos de comentários preferidos. Você pode criar instruções para todo o repositório ou para tipos específicos de arquivo.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo enviado ao Copilot em **todas** as solicitações ao repositório. Ele deve conter informações do projeto relevantes para a maioria das solicitações de chat ou CLI.
- `.github/instructions/*.instructions.md`, arquivos criados para tarefas ou tipos de arquivo específicos. Use-os para fornecer diretrizes de linguagens como TypeScript ou Astro, ou para tarefas como criar componentes de interface e testes unitários.

> [!NOTE]
> Ao trabalhar em uma IDE, os arquivos de instruções são usados para geração de código no Copilot Chat, não para conclusões de código ou sugestões de próxima edição.
>
> O Copilot Chat, o Copilot CLI e o Copilot cloud agent usam arquivos no nível do repositório e arquivos `*.instructions.md` com frontmatter `applyTo` ao gerar código.
>
> O Copilot também [suporta instruções em outros padrões][custom-instructions-support], incluindo AGENTS.md e CLAUDE.md.

### Melhores práticas

Os exemplos deste projeto mostram uma abordagem representativa:

- Mantenha `copilot-instructions.md` focado em orientação global, como a descrição do projeto, sua estrutura e padrões gerais.
- Use `*.instructions.md` para tipos de arquivo ou tarefas específicas, como testes unitários, componentes Astro ou a camada de dados.
- Use linguagem natural, seja claro e forneça exemplos do que deve ou não ser feito.

Não existe uma única maneira correta de criar instruções, assim como não existe uma única maneira correta de usar IA. Experimente até encontrar o que funciona melhor para seu projeto.

> [!TIP]
> Todo projeto que usa GitHub Copilot deve ter uma coleção robusta de arquivos de instruções. Ao explorar os arquivos deste projeto, você encontrará tarefas como [atualizações de interface][ui-instructions] e [Astro][astro-instructions].
>
> O Copilot também pode ajudar a gerar arquivos de instruções. No VS Code, por exemplo, use **Configure Chat → Generate Agent Instructions**; no Copilot CLI, use `/init`.
>
> Para modelos ou pontos de partida, explore o [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explore os arquivos de instruções deste projeto

Reserve um momento para ler os arquivos fornecidos pelo repositório: um `copilot-instructions.md` principal e uma coleção de arquivos `*.instructions.md`.

1. Abra `.github/copilot-instructions.md`.
2. Observe a breve descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra `.github/instructions`.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo`, que define quais arquivos correspondem às instruções.
5. Leia as instruções específicas para testes unitários.
6. Abra `.github/instructions/drizzle.instructions.md` e vá até o final. Observe os links para outras instruções e arquivos existentes do projeto.

> [!NOTE]
> A seção **Code formatting requirements** ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de arquivo.

## Crie uma branch para as alterações

1. Volte ao codespace do exercício anterior.
2. Abra um novo terminal pressionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie e selecione uma nova branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Use o Copilot Chat *antes* de atualizar as instruções

> [!TIP]
> **Abra o Copilot Chat**
>
> Antes de iniciar, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa.

Para ver o impacto das instruções personalizadas, envie um prompt com o arquivo atual. Depois, você o atualizará e reenviará o mesmo prompt.

1. Feche as abas abertas em exercícios anteriores.
2. Abra `src/lib/publishers.ts`.
3. Selecione **Agent** no seletor de agentes do painel Chat.

   ![Captura de tela mostrando o seletor de modo no painel Chat](../../../_images/shared-chat-mode-selector.png)

4. Envie este prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Observe o helper tipado e o `db` como primeiro argumento. Essa convenção vem de `.github/instructions/drizzle.instructions.md`.
6. Observe que o código está sem comentários TSDoc e cabeçalho de arquivo.

> [!CAUTION]
> Como o Copilot é probabilístico, ele pode adicionar comentários mesmo sem orientação explícita. Nesse caso, a melhoria de consistência após a atualização das instruções continua sendo o ponto principal.

## Adicione um novo padrão ao repositório

Reabra `.github/copilot-instructions.md`, localize **Code formatting requirements** próxima da linha 27 e adicione:

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

Salve o arquivo.

## Repita o prompt e observe a mudança

1. Selecione **New Chat** no Copilot Chat.
2. Abra novamente `src/lib/publishers.ts`.
3. Envie o mesmo prompt anterior.
4. Observe um comentário de cabeçalho semelhante a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. Observe um comentário TSDoc semelhante a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Agora você orientou o Copilot a seguir um novo padrão aplicado ao código que será usado no próximo exercício.

## Confirme as instruções e envie a branch

1. Execute `git status` no terminal.
2. Prepare a atualização das instruções e os arquivos alterados pelo Copilot:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. Envie a branch:

   ```bash
   git push -u origin custom-instructions
   ```

## Crie e mescle um pull request

Com a branch enviada, crie um pull request associado à issue de padrão de documentação no backlog. O Copilot pode fazer isso usando as ferramentas do GitHub já conectadas ao projeto.

> [!NOTE]
> Esta é a primeira vez que o Copilot atua no GitHub em seu nome. O template já conecta as ferramentas do GitHub ao workspace.

1. Abra o Copilot Chat.
2. Pressione <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) e selecione **Agent**.
3. Peça ao Copilot que encontre a issue relacionada à atualização das instruções e crie um PR da branch atual:

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Quando solicitado a **Allow** executar ações no GitHub, revise o comando e autorize.
5. Depois que o PR estiver criado, peça ao Copilot que o mescle e retorne localmente a `main`:

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

Você criou e mesclou um pull request com a ajuda do GitHub Copilot!

## Resumo e próximos passos

Você viu como o Copilot obtém contexto dos arquivos de instruções e usou o Copilot Chat no VS Code para:

- enviar um prompt e observar o resultado com as instruções existentes;
- adicionar um padrão global em `.github/copilot-instructions.md`;
- repetir o prompt e observar o novo padrão no código;
- confirmar a atualização e o helper em `main`.

Em seguida, coloque essas instruções em prática no [modo agente][next-lesson].

## Recursos

- [Arquivos de instruções para personalização do GitHub Copilot][instruction-files]
- [Melhores práticas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever melhores instruções personalizadas][copilot-instructions-five-tips]
- [Instruções personalizadas pessoais][personal-instructions]
- [Awesome Copilot — instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
