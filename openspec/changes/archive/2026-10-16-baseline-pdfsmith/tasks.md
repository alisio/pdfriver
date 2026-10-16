# Tasks

## 1. Verificação da baseline contra o código

- [x] 1.1 Conferir cada cenário de `specs/cli/spec.md` contra `src/pdfsmith/cli.py` e corrigir divergências no spec, verificando com `openspec validate --change baseline-pdfsmith --strict` sem erros de specs
- [x] 1.2 Conferir cada cenário de `specs/conversao/spec.md` contra `src/pdfsmith/handlers.py` e corrigir divergências no spec, verificando com `openspec validate --change baseline-pdfsmith --strict` sem erros de specs
- [x] 1.3 Conferir cada cenário de `specs/descoberta/spec.md` contra `src/pdfsmith/utils.py` e corrigir divergências no spec, verificando com `openspec validate --change baseline-pdfsmith --strict` sem erros de specs

## 2. Validação final

- [ ] 2.1 Executar a suíte de fumaça com `pytest tests/ -q` e verificar saída com 1 passed
- [x] 2.2 Executar `openspec validate --change baseline-pdfsmith --strict` e verificar zero erros antes de arquivar

## 3. Achados da verificação (não escopo deste change)

- 3.1 `tests/test_smoke.py:5` invoca `python` nu no `subprocess` — falha (rc=1) quando o `python` do PATH não tem o pacote instalado; trocar por `sys.executable` (proposta p/ change futuro, altera código)
- 3.2 `.venv/` local inconsistente: `bin/python`→`python3`→ miniforge 3.12, mas o venv foi criado com 3.13 (`bin/python3.13` é o único íntegro); `pytest` só existe em `lib/python3.13/site-packages` — recriar o venv (`python3.13 -m venv --clear .venv && .venv/bin/python3.13 -m pip install -e .[test]`)
