---
title: "Lição 7 - Criar e usar um agente de QA"
description: "Crie um agente personalizado de QA que combine requisitos do problema, a skill quality-checks e o MCP do Playwright."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Você usou a skill `quality-checks` para executar verificações automatizadas e o MCP do Playwright para observar a experiência de filtragem em um navegador. Agora, reunirá esses recursos em um agente personalizado com um processo de QA claramente definido.

Nesta lição, você irá:

- explorar como um agente personalizado funciona com instruções, skills e ferramentas MCP;
- criar e examinar um perfil reutilizável de garantia de qualidade;
- selecionar o agente de QA e revisar suas conclusões em relação ao problema de filtragem.

## Cenário

A Tailspin Toys quer uma revisão consistente de requisitos, qualidade do código, verificações automatizadas, cobertura de testes e comportamento no navegador antes de abrir um pull request (PR). Um agente personalizado pode coordenar esse processo de QA e fornecer um relatório reutilizável.

## O que é um agente personalizado?

Um agente personalizado é uma versão especializada do Copilot definida em um perfil Markdown. O perfil descreve a finalidade, as instruções e as ferramentas disponíveis do agente. Neste workshop, você definirá uma função de QA em `.github/agents/qa.agent.md` e a selecionará no Copilot CLI.

As personalizações usadas têm funções distintas. As instruções do repositório descrevem os padrões da equipe. A skill `quality-checks` reúne verificações repetíveis. O MCP do Playwright fornece ferramentas de navegador. O perfil de QA informa ao Copilot como usar esses recursos para avaliar requisitos e apresentar conclusões. Ele não substitui esses recursos nem exige outra conversa.

## Criar o perfil de QA

Antes de abrir o PR do recurso, você pedirá ao Copilot que crie um perfil reutilizável de QA. O perfil definirá tanto as verificações realizadas pela QA quanto os limites que ela deve respeitar.

1. Retorne ao codespace e confirme que a conversa de filtragem está no modo Interactive.
2. Peça ao agente padrão que crie o novo agente personalizado:

   ```plaintext
   Crie um agente personalizado chamado QA em .github/agents/qa.agent.md. Ele deve verificar recursos em relação aos problemas e aos requisitos acordados, seguir as instruções do repositório, executar a skill quality-checks, usar o Playwright MCP para verificar o comportamento e adicionar testes quando houver lacunas na cobertura.

   Faça-o informar cada requisito como aprovado, reprovado ou bloqueado, com evidências de apoio. Ele deve pedir autorização antes de alterar o código de implementação e não deve confirmar alterações nem abrir pull requests.

   Por enquanto, crie apenas o perfil para que eu possa revisá-lo.
   ```

## Examinar o perfil

Antes de usar o novo agente, revise seu perfil para confirmar que o Copilot capturou o fluxo e os limites pretendidos de QA. Isso evita que um agente incompleto ou amplo demais altere o recurso quando você deseja apenas verificá-lo.

1. Digite `/diff` e abra `.github/agents/qa.agent.md`.
2. Leia o frontmatter. O campo `description` é obrigatório; `name` é opcional, mas incluí-lo fornece ao agente um nome de exibição claro.
3. Leia as instruções do perfil e confirme que a QA começa pelos requisitos, segue as instruções do repositório, executa a skill `quality-checks` e usa o MCP do Playwright.
4. Confirme que a QA apresenta evidências de apoio, pede autorização antes de alterar código da implementação e não confirma alterações nem abre pull requests.
5. Se o perfil gerado não contemplar alguma dessas responsabilidades ou limites, peça ao agente padrão que o revise antes de continuar.

## Executar QA em relação ao problema

O Copilot CLI carrega agentes do projeto quando uma conversa começa. Retome a mesma conversa de filtragem depois de criar o perfil e selecione QA para que ele possa usar o problema e as decisões de planejamento já presentes no contexto.

1. Habilite o agente usando o seguinte prompt:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Como você acabou de criar o agente, ele pode não aparecer na lista de agentes disponíveis. Ele está presente, e o comando acima o ativará.

2. Use o seguinte prompt para pedir ao agente de QA que revise o recurso:

   ```plaintext
   Revise o recurso de filtragem em relação ao problema e às decisões do nosso plano. Ele está pronto para um PR?
   ```

3. O agente de QA começa a trabalhar.
4. Leia o relatório fornecido depois que ele concluir o trabalho.

## Resumo e próximos passos

Você adicionou uma função especializada reutilizável ao fluxo de trabalho e revisou o trabalho dela. Nesta lição, você:

- explorou como um agente personalizado funciona com instruções, skills e ferramentas MCP;
- criou e examinou um perfil reutilizável de garantia de qualidade;
- selecionou o agente de QA e revisou suas conclusões em relação ao problema de filtragem.

Agora, a implementação, a atualização da skill, o perfil de QA, os testes e o relatório de verificação estão prontos para revisão. Em seguida, você [os reunirá em um PR do recurso e usará o Agent Merge][next-lesson].

## Recursos

- [Criar agentes personalizados para o Copilot CLI][create-agents]
- [Configuração de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
