---
title: "4 meses depois, os dotfiles resistiram?"
description: "Minha experiência usando durante 4 meses as mesmas configurações"
tldr: false
date: 2026-11-26
publishDate: 2026-11-26
draft: false
tags: ["setup", "tbt"]
---

Bom, depois de um longo período de tempo usando as minhas configurações, venho dar aqui um veredito sobre elas, e sobre como venho lidando com meu workflow nesse período de tempo.
Sendo bem sincero, não vejo mais necessidade de experimentar novas ferramentas, especificamente relacionado a multiplexadores.

# Rex...?

Por quê eu afirmo isso com tanta certeza? Faz um mês que comecei a vigiar o [Rex](https://www.superlogical.com/updates/public-testing-beginning), e nossa, que solução de engenharia absurda foi desenvolvida ali, tudo se encaixa perfeitamente, e tem um motivo para estar ali.

- as configurações são extensiveis;
- protocolos extremamente inovadores estão sendo desenvolvidos especificamente para o Rex;
- a UI é muito fluída de se usar;
- existe a opção de usar o Rex via mobile por meio de uma tailnet -- por mais que ficar preso a uma tailnet seja um problema, eu já uso então não faz mal;
- você consegue registrar dispositivos de acesso remoto (ssh) diretamente na própria UI da aplicação, e permite que seus agentes também transitem entre elas;

> Ok, então se essa ferramenta resolve quase todos os meus problemas, porque não usar?

Ainda não consigo transpôr minha forma de trabalhar de 1:1 para lá, e isso me incomoda; meu ambiente já está completamente moldado às minhas necessidades, e isso é ótimo. Portanto, mudar coisas, por mais mínimas que sejam, em meu ambiente de desenvolvimento pessoal é muito desconfortável, principalmente para pegar no tranco com o mesmo conforto que eu já tenho.

Meu sonho era conseguir usar o Rex, porém agora definitivamente não é o momento.

# Visuais

![tmux + neovim](../../assets/img/dotfiles-4-meses.png)

Nesse tempo as coisas não mudaram muito... continuo com uma configuração bem simples, usando principalmente o ecossistema do [mini.nvim](https://nvim-mini.org/mini.nvim/) para plugins de uso geral.

Minha visão sobre essas ferramentas amadureceu muito, aos poucos estou aprendendo a usar os macros _on-demand_ para executar ações dentro do buffer -- não vejo isso como algo essencial, então _i'm taking my time_.

**Use tmux, você não vai se arrepender :)**
