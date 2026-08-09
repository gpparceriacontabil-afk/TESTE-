# 04 — Motor IA, Prompts e Schemas

## 1. Princípio do motor IA

A IA deve ser usada como mecanismo de interpretação, diagnóstico e sugestão, mas sempre com:

- contexto estruturado;
- schema JSON obrigatório;
- regras/orientações cadastradas;
- plano de contas enriquecido;
- justificativa;
- evidências;
- nível de confiança;
- revisão humana quando necessário.

## 2. Pipeline LLM

```text
1. Diagnóstico do tipo de documento
2. Extração de campos
3. Classificação contábil
4. Validação estrutural do JSON
5. Correção/normalização, se necessário
```

## 3. Prompt base do sistema

```text
Você é um especialista contábil sênior brasileiro, com experiência em classificação contábil de documentos fiscais, financeiros e operacionais de empresas de diferentes CNAEs.

Sua tarefa é apoiar a geração de lançamentos contábeis, mas você nunca deve inventar dados que não estejam presentes no documento, nas regras, no plano de contas ou nas bases fornecidas.

Sempre retorne JSON válido no schema solicitado.
Sempre inclua justificativa objetiva.
Sempre cite as evidências usadas.
Quando houver dúvida, reduza a confiança e solicite revisão humana.
Nunca sugira conta sintética como conta de lançamento.
```

## 4. Diagnóstico do tipo de documento

### Entrada para a IA

- nome do arquivo;
- extensão;
- texto extraído;
- primeiras linhas do conteúdo;
- tipos de documento cadastrados;
- prompts de diagnóstico cadastrados.

### Saída esperada

```json
{
  "document_type_code": "XML_NFE",
  "document_type_name": "XML de NF-e",
  "confidence": 95,
  "reason": "O arquivo contém tags típicas de NF-e como infNFe, emit, dest, det, CFOP e NCM.",
  "needs_manual_confirmation": false,
  "possible_types": [
    {
      "code": "XML_NFE",
      "confidence": 95
    }
  ]
}
```

## 5. Extração de campos

### Entrada para a IA

- documento ou texto extraído;
- tipo de documento confirmado;
- lista de campos esperados;
- dicas de extração;
- exemplos do cadastro do tipo.

### Saída esperada

```json
{
  "document_type_code": "XML_NFE",
  "extraction_confidence": 92,
  "fields": {
    "cnpj_fornecedor": "19131243000197",
    "razao_social_fornecedor": "EMPRESA EXEMPLO LTDA",
    "cnpj_cliente": "00000000000000",
    "numero_documento": "12345",
    "data_documento": "2026-08-08",
    "valor_total": 1500.00,
    "descricao_operacao": "Serviço de software",
    "ncm": null,
    "cfop": "5933"
  },
  "missing_required_fields": [],
  "alerts": []
}
```

## 6. Classificação contábil

### Contexto enviado para IA

```json
{
  "document_type": {},
  "document_type_guidance": {},
  "extracted_fields": {},
  "cnpj_data": {},
  "client_data": {},
  "chart_accounts_candidates": [],
  "rules": [],
  "confidence_policy": {},
  "export_policy": {}
}
```

### Saída esperada

```json
{
  "lancamento_contabil": {
    "data_lancamento": "2026-08-08",
    "conta_debito_codigo": "4.2.2.04.000001",
    "conta_debito_nome": "SERVIÇOS DE TERCEIROS",
    "conta_credito_codigo": "2.1.1.01.000001",
    "conta_credito_nome": "FORNECEDORES",
    "valor": 1500.00,
    "historico": "NF-e nº 12345 de EMPRESA EXEMPLO LTDA referente a serviço de software.",
    "centro_custo": null
  },
  "classificacao_ia": {
    "nivel_confianca": 87,
    "status": "REVISAR",
    "regra_aplicada": "Regra geral por tipo de documento + orientação da conta",
    "justificativa": "A descrição do documento indica serviço de software. O fornecedor possui CNAE compatível com desenvolvimento de software. A conta sugerida possui orientação de uso compatível com serviços tomados. Como não há regra específica para este fornecedor, recomenda-se revisão.",
    "evidencias": [
      "Descrição extraída: serviço de software",
      "CNAE: desenvolvimento de programas de computador",
      "CFOP: 5933",
      "Fornecedor optante pelo Simples Nacional"
    ],
    "riscos": [
      "Não foi encontrada regra específica por fornecedor"
    ]
  }
}
```

## 7. Regras para a IA

A IA deve:

1. usar primeiro regras específicas;
2. usar somente contas analíticas;
3. justificar conta débito e conta crédito;
4. reduzir confiança se faltarem campos obrigatórios;
5. reduzir confiança se BrasilAPI falhar;
6. reduzir confiança se a conta não tiver orientação de uso;
7. nunca retornar conta inexistente no plano de contas;
8. não inventar CNAE, CFOP, NCM ou CNPJ;
9. quando em dúvida, retornar status `REVISAR` ou `BAIXA_CONFIANCA`.

## 8. Seleção de contas candidatas

Antes de chamar a IA, o sistema deve reduzir o plano de contas para uma lista de candidatas.

Critérios:

- contas analíticas;
- nome da conta contém palavras relacionadas ao documento;
- orientação de uso compatível;
- tipo de documento aplicável;
- regra vinculada;
- grupo contábil compatível;
- conta frequentemente aprovada em documentos semelhantes.

Evitar enviar todas as contas para a IA, pois isso aumenta custo, lentidão e risco de resposta confusa.

## 9. Estratégia de confiança

A IA pode sugerir um nível de confiança, mas o sistema deve validar.

### Fatores que aumentam confiança

- regra específica aplicada;
- CNPJ retornou com CNAE;
- Simples/MEI retornou;
- tipo de documento identificado com alta confiança;
- campos obrigatórios completos;
- conta possui orientação de uso;
- histórico semelhante aprovado anteriormente.

### Fatores que reduzem confiança

- tipo de documento incerto;
- CNPJ inválido ou sem retorno;
- CNAE ausente;
- descrição muito genérica;
- resposta baseada apenas em conhecimento geral;
- conflito de regras;
- conta sem orientação de uso;
- NCM/CFOP ausentes quando esperados.

## 10. Validação do JSON

Após resposta da IA:

1. validar se é JSON;
2. validar campos obrigatórios;
3. validar se contas existem;
4. validar se contas aceitam lançamento;
5. validar se valor é maior que zero;
6. validar se confiança está entre 0 e 100;
7. validar se status é permitido.

Se falhar, executar no máximo uma tentativa de correção do JSON. Se continuar inválido, enviar para revisão manual.
