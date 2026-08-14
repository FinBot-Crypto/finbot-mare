# finbot-mare

Projeto independente da estratégia Maré.

A estratégia aplica três telas sobre a mesma moeda:

- Maré: tendência dominante em 4h;
- Onda: contexto/pullback em 1h;
- Marola: gatilho de timing em 15m.

O serviço consome `market.universe.v1`, grava cada avaliação em `mare_signals` e, quando todos os gates forem liberados, publica `trade.order.v1`. O Core é o único executor.

O padrão de deploy é shadow: `MARE_LIVE_ORDERS_ENABLED=false` e o bloco `mare` permanece desligado até a validação dos sinais.

```bash
python -m pytest -q
docker compose --env-file .env up -d --build
```

