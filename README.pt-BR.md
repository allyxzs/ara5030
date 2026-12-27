# Planejador de Personagens Originais · ARA 5030

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5030/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5030/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planejador de Personagens Originais logo">

**Planejador local de personagens originais com metas, tarefas, prazos e lembretes no aparelho.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planejador local de personagens originais com metas, tarefas, prazos e lembretes no aparelho. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Prazo vira número semanal: páginas ou cenas restantes divididas pelas semanas de estúdio. Ajuste o ritmo, nunca o descanso de mãos, olhos e costas.
- Personagem original é silhueta mais desejo: uma forma legível, um desejo que causa problema e uma folha de poses antes de sonhar com produtos.
- Progresso é informação, não pressão: uma semana de desenho mais lenta é dado para o plano, e o descanso de mãos, olhos e costas vem antes da pressa para o prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre suas páginas, cenas, referências ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:50300> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Personagens originais planejadas** = `32.0`
- **Já feito** = `8.0`
- **Feito por semana** = `1.0`
- **Semanas do plano** = `7.0`

Saídas:

- **Falta fazer**: `24.0`
- **Necessário por semana**: `3.43`
- **Projeção no prazo**: `15.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5030 demo
Original Characters Planner
{"agent": "ara5030", "name": "Original Characters Planner", "inputs": [32.0, 8.0, 1.0, 7.0], "result": [24.0, 3.43, 15.0, 25.0]}
$ ./bin/ara5030 calculate 32.0 8.0 1.0 7.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5030","port":50300}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Suas páginas, cenas e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho, e obras protegidas só em trechos curtos com crédito, sem redistribuir. Respeite direitos autorais: obras protegidas só em trechos curtos com crédito, sem redistribuir; desenhe e publique obra sua ou licenciada para você. Personagem original é silhueta mais desejo: uma forma legível, um desejo que causa problema e uma folha de poses antes de sonhar com produtos.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (50xx · Animação, Quadrinhos & Ilustração).
