# PROB-2026-12-23-01 — oscilações recorrentes da câmera Xiaomi C300 Dual

Problema pai: oscilação repetida muitas vezes numa mesma janela. A causa raiz é avaliada aqui, não oscilação a oscilação.

## Janela
- Início / fim / duração: madrugada de 23/12/2026, 01h04–05h00 (America/Sao_Paulo), 11 oscilações; respondendo após as 05h00.
- Impacto percebido: nenhum registrado por Felipe; a câmera vale como sensor de eventos de pessoa/movimento/som/área virtual, então cada oscilação é uma janela sem detecção confiável.
- Serviços e entidades afetados: Câmera Inteligente Xiaomi C300 Dual na integração Xiaomi Home oficial (82 entidades; sem cartão de memória e sem entidade de câmera utilizável). A Xiaomi Smart Pet Fountain 2 segue indisponível desde a importação e é frente separada.

## Linha do tempo
- Noite de 22/12/2026 — integração Xiaomi Home conectada após correção do retorno do OAuth para o endereço privado; importação automática de 109 entidades de 2 aparelhos, C300 respondendo.
- 23/12 01h04–05h00 — C300 oscilou 11 vezes, voltando sozinha a cada vez (monitoramento de entidades).
- 23/12 após 05h00 — respondendo de forma estável nas leituras seguintes.

## Evidências
- Leituras do monitoramento de entidades registradas em 23/12/2026.
- Causa não confirmada nessas leituras; nenhuma evidência direta do mecanismo até aqui.

## Causa raiz
Estado: `não determinada`
- Oscilar e voltar sozinha 11 vezes não prova, sozinho, falha da câmera, da rede de casa, da nuvem Xiaomi ou da integração.

## Hipóteses testadas
- Nenhuma testada ainda. Ordem proposta:
  1. Instabilidade da integração/nuvem Xiaomi — teste: logs do Home Assistant na janela 01h00–05h00 procurando erro/reconexão da integração, e comparar com o estado no app Mi Home se houver registro.
  2. Wi-Fi da câmera em casa — teste: conferir sinal/qualidade no roteador ou no app e cruzar com outros aparelhos na mesma janela.
  3. Energia da câmera — teste: confirmar fonte/cabo e se houve queda de energia na casa na janela.
  4. Falso positivo do monitoramento — teste: comparar os horários das oscilações com eventos do detector interno e com a fila.

## Ação corretiva
- Nenhuma; recuperação espontânea em todas as oscilações. Nenhum comando enviado à câmera.

## Ação preventiva
- Avaliar os logs da janela antes de expirar a retenção de 14 dias e registrar o resultado aqui. Se repetir em outra noite, o teste controlado de eventos da C300 também serve para medir atraso e confiabilidade. Dono: Hideri; prazo: próxima validação semanal de domingo.

## Incidentes filhos
- Oscilações de 23/12 01h04–05h00 registradas neste problema pai, sem issue por oscilação.
