# equipe-ia

Uma equipe de agentes para criadores de conteúdo e mentores, para usar no Claude.

Cada cargo é uma skill: **Braço direito, Estrategista de conteúdo, Copywriter, Editor de vídeo, Designer, Web designer, Gestor de tráfego, Atendimento e vendas, Gestora de mentorias e Gerente da loja**. Todos trabalham a partir de um **brain**, o segundo cérebro da pessoa (um repositório privado no GitHub da própria pessoa, com quem ela é, o negócio, a marca e o contrato de cada cargo), então a memória é dela e vai junto se um dia trocar de IA.

## Como a equipe conversa

- **O Duet é o Braço direito.** Não são duas coisas: o Claude Duet é o app em que a pessoa fala, e o cargo Braço direito é o jeito de trabalhar que ele segue. Ele chama o cargo certo.
- **Correio (e-mail):** porta de entrada do que vem de fora (Muse no WhatsApp, vendas, leads, notas do Granola). Endereço `+claude` da própria pessoa; só ela dá ordens.
- **Quadro (issues do GitHub):** onde os cargos passam tarefas entre si e onde fica o que espera aprovação. Mora no próprio brain privado, então só a pessoa e as IAs dela abrem tarefas. Regras em `template/ferramentas/quadro.md`.

## Instalar

Vai configurar a sua IA? Siga o **[Comece aqui](COMECE-AQUI.md)**. Só o plugin:

1. No Claude, abra **Personalizar › Plugins › Adicionar marketplace** e cole: `https://github.com/evertoncherman/equipe-ia`
2. Instale o plugin **equipe**.
3. Na aba **Conectores** do plugin, conecte o que for usar: HyperFrames (vídeo, conta HeyGen), Lovable (páginas) e ElevenLabs (voz).
4. Numa conversa nova, cole a mensagem de configuração que você recebeu. O Claude cuida do resto.

## O que tem aqui

- `COMECE-AQUI.md`: os 5 passos para a pessoa e o roteiro para o Claude.
- `plugins/equipe/skills/configurar/`: o roteiro da configuração e o modelo do brain (`template/`).
- `plugins/equipe/skills/<cargo>/`: o método de trabalho de cada cargo.
- `plugins/equipe/skills/contratar/`: para criar um cargo novo, que ainda não existe aqui.

Nada aqui é pessoal: os dados de cada pessoa ficam só no brain privado dela.
