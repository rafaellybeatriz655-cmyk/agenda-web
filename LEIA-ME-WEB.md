# Agenda na web — funciona em iPhone, Android e computador

## Colocar no ar (GitHub Pages, grátis)
1. No seu repositório do GitHub, clique em Add file > Upload files.
2. Arraste o CONTEÚDO desta pasta (index.html, manifest.webmanifest, sw.js, os 3 ícones .png e o arquivo .nojekyll) para a primeira tela do repositório (não dentro de pasta) e clique em Commit changes.
3. Settings > Pages > Source: "Deploy from a branch" > branch main, pasta "/ (root)" > Save.
4. Em uns 2 minutos o endereço aparece: https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/

## Instalar no iPhone (Safari)
1. Abra o endereço no Safari (precisa ser o Safari).
2. Toque em Compartilhar (quadrado com seta) > "Adicionar à Tela de Início" > Adicionar.
3. Abra pelo ícone da tela de início. A Agenda funciona como app, até sem internet.

## Instalar no Android (Chrome) e no computador (Chrome/Edge)
Abra o endereço > menu ⋮ > "Instalar app" (ou o ícone de instalar na barra de endereço).

## Avisos no iPhone
O iPhone não permite que uma página agende avisos para o app fechado. Use o botão "Calendário (.ics)" nas tarefas e blocos: ele cria o evento com lembrete no Calendário do iPhone.
Avisos de verdade com o app fechado no iPhone exigem um servidor de push (Firebase Cloud Messaging) ou um app publicado na App Store.

## Para outras pessoas usarem com conta
Em index.html, procure FB_DEFAULT e coloque entre as aspas a apiKey e o projectId do seu Firebase. Assim quem abrir só precisa criar a conta. As regras do Firestore (cada pessoa só lê os próprios dados) já separam os dados de cada uma.
