# Rotina de atualização da documentação

Objetivo: ninguém vigia a documentação. Eventos acionam registro; validação é periódica e curta.

## Gatilhos de atualização (evento -> ação)
- Mudança de configuração ou arquitetura aprovada -> commit no doc do tema + ADR se for decisão.
- Pendência nova, resolvida ou mudada -> abrir, comentar ou fechar issue com evidência.
- Detector novo, removido ou com cobertura provada -> atualizar docs/detectores.md.
- Incidente ou recuperação -> runbook atualizado com o que funcionou.
- Validação semanal dos detectores -> comentário na issue de validação, sem commit se nada mudou.

## Validação
- Semanal: uma issue de validação é aberta automaticamente; Muse confere docs contra estado real, corrige divergência em commit pequeno e fecha com resumo.
- Sem mudança real: fecha sem commit. Documentação viva não é documentação mexida à toa.

## Regras
- Nenhum segredo, token, senha, chave, IP público desnecessário ou dado financeiro.
- Revisão antes de cada push.
- Commit pequeno, mensagem descritiva, issue com critério de aceite.
