# o11y-stack

Repositório de referência para o lab da aula de Observabilidade.

| Arquivo | Para que serve |
|---|---|
| `aula-2/k6/carga.js` | Teste de carga do k6, com os cenários `normal`, `latencia`, `erros` e `saturacao` |
| `aula-2/grafana/dashboards/golden-signals.json` | Dashboard dos 4 golden signals para o Grafana |

O passo a passo está em [gersoncarneiro.dev/obs-aulas](https://gersoncarneiro.dev/obs-aulas/).

## Comandos para subir a aplicação

```
docker compose up -d --build
sleep 15
docker compose ps -a

docker compose -p loja down
```


```
cd /workspaces/o11y-stack/aula-3
docker compose up -d --build
sleep 20
docker compose ps -a
docker run -d --rm --name k6-normal --network loja_default -v "$PWD/k6:/scripts:ro" grafana/k6:2.4.0 run --quiet -e CENARIO=normal /scripts/carga.js
```