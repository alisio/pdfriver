# Proposal

## Why

O `pdfsmith` já está implementado e funcional, mas não possui especificações formais. Sem uma baseline, evoluções futuras não têm contrato verificável do comportamento atual.

## What Changes

- Documentar o comportamento atual como baseline retroativa, sem alterar código:
  - CLI de conversão em lote (`cli`).
  - Roteamento e motores de conversão para PDF (`conversao`).
  - Descoberta de arquivos de entrada (`descoberta`).
- Nenhuma mudança de comportamento, API ou dependência neste change (**sem BREAKING**).

## Capabilities

### New Capabilities

- `cli`: interface de linha de comando, opções, paralelismo, saída, dry-run e relatório.
- `conversao`: roteamento por extensão e motores (Markdown/TXT via HTML→PDF, Office via LibreOffice, PDF passthrough/otimização, fallback Office).
- `descoberta`: expansão de globs, diretórios recursivos, arquivos únicos, dedup e ordenação.

### Modified Capabilities

(nenhuma — projeto sem specs prévias)

## Impact

- Código afetado (somente leitura neste change): `src/pdfsmith/cli.py`, `src/pdfsmith/handlers.py`, `src/pdfsmith/utils.py`, `tests/test_smoke.py`.
- Nenhum impacto em APIs, dependências (`pyproject.toml`) ou sistemas externos.
