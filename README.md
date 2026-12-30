# Studio Anila Silva — Pilates

Site do **Studio Anila Silva**, estúdio de pilates em Taboão da Serra/SP.
Arquivo único: o `index.html` já vem com logo, fotos, textos e animações
embutidos — não precisa de pasta de imagens nem de build.

- WhatsApp: +55 11 94571-1797
- E-mail: anila_silva@hotmail.com
- Instagram: [@anilapilates](https://www.instagram.com/anilapilates)
- Horário: segunda a sexta, das 07h às 19h · sábado, das 07h às 12h
- Turmas de no máximo 4 alunos por aula

## Arquivos

| Arquivo       | Para que serve                                              |
| ------------- | ----------------------------------------------------------- |
| `index.html`  | O site completo (HTML, CSS, JS, fotos e logo embutidos)     |
| `vercel.json` | Configuração da Vercel (URLs limpas e cabeçalhos de segurança) |
| `README.md`   | Este passo a passo                                          |

## 1. Subir no GitHub

1. Entre em [github.com](https://github.com) e clique em **New repository**
   (botão verde ou o **+** no canto superior direito → *New repository*).
2. Dê um nome, por exemplo `studio-anila-silva`, deixe **Public** e clique em
   **Create repository** (não marque "Add a README" — já tem um aqui).
3. Na página do repositório novo, clique em **uploading an existing file**
   (ou **Add file → Upload files**).
4. Arraste os três arquivos (`index.html`, `README.md`, `vercel.json`) para a
   área de upload e clique em **Commit changes**.

Pronto: os arquivos ficam na raiz do repositório.

## 2. Hospedar na Vercel

1. Entre em [vercel.com](https://vercel.com) e faça login com a conta do
   GitHub (**Continue with GitHub**).
2. Clique em **Add New… → Project**.
3. Na lista de repositórios, ache `studio-anila-silva` e clique em **Import**.
   (Se não aparecer, clique em *Adjust GitHub App Permissions* e libere o
   acesso ao repositório.)
4. Não mude nada nas configurações: Framework Preset fica **Other**, sem
   comando de build e sem pasta de saída — o `index.html` da raiz é servido
   direto, e o `vercel.json` já cuida do resto.
5. Clique em **Deploy** e aguarde alguns segundos.
6. A Vercel mostra o link do site no ar, algo como
   `https://studio-anila-silva.vercel.app`.

## Atualizar o site depois

É só subir um `index.html` novo no GitHub (mesmo caminho do passo 1, item 3–4,
substituindo o antigo). A Vercel detecta a mudança e publica a versão nova
automaticamente em poucos segundos.
