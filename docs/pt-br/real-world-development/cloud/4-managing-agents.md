---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos últimos exercícios, você pediu ao agente de nuvem do Copilot que assumisse três tarefas separadas, todas voltadas à melhoria da experiência do usuário e à adição de funcionalidades. Embora o agente de nuvem tenha sido criado para operar de forma assíncrona e autônoma, a capacidade de monitorar essas tarefas ainda é importante.

Há várias ferramentas disponíveis para gerenciar tarefas atribuídas ao agente de nuvem, inclusive a [página de agentes][agents-page] no GitHub.com. Nesse centro de controle, você pode ver todas as tarefas dos agentes que têm pull requests (PRs) abertos. É possível explorar as operações realizadas e até orientar uma sessão em andamento para direcionar o trabalho.

Nesta lição, você irá:

- explorar a página de agentes para monitorar tarefas do agente de nuvem;
- orientar uma sessão em andamento para solicitar funcionalidade adicional.

## Cenário

Depois de atribuir ao agente a criação de um modo de alto contraste, a equipe percebeu que seria uma boa oportunidade para adicionar também um modo claro. Como o trabalho já envolvia atualizar o estilo do site e adicionar a funcionalidade de alternância, parecia lógico incluir essa funcionalidade. Você quer orientar o trabalho do agente para garantir que ele adicione tanto o modo claro quanto o modo de alto contraste.

## Revisar tarefas do agente de nuvem do Copilot

Vamos verificar o status atual de todas as tarefas atribuídas ao agente de nuvem do Copilot.

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas no painel principal e no painel esquerdo. Você deverá ver as tarefas atribuídas ao Copilot, incluindo:
    - Atualizar a documentação da base de código.
    - Gerar APIs para modificar jogos.
    - Adicionar um modo de alto contraste ao site.
3. Selecione uma das tarefas em execução. Revise as tarefas realizadas pelo Copilot. Elas podem incluir:
    - Clonar o código do repositório.
    - Criar o ambiente de trabalho do Copilot.
    - Configurar servidores MCP.
    - Executar várias etapas para concluir a tarefa atribuída.

> [!NOTE]
> As etapas exatas podem variar conforme o estado do trabalho do Copilot e a abordagem utilizada.

4. Observe também o painel do pull request (PR) à direita. Ele permite visualizar o PR e os arquivos alterados para monitoramento adicional.

## Orientar o agente de nuvem

Agora que você viu quais tarefas estão ativas, vamos pedir ao Copilot que inclua o modo claro enquanto ele trabalha no modo de alto contraste.

1. Selecione a sessão que se refere à adição do modo de alto contraste. O título exato pode variar conforme o nome usado pelo Copilot e o estado atual do trabalho.

    ![Sessão de acessibilidade no centro de controle](../../../_images/ex6-accessibility-session.png)

2. Observe a sessão por alguns minutos, até ela indicar que a configuração foi concluída e o trabalho começou. Você saberá que isso aconteceu ao começar a ver mensagens semelhantes às abaixo.
3. Na caixa de diálogo **Steer active session while Copilot is working**, adicione o prompt a seguir:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Captura de tela da tarefa do agente de nuvem na página de agentes, com a caixa de diálogo para orientar a sessão ativa enquanto o Copilot trabalha destacada](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe como o Copilot reconhece o prompt e o incorpora ao fluxo de trabalho.

## Deixar o Copilot executar o trabalho

Como antes, o Copilot começará a trabalhar na tarefa atualizada. Ele incorporará a nova solicitação ao fluxo após concluir a etapa específica em que estava trabalhando quando você enviou a mensagem.

Como antes, isso levará alguns minutos, então este é um bom momento para fazer uma pausa e refletir sobre tudo o que você aprendeu e explorou até agora.

## Resumo e próximos passos

Esta lição apresentou a página de agentes do Copilot, seu centro principal para monitorar e orientar tarefas do agente de nuvem do GitHub Copilot. Com esse centro de controle, você pode acompanhar todas as tarefas ativas e concluídas, revisar o trabalho realizado e até redirecionar tarefas em andamento para ajustar o escopo ou fornecer orientação adicional.

Você explorou estes conceitos:

- o centro de controle e a página de agentes para monitorar tarefas do agente de nuvem;
- o redirecionamento de uma sessão em andamento para solicitar funcionalidade adicional.

Com o Copilot concluindo o trabalho nos recursos de acessibilidade, agora podemos direcionar nossa atenção à [iteração sobre os pull requests criados pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
