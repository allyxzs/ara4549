# Curador de Jogos de Festa · ARA 4549

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4549/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4549/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Curador de Jogos de Festa logo">

**Curador de jogos de festa com seleção comentada, critérios, rankings pessoais e recomendações locais.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Curador de jogos de festa com seleção comentada, critérios, rankings pessoais e recomendações locais. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Classifique pela noite que você realmente tem: número de jogadores, minutos e clima vencem qualquer top dez global.
- Jogos de festa vivem de energia, não de regras: ensine em noventa segundos, comece a rir e esclareça só quando perguntarem.
- Progresso é informação, não pressão: uma semana mais lenta é dado para o plano, e a mesa é para as pessoas primeiro.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus jogos ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:45490> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Itens a classificar (noites de jogos de festa)** = `48.0`
- **Já classificados** = `12.0`
- **Classificados por semana** = `2.0`
- **Semanas de curadoria** = `10.0`

Saídas:

- **Falta classificar**: `36.0`
- **Necessário por semana**: `3.6`
- **Projeção de classificados**: `32.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara4549 demo
Party Games Curator
{"agent": "ara4549", "name": "Party Games Curator", "inputs": [48.0, 12.0, 2.0, 10.0], "result": [36.0, 3.6, 32.0, 25.0]}
$ ./bin/ara4549 calculate 48.0 12.0 2.0 10.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara4549","port":45490}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus dados de jogo nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem apostas e sem dinheiro real, sem contas e sem rastreamento. O conteúdo de dados e sorte ensina só probabilidade e nunca recomenda aposta. Jogos de festa vivem de energia, não de regras: ensine em noventa segundos, comece a rir e esclareça só quando perguntarem.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (45xx · Jogos de Tabuleiro, RPG & Jogos Analógicos).
