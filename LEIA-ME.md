# Caixa da Loja — app instalável com login

App de vendas e compras com login por e-mail e senha. Os dados ficam na nuvem (Firebase), então aparecem iguais em qualquer celular em que a empresa entrar. Funciona offline: registra no celular e sincroniza quando a internet voltar.

Cada e-mail/senha é uma empresa, com dados separados das demais. Para vários funcionários usarem a mesma empresa, todos entram com o mesmo login.

## 1. Criar o projeto Firebase (grátis)
1. Acesse https://console.firebase.google.com e clique em **Adicionar projeto**.
2. Em **Authentication > Método de login**, ative **E-mail/senha**.
3. Em **Firestore Database**, clique em **Criar banco de dados** (modo produção, região `southamerica-east1` se disponível).
4. Na aba **Regras** do Firestore, cole o conteúdo de `firestore.rules` e publique. Isso garante que cada login só veja os próprios dados.

## 2. Conectar o app
1. Em **Configurações do projeto > Seus apps**, clique em **</> (Web)** e registre o app.
2. Copie os valores do `firebaseConfig` para o arquivo `firebase-config.js`.

## 3. Hospedar (precisa de HTTPS)
Opções gratuitas: **Firebase Hosting**, **Netlify**, **Cloudflare Pages** ou **GitHub Pages**. Envie todos os arquivos desta pasta.
Depois, em **Authentication > Configurações > Domínios autorizados**, adicione o domínio onde o app ficou hospedado.

Firebase Hosting, resumo: `npm i -g firebase-tools`, `firebase login`, `firebase init hosting` (pasta pública = `.`, sem SPA) e `firebase deploy`.

## 4. Instalar no celular
- **Android (Chrome):** abra o link, toque em ⋮ > **Instalar app** (ou **Adicionar à tela inicial**).
- **iPhone (Safari):** abra o link, toque em Compartilhar > **Adicionar à Tela de Início**.

## Cadastro de empresas
Qualquer pessoa com o link pode criar uma conta nova (ela só enxerga os próprios dados). Depois de criar as contas que você precisa, mude `permitirCadastro` para `false` em `firebase-config.js` para esconder o botão "Criar conta" e reenvie os arquivos. Para bloquear cadastros de verdade, crie os usuários pelo console (Authentication > Usuários > Adicionar) e desative o cadastro nas configurações de autenticação, se disponível no seu plano.

## Observações
- Os dados do app antigo (que ficavam só no navegador) não migram sozinhos. Exporte o CSV de lá se quiser guardar o histórico.
- Plano gratuito do Firebase (Spark) atende lojas pequenas; confira os limites atuais no site do Firebase.
