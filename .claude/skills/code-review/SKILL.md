---
name: code-review
description: Revisão de código antes de publicar ou mesclar. Use ao revisar uma alteração, um pacote de deploy ou um projeto recebido.
---

# Code Review

## Como revisar
1. Entender a mudança: o que ela deveria fazer, quais arquivos tocou, o que ficou de fora. Mudança grande sem explicação = pedir o resumo antes.
2. Ler o diff inteiro, não só os trechos destacados. Procurar código morto, função duplicada e comportamento que mudou sem aviso.
3. Rodar o que o projeto tiver: build, lint, testes. Reportar o resultado real, não o esperado.

## O que procurar
- **Segurança:** segredo no código, entrada do usuário sem validação, rota admin sem autenticação, upload sem limite de tipo/tamanho. Detalhe na skill `security-check`.
- **Erros silenciosos:** `catch` vazio, promessa sem tratamento, dado demo/seed aparecendo em produção, catálogo vazio por falha de leitura.
- **Mobile:** layout em tela pequena, botão clicável, texto legível, imagem que não estoura a largura.
- **SEO básico:** título e descrição por página, canonical, robots.txt e sitemap reais (não caindo na home), links internos válidos.
- **Conteúdo e promessas:** texto que promete o que o site não faz (estoque próprio, garantia, prazo), preço ou dado desatualizado, placeholder esquecido.
- **Identidade visual:** logo e cores oficiais do site, sem logo redesenhado.

## Como reportar
- Achados por gravidade: quebra/risco primeiro, depois correção, depois melhoria.
- Cada achado com arquivo, linha e o conserto sugerido em uma frase.
- Dizer claramente o que foi testado e o que não deu para testar.
- Não publicar nem mesclar sem aprovação do Michel quando a mudança vai ao ar.
