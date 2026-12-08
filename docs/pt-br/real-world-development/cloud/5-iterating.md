---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Ao longo deste laboratório, você trabalhou com o GitHub Copilot em várias tarefas voltadas à melhoria da experiência do usuário e à adição de funcionalidades. Você pediu ao Copilot que adicionasse documentação ao código, criasse um recurso de jogos relacionados para a equipe de design iterar e implementasse recursos de acessibilidade, incluindo alternâncias de modo de alto contraste e modo claro. Vamos explorar as alterações de código e, se necessário, fornecer feedback ao Copilot para melhorar o trabalho.

### Cenário

Como destacado várias vezes, os fundamentos do desenvolvimento de software e do DevOps não mudam com a inclusão de IA generativa. Sempre queremos revisar o código gerado e seguir nosso processo normal de DevOps. Com isso em mente, vamos revisar as sugestões do GitHub Copilot para criar a documentação, o recurso de jogos relacionados e os recursos de acessibilidade antes de liberar a revisão para o restante da equipe.

## Segurança e agente de nuvem do GitHub Copilot

Como o agente de nuvem do Copilot executa suas tarefas de forma assíncrona e sem supervisão, foram implementadas certas restrições de segurança para garantir que tudo permaneça seguro. Elas incluem:

- O Copilot tem acesso somente leitura ao repositório e acesso de escrita **somente** à branch que usará para o código.
- O agente de nuvem é executado dentro do GitHub Actions, em que cria um ambiente separado e efêmero para trabalhar.
- Qualquer workflow do GitHub Actions exige aprovação humana antes de ser executado.
- O [acesso a recursos externos é limitado por padrão](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), inclusive para servidores MCP.

## Revisar a documentação gerada

Vamos começar explorando o primeiro pull request (PR) gerado pelo agente de nuvem do GitHub Copilot: a adição de documentação ao seu código. Você realizará esta tarefa usando a interface padrão de PR no GitHub.com.

> [!NOTE]
> Ao explorar o PR, talvez você veja um aviso informando que o GitHub Copilot foi bloqueado por um firewall. Isso **é esperado**, pois o Copilot tem acesso limitado a recursos externos por padrão, inclusive a chamadas a servidores MCP externos. Se quiser, você pode [personalizar ou desativar o firewall do agente de nuvem do Copilot][agent-firewall].

1. Retorne ao seu repositório no github.com.
2. Selecione **Pull Requests** para abrir a lista de pull requests.
3. Abra o pull request com um título semelhante a **Add missing documentation** ou algo mais específico.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, o pull request exibirá o indicador **[WIP]**. Nesse caso, aguarde o Copilot concluir o trabalho. Isso pode levar alguns minutos; aproveite para fazer uma pausa ou refletir sobre tudo o que aprendeu até agora.

4. Quando o pull request estiver pronto, selecione a guia **Files changed** e revise as alterações.

    ![Guia Files changed](../../../_images/shared-pr-files-changed.png)

5. Explore o código recém-atualizado, que inclui os comentários TSDoc recém-criados e outra documentação. As alterações exatas podem variar.

    Ao examinar as alterações, procure comentários TSDoc, convenções de TypeScript e cabeçalhos de comentário. Eles vêm dos arquivos de instruções personalizadas que você revisou no início do Exercício 2.

6. Depois de revisar as atualizações e confirmar que tudo está correto, retorne à guia **Conversation** e role a página para baixo.
7. Você verá um indicador informando que alguns workflows aguardam aprovação.
8. Se workflows estiverem aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovação e execução de workflows](../../../_images/shared-approve-workflows.png)

9. Os workflows serão colocados na fila na seção de verificações do pull request. Se tudo estiver correto, você verá que as verificações do projeto passaram para o único aplicativo Astro. Isso pode levar alguns minutos.

## Solicitar alterações ao GitHub Copilot

Trabalhar com o Copilot em um pull request não é uma via de mão única. Você também pode marcar o Copilot em comentários — como faria com outras pessoas da equipe — no pull request ou em comentários incorporados ao código. O Copilot verá esses comentários e iniciará outra sessão para atendê-los. Como os resultados não são determinísticos, não podemos fornecer um texto prescritivo do que pedir. Algumas ideias de alterações que você pode solicitar ao Copilot incluem:

- Adicionar cabeçalhos de comentário no início de cada arquivo de código, com uma breve descrição do que eles fazem.
- Adicionar comentários TSDoc a arquivos TypeScript e Astro.
- Criar um README com uma descrição da estrutura do aplicativo Astro.

1. Adicione um comentário solicitando uma alteração na documentação gerada e marque **@copilot**, como faria com qualquer pessoa usuária. Use uma das ideias acima ou outra sugestão sobre a documentação que você deseja ver na base de código.
2. Selecione **View Session** para observar o Copilot executar o trabalho. Observe como ele inicia uma nova sessão para aplicar as atualizações.
3. Você pode selecionar **Back to pull request** para retornar ao pull request.

    ![Retornar ao pull request](../../../_images/ex7-back-to-pr.png)

4. Depois que o Copilot concluir as alterações, você verá um novo commit no pull request.
5. Selecione a guia **Files changed** para revisar as alterações.

Continue iterando até ficar satisfeito. Depois, converta o PR de rascunho para pronto para revisão e faça o merge na branch principal.

![Converter o PR para pronto](../../../_images/ex7-ready-for-review.png)

## Revisar o recurso de jogos relacionados

Vamos retornar ao PR criado pelo Copilot para resolver o problema sobre mostrar jogos relacionados na página de detalhes do jogo.

1. Retorne ao seu repositório no GitHub.com.
2. Selecione a guia **Pull Requests**.
3. Selecione o PR cujo título seja semelhante a **Show related games on the game details page** ou algo mais específico.
4. Selecione a guia **Files changed** para revisar o código gerado.
5. Depois de revisar as atualizações e confirmar que tudo está correto, retorne à guia **Conversation** e role a página para baixo.
6. Você verá um indicador informando que alguns workflows aguardam aprovação.
7. Se workflows estiverem aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovação e execução de workflows](../../../_images/shared-approve-workflows.png)

8. Os workflows serão colocados na fila na seção de verificações do pull request. Se tudo estiver correto, você verá que as verificações do projeto passaram para o único aplicativo Astro. Isso pode levar alguns minutos.
9. **Opcional:** você pode trocar para essa branch no seu codespace e realizar um teste manual do recurso de jogos relacionados. Acesse seu codespace, abra o terminal e execute os comandos a seguir (substitua `<branch-name>` pelo nome da branch criada pelo Copilot, por exemplo, **copilot/fix-8**):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

O Copilot criou o recurso de jogos relacionados. Como antes, você pode trabalhar iterativamente com o agente de nuvem do Copilot para solicitar atualizações. Por exemplo, talvez queira pedir ao Copilot que ajuste quantos jogos relacionados são exibidos ou que garanta a adição de cabeçalhos de comentário e comentários TSDoc (lembre-se: essa atribuição foi feita **antes** de você atualizar as instruções personalizadas). Como antes, faça essas solicitações adicionando um novo comentário na guia **Conversation**; o Copilot verá o comentário e iniciará uma nova sessão.

## Revisar os recursos de acessibilidade

Por fim, vamos revisar os recursos de acessibilidade implementados pelo agente personalizado de acessibilidade. Este PR deve incluir tanto o modo de alto contraste atribuído no Exercício 3 quanto o modo claro solicitado no centro de controle no Exercício 4.

1. Retorne ao seu repositório no GitHub.com.
2. Selecione a guia **Pull Requests**.
3. Selecione o PR cujo título seja semelhante a **Add high contrast mode to website** ou algo mais específico.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, o pull request exibirá o indicador **[WIP]**. Nesse caso, aguarde o Copilot concluir o trabalho. Isso pode levar alguns minutos.

4. Selecione a guia **Files changed** para revisar o código gerado.
5. Revise a implementação, prestando atenção especial a:
   - Componentes de interface do usuário usados como alternância entre os modos;
   - Uso do armazenamento local para manter as preferências do usuário;
   - Alterações de CSS ou estilo nos modos de alto contraste e claro;
   - Atributos de acessibilidade (rótulos ARIA, navegação pelo teclado etc.);
   - Qualquer código JavaScript/TypeScript que gerencie a troca de modos.

6. Depois de revisar as atualizações e confirmar que tudo está correto, retorne à guia **Conversation** e role a página para baixo.
7. Você verá um indicador informando que alguns workflows aguardam aprovação.
8. Se workflows estiverem aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovação e execução de workflows](../../../_images/shared-approve-workflows.png)

9. Os workflows serão colocados na fila na seção de verificações do pull request. Se tudo estiver correto, você verá que as verificações do projeto passaram para o único aplicativo Astro. Isso pode levar alguns minutos.
10. **Opcional:** você pode trocar para essa branch no codespace para testar manualmente os recursos de acessibilidade. Acesse seu codespace, abra o terminal e execute os comandos a seguir (substitua `<branch-name>` pelo nome da branch criada pelo Copilot):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Em seguida, inicie o aplicativo e teste no navegador as alternâncias de modo de alto contraste e modo claro para garantir que funcionem como esperado e permaneçam configuradas após recarregar a página.

Observe como o agente personalizado de acessibilidade ajudou a orientar o Copilot na implementação desses recursos de acordo com boas práticas de acessibilidade. Se identificar alguma questão ou oportunidade de melhoria de acessibilidade, você pode marcar **@copilot** em um comentário para solicitar atualizações, como fez nos PRs anteriores.

## Exercício opcional — continue delegando

O agente de nuvem funciona melhor quando você pode transferir a ele itens reais do backlog e direcionar sua atenção para outro lugar. Para criar o hábito, registre mais alguns problemas no repositório e atribua-os ao Copilot. Algumas ideias:

- Criar um formulário de interesse de apoiadores na página de detalhes do jogo.
- Implementar paginação na página de lista de jogos.
- Adicionar validação de entrada e tratamento de erros aos helpers de acesso a dados.

## Resumo

Você concluiu a trilha do agente de nuvem. Ao longo destas lições, você:

- **Inspecionou os arquivos de instruções personalizadas fornecidos por este repositório** para verificar mais tarde o efeito deles no resultado do agente de nuvem.
- **Atribuiu problemas ao agente de nuvem do Copilot** e acompanhou a configuração do ambiente, o planejamento e a execução assíncrona.
- **Criou e usou um agente personalizado** para acessibilidade, adicionando alternâncias de modo de alto contraste e modo claro.
- **Usou a página de agentes do Copilot como centro de controle** para monitorar e orientar a sessão de acessibilidade em andamento.
- **Revisou e iterou sobre os pull requests do agente de nuvem**, marcando `@copilot` para solicitar alterações e aprovando workflows.

## Revisão e próximos passos

Você concluiu a trilha do agente de nuvem. Se quiser continuar explorando, as outras trilhas complementam o que você praticou aqui:

- 🖥️ **[Trilha do VS Code](../../vscode/)** — explore o modo agente do Copilot Chat e a integração com MCP diretamente no IDE.
- 💻 **[Trilha da CLI](../../cli/)** — entregue duas alterações revisadas pelo terminal com os modos Plan e Autopilot, skills de agente, um agente personalizado de QA, MCP do Playwright, Agent Merge e uma ponte opcional `/delegate` de volta ao agente de nuvem.

No seu próprio repositório, experimente estas ideias de continuidade:

- Atribua ao agente de nuvem um problema de refatoração ou cobertura de testes.
- Crie um agente personalizado para outra área.
- Configure `copilot-setup-steps.yml` para outra stack.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir problemas do GitHub ao Copilot][assign-issue]
- [Boas práticas do workflow de configuração do agente de nuvem do Copilot][cloud-agent-best-practices]
- [Configurar o firewall do agente de nuvem do Copilot][agent-firewall]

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
