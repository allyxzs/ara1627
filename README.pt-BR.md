<p align="center"><img src="assets/demo.gif" alt="ARA 1627 demo" width="720"></p>

<p align="center"><img src="assets/logo.svg" alt="ARA 1627 logo" width="120"></p>

# ARA 1627 — Caderno de Microbiologia

**Colônias contadas, taxas de crescimento comparadas, culturas sob controle.**

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![CI](https://github.com/allyxzs/ara1627/actions/workflows/ci.yml/badge.svg)

## O que faz

ARA 1627 registra notas de cultura fictícias/educativas de bactérias, leveduras e fungos: contagem de colônias, diâmetro e dias de incubação, taxa de crescimento por dia, diversidade por grupo e classes de ritmo.

- petri dish colonies — dark premium dashboard, glass cards, neon accent #f472b6
- Inputs: Colônias, Diâmetro, Dias de incubação
- Trilingual interface EN (default) / PT / ES with saved preference
- CLI + local JSON API, deterministic offline demo, chart SVG from the code itself

## Interface

![ARA 1627](assets/print.png)

## Gráfico gerado pelo próprio código

![chart](assets/grafico.svg)

## Rodar localmente

Sem dependências externas. Só biblioteca padrão. (Rust)

```bash
./bin/ara1627 demo
./bin/ara1627 cultures exemplo/exemplo.json
./bin/ara1627 grafico assets/grafico.svg
./bin/ara1627 serve   # http://127.0.0.1:16270
make check
```

## Demo determinística

```text
ARA 1627 — Caderno de Microbiologia (demo, 2026-12-18)
- Lactobacillus          80.00 /d    rápido
- Saccharomyces          45.00 /d    constante
- Penicillium             9.00 /d    lento
- Bacillus              160.00 /d    rápido
- Aspergillus            10.00 /d    lento
5 registros · média 60.80 · maior Bacillus · menor Penicillium
```

## Exemplo de entrada

[`exemplo/exemplo.json`](exemplo/exemplo.json) — Dados fictícios e fixos (data de referência 2026-12-18), totalmente offline.

## API local

| Method | Route | Description |
|---|---|---|
| GET | `/api/health` | `{"ok":true,"agente":"ara1627","porta":16270}` |
| GET | `/api/demo` | deterministic demo summary |
| POST | `/api/cultures` | analyze `{"items":[...]}` |

## Testes

```bash
make check
```

## Privacidade

Roda só em 127.0.0.1; seus dados nunca saem desta máquina. Sem telemetria, sem CDN, sem contas.

## Limites honestos

Caderno educativo com dados fictícios — siga as regras reais de segurança de laboratório e nunca cultive organismos desconhecidos em casa.

MIT · Copyright (c) 2026 allyxzs
