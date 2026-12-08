---
title: "Exercício 2 - Adicionar novas funcionalidades com o modo agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até as atualizações mais simples em um aplicativo normalmente exigem alterações em vários arquivos e operações como a execução de testes. Como pessoa desenvolvedora, seu fluxo normalmente envolve localizar todos os arquivos necessários, fazer as alterações, executar os testes, depurar, descobrir qual arquivo ficou de fora e aplicar outra atualização... A lista continua.

É aqui que entra o modo agente do Copilot.

O modo agente do Copilot foi criado para agir com maior autonomia no IDE. Ele se comporta de maneira semelhante à de uma pessoa desenvolvedora: começa explorando a estrutura existente do projeto, faz as atualizações necessárias, executa tarefas como testes e corrige automaticamente eventuais erros encontrados. Vamos explorar como usar o modo agente para introduzir novas funcionalidades no site.

> [!NOTE]
> Embora os nomes sejam semelhantes, o modo agente e o agente de nuvem foram criados para experiências diferentes. O modo agente executa suas tarefas no IDE, permitindo ciclos rápidos de feedback e interação. O agente de nuvem foi criado como um par programador, trabalhando de forma assíncrona como membro da equipe e interagindo por meio de problemas e pull requests.

Neste exercício, você aprenderá como:

- o modo agente do Copilot pode explorar o projeto, identificar arquivos relevantes e fazer alterações coordenadas;
- o modo agente do GitHub Copilot pode implementar novos recursos na interface do usuário e na camada de dados;
- revisar alterações e testes gerados pelo modo agente do Copilot antes de integrá-los à base de código.

## Cenário

À medida que a lista de jogos cresce, você deseja permitir que as pessoas filtrem por categoria e editora. Você já adicionou um helper de editoras no exercício anterior e agora concluirá o restante do trabalho da camada de dados, da interface do usuário e dos testes com o modo agente do Copilot.

## Executar o site Tailspin Toys

Antes de fazer qualquer alteração, vamos explorar o site Tailspin Toys para entender a funcionalidade atual.

O site é uma plataforma de financiamento coletivo para jogos de tabuleiro com tema de desenvolvimento. Ele permite listar jogos e mostrar detalhes sobre eles. É um único aplicativo Astro que renderiza suas páginas como HTML estático no momento da compilação. As páginas consultam diretamente um banco de dados SQLite local no frontmatter por meio do Drizzle ORM — não há uma API de back-end separada nem framework de interface do usuário no lado do cliente. Os helpers reutilizáveis de acesso a dados ficam em `src/lib/`, e qualquer interatividade é adicionada com um `<script>` Astro pequeno e com escopo específico, usando APIs DOM padrão.

### Iniciar o site

Para facilitar a execução do site, foi fornecida uma tarefa `npm run dev` que inicia o único servidor de desenvolvimento Astro. Você pode executá-la no GitHub Codespace seguindo estas etapas:

1. Retorne ao codespace. Você deverá estar de volta à branch `main` após o exercício anterior.
2. Abra uma nova janela de terminal dentro do Codespace pressionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie e troque para uma nova branch para este trabalho de filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Execute o seguinte comando para iniciar o site:

   ```bash
   npm run dev
   ```

   Quando o servidor de desenvolvimento Astro estiver pronto, você verá um banner com a URL, semelhante ao seguinte:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Se uma caixa de diálogo pedir que você abra uma janela do navegador em `http://localhost:4321`, feche-a selecionando o **x**.

5. Abra o site mantendo pressionadas as teclas <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) e selecionando o endereço do servidor Astro `http://localhost:4321` no terminal.

> [!NOTE]
> Ao usar um codespace, selecionar um link para a URL localhost no terminal do Codespace redirecionará automaticamente para `https://<your-codespace-name>-4321.app.github.dev/`. Esse é um túnel privado para seu codespace, que agora hospeda o servidor web.

### Explorar o site

Com o site em execução, você pode explorar sua funcionalidade. Os principais recursos do site são:

- **Página inicial**: exibe uma lista de jogos de tabuleiro com títulos, imagens e descrições.
- **Página de detalhes do jogo**: ao selecionar um jogo, você será levado a uma página de detalhes com mais informações, incluindo título, descrição, editora e categoria.

## Explorar o backlog com o Copilot

> [!TIP]
> **Abra o Copilot Chat**
>
> Antes de iniciar os exercícios abaixo, retorne ao codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. A seleção de modo e modelo varia conforme o exercício — cada etapa indica essa escolha quando relevante.

A implementação inicial do site está funcional, mas queremos aprimorá-la adicionando novos recursos. Vamos começar revisando o backlog. Quando você configurou o projeto a partir do modelo, um backlog de problemas foi criado automaticamente — peça ao GitHub Copilot que mostre esses itens.

1. Selecione **Agent** no menu suspenso de agentes da visualização de chat. O agente **Agent** planeja e implementa alterações em vários arquivos de forma autônoma, executa comandos de terminal e invoca ferramentas.

   ![Captura de tela mostrando o seletor de agente na visualização de chat](../../../_images/shared-chat-mode-selector.png)

2. Selecione **Claude Sonnet 4.5** na lista de modelos disponíveis.

> [!CAUTION]
> As pessoas autoras deste workshop não indicam preferência por nenhum modelo específico. Ao criar este workshop, usamos Claude Sonnet 4.5 e por isso o incluímos nas instruções. Esperamos que as sugestões de código sejam relativamente consistentes para garantir uma boa experiência. No entanto, como os modelos de linguagem grandes são probabilísticos, você poderá notar que as sugestões diferem do indicado no workshop. Isso é normal e esperado.

> [!NOTE]
> Devido à natureza probabilística dos modelos de linguagem grandes, o Copilot pode usar um comando MCP diferente, mas ainda deverá concluir a tarefa.

3. Pergunte ao Copilot sobre o backlog de problemas enviando o seguinte prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para executar o comando e listar todos os problemas.
5. Revise a lista de problemas gerada.

Observe como o Copilot priorizou os itens com base naqueles que considera mais úteis para a pessoa usuária.

## Revisar os arquivos de instruções

Antes de iniciar o agente para gerar código, é um bom momento para revisar o arquivo de instruções usado para fornecer contexto ao Copilot. Você aproveitará o arquivo de [interface do usuário (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md), que contém orientações sobre como adicionar funcionalidades ao site.

1. No codespace, navegue até `.github/instructions/ui.instructions.md`.
2. Observe a orientação geral sobre como adicionar funcionalidades. Isso inclui:
   - uma visão geral da arquitetura;
   - princípios de design de componentes, testabilidade e acessibilidade;
   - links para arquivos de instruções específicos de vários tipos de arquivo, incluindo:
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> Os arquivos de instruções permitem fazer referência a outros arquivos de instruções e a arquivos do projeto. Os caminhos são relativos à localização do arquivo de instruções. Isso permite reutilização, divisão de instruções complexas em partes menores e mais gerenciáveis e fornecimento de exemplos e modelos.

## Implementar o recurso de filtragem

Para concluir a filtragem, será necessário fazer pelo menos três atualizações separadas no aplicativo:

- adicionar ou aprimorar a lógica restante de filtragem na camada de dados (`src/lib/`);
- adicionar ou atualizar testes do comportamento de filtragem;
- atualizar a página de listagem de jogos para introduzir a interface de filtragem.

Além disso, os testes precisam ser executados e aprovados antes da integração à base de código. O modo agente do Copilot pode executar essas tarefas. Vamos adicionar o recurso.

1. Você pode continuar na conversa atual com o Copilot ou iniciar uma nova selecionando **New Chat**.
2. Selecione **Add Context**, **Instructions** e **ui** como arquivo de instruções.

   ![Captura de tela mostrando um exemplo de seleção do arquivo de instruções de UI](../../../_images/ex3-select-instructions-file.png)

3. Certifique-se de que **Agent** ainda esteja selecionado no menu suspenso de agentes da visualização de chat.

   ![Captura de tela mostrando o seletor de agente na visualização de chat](../../../_images/shared-chat-mode-selector.png)

4. Certifique-se de que **Claude Sonnet 4.5** ainda esteja selecionado como modelo.
5. Peça ao Copilot que implemente o recurso com base no problema relacionado no backlog usando o seguinte prompt:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observe enquanto o Copilot começa explorando o projeto e localizando os arquivos associados ao recurso desejado. Você verá que ele encontrará os helpers da camada de dados e da interface do usuário, além dos testes. Em seguida, começará a modificar os arquivos e executar os testes.

   ![Captura de tela mostrando o Copilot explorando os arquivos do projeto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Você verá o Copilot executar várias tarefas, como explorar o projeto, modificar arquivos e executar testes. Isso pode levar alguns minutos, dependendo da complexidade da tarefa e da base de código. Durante o processo, poderão aparecer os botões **Keep** e **Undo** no editor de código. Ao concluir o trabalho, haverá um **Keep** ou **Undo** para todas as alterações, portanto não é necessário selecioná-los enquanto o trabalho estiver em andamento.

7. Conforme solicitado pelo Copilot, selecione **Continue** para executar os testes.

   ![Captura de tela mostrando uma caixa de diálogo no painel do Copilot Chat pedindo confirmação para executar testes](../../../_images/ex3-agent-mode-run-tests.png)

8. Pode haver pausas e até alguns testes com falha durante o processo. Isso é normal. O Copilot alterna entre geração de código e testes até concluir a tarefa e não encontrar erros.

   ![Captura de tela mostrando uma sessão completa do chat com o modo agente do Copilot](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Explore o código gerado em busca de possíveis problemas.

> [!CAUTION]
> Lembre-se: é sempre importante revisar o código gerado pelo Copilot ou por qualquer outra ferramenta de IA.

10. Retorne ao navegador com o site em execução e explore o novo recurso.
11. Depois de confirmar que tudo funciona e revisar o código, selecione **Keep** na janela do Copilot Chat.

## Resumo e próximos passos

Parabéns. Neste exercício, exploramos como usar o modo agente do GitHub Copilot para adicionar novos recursos ao site Tailspin Toys. Aprendemos como:

- o modo agente do GitHub Copilot pode implementar novos recursos na interface do usuário e na camada de dados;
- o modo agente do Copilot pode explorar o projeto, identificar arquivos relevantes e fazer alterações coordenadas;
- revisar alterações e testes gerados pelo modo agente do Copilot antes de integrá-los à base de código.

Agora vamos [testar o recurso com o servidor MCP do Playwright][next-lesson] e abrir um pull request.

### Exercício bônus — implementar paginação

À medida que a lista de jogos cresce, será necessário habilitar paginação. Usando as habilidades aprendidas neste exercício, peça ao Copilot que atualize o site para implementar a paginação. Algumas considerações para o código são:

- seguir as boas práticas existentes, inclusive usar os arquivos de instruções existentes;
- considerar como implementar a paginação e se a pessoa usuária poderá selecionar o tamanho da página ou se ele será fixado;
- ao criar o prompt, fornecer ao Copilot a orientação necessária para criar a implementação desejada;
- talvez seja necessário iterar com o GitHub Copilot, solicitar alterações e fornecer contexto. Esse é o fluxo normal ao trabalhar com o Copilot.

## Recursos

- [Modos ask, edit e agent do Copilot: o que fazem e quando usar][choose-mode]
- [Modo agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
