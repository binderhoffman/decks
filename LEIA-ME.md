# KingDeck – como ativar login com Google e decks na nuvem

O site funciona sem configurar nada (modo local, sem login). Para ter login com Google,
edição e links de compartilhamento que funcionam para qualquer pessoa, use o Firebase (grátis).

## 1. Criar o projeto
1. Acesse https://console.firebase.google.com → **Adicionar projeto** (pode desativar o Analytics).
2. Em **Visão geral do projeto → </> (Web)**, registre um app web. Copie o objeto `firebaseConfig`
   e cole no arquivo `firebase-config.js`.

## 2. Ativar o login com Google
**Build → Authentication → Começar → Google → Ativar** (informe um e-mail de suporte e salve).

## 3. Criar o banco de dados
**Build → Firestore Database → Criar banco de dados** (modo produção, região `southamerica-east1`).
Depois, na aba **Regras**, cole o conteúdo do arquivo `firestore.rules` e clique em **Publicar**.

## 4. Autorizar o domínio do site
**Authentication → Configurações → Domínios autorizados → Adicionar domínio**:
coloque o domínio do Netlify (ex.: `kingdeck.netlify.app`) e/ou do GitHub Pages
(ex.: `seuusuario.github.io`). Sem isso, o login do Google é bloqueado.

## 5. Publicar
Envie a pasta inteira (index.html, firebase-config.js, logo.png, favicon.png) para o Netlify ou GitHub.
A configuração do Firebase (apiKey etc.) pode ficar pública: quem protege os dados são as regras do passo 3.

## Como funciona
- Cada deck é salvo com o id do dono; só ele edita ou exclui. Qualquer pessoa com o link `?d=...` visualiza.
- "Compartilhar" oferece: copiar link, baixar a imagem do deck (PNG) e o menu de compartilhar do celular.
