# Incidentes e causa raiz

Processo aprovado por Felipe em 23 de dezembro de 2026 (fase 1, sem serviço novo e sem custo). Vale para todas as frentes monitoradas.

## Regra principal

Um incidente = uma janela de impacto, não um aviso. Oscilações do mesmo serviço em sequência curta entram no mesmo registro, com a linha do tempo completa. Aviso no WhatsApp continua curto; o detalhe fica no registro em `incidentes/`.

## Regra dos 5 minutos (Felipe, 23/12/2026)

Impacto, incidente e reporte no WhatsApp só após entidade/serviço ficar **mais de 5 minutos** fora. Queda de até 5 minutos não é identificada no reporte — nem nome, nem contagem identificável — embora o registro no banco continue sendo feito normalmente e nada seja apagado. Recuperação só é reportada se a janela fora passou de 5 minutos.

## Sensores Alexa sem programação (Felipe, 23/12/2026)

Sensor Alexa de próximo alarme, próximo lembrete ou próximo temporizador indisponível significa **sem programação**, não queda: não abre incidente nem problema pai em qualquer duração, e o caso do sensor de próximo alarme do Echo da sala está fechado. Só vira incidente se um horário futuro sumir antes da hora com o Echo online, ou se o Echo ficar offline pelas outras entidades do aparelho, respeitada a regra dos 5 minutos. O registro no banco/fila continua e nada é apagado.

## Quando abrir, quando só registrar

- **Incidente completo:** janela fora acima de 5 minutos com impacto percebido ou serviço principal fora. Vira registro em `incidentes/` e issue espelho no GitHub.
- **Registro curto:** entidade isolada caiu e voltou sem impacto, ou qualquer queda de até 5 minutos; fica só no registro interno/banco, sem identificação no reporte, sem avaliação de causa raiz própria e sem issue.
- **Problema pai:** três incidentes do mesmo padrão em sete dias, um padrão que voltou depois de ação preventiva, ou oscilação repetida muitas vezes numa mesma janela — inclusive quedas curtas repetidas, que entram no problema pai sem serem identificadas uma a uma no reporte. A causa raiz é avaliada no problema pai, não incidente a incidente.
- **Avaliação de causa raiz:** depois da recuperação, com os logs da janela ainda dentro da retenção de 14 dias. Se a evidência não fechar, o estado honesto é `não determinada`, com as hipóteses e o que faltou para provar.

## Campos do registro

1. **ID e título** — ex.: `INC-2026-12-22-01 — oscilação do Home Assistant / entidades Alexa`. Problema pai usa `PROB-AAAA-MM-DD-NN`.
2. **Início, fim e duração** — primeiro e último evento da janela, em America/Sao_Paulo.
3. **Impacto** — o que parou de funcionar para Felipe, não só o que o detector viu. Sem impacto percebido, registrar isso também.
4. **Serviços e entidades afetados** — lista fechada, com estado antes/depois quando houver.
5. **Linha do tempo** — detector, logs, verificação manual e recuperação, cada linha com horário e fonte.
6. **Evidências** — consulta de log, evento da fila, issue ou print que sustenta cada afirmação. Sem evidência, a afirmação não entra como fato.
7. **Causa raiz** — um destes estados, nunca presumido:
   - `confirmada` — evidência direta mostra o mecanismo;
   - `provável` — evidência forte, sem prova direta;
   - `hipótese` — explicação possível, ainda sem teste;
   - `descartada` — hipótese testada e eliminada, com o teste registrado;
   - `não determinada` — janela fechou sem evidência suficiente.
8. **Hipóteses testadas** — cada uma com o teste feito e o resultado, para não repetir o mesmo ciclo na próxima queda.
9. **Ação corretiva** — o que foi feito para recuperar, se algo foi feito.
10. **Ação preventiva** — o que muda para não repetir, com dono e prazo. Sem ação, registrar por quê.
11. **Problema pai** — quando o mesmo padrão se repetir, os incidentes apontam para um problema recorrente único, em vez de virarem registros isolados.

## Template

Novos registros partem de `.github/ISSUE_TEMPLATE/incidente.md` (issue espelho) e seguem os campos acima no arquivo em `incidentes/`. Nenhum segredo, token, código ou URL com credencial entra em registro ou issue.

## Validação semanal

A validação de domingo confere incidentes abertos sem causa avaliada e problemas pais sem ação preventiva, junto da validação dos detectores e da documentação.

## Fase 2 (só se o volume pedir)

Tabela de incidentes no PostgreSQL existente, alimentada pelo detector, Grafana de recorrência e agrupamento automático de oscilações na mesma janela. Não implantada; exige nova aprovação.
