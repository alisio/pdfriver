# Spec Delta

## Purpose

Define como o pdfsmith roteia cada arquivo de entrada para o motor de conversão adequado e quando a otimização de PDFs é aplicada.

## ADDED Requirements

### Requirement: Roteamento por extensão

O sistema SHALL rotear cada arquivo conforme sua extensão (minúsculas).

#### Scenario: Markdown e texto via HTML intermediário

- **WHEN** a extensão é `.md`, `.markdown` ou `.txt`
- **THEN** o sistema rendeza via HTML intermediário (Markdown convertido, TXT escapado em `<pre>`) e gera o PDF com wkhtmltopdf ou Chrome/Chromium headless.

#### Scenario: Documentos Office via LibreOffice

- **WHEN** a extensão é `.docx`, `.doc`, `.pptx`, `.xlsx`, `.odt`, `.odp` ou `.ods`
- **THEN** o sistema converte com LibreOffice (`soffice --headless --convert-to pdf`) para o diretório de saída.

#### Scenario: PDF de entrada com otimização opcional

- **WHEN** a entrada já é `.pdf`
- **THEN** o sistema aplica o perfil Ghostscript (`-dPDFSETTINGS`) quando `--optimize` e Ghostscript estão disponíveis, senão copia o arquivo.

#### Scenario: Extensão desconhecida

- **WHEN** a extensão não é reconhecida
- **THEN** o sistema tenta a conversão via LibreOffice como fallback.

### Requirement: Erros de motor ausente

O sistema SHALL falhar de forma explícita quando o motor necessário não estiver instalado.

#### Scenario: Sem motor HTML para PDF

- **WHEN** nem wkhtmltopdf nem Chrome/Chromium estão disponíveis
- **THEN** o sistema aborta o arquivo com erro "Nenhum motor HTML->PDF encontrado (wkhtmltopdf ou Chrome/Chromium)".

#### Scenario: Sem LibreOffice

- **WHEN** `soffice`/`libreoffice` não está instalado e é necessário
- **THEN** o sistema aborta o arquivo com erro "LibreOffice (soffice) não encontrado".
