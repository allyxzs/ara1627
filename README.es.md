<p align="center"><img src="assets/demo.gif" alt="ARA 1627 demo" width="720"></p>

<p align="center"><img src="assets/logo.svg" alt="ARA 1627 logo" width="120"></p>

# ARA 1627 — Cuaderno de Microbiología

**Colonias contadas, tasas de crecimiento comparadas, cultivos bajo control.**

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![CI](https://github.com/allyxzs/ara1627/actions/workflows/ci.yml/badge.svg)

## Qué hace

ARA 1627 registra notas de cultivo ficticias/educativas de bacterias, levaduras y hongos: recuento de colonias, diámetro y días de incubación, tasa de crecimiento por día, diversidad por grupo y clases de ritmo.

- petri dish colonies — dark premium dashboard, glass cards, neon accent #f472b6
- Inputs: Colonias, Diámetro, Días de incubación
- Trilingual interface EN (default) / PT / ES with saved preference
- CLI + local JSON API, deterministic offline demo, chart SVG from the code itself

## Interfaz

![ARA 1627](assets/print.png)

## Gráfico generado por el propio código

![chart](assets/grafico.svg)

## Ejecutar localmente

Sin dependencias externas. Solo biblioteca estándar. (Rust)

```bash
./bin/ara1627 demo
./bin/ara1627 cultures exemplo/exemplo.json
./bin/ara1627 grafico assets/grafico.svg
./bin/ara1627 serve   # http://127.0.0.1:16270
make check
```

## Demo determinista

```text
ARA 1627 — Cuaderno de Microbiología (demo, 2026-12-18)
- Lactobacillus          80.00 /d    rápido
- Saccharomyces          45.00 /d    constante
- Penicillium             9.00 /d    lento
- Bacillus              160.00 /d    rápido
- Aspergillus            10.00 /d    lento
5 registros · promedio 60.80 · mayor Bacillus · menor Penicillium
```

## Ejemplo de entrada

[`exemplo/exemplo.json`](exemplo/exemplo.json) — Datos ficticios y fijos (fecha de referencia 2026-12-18), totalmente sin conexión.

## API local

| Method | Route | Description |
|---|---|---|
| GET | `/api/health` | `{"ok":true,"agente":"ara1627","porta":16270}` |
| GET | `/api/demo` | deterministic demo summary |
| POST | `/api/cultures` | analyze `{"items":[...]}` |

## Pruebas

```bash
make check
```

## Privacidad

Se ejecuta solo en 127.0.0.1; tus datos nunca salen de esta máquina. Sin telemetría, sin CDN, sin cuentas.

## Límites honestos

Cuaderno educativo con datos ficticios — sigue las reglas reales de seguridad de laboratorio y nunca cultives organismos desconocidos en casa.

MIT · Copyright (c) 2026 allyxzs
