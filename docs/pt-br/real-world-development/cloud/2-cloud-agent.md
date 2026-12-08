---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Provavelmente poucas organizações, ou nenhuma, não tenham problemas com dívida técnica. Isso pode incluir problemas de segurança não resolvidos, código legado que precisa ser atualizado ou solicitações de recursos que ficaram no backlog porque simplesmente não havia tempo para implementá-las. O agente de nuvem do GitHub Copilot foi criado para executar tarefas como atualizar código e adicionar funcionalidades de forma autônoma. Depois que o agente conclui o trabalho, ele gera um pull request em rascunho para um desenvolvedor humano revisar. Isso permite delegar tarefas tediosas, acelerar o processo de desenvolvimento e liberar pessoas desenvolvedoras para se concentrarem em assuntos de alto nível.

Você explorará os seguintes pontos com o agente de nuvem do Copilot:

- personalizar o ambiente para gerar código;
- garantir que as operações sejam executadas com segurança;
- a importância de problemas claramente delimitados;
- atribuir problemas ao Copilot.

## Cenários

A Tailspin Toys deseja resolver parte da dívida técnica acumulada. Os profissionais contratados inicialmente para criar a primeira versão do site deixaram a documentação em péssimo estado — e você verá que ela está totalmente ausente. Como primeiro passo, a equipe deseja adicionar comentários TSDoc a todas as funções exportadas do aplicativo.

Além disso, a equipe de design está pronta para melhorar a descoberta de jogos. Ela deseja que a página de detalhes de cada jogo mostre jogos relacionados — outros títulos da mesma categoria — para que as pessoas possam continuar navegando. Ainda não é necessário implementar uma solução refinada; a equipe só quer algo utilizável para testes de aceitação da experiência do usuário. Isso é um bloqueio atualmente, mas há outros problemas de prioridade maior no momento.

Ambas são tarefas que podem rapidamente ser despriorizadas e são boas candidatas para serem atribuídas ao agente de nuvem do Copilot. O agente pode trabalhar nelas de forma assíncrona, permitindo que a pessoa desenvolvedora se concentre em outras tarefas e depois retorne para revisar o trabalho do Copilot e verificar se tudo está como esperado.

## Apresentando o agente de nuvem do GitHub Copilot

O [agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) pode executar tarefas em segundo plano, de forma semelhante a uma pessoa desenvolvedora. Assim como no trabalho com uma pessoa, isso pode ser feito de várias maneiras, inclusive [atribuindo um problema do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Depois da atribuição, o Copilot cria um pull request em rascunho para acompanhar o progresso, prepara um ambiente e começa a trabalhar na tarefa. Você pode acompanhar a sessão do Copilot enquanto ela estiver em andamento ou depois de concluída. Quando estiver pronta para revisão da solução proposta, o Copilot marcará você no pull request.

## A importância de instruções bem delimitadas

Não há mágica no GitHub Copilot — você não pode deixar de pensar. Até operações aparentemente simples apresentam complexidade quando você explora suas camadas; por isso, [preste atenção ao delimitar tarefas para o agente de nuvem do Copilot][cloud-agent-best-practices]. Trate-o como um par programador com IA: trabalhe em etapas, aprenda, experimente e adapte-se ao longo do processo. Os fundamentos do desenvolvimento de software não mudam com a inclusão de IA generativa.

## Instruções personalizadas neste repositório

Exercícios anteriores apresentaram as instruções personalizadas e mostraram como elas orientam o Copilot. Se você já concluiu o exercício prático de instruções personalizadas, viu o `.github/copilot-instructions.md` em ação; caso contrário, este é um bom momento para dar uma rápida olhada. Antes de atribuir trabalho ao agente de nuvem do Copilot, examine os arquivos de instruções já incluídos neste repositório em modo somente leitura para identificar o efeito deles depois.

Abra os arquivos a seguir na interface web do GitHub do seu repositório ou em um codespace que já esteja em execução:

- `.github/copilot-instructions.md` — revise a seção **Code standards**, especialmente as expectativas para convenções de TypeScript e comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md` — observe o frontmatter `applyTo`, que limita essas instruções a arquivos `**/*.test.ts`.

Ao atribuir o problema `Code lacks documentation` ao agente de nuvem na próxima seção, observe no pull request resultante os comentários TSDoc, as convenções de TypeScript e os cabeçalhos de comentário — eles vêm desses arquivos de instruções. Faremos essa observação novamente ao revisar pull requests em um exercício posterior.

## Configurar o ambiente de desenvolvimento para o agente de nuvem do Copilot

Independentemente de quem esteja envolvido, criar código geralmente exige um ambiente específico e scripts de configuração que precisam ser executados para garantir que tudo esteja em boas condições. Isso também vale ao atribuir tarefas ao Copilot, que executa tarefas de forma semelhante a um engenheiro de software.

O agente de nuvem usa o [GitHub Actions][github-actions] como ambiente durante o trabalho. Você pode personalizar esse ambiente criando um [workflow especial de configuração][setup-workflow], configurado no arquivo `.github/workflows/copilot-setup-steps.yml`, para executá-lo antes de o agente começar. Isso permite que ele tenha acesso às ferramentas de desenvolvimento e às dependências necessárias. A configuração já foi preparada para este laboratório, com o objetivo de facilitar o fluxo e proporcionar esta oportunidade de aprendizado. Ela garante que o Copilot tenha acesso ao Node.js, às dependências do projeto, aos binários do navegador para testes ponta a ponta e ao banco SQLite migrado e populado para o único aplicativo Astro:

```yaml
name: "Copilot Setup Steps"

# Allows you to test the setup steps from your repository's "Actions" tab
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Set the permissions to the lowest permissions possible needed for *your steps*. Copilot will be given its own token for its operations.
    permissions:
      # If you want to clone the repository as part of your setup steps, for example to install dependencies, you'll need the `contents: read` permission. If you don't clone the repository in your setup steps, Copilot will do this for you automatically after the steps complete.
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

O conteúdo é semelhante ao de qualquer outro arquivo de workflow do GitHub, mas apresenta alguns pontos importantes:

- Ele contém um único job chamado `copilot-setup-steps`. Esse job é executado no GitHub Actions antes o Copilot começar a trabalhar no pull request.
- Observe o gatilho `workflow_dispatch`, que permite executar o workflow manualmente a partir da guia **Actions** do repositório. Isso é útil para testar se o workflow é executado com sucesso, em vez de esperar que o Copilot o execute.

## Adicionar documentação

Embora todos entendam a importância da documentação, a maioria dos projetos tem informações desatualizadas ou não tem nenhuma documentação. Esse é o tipo de dívida técnica que muitas vezes não é resolvida, reduzindo a produtividade e dificultando a manutenção da base de código ou a integração de novas pessoas desenvolvedoras à equipe. Felizmente, o Copilot se destaca na criação de documentação, e este é um problema perfeito para atribuir ao agente de nuvem. Ele trabalhará em segundo plano para gerar a documentação necessária. Em um exercício futuro, você retornará para revisar o trabalho.

1. Navegue até seu repositório no github.com em uma nova guia do navegador.
2. Selecione a guia **Issues**.
3. Selecione **New issue** para abrir a caixa de diálogo do novo problema.
4. Selecione **Blank issue** para criar o novo problema.
5. Defina o **Title** como `Code lacks documentation`.
6. Defina a **Description** como:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. Selecione **Create** para criar o problema.
8. À direita, selecione **Assign to Copilot** para abrir a caixa de diálogo de atribuição.

  ![Atribuição do Copilot a um problema](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

  ![Detalhes da atribuição ao Copilot](../../../_images/ex4-assign-copilot-details.png)

10. Selecione a guia **Pull Requests**.
11. Abra o pull request recém-gerado, que terá um título semelhante a `[WIP]: Code lacks documentation`. Se nenhum novo PR aparecer na lista, aguarde um ou dois minutos e atualize a janela do navegador.
12. Depois de alguns minutos, você verá que o Copilot criou uma lista de tarefas.

> [!NOTE]
> Pode levar vários minutos para a lista de tarefas do Copilot aparecer no PR. O Copilot está criando o ambiente (executando o workflow destacado anteriormente), analisando o projeto e determinando a melhor abordagem para resolver o problema.

13. Revise a lista e as tarefas que serão concluídas.
14. Role a linha do tempo do pull request; você verá uma atualização indicando que o Copilot começou a trabalhar no problema.
15. Selecione o botão **View session**.

  ![Visualização da sessão do Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Pode ser necessário atualizar a janela para visualizar o indicador atualizado.

16. Observe que você pode percorrer a sessão ao vivo e ver como o Copilot está resolvendo o problema, incluindo a exploração do código e a compreensão do estado, as pausas para pensar e decidir o plano adequado e a criação de código.

Esse processo provavelmente levará vários minutos. Um dos principais objetivos do agente de nuvem do Copilot é permitir que ele execute tarefas de forma assíncrona, deixando você livre para se concentrar em outras atividades. Vamos aproveitar esse recurso atribuindo outra tarefa ao agente de nuvem e, ao mesmo tempo, dedicaremos nossa atenção à criação de código para adicionar recursos ao aplicativo.

## Adicionar uma seção de jogos relacionados à página de detalhes do jogo

Como já destacamos, uma das grandes vantagens do agente de nuvem do Copilot é a capacidade de dividir o trabalho: você pode se concentrar em uma série de tarefas enquanto ele se concentra em outra. Embora adicionar uma seção de jogos relacionados para a equipe de design talvez não demore muito, esse tempo poderia ser usado em outras tarefas. Vamos atribuí-la ao agente de nuvem do Copilot.

1. Retorne ao seu repositório no github.com.
2. Selecione a guia **Issues**.
3. Selecione **New issue** para abrir a caixa de diálogo do novo problema.
4. Selecione **Blank issue** para usar o modelo em branco.
5. Defina o **Title** como: `Show related games on the game details page`
6. Defina a **Description** como:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. Selecione **Create** para criar o problema.
8. À direita, selecione **Assign to Copilot** para abrir a caixa de diálogo de atribuição.

  ![Atribuição do Copilot a um problema](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

Pouco tempo depois, você verá uma série de 👀 no primeiro comentário do problema, indicando que o Copilot está trabalhando.

![O Copilot usa o emoji de olhos para indicar que está trabalhando no problema](../../../_images/ex4-issue-eyes-emoji.png)

O Copilot está trabalhando diligentemente em sua segunda solicitação. O agente de nuvem trabalha de forma semelhante a um engenheiro de software, portanto você não precisa monitorá-lo ativamente; basta revisar o trabalho depois que ele estiver concluído. Vamos agora direcionar nossa atenção à criação e ao uso de agentes personalizados.

## Resumo e próximos passos

Esta lição apresentou o [agente de nuvem do GitHub Copilot][copilot-agents]. Com o agente de nuvem, você pode atribuir problemas ao Copilot para execução assíncrona. Use-o para resolver dívida técnica, criar novos recursos ou migrar código de um framework para outro.

Você explorou estes conceitos:

- personalizar o ambiente para gerar código;
- garantir que as operações sejam executadas com segurança;
- a importância de problemas claramente delimitados;
- atribuir problemas ao Copilot.

Com o agente de nuvem trabalhando diligentemente em segundo plano, podemos direcionar nossa atenção à criação e ao uso de agentes personalizados. [O agente de nuvem do Copilot também pode usar servidores MCP][cloud-agent-mcp] e tem instruções personalizadas disponíveis, conforme exploramos em módulos anteriores.

## Recursos

- [Sobre o agente de nuvem do Copilot][copilot-agents]
- [Atribuir problemas do GitHub ao Copilot][assign-issue]
- [Boas práticas do workflow de configuração do agente de nuvem do Copilot][cloud-agent-best-practices]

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
