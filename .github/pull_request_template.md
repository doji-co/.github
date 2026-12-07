## Linear

<!-- Link da issue. Sem issue? Diga por quê. -->

## O que muda e por quê

<!-- O problema, a mudança e o motivo. Quem revisa deve entender sem abrir a issue. -->

## Como testar

<!-- Passos para validar e o que você rodou: testes, `.deploy` em dev, e2e. -->

## Evidência

<!-- Tela: captura ou gravação. API, dado ou job: request/resposta, log ou query. Se não se aplica, diga. -->

## Riscos e ordem de merge

<!-- Migração, flag, segredo novo, contrato que outros repos consomem. Mudança em vários repos: links das outras PRs e a ordem de merge. Se não há, "Nenhum". -->

## Checagens

- [ ] PR pequena (até ~200 linhas inseridas) ou o motivo está acima
- [ ] O que não foi testado ou verificado está descrito acima
- [ ] App, site, API ou edge function: checklist do `doji-apps:rules` rodado, resultado acima
- [ ] Contrato mudou (endpoint, payload, evento): consumidores atualizados ou PRs linkadas
