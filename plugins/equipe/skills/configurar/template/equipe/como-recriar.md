---
tipo: portabilidade
atualizado: AAAA-MM-DD
---
# Como recriar esta equipe em outra IA

Tudo o que a equipe precisa está neste caderno. Para montar em outra IA (Muse, ChatGPT, Gemini ou um Claude novo):

1. Dê à IA acesso a este repositório (conector GitHub) ou envie os arquivos.
2. Peça para a pessoa ler, nesta ordem: `AGENTS.md`, `eu/`, `negocio/`, `marca/`.
3. Para cada pasta em `equipe/`, crie um assistente (GPT, Gem, Projeto ou skill) com as instruções = `metodo.md` + `contrato.md` + "leia `marca/` antes de produzir".
4. Recrie as rotinas listadas em `rotinas.md` no agendador da nova IA.
5. Reconecte as ferramentas listadas em `ferramentas/stack.json`.
