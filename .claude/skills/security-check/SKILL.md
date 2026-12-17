---
name: security-check
description: Verificação de segurança antes de commit, push ou publicação. Use ao revisar um repositório, antes de tornar algo público, ou quando houver suspeita de segredo versionado.
---

# Security Check

## Regra principal
Segredo nunca vai para o Git. Se um segredo já foi versionado, remover o arquivo não basta: ele continua no histórico e a chave precisa ser **trocada/rotacionada** no serviço de origem.

## Checklist
1. Procurar arquivos sensíveis versionados: `.env`, `.env.*` (exceto `.env.example` sem valores), `credentials*`, `*.pem`, `*.key`, `id_rsa*`, dumps de banco, backups.
   - `git ls-files | grep -E '(^|/)\.env|credential|\.pem$|\.key$'`
2. Procurar segredos no código (sem imprimir os valores no relatório — só arquivo e linha):
   - padrões: `api_key`, `secret`, `token`, `password`, `passwd`, `BEGIN PRIVATE KEY`, URLs com senha embutida, chaves de provedores (Supabase service_role, Mercado Pago, Stripe, AWS).
   - `git grep -nIE '(api[_-]?key|secret|token|password)\s*[:=]' -- ':!*.lock*' ':!package-lock.json'`
3. Confirmar que o `.gitignore` cobre: `.env*` com `!.env.example`, `node_modules/`, `dist/`, `build/`, `data/`, `*.log`.
4. Conferir o `.env.example`: só nomes de variáveis e valores fictícios, nunca valores reais.
5. Dependências: rodar `npm audit` (ou equivalente) e listar vulnerabilidades altas/críticas com a correção sugerida. Não atualizar pacote sem avisar o impacto.
6. Painéis admin: senha só via variável de ambiente; nada de credencial padrão no código, no seed ou no manual de instalação. Login com limite de tentativas.
7. Antes de tornar um repositório público: repetir os itens 1–4 e revisar o histórico (`git log --all --oneline -- .env`).

## Como reportar
- Listar achados por gravidade, com arquivo/linha, **sem reproduzir o valor do segredo**.
- Para cada segredo exposto: dizer onde rotacionar (painel do serviço) e lembrar que a troca é passo do Michel.
- Não apagar histórico nem fazer force-push sem aprovação explícita.
