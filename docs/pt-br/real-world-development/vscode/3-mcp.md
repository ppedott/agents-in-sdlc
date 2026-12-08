---
title: "Exercício 3 - Testar seu recurso com o servidor MCP do Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Modo agente][previous-lesson] · [Próxima lição: Agentes personalizados →][next-lesson]

Você acabou de criar o recurso de filtragem com o modo agente. Antes de abrir um pull request, confirme que ele realmente funciona no navegador. Em vez de navegar pelo aplicativo manualmente, conecte o **servidor MCP do Playwright** e permita que o Copilot controle um navegador real para testar o recurso — depois publique sua branch e abra o PR.

Neste exercício, você irá:

- aprender o que é o Model Context Protocol (MCP) e como servidores MCP estendem o Copilot com novas ferramentas,
- adicionar o servidor MCP do Playwright ao workspace,
- pedir ao Copilot que use o servidor para testar manualmente o recurso de filtragem em um navegador,
- publicar sua branch e abrir um pull request para o trabalho de filtragem.

## O que é Model Context Protocol (MCP)?

O modo agente se torna muito mais poderoso quando pode ir além do editor. O Model Context Protocol (MCP) permite que o Copilot faça isso — é uma maneira padrão de o agente conversar com ferramentas e serviços externos.

![Diagrama mostrando o funcionamento interno do modo agente e como ele interage com contexto, o modelo de linguagem grande e ferramentas — incluindo ferramentas fornecidas por servidores MCP e extensões do VS Code](../../../_images/ex1-mcp-diagram.png)

O [Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) oferece aos agentes de IA uma maneira de se comunicar com ferramentas e serviços externos. Ao usar o MCP, os agentes de IA podem se comunicar com ferramentas e serviços externos em tempo real. Isso permite acessar informações atualizadas (por meio de recursos) e executar ações em seu nome (por meio de ferramentas).

Essas ferramentas e recursos são acessados por meio de um servidor MCP, que atua como ponte entre o agente de IA e as ferramentas e os serviços externos. O servidor MCP gerencia a comunicação entre o agente de IA e as ferramentas externas (como APIs existentes ou ferramentas locais, por exemplo pacotes NPM). Cada servidor MCP representa um conjunto diferente de ferramentas e recursos que o agente de IA pode acessar.

Alguns servidores MCP populares existentes são:

- **[Servidor MCP do GitHub](https://github.com/github/github-mcp-server)**: este servidor oferece acesso a um conjunto de APIs para gerenciar seus repositórios do GitHub. Ele permite que o agente de IA execute ações como criar novos repositórios, atualizar repositórios existentes e gerenciar problemas e pull requests.
- **[Servidor MCP do Playwright](https://github.com/microsoft/playwright-mcp)**: este servidor oferece recursos de automação de navegador usando o Playwright. Ele permite que o agente de IA execute ações como navegar para páginas web, preencher formulários e selecionar botões.

Há muitos outros servidores MCP disponíveis que oferecem acesso a ferramentas e recursos diferentes. O GitHub hospeda um [registro MCP](https://github.com/mcp) para melhorar a descoberta e a contribuição para o ecossistema.

> [!CAUTION]
> Em relação à segurança, trate servidores MCP como qualquer outra dependência do projeto. Antes de usar um servidor MCP, revise cuidadosamente o código-fonte, confirme a identidade da pessoa ou organização responsável pela publicação e considere as implicações de segurança. Use apenas servidores MCP em que confie e tenha cuidado ao conceder acesso a recursos ou operações confidenciais.

## Revisar a configuração do MCP

O arquivo `.vscode/mcp.json` configura os servidores MCP disponíveis neste workspace do VS Code.

1. Abra `.vscode/mcp.json` no codespace.
2. Você deverá ver um servidor `github` já configurado:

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

Esta entrada `github` acompanha o modelo do projeto, motivo pelo qual o Copilot conseguiu ler seu backlog de problemas no exercício anterior. Ela usa o [servidor MCP remoto do GitHub][remote-github-mcp-server], portanto não há nada para instalar localmente — o VS Code se conecta ao servidor por HTTP e você autentica com o GitHub na primeira vez que o Copilot usa uma de suas ferramentas.

## Adicionar o servidor MCP do Playwright

Agora você adicionará um segundo servidor. O [servidor MCP do Playwright][playwright-mcp-server] oferece ao Copilot um navegador que ele pode controlar, exatamente o que você precisa para testar o recurso.

1. Em `.vscode/mcp.json`, adicione uma entrada `playwright` ao lado de `github` para que o arquivo fique assim:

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

Diferentemente do servidor remoto `github`, o `playwright` é um servidor **local**: o VS Code o inicia na sua máquina executando `npx @playwright/mcp@latest`. A opção `--headless` informa ao Playwright que ele deve executar o navegador sem uma janela visível, o que é necessário em um codespace sem área de trabalho para exibi-lo.

> [!NOTE]
> O projeto Tailspin Toys já usa o Playwright para seus testes ponta a ponta, portanto o navegador necessário para o Playwright normalmente já está instalado. Se o Copilot informar que falta um navegador, peça a ele para executar `npx playwright install chromium` e tente novamente.

## Iniciar e confiar no servidor

O VS Code inicia servidores MCP **sob demanda** — na primeira vez que o Copilot precisar das ferramentas de um servidor, o VS Code o inicia e pede que você confirme se confia nele.

1. Em `.vscode/mcp.json`, uma ação **Start** aparece acima da entrada `playwright`. Selecione-a para iniciar o servidor agora e confirmar que a configuração está correta.
2. Se o VS Code pedir que confirme a confiança no servidor, revise a configuração e escolha confiar nele para permitir que o servidor seja iniciado.

Iniciar o servidor manualmente é opcional — se você não fizer isso, o VS Code iniciará o servidor (e solicitará sua confiança) na primeira vez que o Copilot precisar das ferramentas na próxima etapa.

## Testar o recurso de filtragem

O [servidor MCP do Playwright][playwright-mcp-server] oferece ao Copilot um navegador real para controlar. Em vez de navegar pelo aplicativo para verificar o trabalho, o agente pode abrir uma página, navegar, aplicar filtros e informar o resultado — depois resumir o que viu. É a maneira mais rápida de confirmar que um recurso se comporta como esperado sem sair da conversa.

Nos bastidores, o servidor MCP do Playwright trabalha a partir da [árvore de acessibilidade][playwright-mcp-server] da página, não de capturas de tela. Isso significa que o agente interpreta elementos estruturados e identificados (botões, links e itens de lista) da mesma forma que uma tecnologia assistiva — portanto, uma verificação funcional rápida também funciona como uma avaliação leve de acessibilidade.

Com o servidor conectado e o aplicativo em execução, peça ao Copilot que exercite o recurso de filtragem recém-criado:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

O Copilot iniciará um navegador por meio do servidor MCP do Playwright, seguirá cada etapa e informará o que encontrou. Compare o resumo com os critérios de aceitação do problema — se algo estiver incorreto, faça perguntas de acompanhamento ou peça ao agente que corrija o código antes de abrir um pull request.

> [!NOTE]
> O aplicativo precisa estar em execução em `http://localhost:4321` para este teste. Se tiver interrompido o servidor de desenvolvimento, inicie-o novamente antes de enviar o prompt. Na primeira vez que o Copilot usar o servidor MCP do Playwright, talvez seja necessário baixar um navegador — se ele informar que falta um navegador, peça a ele para executar `npx playwright install chromium` e tente novamente.

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Publicar a branch e criar um pull request

Agora que você confirmou que o recurso funciona, está pronto para abrir um pull request (PR) para que sua equipe possa revisá-lo. O primeiro passo é publicar a branch `filtering-vscode`.

1. Acesse o painel **Source Control** no codespace e revise as alterações feitas pelo Copilot.
2. Adicione as alterações à área de stage selecionando o ícone **+**.
3. Gere uma mensagem de commit usando o botão **Sparkle**.

   ![Captura de tela do painel Source Control mostrando as alterações feitas](../../../_images/ex3-source-control-changes.png)

4. Selecione **Publish** para enviar a branch ao repositório.

## Criar o pull request

Há várias formas de criar um pull request, inclusive pelo github.com e pela interface de linha de comando (CLI) do GitHub. Mas como você já está trabalhando com o GitHub Copilot, vamos deixar que ele crie o PR. Ele pode encontrar o problema relevante e criar o PR com associação a ele.

1. Acesse o painel Copilot Chat e selecione **New Chat** para iniciar uma nova sessão.
2. Certifique-se de que **Agent** esteja selecionado no menu suspenso de agentes para que o Copilot possa usar as ferramentas do GitHub.
3. Peça ao Copilot que crie um PR:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Se necessário, selecione **Continue** para permitir que o Copilot execute as tarefas necessárias para reunir informações e realizar operações. Na primeira vez que ele usar uma ferramenta do GitHub, talvez seja solicitado que você autentique no GitHub — siga as instruções para permitir.
5. Observe como o Copilot pesquisa os problemas, encontra o correto e cria o PR.
6. Selecione o link gerado pelo Copilot para revisar o pull request, mas **não faça o merge ainda**.

## Resumo e próximos passos

Parabéns. Neste exercício, você:

- aprendeu o que é o Model Context Protocol (MCP) e como servidores MCP estendem o Copilot com novas ferramentas,
- adicionou o servidor MCP do Playwright ao workspace,
- usou o servidor para testar manualmente o recurso de filtragem em um navegador antes da entrega,
- publicou sua branch e abriu um pull request para o trabalho de filtragem.

Você usou um servidor MCP para *testar* um recurso — mas o MCP é apenas uma das formas de estender o Copilot. Em seguida, vamos [criar um agente personalizado][next-lesson] para otimizar tarefas específicas, como revisões de acessibilidade.

## Recursos

- [O que é MCP e por que todos estão falando sobre isso?][mcp-blog-post]
- [Servidor MCP do Microsoft Playwright][playwright-mcp-server]
- [Servidor MCP do GitHub][github-mcp-server]
- [Registro MCP do GitHub][mcp-registry]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
