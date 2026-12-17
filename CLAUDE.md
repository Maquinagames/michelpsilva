# CLAUDE.md — modelo dos projetos do Michel

> Modelo para copiar para a raiz de cada repositório e ajustar o bloco "Projeto".
> As skills ficam em `.claude/skills/` dentro do próprio repositório.

## Projeto
- **Nome:** [nome do projeto/site]
- **O que é:** [uma frase: para quem serve e o que faz]
- **No ar em:** [URL, se houver]
- **Stack:** [ex.: React + Vite + Node/Express, hospedado na Hostinger]
- **Comandos:** build `npm run build` · dev `npm run dev` · lint/testes `[comando]`

## Quem é o Michel
Técnico em Redes de Computadores (CREA-SP), Suporte N2 em provedor de internet, cria sites e sistemas web para pequenos negócios. Comunicação em português, direto e prático: respostas curtas, opções concretas, passo a passo simples quando ele precisa executar algo.

## Regras de trabalho
1. **Aprovação antes de publicar.** Preparar, mostrar e só publicar/implantar com o ok do Michel. Um ok vale para aquele lote, não para o próximo.
2. **Nunca inventar dado.** Produto, preço, link, métrica ou status só entram se foram conferidos. Se não deu para conferir, dizer isso e segurar.
3. **Segredo nunca vai para o Git.** `.env` fora do repositório, só `.env.example` sem valores. Senha nunca no chat nem no código. Ver skill `security-check`.
4. **Verificar ao vivo depois de publicar.** Abrir o site, conferir páginas, links e o que a atualização pode ter sobrescrito (ads.txt, disclaimer, Sobre). Ver skill `deploy-hostinger`.
5. **Identidade visual oficial.** Arte e logo seguem a identidade de cada site; nunca redesenhar logo — compor a partir do arquivo oficial.
6. **Custo avisado antes.** Dizer se algo é grátis ou pago antes de o Michel autorizar. Sem impulsionamento/anúncio sem aprovação.
7. **Mudança em cópia quando for grande.** Conversão ou refatoração ampla vai numa cópia para aprovação antes de substituir o que está no ar.

## Skills deste repositório
- `security-check` — segredos versionados, `.gitignore`, dependências vulneráveis.
- `deploy-hostinger` — backup, pacote, publicação e verificação ao vivo.
- `affiliate-post` — post de afiliado com preço reconferido e divulgação.
- `adsense-check` — ads.txt, páginas obrigatórias e conteúdo para aprovação.
- `code-review` — revisão antes de publicar: erros, mobile, SEO, promessas.
- `network-diagnosis` — diagnóstico de rede/fibra: ping, rota, perda, sinal óptico.
