# Spec Delta

## Purpose

Estabelece como o pdfsmith descobre os arquivos de entrada a partir dos caminhos informados na CLI, antes do cálculo dos destinos.

## ADDED Requirements

### Requirement: Expansão de entradas

O sistema SHALL aceitar globs, diretórios e arquivos únicos na mesma invocação.

#### Scenario: Glob expandido

- **WHEN** um caminho contém `*?[]`
- **THEN** o sistema expande via glob e inclui os resultados.

#### Scenario: Diretório recursivo

- **WHEN** um caminho é um diretório
- **THEN** o sistema inclui todos os arquivos sob ele, recursivamente.

#### Scenario: Arquivo único

- **WHEN** um caminho é um arquivo existente
- **THEN** o sistema inclui exatamente esse arquivo.

### Requirement: Dedup e ordenação

O sistema SHALL remover duplicatas e ordenar a lista final de entradas.

#### Scenario: Entradas sobrepostas

- **WHEN** o mesmo arquivo é alcançado por duas entradas (ex. glob + diretório)
- **THEN** o sistema o processa uma única vez, em ordem crescente de caminho.
