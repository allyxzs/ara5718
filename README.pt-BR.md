# Guia de Genealogia Familiar · ARA 5718

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5718/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5718/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guia de Genealogia Familiar logo">

**Guia interativo de genealogia familiar com orientações educativas, mitos e verdades e perguntas frequentes.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Guia interativo de genealogia familiar com orientações educativas, mitos e verdades e perguntas frequentes. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Ensine o primeiro passo cuidadoso, não o arquivo inteiro: quem chega aprende terminando uma caixa bem feita, com o guia aberto ao lado da mesa.
- Genealogia é evidência, não lenda: cada nome pede uma fonte, cada data um documento e cada palpite um rótulo de palpite.
- Progresso é informação, não pressão: uma semana de arquivo mais lenta é dado para o plano, e o cuidado com originais frágeis vem antes da pressa para o prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seu arquivo, nomes, datas ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:57180> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Temas a aprender (ramos da árvore genealógica)** = `18.0`
- **Temas já cobertos** = `4.5`
- **Temas por semana** = `1.0`
- **Semanas de estudo** = `9.0`

Saídas:

- **Temas restantes**: `13.5`
- **Necessário por semana**: `1.5`
- **Projeção de cobertos**: `13.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5718 demo
Family Genealogy Guide
{"agent": "ara5718", "name": "Family Genealogy Guide", "inputs": [18.0, 4.5, 1.0, 9.0], "result": [13.5, 1.5, 13.5, 25.0]}
$ ./bin/ara5718 calculate 18.0 4.5 1.0 9.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5718","port":57180}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seu arquivo, nomes e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho. Arquivos pessoais e familiares ficam só neste aparelho: nomes, datas, digitalizações e notas nunca são enviados. Compartilhe só o que é seu compartilhar, com consentimento das pessoas vivas citadas. Genealogia é evidência, não lenda: cada nome pede uma fonte, cada data um documento e cada palpite um rótulo de palpite.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (57xx · Memória, Arquivos & Preservação Digital).
