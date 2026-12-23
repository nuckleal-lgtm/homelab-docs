# Rotina de atualização da documentação

Objetivo: ninguém vigia a documentação. Eventos acionam registro; validação é periódica e curta.

## Gatilhos de atualização (evento -> ação)
- Mudança de configuração ou arquitetura aprovada -> commit no doc do tema + ADR se for decisão.
- Pendência nova, resolvida ou mudada -> abrir, comentar ou fechar issue com evidência.
- Detector novo, removido ou com cobertura provada -> atualizar docs/detectores.md.
- Incidente ou recuperação -> registro em `incidentes/` (um por janela de impacto, causa raiz em estado explícito, sem afirmar causa sem prova), issue espelho só para incidente completo ou problema pai, e runbook atualizado com o que funcionou. Ver `docs/incidentes.md`.
- Validação semanal dos detectores -> comentário na issue de validação, sem commit se nada mudou.

## Validação
- Semanal: o agente de validação dos detectores (domingos, fim da tarde) também confere a documentação contra o estado real, incidentes abertos sem causa avaliada e problemas pais sem ação preventiva, corrige divergência em commit pequeno, comenta ou fecha issues com evidência e avisa em uma mensagem só. Não há automação dentro do GitHub: o aplicativo não tem permissão para arquivos de automação.
- Sem mudança real: fecha sem commit. Documentação viva não é documentação mexida à toa.

## Regras
- Nenhum segredo, token, senha, chave, IP público desnecessário ou dado financeiro.
- Revisão antes de cada push.
- Commit pequeno, mensagem descritiva, issue com critério de aceite.
