# Extrator de Itens de NF-e

Projeto pessoal - UC9 SENAC SP
Automação para extrair código, nome, quantidade e unidade de Notas Fiscais Eletrônicas e exportar para Excel.

### O problema
Digitação manual de itens de DANFE em PDF para planilha. Lento e sujeito a erro.

### Versão atual
`extrator_nfe.py` - Versão nova do extrator de XML, com `xmltodict` e menu interativo: extrai os itens de todas as NF-e ou busca produtos por código, incluindo o número da nota. Lê o XML da SEFAZ direto. Sem regex.
`<cProd>`, `<xProd>`, `<qCom>`, `<uCom>` - 100% fiel.

### Versões anteriores
`extrator_nfe_xml.py` - Versão anterior do extrator de XML, com `xml.etree` em vez de `xmltodict`.
`extrator_nfe_pdf.py` - V1, extrator de PDF. Lê PDFs com `pdfplumber`, extrai via regex.
Aprendizado real: descrição quebrada em 2 linhas, vírgula brasileira `2.251,6000`, duplicação de itens, protocolo sendo lido como código de produto. Tudo debugado na mão.

### Tecnologias
Python, pdfplumber, pandas, xml.etree, xmltodict, openpyxl

### Como usar
1. Coloque os .xml ou .pdf na pasta `PASTA_NOTAS`
2. `python extrator_nfe.py`
3. Sai `lista_materiais_xml.xlsx`

---
Desenvolvido com Python básico + pair programming com IA. Eu guiei o processo, validei cada saída e corrigi os bugs. A IA acelerou, o domínio fiscal foi meu.
