# Detectores e monitoramento
Modelo orientado a eventos: verificadores leves acordam o agente só em mudança; agendamentos antigos são rede de segurança até validação semanal provar cobertura.
- Entidades do HA indisponíveis: 5 min.
- PS5/Xbox para Backloggd: fase 3 do Node-RED por evento desde 25/12/2026 (monitor interno lê o recorder a cada 60 s, transição de título vai ao fluxo "Jogos PS5 Xbox" com deduplicação de 15 min por plataforma+título e entra na fila do recebedor; fallback direto para a fila se o Node não responder; unknown/sem título não gera evento). Detector de 15 min e check diário seguem em paralelo como rede de segurança até a validação de domingo comparar cobertura; nada desligado ou espaçado antes da prova. Login do Backloggd não vai para a VM.
- Crunchyroll/MyAnimeList: check 2x no mês (dias 1 e 15) desde 25/12/2026; detector da LG CX desativado, sem validação contínua via TV.
- E-mail financeiro/segurança: 1 h. Aparelho novo na rede: 1 h.
- Uptime Kuma via webhook para recebedor isolado com fila e deduplicação.
Regra: alerta só na transição, sem repetição espaçada.

## Regra dos 5 minutos (Felipe, 23/12/2026)
Impacto, incidente e reporte no WhatsApp só após entidade/serviço ficar **mais de 5 minutos** fora. Queda de até 5 minutos não é identificada no reporte — nem nome, nem contagem identificável — embora o registro no banco continue sendo feito normalmente. Recuperação só é reportada se a janela fora passou de 5 minutos.

Onde está aplicada: o detector interno da VM e o Node-RED continuam registrando/encaminhando o evento na hora para a fila do recebedor (banco); o filtro fica na camada de reporte — gate nos hooks `webhook-receiver-events` e `ha-entity-events` e instruções dos monitores agendados de entidades, recursos e validação semanal. Evento curto confirmado em silêncio continua no banco, só marcado como tratado; nada é apagado.

## Sensores Alexa sem programação (Felipe, 23/12/2026)
Sensor Alexa de próximo alarme, próximo lembrete ou próximo temporizador indisponível significa **sem programação**, não queda: fora do alerta de entidade caída, da contagem reportável e de incidente em qualquer duração. O caso do sensor de próximo alarme do Echo da sala foi fechado por decisão de Felipe. Só alertar se um horário futuro sumir antes da hora com o Echo online, ou se o Echo ficar offline pelas outras entidades do aparelho.

Onde está aplicada: gates `report_gate.py` (eventos da fila confirmados em silêncio, registro preservado) e `ha_entity_gate.py`, detector local `ha-entity-detector.py` (guarda o valor anterior e emite `schedule_alerts` só para horário futuro que some antes da hora), linha de base do monitor, prompts dos hooks `webhook-receiver-events` e `ha-entity-events` e instruções dos monitores agendados de entidades, recursos e validação semanal. Detector interno da VM e Node-RED continuam registrando na hora; o filtro é na camada de reporte e nada é apagado.
