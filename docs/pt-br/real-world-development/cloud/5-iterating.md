---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisando o trabalho

Durante este laboratório, você trabalhou com o GitHub Copilot em várias tarefas voltadas à melhoria da experiência do usuário e à adição de funcionalidades. Você pediu ao Copilot que adicionasse documentação ao código, criasse um recurso de jogos relacionados para a equipe de design iterar e implementasse recursos de acessibilidade, incluindo alternâncias de modo de alto contraste e modo claro. Vamos explorar as alterações de código e, se necessário, fornecer feedback ao Copilot para aprimorar seu trabalho.

### Cenário

Como já foi destacado várias vezes, os fundamentos do design de software e de DevOps não mudam com a IA generativa. Sempre queremos revisar o código gerado e seguir nosso processo normal de DevOps. Com isso em mente, vamos revisar as sugestões do GitHub Copilot para criar a documentação, o recurso de jogos relacionados e os recursos de acessibilidade antes de ativar a revisão para o restante da equipe.

## Segurança e GitHub Copilot cloud agent

Como o Copilot cloud agent executa suas tarefas de forma assíncrona e sem supervisão, certas restrições de segurança foram implementadas para manter a segurança. Elas incluem:

- O Copilot tem acesso somente leitura ao repositório e acesso de escrita **somente** à branch usada para o código.
- O cloud agent é executado dentro do GitHub Actions, em um ambiente separado e efêmero.
- Todos os fluxos de trabalho do GitHub Actions exigem aprovação humana antes da execução.
- [O acesso a recursos externos é limitado por padrão](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), inclusive servidores MCP.

## Revise a documentação gerada

Vamos começar explorando o primeiro pull request (PR) gerado pelo GitHub Copilot cloud agent: a documentação adicionada ao código. Você realizará esta tarefa usando a interface padrão de PR no GitHub.com.

> [!NOTE]
> Ao explorar o PR, talvez veja um aviso indicando que o GitHub Copilot foi bloqueado por um firewall. Isso é esperado, pois o Copilot tem acesso limitado a recursos externos por padrão, inclusive chamadas a servidores MCP externos. Se quiser, você pode [personalizar ou desativar o firewall do Copilot cloud agent][agent-firewall].

1. Volte ao seu repositório no github.com.
2. Selecione **Pull Requests** para abrir a lista de pull requests.
3. Abra o pull request com um título semelhante a **Add missing documentation** ou algo mais específico.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, o pull request conterá a marca **[WIP]**. Nesse caso, aguarde a conclusão do trabalho. Isso pode levar alguns minutos; use esse tempo para fazer uma pausa ou refletir sobre o que aprendeu até agora.

4. Quando o pull request estiver pronto, selecione a aba **Files changed** e revise as alterações.

    ![Aba Files changed](../../../_images/shared-pr-files-changed.png)

5. Examine o código atualizado, incluindo os comentários TSDoc recém-criados e outra documentação. As alterações exatas podem variar.

    Ao revisar, procure comentários TSDoc, convenções TypeScript e cabeçalhos de comentário. Eles vêm dos arquivos de instruções personalizados que você revisou no início do Exercício 2.

6. Depois de revisar as atualizações e confirmar que tudo está correto, volte à aba **Conversation** e role até o final.
7. Você verá um indicador informando que alguns fluxos de trabalho aguardam aprovação.
8. Se houver fluxos de trabalho aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

9. Os fluxos entrarão na fila na seção de verificações do pull request. Se tudo estiver correto, as verificações do projeto para o aplicativo Astro único serão aprovadas. Isso pode levar alguns minutos.

## Solicite alterações ao GitHub Copilot

Trabalhar com o Copilot em um pull request não é uma via de mão única. Você também pode mencionar o Copilot em comentários — como faria com outros membros da equipe — no PR ou em comentários inline no código. O Copilot verá esses comentários e iniciará outra sessão para atendê-los. Como os resultados são não determinísticos, não fornecemos um texto prescritivo do que solicitar. Algumas ideias de alterações incluem:

- Adicionar cabeçalhos de comentário ao início de cada arquivo de código, com uma breve descrição de sua finalidade.
- Adicionar comentários TSDoc aos arquivos TypeScript e Astro.
- Criar um README descrevendo a estrutura do aplicativo Astro.

1. Adicione um comentário solicitando uma alteração na documentação gerada, mencionando **@copilot** como faria com qualquer usuário. Use uma das ideias acima ou outra melhoria que você gostaria de ver no código.
2. Selecione **View Session** para acompanhar o trabalho do Copilot. Observe como ele inicia uma nova sessão para fazer as alterações.
3. Selecione **Back to pull request** para retornar ao pull request.

    ![Voltar ao pull request](../../../_images/ex7-back-to-pr.png)

4. Depois que o Copilot concluir as alterações, você verá um novo commit no pull request.
5. Selecione a aba **Files changed** para revisar as alterações.

Você pode continuar iterando até ficar satisfeito. Quando estiver pronto, transforme o PR de rascunho em pronto para revisão e mescle-o na branch principal.

![Transformar o PR em pronto](../../../_images/ex7-ready-for-review.png)

## Revisar o recurso de jogos relacionados

Vamos voltar ao PR gerado pelo Copilot para resolver a issue sobre a exibição de jogos relacionados na página de detalhes.

1. Volte ao seu repositório no GitHub.com.
2. Selecione a aba **Pull Requests**.
3. Selecione o PR cujo título seja semelhante a **Show related games on the game details page** ou algo mais específico.
4. Selecione a aba **Files changed** para revisar o código gerado.
5. Depois de revisar as atualizações e confirmar que tudo está correto, volte à aba **Conversation** e role até o final.
6. Você verá um indicador informando que alguns fluxos de trabalho aguardam aprovação.
7. Se houver fluxos aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

8. Os fluxos entrarão na fila na seção de verificações do pull request. Se tudo estiver correto, as verificações do projeto para o aplicativo Astro único serão aprovadas. Isso pode levar alguns minutos.
9. **Opcional:** você pode selecionar essa branch no Codespace para testar manualmente o recurso de jogos relacionados. No terminal do Codespace, execute:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

O Copilot criou o recurso de jogos relacionados! Como antes, você pode trabalhar de forma iterativa com o Copilot cloud agent para solicitar alterações. Por exemplo, pode pedir que ele ajuste a quantidade de jogos relacionados exibidos ou que adicione cabeçalhos de comentário e comentários TSDoc (lembre-se de que essa tarefa foi atribuída **antes** da atualização das instruções personalizadas). Como antes, faça essas solicitações em um novo comentário na aba **Conversation**, que iniciará uma nova sessão do Copilot.

## Revisar os recursos de acessibilidade

Por fim, vamos revisar os recursos de acessibilidade implementados pelo agente personalizado de acessibilidade. Este PR deve incluir o modo de alto contraste atribuído no Exercício 3 e o modo claro solicitado no mission control no Exercício 4.

1. Volte ao seu repositório no GitHub.com.
2. Selecione a aba **Pull Requests**.
3. Selecione o PR cujo título seja semelhante a **Add high contrast mode to website** ou algo mais específico.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, o pull request terá a marca **[WIP]**. Nesse caso, aguarde a conclusão. Isso pode levar alguns minutos.

4. Selecione a aba **Files changed** para revisar o código gerado.
5. Revise a implementação, prestando atenção especial a:
   - Os componentes de interface de alternância entre modos.
   - O uso de armazenamento local para preservar as preferências do usuário.
   - Alterações de CSS ou estilo nos modos de alto contraste e claro.
   - Atributos de acessibilidade, como rótulos ARIA e navegação pelo teclado.
   - Qualquer código JavaScript/TypeScript que gerencie a troca de modos.

6. Depois de revisar as atualizações e confirmar que tudo está correto, volte à aba **Conversation** e role até o final.
7. Você verá um indicador informando que alguns fluxos aguardam aprovação.
8. Se houver fluxos aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

9. Os fluxos entrarão na fila na seção de verificações do pull request. Se tudo estiver correto, as verificações do projeto para o aplicativo Astro único serão aprovadas.
10. **Opcional:** você pode selecionar essa branch no Codespace para testar manualmente os recursos de acessibilidade. No terminal, execute:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Em seguida, inicie o aplicativo e teste os controles de modo de alto contraste e modo claro no navegador para confirmar que funcionam como esperado e persistem após recarregar a página.

Observe como o agente personalizado de acessibilidade orientou o Copilot a implementar esses recursos seguindo as melhores práticas de acessibilidade. Se encontrar alguma preocupação ou oportunidade de melhoria, mencione **@copilot** em um comentário para solicitar alterações, como fez nos PRs anteriores.

## Exercício opcional — continue delegando

O cloud agent funciona melhor quando você pode entregar itens reais do backlog e se concentrar em outras tarefas. Para criar esse hábito, registre mais algumas issues no repositório e atribua-as ao Copilot. Algumas ideias:

- Criar um formulário de interesse de apoiadores na página de detalhes do jogo.
- Implementar paginação na página da lista de jogos.
- Adicionar validação de entrada e tratamento de erros aos helpers de acesso a dados.

## Resumo

Você concluiu o módulo do Cloud agent. Ao longo destas lições, você:

- **inspecionou os arquivos de instruções personalizados fornecidos pelo repositório** para ver seu efeito posteriormente na saída do cloud agent;
- **atribuiu issues ao Copilot cloud agent** e acompanhou a configuração do ambiente, o planejamento e a execução assíncrona;
- **criou e usou um agente personalizado** para acessibilidade, adicionando controles de modo de alto contraste e modo claro;
- **usou a página de agentes do Copilot como mission control** para monitorar e orientar a sessão de acessibilidade em andamento;
- **revisou e iterou nos pull requests do cloud agent**, mencionando `@copilot` para solicitar alterações e aprovando fluxos de trabalho.

## Revisão e próximos passos

Você concluiu o módulo do Cloud agent. Para continuar explorando, os outros módulos complementam o que você praticou aqui:

- 🖥️ **[Módulo do VS Code](../../vscode/)** — explore o modo agente do Copilot Chat e a integração com MCP diretamente na IDE.
- 💻 **[Módulo do CLI](../../cli/)** — entregue duas alterações revisadas pelo terminal com os modos Plan e Autopilot, skills de agentes, um agente personalizado de QA, Playwright MCP, Agent Merge e uma ponte opcional `/delegate` para o cloud agent.

Em seu próprio repositório, experimente estas ideias:

- Atribua ao cloud agent uma issue de refatoração ou cobertura de testes.
- Crie um agente personalizado para outra área.
- Configure `copilot-setup-steps.yml` para outra pilha tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Melhores práticas para configurar o ambiente do Copilot cloud agent][cloud-agent-best-practices]
- [Configurar o firewall do Copilot cloud agent][agent-firewall]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
