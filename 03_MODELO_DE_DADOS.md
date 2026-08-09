# 03 — Modelo de Dados

## 1. Convenção

- Chaves primárias: `id`.
- Datas: `created_at`, `updated_at`.
- Registros inativados: usar `is_active`.
- JSONs estruturados: armazenar como texto JSON em SQLite.
- Senhas: armazenar somente hash.

## 2. Tabelas principais

## 2.1 users

Usuários do sistema.

| Campo | Tipo | Obrigatório | Observação |
|---|---|---:|---|
| id | integer | Sim | PK |
| username | text | Sim | Único |
| password_hash | text | Sim | Nunca salvar senha pura |
| role | text | Sim | MVP: ADMIN |
| is_active | boolean | Sim | Padrão true |
| created_at | datetime | Sim |  |
| updated_at | datetime | Sim |  |

## 2.2 office_companies

Empresas do escritório contábil.

| Campo | Tipo | Obrigatório |
|---|---|---:|
| id | integer | Sim |
| name | text | Sim |
| cnpj | text | Não |
| is_active | boolean | Sim |
| created_at | datetime | Sim |
| updated_at | datetime | Sim |

## 2.3 clients

Clientes atendidos pelo escritório.

| Campo | Tipo | Obrigatório | Observação |
|---|---|---:|---|
| id | integer | Sim | PK |
| office_company_id | integer | Não | FK |
| name | text | Sim | Nome/razão social |
| cnpj | text | Não | Opcional |
| tax_regime | text | Não | Simples, MEI, Lucro Presumido etc. |
| is_active | boolean | Sim |  |
| created_at | datetime | Sim |  |
| updated_at | datetime | Sim |  |

## 2.4 document_types

Cadastro do tipo de documento.

| Campo | Tipo | Obrigatório | Observação |
|---|---|---:|---|
| id | integer | Sim | PK |
| code | text | Sim | Ex: XML_NFE |
| name | text | Sim | Ex: XML de NF-e |
| description | text | Não |  |
| accepted_extensions_json | text | Sim | Lista JSON |
| diagnosis_prompt | text | Sim | Prompt para identificar tipo |
| extraction_prompt | text | Sim | Prompt de extração |
| classification_prompt | text | Sim | Prompt de classificação |
| general_guidance | text | Não | Orientações do usuário final |
| examples | text | Não | Exemplos de situações |
| is_active | boolean | Sim |  |
| created_at | datetime | Sim |  |
| updated_at | datetime | Sim |  |

## 2.5 document_type_fields

Campos esperados por tipo de documento.

| Campo | Tipo | Obrigatório | Observação |
|---|---|---:|---|
| id | integer | Sim | PK |
| document_type_id | integer | Sim | FK |
| field_key | text | Sim | Ex: cnpj_fornecedor |
| field_label | text | Sim | Ex: CNPJ fornecedor |
| data_type | text | Sim | text, number, date, boolean |
| is_required | boolean | Sim |  |
| extraction_hint | text | Não | Orientação para extrair |
| accounting_use | text | Não | Como esse campo ajuda na classificação |
| order_index | integer | Sim |  |
| is_active | boolean | Sim |  |

## 2.6 chart_accounts

Plano de contas enriquecido.

| Campo | Tipo | Obrigatório | Observação |
|---|---|---:|---|
| id | integer | Sim | PK |
| internal_code | text | Não | Código interno da planilha |
| classification_code | text | Sim | Código contábil |
| name | text | Sim | Nome da conta |
| level | integer | Sim | Grau |
| is_synthetic | boolean | Sim | Conta sintética |
| accepts_entry | boolean | Sim | true somente para analítica |
| parent_code | text | Não | Código da conta pai |
| group_name | text | Não | Ativo, Passivo, Receita etc. |
| nature | text | Não | D, C ou NULL |
| usage_guidance | text | Não | Explicação de uso |
| keywords_json | text | Não | Palavras-chave |
| applicable_document_types_json | text | Não | Tipos aplicáveis |
| applicable_cnaes_json | text | Não | CNAEs aplicáveis |
| applicable_tax_regimes_json | text | Não | Simples, MEI etc. |
| default_counterpart_account_id | integer | Não | FK para conta padrão |
| is_active | boolean | Sim |  |
| created_at | datetime | Sim |  |
| updated_at | datetime | Sim |  |

## 2.7 classification_rules

Regras e exceções.

| Campo | Tipo | Obrigatório | Observação |
|---|---|---:|---|
| id | integer | Sim | PK |
| name | text | Sim | Nome da regra |
| rule_type | text | Sim | GERAL, EXCECAO, CLIENTE, FORNECEDOR, CNAE, TEXTO |
| priority | integer | Sim | Menor número = maior prioridade |
| client_id | integer | Não | FK |
| supplier_cnpj | text | Não | CNPJ fornecedor |
| document_type_id | integer | Não | FK |
| cnae_code | text | Não |  |
| text_pattern | text | Não | Termo/padrão textual |
| debit_account_id | integer | Não | FK |
| credit_account_id | integer | Não | FK |
| history_template | text | Não | Modelo de histórico |
| guidance | text | Sim | Orientação para a IA |
| confidence_boost | integer | Não | Ex: +10 |
| is_active | boolean | Sim |  |
| created_at | datetime | Sim |  |
| updated_at | datetime | Sim |  |

## 2.8 documents

Documentos processados.

| Campo | Tipo | Obrigatório |
|---|---|---:|
| id | integer | Sim |
| client_id | integer | Não |
| office_company_id | integer | Não |
| original_filename | text | Sim |
| stored_path | text | Sim |
| file_hash | text | Sim |
| file_extension | text | Sim |
| detected_document_type_id | integer | Não |
| detection_confidence | integer | Não |
| status | text | Sim |
| created_at | datetime | Sim |
| updated_at | datetime | Sim |

Status sugeridos:

- UPLOADED
- TYPE_DETECTED
- EXTRACTED
- CLASSIFIED
- APPROVED
- REJECTED
- EXPORTED
- ERROR

## 2.9 document_extractions

Dados extraídos.

| Campo | Tipo | Obrigatório |
|---|---|---:|
| id | integer | Sim |
| document_id | integer | Sim |
| extracted_json | text | Sim |
| required_fields_missing_json | text | Não |
| extraction_confidence | integer | Não |
| alerts_json | text | Não |
| created_at | datetime | Sim |

## 2.10 cnpj_cache

Cache de CNPJ.

| Campo | Tipo | Obrigatório |
|---|---|---:|
| id | integer | Sim |
| cnpj | text | Sim |
| razao_social | text | Não |
| nome_fantasia | text | Não |
| descricao_situacao_cadastral | text | Não |
| cnae_fiscal | text | Não |
| cnae_fiscal_descricao | text | Não |
| cnaes_secundarios_json | text | Não |
| municipio | text | Não |
| uf | text | Não |
| porte | text | Não |
| opcao_pelo_simples | boolean | Não |
| data_opcao_pelo_simples | text | Não |
| data_exclusao_do_simples | text | Não |
| opcao_pelo_mei | boolean | Não |
| data_opcao_pelo_mei | text | Não |
| data_exclusao_do_mei | text | Não |
| raw_json | text | Sim |
| source | text | Sim |
| status | text | Sim |
| queried_at | datetime | Sim |
| expires_at | datetime | Sim |

## 2.11 accounting_entries

Lançamento contábil sugerido/aprovado.

| Campo | Tipo | Obrigatório |
|---|---|---:|
| id | integer | Sim |
| document_id | integer | Sim |
| client_id | integer | Não |
| entry_date | date | Sim |
| debit_account_id | integer | Sim |
| credit_account_id | integer | Sim |
| amount | numeric | Sim |
| history | text | Sim |
| cost_center | text | Não |
| confidence | integer | Sim |
| confidence_status | text | Sim |
| justification | text | Sim |
| evidences_json | text | Sim |
| applied_rules_json | text | Não |
| llm_response_json | text | Sim |
| status | text | Sim |
| approved_by_user_id | integer | Não |
| approved_at | datetime | Não |
| created_at | datetime | Sim |
| updated_at | datetime | Sim |

Status do lançamento:

- SUGGESTED
- NEEDS_REVIEW
- APPROVED
- EDITED_APPROVED
- REJECTED
- EXPORTED

## 2.12 export_layouts

Layouts de exportação.

| Campo | Tipo | Obrigatório |
|---|---|---:|
| id | integer | Sim |
| name | text | Sim |
| description | text | Não |
| separator | text | Sim |
| include_header | boolean | Sim |
| encoding | text | Sim |
| date_format | text | Sim |
| decimal_format | text | Sim |
| is_active | boolean | Sim |

## 2.13 export_layout_fields

Campos do layout.

| Campo | Tipo | Obrigatório |
|---|---|---:|
| id | integer | Sim |
| export_layout_id | integer | Sim |
| order_index | integer | Sim |
| source_field | text | Sim |
| output_name | text | Sim |
| is_required | boolean | Sim |
| default_value | text | Não |

## 2.14 audit_events

Auditoria.

| Campo | Tipo | Obrigatório |
|---|---|---:|
| id | integer | Sim |
| user_id | integer | Não |
| entity_type | text | Sim |
| entity_id | integer | Não |
| event_type | text | Sim |
| event_payload_json | text | Não |
| created_at | datetime | Sim |

## 2.15 llm_runs

Registro das chamadas de IA.

| Campo | Tipo | Obrigatório |
|---|---|---:|
| id | integer | Sim |
| document_id | integer | Não |
| run_type | text | Sim |
| provider | text | Sim |
| model_name | text | Não |
| prompt_hash | text | Sim |
| prompt_text | text | Não |
| response_json | text | Não |
| success | boolean | Sim |
| error_message | text | Não |
| created_at | datetime | Sim |

## 3. Relacionamentos principais

```text
office_companies 1:N clients
document_types 1:N document_type_fields
clients 1:N documents
documents 1:1 document_extractions
documents 1:N accounting_entries
chart_accounts 1:N classification_rules
export_layouts 1:N export_layout_fields
documents 1:N llm_runs
users 1:N audit_events
```

## 4. Campos calculados

### chart_accounts.parent_code

Para `1.1.1.02.000001`, o pai é `1.1.1.02`.

### chart_accounts.accepts_entry

```text
accepts_entry = not is_synthetic and classification_code is not empty
```

### accounting_entries.confidence_status

```text
>= 90 => ALTA_CONFIANCA
70-89 => REVISAR
< 70 => BAIXA_CONFIANCA
```
