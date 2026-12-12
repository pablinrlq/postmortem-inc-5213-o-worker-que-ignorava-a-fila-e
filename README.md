<div align="center">

# 🧯 INC-5213 · O worker que ignorava a fila e nunca ficava unhealthy

<sub>Post mortem sem culpados · Descomplicando o Docker · Day 2</sub>

![Descomplicando o Docker](https://img.shields.io/badge/Descomplicando_o_Docker-Day_2-2496ED?style=flat-square&logo=docker&logoColor=white) ![revisão](https://img.shields.io/badge/revis%C3%A3o-aprovado-2ea44f?style=flat-square) ![MTTR](https://img.shields.io/badge/MTTR-0_min_24_s-0969da?style=flat-square) ![formato](https://img.shields.io/badge/formato-sem_culpados-8250df?style=flat-square)

</div>

> [!NOTE]
> Exercício de **Day 2** do treinamento *Descomplicando o Docker* (LINUXtips / plataforma MESA).
> **Cenário fictício de treinamento**: nenhum sistema, empresa ou cliente real foi afetado.

| 🧾 Ficha | |
|---|---|
| **Resultado da revisão** | ✅ Aprovado na revisão da plataforma |
| **MTTR (medido pela plataforma)** | ⏱️ 0 min 24 s |
| **Formato** | post mortem sem culpados, 8 seções |

## 📌 Resumo

Em 05/10 às 21:40 a imagem `fila-worker:3.0` (PR 1184, só mudou o Dockerfile) entrou em produção e os workers de pagamentos ficaram Up sem consumir a fila pagamentos: 4.812 mensagens paradas às 21:52. Um worker travado seguiu Up, o hotfix de homologação fez o container sair ao iniciar e no rollback das 22:20 cada container levou 10 s para parar, duplicando notificações. A causa foi a forma do `ENTRYPOINT`/`CMD` e a falta de `HEALTHCHECK`; a 3.1 corrige o Dockerfile mantendo a padronização.

## 💥 Impacto

A fila pagamentos ficou parada de 21:40 até o rollback das 22:20, acumulando 4.812 mensagens às 21:52 e sendo zerada só às 23:05, atrasando o processamento de pagamentos por mais de 1 hora. O worker-default-3 ficou travado de 22:01 ao rollback sem ser reiniciado. No rollback, jobs interrompidos foram reenviados e três clientes receberam a notificação de pagamento em dobro.

## 🔎 Detecção

A detecção veio do alerta FilaPagamentosParada às 21:52, 12 minutos após o deploy, baseado no tamanho da fila, não na saúde dos containers. O travamento do worker-default-3 às 22:01 só aparecia no log (`/healthz` respondendo 503), pois sem `HEALTHCHECK` o `docker ps` continuava mostrando Up. O log de inicialização `queue=default` nos workers de pagamentos já indicava o problema, mas não gerava alerta.

## ⏱️ Linha do tempo

### 🎬 Antes do plantão (cenário)

| Hora | O que aconteceu |
|:--:|---|
| **21:40**<br><sub>05/10</sub> | `fila-worker:3.0` do PR 1184 entra em produção; workers de pagamentos sobem com `queue=default` no log, sinal de que o argumento `--queue` pagamentos não chegou ao binário. |
| **21:52** | Alerta FilaPagamentosParada com 4.812 mensagens paradas, primeiro sinal externo do problema. |
| **22:01** | worker-default-3 trava, `/healthz` passa a 503, mas `docker ps` segue mostrando Up porque a imagem não tem `HEALTHCHECK`. |
| **22:05** | Hotfix em homologação passa o `ENTRYPOINT` para forma exec, mas o `CMD` ainda começa com o caminho do binário; o worker recusa o argumento posicional e sai com código 2. |
| **22:20** | Rollback para 2.8; `docker stop` leva 10 s e termina em exit 137 (`SIGKILL`), porque o `/bin/sh` da forma shell é PID 1 e não repassa `SIGTERM`; job pag-88213 interrompido e reenviado, gerando notificações em dobro. |

### 🧑‍🚒 Atendimento

- **15:24:01** · 🚨 Assumi o incidente
- **15:24** · Assumi o incidente e li o rastro e o contrato do binário: `--config` obrigatório, `--queue` opcional, argumento posicional proibido, `/healthz` em 8081 e `SIGTERM` com encerramento limpo em até 25 s.
- **10:09:22** · 📤 **Submissão: passou em todos os testes** — Submeti o Dockerfile da 3.1 e passou em todos os testes: `ENTRYPOINT` em forma exec com `--config`, `CMD` só com `--queue` default (sobrescrito pelo command do orquestrador), `STOPSIGNAL` `SIGTERM` e `HEALTHCHECK` com curl em `127.0.0.1:8081/healthz`. Depois reenviei o mesmo Dockerfile explícito e ele foi aceito de novo.
- **10:09:22** · ✅ **Conserto confirmado pelo servidor**

## 🧬 Causa raiz

O PR 1184 trocou o `ENTRYPOINT` para a forma shell. Na forma shell o Docker executa `/bin/sh -c` e ignora os argumentos de `CMD`/command, então o argumento de fila passado pelo orquestrador a cada container nunca chegava ao binário e todos subiam com o padrão `queue=default`. Além disso o shell vira PID 1 e não repassa o `SIGTERM` ao binário, então o `docker stop` esperava 10 s e matava com `SIGKILL` (exit 137), interrompendo jobs no meio e gerando reenvios duplicados. A imagem também não tinha `HEALTHCHECK`, então um worker travado com `/healthz` 503 continuava Up. O hotfix passou o `ENTRYPOINT` para a forma exec, mas o `CMD` ainda repetia o caminho do binário, que virou argumento inesperado e fez o processo sair com código 2.

## 🛠️ Resolução

Entreguei o Dockerfile da `fila-worker:3.1` mantendo `debian:12-slim`, portas 8081/9100, `USER` worker (UID 10001) e binário/config na imagem. Mudanças: (1) `ENTRYPOINT` ["`/usr/local/bin/fila-worker`", "`--config`", "`/etc/fila-worker/config.yaml`"] na forma exec: o binário vira PID 1 e o `--config` obrigatório fica fixo; (2) `CMD` ["`--queue`", "default"] só com argumentos: sem command o worker consome a default e o command ["`--queue`", "pagamentos"] do orquestrador substitui o `CMD` e chega ao binário; o binário não é repetido, evitando o `argumento inesperado` do hotfix; (3) `STOPSIGNAL` `SIGTERM`, que agora chega ao processo, termina o job em andamento e sai com 0 sem `SIGKILL` nem notificação duplicada; (4) `HEALTHCHECK` `--interval=15s` `--timeout=3s` `--start-period=10s` `--retries=3` `CMD` `curl -fsS` http://127.0.0.1:8081/healthz || exit 1, então um worker com o loop parado (503) fica unhealthy. Validação: a submissão passou em todos os testes do exercício (fila correta por container, fila padrão sem command, sinal de parada e healthcheck), foi reenviada e aceita de novo, e o servidor confirmou o conserto.

```dockerfile
FROM debian:12-slim
LABEL maintainer="plataforma@giropops.io"
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates curl && rm -rf /var/lib/apt/lists/* && useradd --system --uid 10001 --no-create-home worker
COPY --chown=worker:worker dist/fila-worker /usr/local/bin/fila-worker
COPY config/config.yaml /etc/fila-worker/config.yaml
EXPOSE 8081 9100
USER worker
STOPSIGNAL SIGTERM
HEALTHCHECK --interval=15s --timeout=3s --start-period=10s --retries=3 CMD curl -fsS http://127.0.0.1:8081/healthz || exit 1
ENTRYPOINT ["/usr/local/bin/fila-worker", "--config", "/etc/fila-worker/config.yaml"]
CMD ["--queue", "default"]
```

## ⚖️ O que ajudou e o que atrapalhou

> [!TIP]
> **O que ajudou**
>
> O rastro do plantão com o log de inicialização mostrando `queue=default` nos workers de pagamentos, a mensagem `argumento inesperado: /usr/local/bin/fila-worker` do hotfix, o tempo de 10 s e exit 137 no `docker stop` e o aviso de `/healthz` 503 com o container ainda Up; juntos eles apontaram para `ENTRYPOINT`/`CMD`, sinais e healthcheck.

> [!WARNING]
> **O que atrapalhou**
>
> A mudança parecia só cosmética (padronização), o mesmo binário e configuração escondiam que o comportamento mudou, e o hotfix testou só a forma do `ENTRYPOINT` sem revisar a interação com `CMD`.

## ✅ Ações para não repetir

| # | Ação |
|:-:|---|
| 1 | Adicionar ao pipeline um teste que sobe a imagem com o command real do orquestrador e confere no log a fila consumida. |
| 2 | Exigir `ENTRYPOINT` na forma exec e `HEALTHCHECK` em todas as imagens de worker via lint de Dockerfile (`hadolint`). |
| 3 | Testar no CI que `docker stop` encerra em menos de 10 s com exit 0. |
| 4 | Alertar quando um container ficar unhealthy e tornar o envio de notificações idempotente por id de job. |

---

<div align="center">

<sub>📚 Exercício do treinamento <i>Descomplicando o Docker</i> (LINUXtips / plataforma MESA) · cenário fictício · formato sem culpados</sub>

</div>
