# Dashboard de SLO e confiabilidade

Complementa o dashboard básico com a visão usada em SRE: quanto o serviço pode
falhar, quanto dessa margem já foi gasta e em que velocidade.

- **Endereço:** http://localhost:3000/d/healthcheck-slo
- **Arquivo:** [`grafana/provisioning/dashboards/slo.json`](../grafana/provisioning/dashboards/slo.json)
- **Filtros:** alvo (um, vários ou todos) e SLO (95, 99, 99,5 ou 99,9%)

O Grafana carrega o arquivo automaticamente. Não é preciso importar nada.

## Conceitos

| Conceito | Significado | Exemplo com SLO de 99% |
| --- | --- | --- |
| SLI | O que foi medido: percentual de checagens com sucesso | 99,5% |
| SLO | A meta para o SLI | 99% |
| Error budget | A margem de falhas permitida: `100% - SLO` | 1% das checagens |
| Burn rate | Taxa de falhas dividida pela margem permitida | 2% de falhas = 2x |

Um burn rate de **1x** consome exatamente a margem permitida. Acima disso, o SLO
será violado se o ritmo continuar. A linha de **14,4x** é uma referência comum para
incidentes graves: nesse ritmo, 2% da margem de 30 dias é gasta em uma hora.

## Painéis

| Painel | Pergunta que responde |
| --- | --- |
| Estado atual | O alvo respondeu como esperado na última checagem? |
| Disponibilidade | Qual percentual das checagens teve sucesso no período? |
| Error budget restante | Quanto da margem de falhas ainda existe? Negativo indica SLO violado |
| Burn rate (5 min) | O problema está acontecendo agora? Com que intensidade? |
| Alertas disparados | Há alertas em `firing` no Prometheus? |
| Coleta de métricas | Os dados do dashboard são confiáveis neste momento? |
| Linha do tempo de disponibilidade | Quando a falha começou e terminou? |
| Burn rate do error budget | A falha é passageira (5 min) ou persistente (1 h)? |
| Latência | As respostas estão mais lentas que o normal? |
| Checagens por resultado | Qual a proporção entre sucesso e falha? |
| Resumo dos alvos | Qual alvo precisa de atenção? |

Alertas em `firing` também aparecem como marcações nos gráficos.

## Consultas principais

Error budget restante, em percentual:

```promql
100 * (1 - (
  sum by (target) (increase(healthcheck_checks_total{target=~"$target", result="failure"}[$__range]))
  / sum by (target) (increase(healthcheck_checks_total{target=~"$target"}[$__range]))
) / (1 - $slo / 100))
```

Burn rate em 5 minutos:

```promql
(
  sum by (target) (increase(healthcheck_checks_total{target=~"$target", result="failure"}[5m]))
  / sum by (target) (increase(healthcheck_checks_total{target=~"$target"}[5m]))
) / (1 - $slo / 100)
```

`$target`, `$slo` e `$__range` são variáveis do Grafana. No Prometheus, troque por
valores, como `demo-app`, `99` e `1h`.

## Ver uma falha acontecer

```bash
docker compose stop demo-app
```

O estado muda para "Indisponível" em cerca de 30 segundos e o alerta `TargetDown`
dispara após mais 1 minuto de falha, além dos atrasos de coleta. Para recuperar:

```bash
docker compose start demo-app
```

O estado volta logo ao verde. O error budget **não** volta: a falha continua contando
enquanto estiver dentro do período selecionado.

**Durante a falha:**

![Dashboard de SLO durante a falha do demo-app](slo-falha.png)

**Após a recuperação:**

![Dashboard de SLO após a recuperação do demo-app](slo-recuperacao.png)

As capturas são de uma execução real com Colima em um Mac Apple Silicon. O histórico
era de poucos minutos, por isso uma falha curta já consome toda a margem.

## Limites

- A medição é por checagem, a cada 15 segundos. Falhas mais curtas podem passar despercebidas.
- O p95 de latência usa as amostras do checker, não requisições de usuários reais.
- O período é o selecionado no Grafana, limitado ao histórico coletado. Um SLO formal
  costuma usar uma janela fixa, como 30 dias.
- O dashboard mostra o burn rate, mas não há alertas configurados para ele.

## Alterar o dashboard

Mudanças feitas na tela não alteram o repositório. Para versionar, exporte o JSON
do dashboard, substitua `slo.json` mantendo o `uid` `healthcheck-slo` e rode:

```bash
python3 scripts/smoke_test.py healthy
```

O teste confirma que todas as consultas do dashboard retornam dados. Ele também roda na CI.
