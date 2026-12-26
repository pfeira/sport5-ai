# SPORT 5 AI no Render — guia passo a passo (gratuito)

Objetivo: colocar o backend (`server.py`) no ar 24h para a raspagem de feeds
funcionar de verdade. A interface já está no GitHub Pages
(https://pfeira.github.io/sport5-ai/); o Render roda só o servidor.

## Antes de começar

- Você precisa do **token do editor-chefe** (SPORT5_TOKEN), entregue pelo
  Muse no chat. Guarde em local seguro. Ele **não** está no repositório e
  não deve ser colado em nenhum arquivo — só no painel do Render e na tela
  de conexão da interface.
- Sem o token configurado no servidor, toda escrita (aprovar, rejeitar,
  sincronizar) é recusada. É proposital (fail-closed).

## Passo a passo

1. Acesse https://render.com e crie a conta gratuita (pode entrar com o
   GitHub, conta **pfeira**).
2. No painel, clique em **New +** → **Blueprint** (o repositório já tem o
   arquivo `render.yaml` pronto) — ou **Web Service**, se preferir manual.
3. Conecte o repositório **pfeira/sport5-ai** e confirme. O Render lê o
   `render.yaml`: serviço `sport5-ai-live`, Python, plano **Free**,
   build `pip install -r requirements.txt`, start `python server.py`.
4. Na tela de variáveis de ambiente, o Render pede o valor de
   **SPORT5_TOKEN** (marcado como "sync: false", ou seja, só você preenche).
   Cole o token entregue pelo Muse e confirme.
   - Se não pedir na criação: depois, em **Environment** do serviço,
     adicione `SPORT5_TOKEN` com o valor e salve (o serviço reinicia).
5. Clique em **Create / Apply** e aguarde o deploy (alguns minutos no plano
   gratuito). O Render gera uma URL do tipo
   `https://sport5-ai-live.onrender.com`.
6. Teste: abra `https://sport5-ai-live.onrender.com/api/status` no navegador.
   Deve responder JSON com `"status": "online"` e
   `"token_configurado": true`. Se vier `false`, o token não foi salvo —
   volte ao passo 4.
7. Abra a URL do serviço no navegador: a interface do SPORT 5 AI carrega
   já conectada ao backend. Clique no indicador de conexão no topo, cole o
   **mesmo token** no campo "Token do Editor-Chefe" e salve. A partir daí
   aprovar, rejeitar e sincronizar funcionam e ficam registrados no servidor.

## Avisos honestos

- **Plano gratuito dorme:** após ~15 minutos sem acesso, o serviço hiberna e
  a primeira visita demora ~1 minuto para acordar. A varredura automática
  só roda com o serviço acordado.
- **Banco efêmero:** no plano gratuito o disco não é persistente; aprovações
  e pautas novas podem se perder num redeploy/restart. Para persistência de
  verdade, seria preciso um banco externo (passo futuro, com sua aprovação).
- **GitHub Pages continua estático:** lá a interface mostra a base publicada
  e avisa que raspagem ao vivo requer o backend. Para usar ao vivo, abra a
  URL do Render.
- **Trocar o token:** gere um novo, atualize em Environment no Render e cole
  o novo na interface. O antigo para de funcionar na hora.
