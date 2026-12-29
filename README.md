# Labs — condições comerciais

Página (Firebase Hosting) + login Microsoft (Firebase Authentication) + chat (Cloud Function que chama a API do Claude).

## Antes de começar
- Aprovação da liderança/TI (a base tem dados internos).
- Contas da EMPRESA no GitHub, Firebase e Anthropic (console.anthropic.com, para a chave de API).
- Node.js 22 instalado.

## 1. Firebase
1. console.firebase.google.com → criar projeto → ativar o plano **Blaze**. Crie um alerta de orçamento.
2. Authentication → Método de login → ativar **só Microsoft**. Copie a "URI de redirecionamento" mostrada.

## 2. Microsoft (pedir à TI)
1. Entra ID → Registros de aplicativo → novo registro.
2. Tipos de conta: **somente este diretório organizacional** (locatário único). Isto é obrigatório para a segurança.
3. URI de redirecionamento (Web): a copiada do Firebase.
4. Criar um segredo do cliente. Ele vence: anote a data para renovar.
5. Colocar o ID do aplicativo e o segredo no provedor Microsoft do Firebase.
6. Colocar o **ID do diretório (tenant)** em `public/config.js`.

## 3. Publicar (no terminal, dentro desta pasta)
    npm install -g firebase-tools
    firebase login
    firebase use --add
    cd functions && npm install && cd ..
    firebase functions:secrets:set ANTHROPIC_API_KEY
    firebase deploy

O link final é https://SEU-PROJETO.web.app. Se o seu domínio de e-mail não for amlabs.com.br, ajuste `DOMINIOS` em `functions/index.js`.

## 4. GitHub
Crie um repositório **privado** e envie usando git (`git init`, `git add .`, `git commit`, `git push`).
**Não** arraste a pasta pelo site do GitHub: isso ignora o `.gitignore` e enviaria a base.

## Atualizar a base
Editar `functions/private/kb.json` e rodar `firebase deploy`.
A pasta `functions/private` não vai para o GitHub: guarde uma cópia em um local da empresa (ex.: SharePoint).

## Teste depois de publicar
- Entrar com e-mail da empresa e perguntar sobre o módulo fiscal.
- Tentar entrar com um e-mail de fora: deve ser recusado.
- Alternar para "Vou enviar ao licenciado" e conferir se nada interno aparece.
