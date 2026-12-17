---
name: adsense-check
description: Revisão de site para aprovação e manutenção no Google AdSense. Use ao preparar um site para solicitar revisão, corrigir reprovação ou conferir ads.txt e páginas obrigatórias.
---

# AdSense Check

## Ordem de trabalho
1. Primeiro o status no painel: qual é a situação do site, o motivo apontado e qual variante está cadastrada (os sites do Michel estão cadastrados **sem www**). Não corrigir no escuro.
2. Nunca remover e readicionar um site em revisão. Nunca prometer data de aprovação — a análise leva de dias a poucas semanas.

## Checklist do site
- `/ads.txt` no ar na raiz, com a linha da conta do Michel. Conferir presença e correspondência **sem reproduzir o ID de editor** em relatórios ou memória. Ausência só vale com resposta real de não encontrado.
- Página Sobre com responsável identificado (Michel Pereira da Silva) e propósito do site.
- Política de privacidade citando cookies e Google AdSense, com link para as configurações de anúncios do Google.
- Página de contato acessível.
- Conteúdo original e útil: artigos com autor, data, texto completo — nada de página vazia, placeholder de "espaço reservado para publicidade" ou texto copiado.
- Sem promessas enganosas (ganhos garantidos, "nº 1 do Brasil" sem prova) e sem conteúdo que viole as políticas do programa.
- Navegação clara, site rápido no celular, links internos funcionando, sitemap e robots.txt corretos.
- www e sem www consistentes, sem redirecionar para longe da variante cadastrada sem antes acertar a canonização.

## Reprovação por "conteúdo de baixo valor"
- Melhorar antes de pedir nova revisão: mais artigos úteis e originais, ferramentas que funcionam, páginas completas, autoria visível.
- Só solicitar revisão quando o painel oferecer o botão e as correções estiverem verificadas ao vivo.

## Depois de qualquer atualização do site
Reconferir `/ads.txt`, Sobre, privacidade e disclaimer — atualização já sobrescreveu esses itens antes. Ver a skill `deploy-hostinger`.
