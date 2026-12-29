---
name: contratar
description: Contrata um cargo para a equipe de IA da pessoa, como numa contratação de verdade. Pode ser um cargo que já existe no plugin (editor de vídeo, web designer, gestor de tráfego…) ou um cargo novo que ainda não existe (ex.: "produtor de lançamento", "assistente de podcast"). Também demite, pausa ou muda as regras de um cargo. Use quando a pessoa disser "quero contratar", "preciso de alguém que…", "me ajuda com X toda semana", "demite", "pausa o…", ou quando o mesmo tipo de pedido se repetir e nenhum cargo cobrir.
---

# Contratar (ou mudar) um cargo da equipe

A pessoa está "contratando" um profissional. Conduza como uma conversa de contratação: curta, prática, em linguagem de gente.

## 1. Entender a vaga (no máximo 2 rodadas de perguntas)
- O que esse profissional faria por você? Me dá 3 exemplos de tarefas reais.
- Com que frequência? Tem algo que ele deveria fazer sozinho, sem você pedir?
- O que ele **nunca** pode fazer sem te perguntar?
- Hoje alguém faz isso (você, um freelancer)? Quanto tempo leva ou quanto custa?

Se já existe uma skill do cargo no plugin `equipe`, use-a como base e pergunte só o que for específico desta pessoa.

## 2. Ser honesto sobre o que dá e o que não dá
Antes de fechar, diga em 3 linhas:
- O que você consegue fazer bem neste cargo.
- O que precisa de uma ferramenta ou conexão a mais (e já guie a conexão).
- O que ainda é melhor um humano fazer (ex.: gravar, aparecer em vídeo, decisões de dinheiro).

## 3. Escrever no caderno
1. Pasta `equipe/<cargo>/` (minúsculas com hífen).
2. `metodo.md`: se o cargo existe no plugin, copie a skill (sem o cabeçalho YAML). Se é novo, escreva no mesmo formato: missão, antes de começar, rotinas, sob demanda, como trabalha (com checklist de qualidade), ferramentas, alçadas, onde entrega, com quem passa a bola.
3. `contrato.md`: a partir de `equipe/_modelo-contrato.md`, com o que a pessoa respondeu.
4. Linha nova em `equipe/README.md` e etiqueta `cargo:<cargo>` no repositório (o quadro de tarefas).
5. Crie as rotinas (Duet ou tarefa agendada), anote em `rotinas.md`, e a subpasta `Equipe IA/<Cargo>/` no Drive.
6. Commit: "contrata <cargo>".

## 4. Primeiro dia
Faça na hora uma primeira entrega real e pequena, para a pessoa ver o cargo funcionando.

## Demitir, pausar ou mudar regras
- **Pausar:** status `pausado` no contrato e no `equipe/README.md`; pause as rotinas.
- **Demitir:** status `desligado`; apague as rotinas; passe as issues abertas do cargo para outro ou feche com comentário; mantenha a pasta (o histórico ensina).
- **Mudar alçada:** só com o pedido explícito da pessoa; registre a data e o motivo no contrato.
- Commit com o que mudou.

## Se o cargo novo pode servir a outras pessoas
Diga à pessoa que o Everton pode incluí-lo no plugin `equipe` para todo mundo (sem os dados dela).
