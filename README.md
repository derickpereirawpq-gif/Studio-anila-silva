# Craft Makers — hospedar no GitHub + Vercel

Sistema gerador de sites da Craft Makers. Entrada **só com Google**
(sem campo de e-mail); depois do Google, a pessoa completa só
**nome e senha**. Teste grátis de 5 sites; assinatura de
**R$ 34,75/mês** no Pix, liberada manualmente por 30 dias.

## O que subir

Suba **tudo que está nesta pasta** para o repositório do GitHub —
não é só o `index.html`. O sistema precisa de todos estes arquivos:

- `index.html` — a página inicial (na raiz, é ela que abre)
- `app.js`, `styles.css`, `templates.js`, `templates-gallery.js`,
  `fotos-realistas.js`, `galeria-cerebro.js`, `referencias-cerebro.js`
  e os cérebros (`cerebro-*.js`) — o sistema em si
- `cartazes/` e `fotos/` — as fotos da galeria e dos nichos
- `api/` — o servidor (login, assinatura, gerar/baixar site, chat)
- `vercel.json` — a configuração da Vercel
- `package.json` — diz que é Node (sem instalar nada)
- `supabase/schema.sql` — o banco (não vai pra Vercel, é pra rodar
  no Supabase, passo 3)
- `.env.example` — só os **nomes** das chaves, sem nenhum segredo

Nunca suba um arquivo `.env` com valores de verdade.

## Passo a passo

### 1. GitHub
Crie um repositório novo (ex.: `craft-makers`) e suba todos os
arquivos desta pasta, mantendo as pastas `api/`, `cartazes/`,
`fotos/` e `supabase/` do jeito que estão.

### 2. Vercel
Em vercel.com → **Add New → Project** → importe o repositório.
Framework: **Other**. Não precisa de comando de build nem de
pasta de saída — o `index.html` já está na raiz e a pasta `api/`
vira o servidor sozinha. Clique em **Deploy**.

### 3. Supabase (banco + login Google)
1. No projeto **gerador-de-sites** do Supabase, abra **SQL Editor**,
   cole todo o conteúdo de `supabase/schema.sql` e clique em **Run**
   (pode rodar de novo sem apagar nada).
2. Em **Authentication → Providers**, deixe **Google ligado**.
3. Depois do primeiro deploy, pegue o endereço que a Vercel te deu
   (ex.: `https://craft-makers.vercel.app`) e cadastre em
   **Authentication → URL Configuration**:
   - **Site URL**: esse endereço
   - **Redirect URLs**: esse endereço + `/**`
     (ex.: `https://craft-makers.vercel.app/**`)
   
   É isso que faz a volta do login Google cair na Craft Makers
   em vez de cair em `localhost`.
4. Enquanto o app do Google estiver em **modo de teste**, só a sua
   conta entra pelo Google. Para cliente entrar, publique o app no
   Google Cloud (tela de consentimento → publicar).

### 4. Chaves na Vercel (Environment Variables)
Em **Settings → Environment Variables** do projeto na Vercel,
cadastre os nomes que estão no `.env.example`, com os valores de
verdade (eles ficam só na Vercel, nunca no código):

- `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`
  (Supabase → Project Settings → API)
- `ADMIN_EMAIL` — seu e-mail, é o que te reconhece como dono
  (nunca aparece pra ninguém na tela)
- `VERCEL_TOKEN` — só se for usar o botão de hospedar site do
  cliente direto da Craft
- `AI_API_KEY` (opcional) — chat com IA entendendo pedido livre;
  sem ela, o chat usa os comandos básicos

Depois de cadastrar, faça **Redeploy** na Vercel pra valer.

### 5. Testar
Abra o endereço da Vercel: tem que abrir direto na página inicial
com **Criar conta** e **Testar grátis** (sem pedir e-mail antes).
Apertando em um dos dois, aparece só **Entrar com Google**.
Entrando com a sua conta, você cai direto no seu painel.

## Atualizações depois

Quando a Heloísa fizer uma atualização, ela te entrega os arquivos
novos: é só substituir no GitHub que a Vercel publica sozinha no
**mesmo endereço** — o login do Google continua funcionando, sem
precisar mexer em nada.
