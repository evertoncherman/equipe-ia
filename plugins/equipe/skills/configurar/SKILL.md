---
name: configurar
description: Configura do zero a IA de um criador ou mentor não técnico, em 4 partes. (1) Uma base simples que cresce: Google, GitHub, Granola, ElevenLabs (opcional), um brain privado e o design system replicado no Claude. (2) Mostrar o dia a dia com o Duet. (3) Ensinar a criar um agente. (4) Criar os 3 primeiros agentes, com rotina e primeira entrega. Use quando a pessoa colar a mensagem de configuração, disser "vamos configurar" ou pedir para continuar a configuração.
---

# Configurar a IA de alguém (o primeiro dia)

A pessoa não é técnica. **Tudo o que for técnico é com você**: ela só clica em "Conectar"/"Permitir", aprova e responde sobre o negócio.

**Regra de ouro: comece pequeno.** Só o essencial entra hoje. Todo o resto (vídeo editado, páginas, anúncios, correio por e-mail, quadro de tarefas) fica na lista "Para depois", e entra quando surgir uma tarefa que precise disso.

## Jeito de conduzir
- Português simples, **um passo por vez**, no máximo 3 perguntas de cada vez. A pessoa pode responder por áudio.
- Comece mostrando as 4 partes em 4 linhas e o tempo (uns 45 minutos; dá para parar e continuar).
- Algo falhou? Tente outro caminho e só peça o clique indispensável, com o link exato.
- Ao fim de cada parte, diga em uma linha o que ficou pronto, com ✅.
- Se a conversa cair, leia `rotinas.md` e o histórico do brain para saber onde parou.

## Parte 1: a base (simples, e que cresce)
1. **Conectar e testar de verdade** (Configurações › Conectores):
   - **Gmail, Google Agenda e Google Drive.** Teste: liste os 3 últimos e-mails e a agenda de amanhã.
   - **GitHub**, com permissão de criar repositório e escrever. Teste: liste os repositórios.
   - **Granola** (grava e resume as reuniões e mentorias do Meet). **Sai instalado hoje.**
     - Conta em granola.ai com o mesmo e-mail do Google.
     - **App no computador** (Mac ou Windows): mande o link de download e guie a instalação.
     - Permissão para o Meet: acessibilidade no Mac ou a extensão do Chrome.
     - Conector Granola no Claude. Teste: liste as reuniões da semana.
     - Explique o limite: no plano grátis o Claude lê as notas; a transcrição completa pelo conector exige o Business (US$14/mês). Não force o upgrade.
   - **ElevenLabs** (opcional: só se a pessoa quer fazer vídeos com voz). Pergunte antes. Se sim:
     - Conta em elevenlabs.io e conector ElevenLabs do plugin.
     - Escolher uma voz pronta parecida com a dela, ou clonar a própria (gravar 1–2 minutos).
     - Grave a escolha em `marca/voz-falada.json`. Se não quiser agora, anote "depois".
2. **Criar o brain:** um repositório **privado** `<primeiro-nome>-brain` no GitHub da pessoa, a partir da pasta `template/` desta skill.
   - Troque `{{NOME}}` e `AAAA-MM-DD`.
   - Preencha com a ficha da mensagem. Não pergunte o que já está nela.
   - Commit: "cria o brain".
   - Explique em duas frases: o brain é a memória da pessoa, é privado, guarda cada mudança, qualquer IA pode ler, e ela nunca precisa abrir o GitHub.
3. **Completar o essencial**, com no máximo 2 rodadas de perguntas:
   - `eu/perfil.md`: objetivo para 2027, o que mais toma tempo, o que nunca delega.
   - `negocio/produtos.md`: o que vende, preço, link.
   - `eu/agenda.md`: blocos de trabalho e horário do resumo da manhã.
   - `marca/voz.md`: leia pelo navegador ~30 legendas recentes; se não der, use o que a pessoa escreve. Mostre 5 linhas e pergunte "é assim que você fala?".
4. **Design system** (a cara da marca, igual em tudo que a IA fizer):
   1. **No brain:** pegue cores, fontes e logo do que já existe (páginas, Canva, Instagram, logo). Se não houver nada, proponha 2 opções e deixe a pessoa escolher.
      - Preencha `marca/design.md` (em palavras) e `marca/design.json` (códigos exatos: cores, fontes, raio, espaçamento, estilo de legenda em vídeo).
      - Mostre uma amostra: um card, um post e uma página simples com as cores e as fontes. Confirme.
   2. **Replicar no Claude:** crie uma skill pessoal `marca-<primeiro-nome>`.
      - Conteúdo: um `SKILL.md` com cores, fontes, logo, a voz em 10 linhas e as regras do que nunca usar. A descrição deve dizer "use em qualquer coisa que outra pessoa vá ver: texto, post, carrossel, página, apresentação, documento, vídeo".
      - Entregue o arquivo .zip para download e guie o envio em **Configurações › Capacidades › Skills › Enviar skill**.
      - Assim, tudo que o Claude e o Duet fizerem sai com a marca, mesmo sem abrir o brain.
      - A fonte da verdade continua no brain: mudou a marca, atualize o brain e gere a skill de novo.
   3. Preencha a linha "Claude" da tabela "Onde a marca mora" em `marca/design.md`. Canva e Lovable recebem a marca depois, quando forem ligados.
   - Commit: "design system".
5. **Claude Duet no celular:** entrar com a mesma conta e **permitir notificações**. Explique em uma frase: "o Duet é o seu Braço direito; é com ele que você fala no dia a dia".
6. Grave em `ferramentas/stack.json` o que ficou ligado e o que ficou para depois.

## Parte 2: mostrar o dia a dia
Mostre, com os dados reais da pessoa, como vai ser uma manhã:
1. **O resumo das 8h** (ou do horário dela) chegando no Duet: agenda, 3 prioridades, e-mails que precisam dela. Monte um de verdade agora, para amanhã.
2. **Um pedido por áudio** no Duet: "me dá 3 ganchos para o post de hoje". Peça para a pessoa mandar e responda.
3. **Uma aprovação:** um rascunho de e-mail que só sai com o "pode mandar" dela.
4. Diga a regra do dia a dia: "fale comigo como falaria com uma pessoa. Pedido rápido, no Duet. Trabalho maior, aqui no Claude."

## Parte 3: ensinar a criar um agente (é só falar)
A regra que a pessoa precisa lembrar: **"é só falar a demanda para o Duet"**. Ela não cria agente: ela conta o que precisa, e o Braço direito decide se um agente da equipe já faz, se atualiza um ou se contrata um novo, e confirma em uma frase.

Mostre ao vivo, com uma demanda real dela:
1. A pessoa fala (de preferência por áudio no Duet): "toda segunda eu quero saber quantos seguidores ganhei e qual post foi melhor".
2. O Braço direito responde em uma frase: "Vou pôr isso com a Estrategista: toda segunda às 10h. Pode ser?"
3. Ela diz "pode". Pronto: o contrato e a rotina estão feitos e gravados no brain.

Se ela quiser entender o que existe por trás, explique em uma tabela. Um agente tem 4 peças:

| Peça | Analogia | Onde fica |
|---|---|---|
| **Método** | A formação do profissional | Skill do plugin `equipe` e cópia em `equipe/<cargo>/metodo.md` |
| **Contrato** | O que foi combinado: missão, o que faz sozinho, o que pede antes, o que nunca faz | `equipe/<cargo>/contrato.md` |
| **Rotina** | O horário de trabalho | Tarefa agendada ou rotina do Duet, anotada em `rotinas.md` |
| **Acessos** | O crachá | Conectores |

Mudar depois também é só falar: "a partir de agora, o resumo é às 9h" ou "pausa o Designer".

## Parte 4: criar os 3 primeiros agentes
1. São 3 agentes: o **Braço direito, que é o próprio Duet** (não crie outro agente para isso: o contrato e o método só dizem ao Duet como trabalhar para esta pessoa), e mais os 2 que aliviam o que a pessoa disse que mais toma tempo. A ficha pode trazer uma sugestão ou um contrato de rascunho; confirme com ela.
2. Para cada cargo:
   - Pasta `equipe/<cargo>/` com `metodo.md` (cópia da skill, sem o cabeçalho) e `contrato.md` (de `equipe/_modelo-contrato.md`).
   - Feche com a pessoa as 3 decisões que só ela toma: o horário da rotina, o que pede aprovação e o que nunca faz.
   - **Crie a rotina** e anote em `rotinas.md`. O resumo da manhã é o do próprio Duet, ajustado ao horário e ao conteúdo que a pessoa quer: não crie um segundo resumo.
   - **Faça a primeira entrega real agora.** É o momento "uau": capriche.
3. No Duet, apresente a equipe com uma mensagem curta para a pessoa colar: "Você é o meu Braço direito. A minha equipe e as regras estão no meu brain (`<repo>`): leia `AGENTS.md` e `equipe/`. Chame o cargo certo para cada pedido. Quando eu falar uma demanda nova, decida se um cargo já faz, se atualiza um ou se contrata um novo (skill contratar), me confirme em uma frase e organize a equipe. O que for importante, grave no brain."
4. Atualize `equipe/README.md`. Commit: "contrata <cargos>".

## Fechar
- Resumo em até 8 linhas: o que está ligado, quem foi contratado, o que roda sozinho e quando, e a lista "Para depois".
- Desafio da semana: usar todo dia, pelo menos uma vez.
- Commit: "configuração concluída".

## Para depois (só quando surgir uma tarefa que precise)
Ofereça na hora certa, não hoje:

| Quando a pessoa precisar de… | Ligue |
|---|---|
| Ferramentas sem conector (Instagram, Lastlink, Nuvemshop…) | Claude no Chrome |
| Artes e carrosséis | Canva |
| Páginas | Lovable (conector do plugin) |
| Vídeo editado | HyperFrames (conector do plugin; conta HeyGen, gasta créditos) |
| Anúncios | Meta Ads (conector personalizado `https://mcp.facebook.com/ads`) |
| Receber pedidos do Muse, vendas e leads por e-mail | Correio: veja `template/ferramentas/correio.md` |
| Cargos passando tarefas entre si | Quadro de issues: veja `template/ferramentas/quadro.md` |
| Marca no Canva e no Lovable | Kit de marca no Canva e conhecimento do projeto no Lovable, a partir de `marca/design.json` |

## Nunca
- Guardar senha, token, chave de API, cartão, CPF ou dado de saúde no brain ou na conversa.
- Enviar mensagem, publicar, gastar ou apagar sem aprovação.
- Deixar o repositório público.
- Ligar tudo no primeiro dia.
