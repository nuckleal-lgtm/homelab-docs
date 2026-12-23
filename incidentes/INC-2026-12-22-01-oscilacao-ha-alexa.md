# INC-2026-12-22-01 — oscilação do Home Assistant / entidades Alexa

## Janela
- Início / fim / duração: 22/12/2026 21h01–23h44 (America/Sao_Paulo), com duas quedas das entidades Alexa na mesma noite; janela fechada na última leitura registrada.
- Impacto percebido: nenhum registrado por Felipe nessa janela.
- Serviços e entidades afetados: 5 entidades Alexa (Drop In, Anúncios e Comunicações do Echo da sala; Anúncios e Comunicações do Fire TV do quarto), que voltaram às 21h03 e caíram de novo às 23h10 após oscilação do Home Assistant às 23h09–23h10. Total de entidades indisponíveis: 61 às 23h44, incluindo itens de outras frentes (Abajur Quarto, My Cloud Home, Plex) registrados separadamente.

## Linha do tempo
- 21h01:54 — detector interno registrou `service.up` (fila do recebedor).
- 21h03:00 — detector interno registrou `service.down`.
- 21h03:27 — as 5 entidades Alexa voltaram; Home Assistant respondeu normalmente à leitura e o total de indisponíveis caiu para 25, sem nenhuma nova.
- 23h09–23h10 — oscilação do Home Assistant registrada pelo monitoramento.
- 23h10 — as 5 entidades Alexa caíram de novo.
- 23h44 — leitura de monitoramento: 61 entidades indisponíveis no total.

## Evidências
- Eventos do detector interno na fila do recebedor (horários acima).
- Leituras de monitoramento de entidades de 22/12 à noite e 23/12.
- Origens não confirmadas nessas leituras; nenhuma evidência direta do mecanismo até aqui.

## Causa raiz
Estado: `não determinada`
- A sequência up → down → entidades recuperadas segundos depois, e a repetição às 23h10, não provam sozinhas nem queda do Home Assistant nem falha do detector.

## Hipóteses testadas
- Nenhuma testada ainda. Ordem proposta, nos logs da janela (retenção de 14 dias):
  1. Recarregamento da integração Alexa dentro do Home Assistant, sem queda do serviço — teste: logs do Home Assistant entre 21h00–21h05 e 23h05–23h15 procurando reload/erro da integração.
  2. Reinício ou indisponibilidade breve do contêiner — teste: logs do contêiner e eventos de subida nas mesmas janelas.
  3. Falso positivo do detector/probe — teste: comparar horário do probe com resposta registrada do serviço e com a fila de eventos.

## Ação corretiva
- Nenhuma; recuperação espontânea nas duas quedas.

## Ação preventiva
- Nenhuma até uma hipótese sair de `hipótese`. Se repetir, vira problema pai e a avaliação sobe de nível. Dono: Hideri; prazo: avaliar os logs da janela antes de expirar a retenção de 14 dias.

## Problema pai
- Nenhum ainda (duas quedas na mesma noite = incidente completo; problema pai se atingir três incidentes do mesmo padrão em sete dias).
