---
name: deploy-hostinger
description: Publicação e verificação de sites hospedados na Hostinger. Use ao preparar pacote de deploy, publicar atualização ou conferir um site depois de publicar.
---

# Deploy Hostinger

## Antes de publicar
1. Backup primeiro: confirmar backup automático recente ou gerar um manual no hPanel. Sem backup confirmado, não publicar.
2. Build local limpo: `npm ci && npm run build` (e lint/testes se existirem). Erro de build = não sobe.
3. Pacote sem segredos: fora do ZIP ficam `.env`, `node_modules/`, `dist/` gerado localmente (se o build roda no servidor), dados de produção e arquivos temporários. Rodar a skill `security-check` no pacote.
4. Conferir as configurações do app no hPanel antes de enviar: raiz `./`, arquivo de entrada (ex.: `server.js`), comando de build (`npm run build`), versão do Node (22.x nos projetos atuais). Não mudar essas configurações sem necessidade.
5. Variáveis de ambiente ficam no hPanel, nunca no pacote: `NODE_ENV=production`, `PORT` da Hostinger, senhas e segredos só lá.

## Publicar
- Enviar o ZIP em hPanel > Implantações > Configurações e reimplantação > Carregar novos arquivos.
- Se o hPanel retornar erro de API/serviço, não insistir em loop: avisar o Michel e passar o arquivo para ele publicar, com os passos curtos.
- Mudança de código só vai ao ar com aprovação do Michel; preparar numa cópia e mostrar antes quando for conversão grande.

## Depois de publicar — verificar ao vivo
1. Abrir a home e as páginas principais: título, conteúdo, imagens e botões funcionando.
2. Conferir o que uma atualização pode sobrescrever: `/ads.txt`, aviso/disclaimer no rodapé, página Sobre, política de privacidade.
3. Conferir `/robots.txt` e `/sitemap.xml` acessíveis e corretos.
4. Testar o painel admin (`/admin`) com login e uma ação simples de leitura.
5. Conferir www e sem www: os dois devem levar ao mesmo site, sem quebrar a variante cadastrada no AdSense (sem www).
6. Reportar com links do que foi verificado; se algo quebrou, dizer o que é e a opção de rollback no painel de implantações.
