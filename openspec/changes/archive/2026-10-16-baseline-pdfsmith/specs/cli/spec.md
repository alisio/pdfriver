# Spec Delta

## Purpose

Documenta a interface de linha de comando do pdfsmith para conversão em lote de arquivos em PDF, preservando o comportamento atual como contrato verificável.

## ADDED Requirements

### Requirement: Conversão em lote via CLI

O sistema SHALL aceitar uma lista de caminhos (arquivos, pastas ou globs) e converter cada arquivo de entrada em um PDF de saída.

#### Scenario: Conversão básica com outdir

- **WHEN** o usuário executa `pdfsmith <origem> --outdir ./pdfs`
- **THEN** o sistema cria `./pdfs` quando necessário e gera um `.pdf` por arquivo de entrada.

#### Scenario: Saída padrão sem outdir

- **WHEN** o usuário omite `--outdir`
- **THEN** o sistema grava cada PDF ao lado do arquivo de origem, com o mesmo nome-base e extensão `.pdf`.

#### Scenario: Nenhum arquivo encontrado

- **WHEN** a descoberta não retorna arquivos
- **THEN** o sistema exibe "Nenhum arquivo encontrado." e encerra com código 2.

### Requirement: Controle de sobrescrita

O sistema SHALL nunca sobrescrever um PDF existente, exceto quando `--overwrite` for informado.

#### Scenario: Destino existente sem overwrite

- **WHEN** o PDF de destino já existe e `--overwrite` não foi passado
- **THEN** o sistema pula o arquivo, contabiliza como ignorado e sugere `--overwrite` ou `--outdir`.

#### Scenario: Destino existente com overwrite

- **WHEN** o usuário passa `--overwrite`
- **THEN** o sistema reconverte e substitui o PDF de destino.

### Requirement: Paralelismo e timeout

O sistema SHALL converter arquivos em paralelo e aplicar timeout por arquivo.

#### Scenario: Paralelismo padrão

- **WHEN** `jobs` é 0 ou omitido
- **THEN** o sistema usa o número de núcleos da CPU como número de processos.

#### Scenario: Falha isolada por arquivo

- **WHEN** um arquivo falha (motor ausente, timeout, erro de conversão)
- **THEN** o sistema registra a falha, continua os demais e reflete o resultado no relatório final de sucesso/falhas.

### Requirement: Simulação e relatório

O sistema SHALL oferecer simulação sem efeitos e exibir relatório ao final.

#### Scenario: Dry-run lista sem converter

- **WHEN** o usuário passa `--dry-run`
- **THEN** o sistema imprime `DRY-RUN: <origem> -> <destino>` por item e encerra com código 0 sem criar PDFs.

#### Scenario: Relatório final

- **WHEN** a conversão termina
- **THEN** o sistema exibe `Sucesso: <n> | Falhas: <m>` e lista os ignorados com o motivo.
