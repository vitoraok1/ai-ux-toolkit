# Guia: Auditoria de acessibilidade com o Claude

[🇺🇸 English](../en/accessibility-audit.md) · **🇧🇷 Português**

Este guia mostra como usar a [skill accessibility-audit](../../skills/accessibility-audit/SKILL.md) para revisar uma tela com base na **WCAG 2.2 (nível AA)** e no **eMAG 3.1**, o Modelo de Acessibilidade em Governo Eletrônico.

Não precisa saber programar.

## Quando usar

- Antes de entregar o design para o time de desenvolvimento
- Para revisar uma página que já está no ar
- Quando você precisa de um checklist rápido e organizado para começar a conversa sobre acessibilidade com o time

Ela **não** substitui testes com leitor de tela, teclado e pessoas reais. Pense nela como uma primeira passada que pega os problemas óbvios cedo.

## Opção 1: Claude.ai (mais fácil)

1. Baixe o arquivo [`SKILL.md`](../../skills/accessibility-audit/SKILL.md).
2. No Claude.ai, crie um **Projeto** e cole o conteúdo do arquivo nas instruções do projeto.
3. Abra uma conversa dentro do projeto e envie um print da tela com uma mensagem como:

   > Faça uma auditoria desta tela. É um formulário de cadastro de um app web mobile.

Dica: se o seu plano tiver **Skills**, você pode enviar a pasta da skill em ZIP pelas configurações. Assim o Claude usa a skill automaticamente quando você pedir uma revisão de acessibilidade.

## Opção 2: Claude Code

1. Copie a pasta `skills/accessibility-audit` para `~/.claude/skills/` (vale para todos os seus projetos) ou para `.claude/skills/` dentro de um projeto.
2. No Claude Code, peça:

   > Faça uma auditoria de acessibilidade em src/pages/cadastro.html

O Claude Code consegue ler o HTML de verdade, então também verifica semântica, labels e ARIA.

## O que você recebe

1. Um resumo de uma linha com o número de problemas.
2. Uma tabela ordenada por gravidade (**Crítico**, **Sério**, **Menor**) com:
   - onde está o problema
   - qual critério da WCAG / eMAG ele envolve
   - como corrigir, de preferência no Figma ou num token de design
3. Um lembrete do que a auditoria não consegue verificar.

## Dicas para resultados melhores

- **Envie os estados, não só a tela padrão.** Inclua os estados de erro, foco e desabilitado.
- **Dê o contexto.** É mobile ou desktop? É site do setor público (aí vale o eMAG)?
- **Prints dão contraste estimado.** Para valores exatos, passe as cores em hex ou o HTML/CSS.
- **Faça perguntas de acompanhamento.** Por exemplo: "Sugira uma nova paleta para os botões que passe em 4,5:1."

## Referências

- [WCAG 2.2: Referência rápida (W3C, em inglês)](https://www.w3.org/WAI/WCAG22/quickref/)
- [eMAG: Modelo de Acessibilidade em Governo Eletrônico](https://emag.governoeletronico.gov.br/)
