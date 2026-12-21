# Plantas companheiras · Calendário de semeadura · ARA 3492

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Transforma o dia de semeadura de pares companheiros em germinação, colheita e semeaduras sucessivas.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Transforma o dia de semeadura de pares companheiros em germinação, colheita e semeaduras sucessivas. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Dia do ano é mapa, não previsão: ajuste ao seu clima.
- Dias de germinação supõem calor; solo frio espera.
- Semeadura sucessiva transforma uma colheita numa estação delas.
- Anote as datas reais; ano que vem você se agradece.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:34920> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Dia da semeadura no ano (1-365)** = `60.0`
- **Germinação (dias)** = `8.0`
- **Dias até a colheita** = `60.0`
- **Intervalo de sucessão (dias)** = `14.0`

Saídas:

- **Dia da germinação**: `68.0`
- **Dia da colheita**: `120.0`
- **Próxima semeadura (dia)**: `74.0`
- **Duração da estação (dias)**: `52.0`

```console
$ ./bin/ara3492 demo
Companion Planting Sowing Calendar
{"agent": "ara3492", "name": "Companion Planting Sowing Calendar", "inputs": [60.0, 8.0, 60.0, 14.0], "result": [68.0, 120.0, 74.0, 52.0]}
$ ./bin/ara3492 calculate 60.0 8.0 60.0 14.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3492","port":34920}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento, não recomendação agronômica profissional: espaçamento, água e datas são estimativas iniciais para jardim caseiro. Solo, clima, cultivar e pragas mudam tudo - observe suas plantas, siga o envelope de sementes e a orientação local, e ajuste. Nada aqui substitui um agrônomo para cultivo comercial.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (34xx · Garden, Plants & Cultivation).
