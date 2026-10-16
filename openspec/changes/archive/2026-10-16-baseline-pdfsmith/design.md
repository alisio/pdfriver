# Design

## Context

Baseline retroativa: documenta a arquitetura já implementada (ver `proposal.md` — Why). Estado atual: CLI Typer em `src/pdfsmith/cli.py`, roteamento em `src/pdfsmith/handlers.py`, descoberta em `src/pdfsmith/utils.py`, teste smoke em `tests/test_smoke.py`.

## Goals / Non-Goals

**Goals:**

- Registrar as decisões arquiteturais já em vigor como referência para evoluções.
- Delimitar onde cada comportamento mora (CLI/orquestração vs. motores vs. descoberta).

**Non-Goals:**

- Nenhuma mudança de código, dependência ou API neste change.
- Não detalhar linha a linha; o essencial de cada etapa vive nos specs.

## Decisions

- **Typer + Rich para a CLI** (em vez de argparse puro): gera `--help`, trata `list[str]` de caminhos e barra de progresso com pouco código. Alternativa considerada: argparse — descartada pelo custo de UX equivalente.
- **Paralelismo via `ProcessPoolExecutor`** com `jobs=0` = núcleos: conversões são dominadas por processos externos (soffice, gs, wkhtmltopdf/Chrome), logo processos isolam falhas e usam todos os núcleos. Alternativa: threads — descartada porque os gargalos são processos filhos e GIL não ajudaria no isolamento de crashes.
- **Detecção de motores em import (`detect`/`shutil.which`)**: resolve uma vez (`WKHTML`, `CHROME`, `SOFFICE`, `GS`) e falha por arquivo com mensagem explícita. Alternativa: checar a cada arquivo — descartada por custo repetido sem benefício.
- **HTML intermediário para md/txt** com fallback wkhtmltopdf → Chrome `--print-to-pdf`: cobre estações com ou sem wkhtmltopdf sem duplicar templates.
- **LibreOffice headless como fallback universal** para extensões desconhecidas: maximiza formatos aceitos sem tabela exaustiva.
- **Relatório por existência do arquivo de saída** (não por exceção): `work()` captura exceções e o relatório final deriva sucesso/falha de `Path.exists()`, tolerando motores que falham silenciosamente.

## Risks / Trade-offs

- [Detecção em import congela PATH do boot] → Mitigação: documentado; reiniciar o processo após instalar motores.
- [Paralelismo dimensionado por CPU pode saturar LibreOffice] → Mitigação: `--jobs N` permite limitar; padrão cobre o caso comum.
- [Relatório por existência pode mascarar erro parcial] → Mitigação: mensagem de exceção é capturada em `work()` e pode ser exposta com `--verbose` em evoluções.

## Open Questions

Nenhuma — baseline do implementado; dúvidas futuras entram nos changes de evolução.
