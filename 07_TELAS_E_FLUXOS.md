# 07 — Telas e Fluxos

## 1. Login

### Objetivo

Permitir acesso simples ao sistema.

### Campos

- usuário;
- senha.

### Regra

Na primeira versão, haverá apenas o perfil Admin.

## 2. Dashboard

### Objetivo

Apresentar visão rápida do uso.

### Indicadores sugeridos

- documentos processados;
- lançamentos pendentes de revisão;
- lançamentos aprovados;
- lançamentos exportados;
- classificações de baixa confiança;
- regras cadastradas;
- contas sem orientação de uso.

## 3. Cadastros base

### Abas

- empresas do escritório;
- clientes;
- usuários.

### Campos mínimos de cliente

- nome;
- CNPJ;
- regime tributário;
- empresa do escritório vinculada;
- ativo/inativo.

## 4. Tipos de documento

### Campos principais

- código;
- nome;
- descrição;
- extensões aceitas;
- prompt de diagnóstico;
- prompt de extração;
- prompt de classificação;
- orientação geral;
- exemplos;
- ativo/inativo.

### Subtela: campos esperados

Para cada campo:

- chave técnica;
- rótulo;
- tipo;
- obrigatório;
- dica de extração;
- uso contábil;
- ordem.

## 5. Plano de contas

### Funções

- importar arquivo `.xls` ou `.xlsx`;
- listar contas;
- filtrar por código, nome, grupo, sintética/analítica;
- editar orientação de uso;
- editar palavras-chave;
- definir tipo de documento aplicável;
- ativar/inativar conta.

## 6. Regras e orientações

### Tipos de regra

- geral;
- exceção;
- por cliente;
- por fornecedor/CNPJ;
- por tipo de documento;
- por CNAE;
- por texto.

### Campos

- nome;
- tipo;
- prioridade;
- escopo;
- conta débito sugerida;
- conta crédito sugerida;
- orientação;
- status.

## 7. Upload e processamento

### Fluxo da tela

1. selecionar cliente;
2. selecionar empresa do escritório;
3. enviar documento;
4. clicar em processar;
5. visualizar tipo identificado;
6. confirmar ou alterar tipo;
7. visualizar dados extraídos;
8. visualizar dados enriquecidos;
9. visualizar lançamento sugerido;
10. visualizar justificativa;
11. aprovar, editar ou rejeitar;
12. opcionalmente criar regra a partir da correção.

### Resultado exibido

- tipo de documento;
- confiança no tipo;
- campos extraídos;
- CNPJ/CNAE/Simples/MEI;
- conta débito;
- conta crédito;
- valor;
- histórico;
- confiança da classificação;
- justificativa;
- evidências;
- alertas.

## 8. Layout de exportação

### Funções

- criar layout;
- definir separador;
- incluir ou não cabeçalho;
- definir codificação;
- definir formato de data;
- ordenar campos;
- escolher campos de origem.

### Layout padrão

| Ordem | Campo origem | Nome no CSV |
|---:|---|---|
| 1 | entry_date | Data |
| 2 | debit_account_code | Conta Debito |
| 3 | credit_account_code | Conta Credito |
| 4 | amount | Valor |
| 5 | history | Historico |
| 6 | cost_center | Centro Custo |
| 7 | supplier_cnpj | CNPJ Fornecedor |
| 8 | document_number | Documento |
| 9 | document_type | Tipo Documento |
| 10 | confidence | Confianca IA |
| 11 | justification | Justificativa IA |

## 9. Histórico e auditoria

### Funções

- pesquisar documentos processados;
- visualizar lançamento;
- visualizar resposta da IA;
- visualizar justificativa;
- visualizar usuário que aprovou;
- visualizar exportações;
- rastrear regras aplicadas.

## 10. Fluxo de aprovação

```text
SUGGESTED
  ↓
NEEDS_REVIEW
  ↓
APPROVED ou EDITED_APPROVED
  ↓
EXPORTED
```

Rejeição:

```text
SUGGESTED ou NEEDS_REVIEW
  ↓
REJECTED
```
