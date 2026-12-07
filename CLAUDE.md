# ArbitrationLab

Arbitragem calibrada de extracções de LLMs, com evidência, abstenção e revisão humana.

## Stack
Python >=3.12,<3.13 · código em `src/` · Frontend Vite + React 19.

## Directórios
`src/` · `datasets/` · `experiments/` · `frontend/` · `tests/` · `openspec/{changes,specs,config.yaml}`

## Comandos
- Testes: `pytest`
- Lint: `ruff check .` (line-length 100)
- Stack: `docker compose up` (api, arbitrationlab-data)
- Frontend (em `frontend/`): `npm run dev` e `npm run build`.

## Regras
- Toda a decisão tem evidência; sem evidência suficiente, abster-se e encaminhar a revisão humana.
- Calibração medida em `experiments/`; não alterar datasets sem registar.
- Specs em `openspec/`; sem segredos no repo.
- Trabalhar neste repositório. Consultar apenas a spec relevante em `openspec/specs/` ou na mudança activa em `openspec/changes/`. Abrir `docs/briefing.md` quando for necessário recuperar os objectivos originais.
