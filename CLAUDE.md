# Calculadora5x2

## Documentos e privacidade

- Ao converter documentos com o `anydoc` (skill `convert-documents-to-markdown`), nunca use `--ocr hosted` (nem `ocr: 'hosted'` nas bibliotecas) sem autorização explícita do usuário para aquele documento. Essa opção envia o arquivo inteiro para um serviço externo, a Firecrawl.
- Se a conversão falhar porque o PDF é escaneado (código de saída 3), avise o usuário e pergunte como prosseguir.
