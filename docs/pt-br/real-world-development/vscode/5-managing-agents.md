---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Agentes personalizados][previous-lesson] |
|:--|

Quando você coloca o GitHub Copilot no modo agente, ele trabalha de forma autônoma — explorando sua base de código, propondo alterações, editando arquivos e executando comandos. Como esse trabalho acontece na máquina em tempo real, o Copilot Chat no VS Code oferece uma visualização contínua de cada chamada de ferramenta e cada edição de arquivo à medida que elas acontecem. Você pode revisar cada diff incorporado ao chat, aceitar ou rejeitar alterações individuais e orientar a conversa com prompts de acompanhamento para ajustar ou ampliar o trabalho sem sair do editor.

Neste exercício, você irá:

- monitorar o trabalho do agente de acessibilidade em tempo real;
- revisar e aceitar as edições de arquivo propostas;
- orientar o agente durante a sessão para adicionar um modo claro ao lado do modo de alto contraste.

## Cenário

O agente personalizado de acessibilidade usado no [Exercício 4][previous-lesson] está implementando o modo de alto contraste. Durante o trabalho, a equipe de design voltou com uma solicitação adicional — ela também deseja um modo claro para pessoas que consideram o tema padrão muito escuro. Em vez de começar uma nova conversa do zero, você orientará a sessão existente para ampliar o trabalho.

## Monitorar o progresso do Copilot

A visualização do Copilot Chat mostra cada etapa executada pelo agente — os arquivos explorados, os comandos executados e as edições propostas. Cada edição de arquivo aparece incorporada ao chat com um diff e controles **Keep** / **Undo**.

1. Retorne à visualização do Copilot Chat do Exercício 4.
2. Enquanto o agente trabalha, role o chat para acompanhar cada chamada de ferramenta. Você verá leituras de arquivos, edições de arquivos e quaisquer comandos de terminal que ele pedir para executar.
3. Quando o agente propor uma edição de arquivo, o diff aparecerá incorporado:
    - Selecione **Keep** para aceitar a alteração.
    - Selecione **Undo** para reverter a alteração e permitir que o agente faça outra tentativa.
4. Você também pode abrir o indicador **Files changed** na parte superior do chat para ver todo o conjunto de trabalho que o agente modificou durante esta sessão.

> [!NOTE]
> Se uma chamada de ferramenta pedir autorização (por exemplo, para executar um comando de terminal), o agente pausará e mostrará um prompt **Allow**. Aprove apenas os comandos com os quais se sentir confortável.

5. Aguarde o agente concluir a implementação do modo de alto contraste. Você verá uma mensagem final resumindo as alterações feitas.

## Orientar o agente para adicionar o modo claro

Agora que o modo de alto contraste está instalado, você ampliará a mesma conversa para adicionar um modo claro. Como continuará na mesma sessão de chat, o agente manterá todo o contexto do trabalho anterior — inclusive os componentes que modificou, a abordagem de estilo usada e o padrão de armazenamento local configurado.

1. Na entrada do Copilot Chat, envie o seguinte prompt de acompanhamento:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. O agente retomará de onde parou, explorará as alterações já feitas e proporá complementos para o modo claro.
3. Revise cada nova edição à medida que ela aparecer, como fez com o modo de alto contraste. Use **Keep** ou **Undo** em cada diff.
4. Se o agente seguir uma direção indesejada — por exemplo, tentar refatorar a interface da alternância de forma que você não queira — você pode interrompê-lo com o botão **Stop** ao lado da entrada do chat e enviar uma mensagem de acompanhamento para esclarecer.

> [!TIP]
> Orientar uma sessão em andamento é mais rápido do que recomeçar. Use prompts de acompanhamento para solicitar ajustes ("simplify the CSS — use CSS variables instead of duplicating selectors"), corrigir o rumo ("don't add a third toggle, integrate light mode into the existing settings panel") ou ampliar o escopo ("also add keyboard shortcuts for both toggles").

## Revisar o conjunto de trabalho

Antes de confirmar o trabalho, faça uma revisão rápida de tudo que o agente modificou.

1. Abra a visualização **Source Control** no VS Code.
2. Revise a lista completa de arquivos alterados. Você deverá ver atualizações nos componentes Astro, nos estilos e em testes relacionados.
3. Abra alguns dos arquivos alterados e examine os diffs. Confirme que os padrões de acessibilidade do agente personalizado foram refletidos — atributos ARIA, navegação pelo teclado, HTML semântico e persistência por meio do armazenamento local.
4. Quando estiver satisfeito, adicione e confirme as alterações no painel Source Control. Você publicará o trabalho na [próxima lição][next-lesson].

## Resumo e próximos passos

Você usou o modo agente do Copilot Chat para monitorar e orientar uma sessão em andamento — revisando cada edição de arquivo à medida que ela aparecia, aceitando ou rejeitando alterações e enviando prompts de acompanhamento para ampliar o trabalho sem perder o contexto.

Nesta lição, você explorou:

- como monitorar o trabalho de um agente em tempo real;
- como aceitar e rejeitar edições de arquivo individuais;
- como orientar uma sessão em andamento com prompts de acompanhamento.

Na [próxima lição][next-lesson], você publicará seu trabalho de acessibilidade como pull request e revisará as alterações produzidas pelo agente personalizado local ao longo deste laboratório.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo agente][agent-mode]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
