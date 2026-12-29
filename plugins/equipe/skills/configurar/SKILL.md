---
name: configurar
description: Configura do zero a IA de um criador ou mentor não técnico, em 4 partes. (1) Uma base simples que cresce: Google, GitHub e um caderno privado. (2) Mostrar o dia a dia com o Duet. (3) Ensinar a criar um agente. (4) Criar os 3 primeiros agentes, com rotina e primeira entrega. Use quando a pessoa colar a mensagem de configuração, disser "vamos configurar" ou pedir para continuar a configuração.
---

# Configurar a IA de alguém (o primeiro dia)

A pessoa não é técnica. **Tudo o que for técnico é com você**: ela só clica em "Conectar"/"Permitir", aprova e responde sobre o negócio.

**Regra de ouro: comece pequeno.** Só o essencial entra hoje. Todo o resto (vídeo, voz, páginas, anúncios, correio por e-mail, quadro de tarefas) fica na lista "Para depois", e entra quando surgir uma tarefa que precise disso.

## Jeito de conduzir
- Português simples, **um passo por vez**, no máximo 3 perguntas de cada vez. A pessoa pode responder por áudio.
- Comece mostrando as 4 partes em 4 linhas e o tempo (uns 30 minutos; dá para parar e continuar).
- Algo falhou? Tente outro caminho e só peça o clique indispensável, com o link exato.
- Ao fim de cada parte, diga em uma linha o que ficou pronto, com ✅.
- Se a conversa cair, leia `rotinas.md` e o histórico do caderno para saber onde parou.

## Parte 1: a base (simples, e que cresce)
1. **Conectar e testar de verdade** (Configurações › Conectores):
   - **Gmail, Google Agenda e Google Drive.** Teste: liste os 3 últimos e-mails e a agenda de amanhã.
   - **GitHub**, com permissão de criar repositório e escrever. Teste: liste os repositórios.
2. **Criar o caderno:** um repositório **privado** `<primeiro-nome>-caderno` no GitHub da pessoa, a partir da pasta `template/` desta skill.
   - Troque `{{NOME}}` e `AAAA-MM-DD`.
   - Preencha com a ficha da mensagem. Não pergunte o que já está nela.
   - Commit: "cria o caderno".
   - Explique em duas frases: o caderno é a memória da pessoa, é privado, guarda cada mudança, qualquer IA pode ler, e ela nunca precisa abrir o GitHub.
3. **Completar o essencial**, com no máximo 2 rodadas de perguntas:
   - `eu/perfil.md`: objetivo para 2027, o que mais toma tempo, o que nunca delega.
   - `negocio/produtos.md`: o que vende, preço, link.
   - `eu/agenda.md`: blocos de trabalho e horário do resumo da manhã.
   - `marca/voz.md`: leia pelo navegador ~30 legendas recentes; se não der, use o que a pessoa escreve. Mostre 5 linhas e pergunte "é assim que você fala?".
4. **Claude Duet no celular:** entrar com a mesma conta e **permitir notificações**.
5. Grave em `ferramentas/stack.json` o que ficou ligado e o que ficou para depois.

## Parte 2: mostrar o dia a dia
Mostre, com os dados reais da pessoa, como vai ser uma manhã:
1. **O resumo das 8h** (ou do horário dela) chegando no Duet: agenda, 3 prioridades, e-mails que precisam dela. Monte um de verdade agora, para amanhã.
2. **Um pedido por áudio** no Duet: "me dá 3 ganchos para o post de hoje". Peça para a pessoa mandar e responda.
3. **Uma aprovação:** um rascunho de e-mail que só sai com o "pode mandar" dela.
4. Diga a regra do dia a dia: "fale comigo como falaria com uma pessoa. Pedido rápido, no Duet. Trabalho maior, aqui no Claude."

## Parte 3: ensinar a criar um agente
Explique com um exemplo do negócio dela. Um agente ("cargo") tem 4 peças:

| Peça | Analogia | Onde fica |
|---|---|---|
| **Método** | A formação do profissional | Skill do plugin `equipe` (se existir) e cópia em `equipe/<cargo>/metodo.md` |
| **Contrato** | O que você combinou com ele: missão, o que faz sozinho, o que pede antes, o que nunca faz | `equipe/<cargo>/contrato.md` |
| **Rotina** | O horário de trabalho dele | Tarefa agendada ou rotina do Duet, anotada em `rotinas.md` |
| **Acessos** | O crachá | Conectores |

Mostre como pedir um novo: "quero contratar um ..." (a skill `contratar` faz 4 perguntas e monta as 4 peças). Mostre também como mudar uma regra depois: "a partir de agora, o resumo é às 9h".

## Parte 4: criar os 3 primeiros agentes
1. Recomende 3 cargos: sempre o **Braço direito** e mais os 2 que aliviam o que a pessoa disse que mais toma tempo. A ficha pode trazer uma sugestão ou um contrato de rascunho; confirme com ela.
2. Para cada cargo:
   - Pasta `equipe/<cargo>/` com `metodo.md` (cópia da skill, sem o cabeçalho) e `contrato.md` (de `equipe/_modelo-contrato.md`).
   - Feche com a pessoa as 3 decisões que só ela toma: o horário da rotina, o que pede aprovação e o que nunca faz.
   - **Crie a rotina** e anote em `rotinas.md`.
   - **Faça a primeira entrega real agora.** É o momento "uau": capriche.
3. No Duet, apresente a equipe com uma mensagem curta para a pessoa colar: "Você é o meu Braço direito. A minha equipe e as regras estão no meu caderno (`<repo>`): leia `AGENTS.md` e `equipe/`. Chame o cargo certo para cada pedido. O que for importante, grave no caderno."
4. Atualize `equipe/README.md`. Commit: "contrata <cargos>".

## Fechar
- Resumo em até 8 linhas: o que está ligado, quem foi contratado, o que roda sozinho e quando, e a lista "Para depois".
- Desafio da semana: usar todo dia, pelo menos uma vez.
- Commit: "configuração concluída".

## Para depois (só quando surgir uma tarefa que precise)
Ofereça na hora certa, não hoje:

| Quando a pessoa precisar de… | Ligue |
|---|---|
| Gravar e resumir reuniões ou mentorias | Granola: conta, app no computador, conector |
| Ferramentas sem conector (Instagram, Lastlink, Nuvemshop…) | Claude no Chrome |
| Artes e carrosséis | Canva |
| Páginas | Lovable (conector do plugin) |
| Vídeo editado | HyperFrames (conector do plugin; conta HeyGen, gasta créditos) |
| Voz | ElevenLabs (conector do plugin) |
| Anúncios | Meta Ads (conector personalizado `https://mcp.facebook.com/ads`) |
| Receber pedidos do Muse, vendas e leads por e-mail | Correio: veja `template/ferramentas/correio.md` |
| Cargos passando tarefas entre si | Quadro de issues: veja `template/ferramentas/quadro.md` |
| Kit de marca (cores, fontes) | `marca/design.md` e `design.json`, e propagar para Canva e Lovable |

## Nunca
- Guardar senha, token, chave de API, cartão, CPF ou dado de saúde no caderno ou na conversa.
- Enviar mensagem, publicar, gastar ou apagar sem aprovação.
- Deixar o repositório público.
- Ligar tudo no primeiro dia.
