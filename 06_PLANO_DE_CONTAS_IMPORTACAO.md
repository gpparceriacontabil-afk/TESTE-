# 06 — Plano de Contas e Importação

## 1. Arquivo analisado

Arquivo usado como modelo: `Plano de Contas - Contabilidade.xls`.

A planilha possui uma aba chamada `Contas`.

## 2. Estrutura identificada

Foram identificadas 4953 linhas válidas de plano de contas.

| Tipo | Quantidade |
|---|---:|
| Contas sintéticas | 197 |
| Contas analíticas | 4756 |

## 3. Grupos principais

| Código | Nome | Total | Sintéticas | Analíticas |
|---|---|---:|---:|---:|
| 1 | ATIVO | 338 | 69 | 269 |
| 2 | PASSIVO | 4108 | 53 | 4055 |
| 3 | CONTAS DE RESULTADO - RECEITAS | 71 | 23 | 48 |
| 4 | CONTAS DE RESULTADOS - CUSTOS E DESPESAS | 430 | 48 | 382 |
| 5 | CONTAS DE APURAÇÃO | 6 | 4 | 2 |
## 4. Colunas conceituais do arquivo

A estrutura visual do arquivo usa indentação por colunas. A importação não deve depender rigidamente da posição exata da coluna, mas deve detectar os seguintes conceitos:

| Conceito | Descrição |
|---|---|
| Código interno | Sequencial interno da planilha. |
| T | Indicador de conta sintética; `S` indica sintética. |
| Classificação | Código contábil hierárquico, ex: `1.1.1.02.000001`. |
| Nome | Nome da conta. Pode aparecer em colunas diferentes por causa da indentação. |
| Grau | Nível hierárquico da conta. |

## 5. Regra de importação

A importação deve:

1. localizar a aba `Contas`;
2. ignorar linhas antes do cabeçalho;
3. importar apenas linhas cuja classificação tenha formato de código contábil;
4. identificar `T = S` como conta sintética;
5. considerar contas sem `S` como analíticas;
6. marcar como lançável somente conta analítica;
7. calcular o código pai pela classificação;
8. ignorar rodapés, assinaturas e linhas sem classificação válida;
9. criar orientação de uso em branco quando não existir;
10. permitir edição posterior da orientação de uso.

## 6. Regra para código pai

Exemplo:

```text
Conta: 1.1.1.02.000001
Pai:   1.1.1.02
```

Exemplo:

```text
Conta: 4.2.2.04.000001
Pai:   4.2.2.04
```

## 7. Exemplo de registro importado

```json
{
  "internal_code": "8",
  "classification_code": "1.1.1.02.000001",
  "name": "BANCO DO BRASIL",
  "level": 5,
  "is_synthetic": false,
  "accepts_entry": true,
  "parent_code": "1.1.1.02",
  "usage_guidance": "",
  "keywords_json": [],
  "is_active": true
}
```

## 8. Enriquecimento posterior da conta

Após importação, o usuário poderá cadastrar:

- orientação de uso;
- palavras-chave;
- tipo de documento aplicável;
- CNAE aplicável;
- regime aplicável;
- conta de contrapartida padrão;
- observações.

## 9. Conta sintética versus analítica

### Conta sintética

- serve para agrupamento;
- não pode receber lançamento;
- pode ajudar a IA a entender contexto.

### Conta analítica

- pode receber lançamento;
- deve ser usada como conta débito ou crédito;
- deve ter orientação de uso sempre que possível.

## 10. Validações obrigatórias

Antes de aprovar lançamento:

- conta débito existe;
- conta crédito existe;
- ambas são analíticas;
- ambas estão ativas;
- ambas aceitam lançamento;
- valor é maior que zero.

## 11. Importador recomendado

Criar serviço:

```text
src/services/chart_account_importer.py
```

Responsabilidade:

- ler `.xls` e `.xlsx`;
- normalizar colunas;
- validar classificação;
- montar hierarquia;
- gravar no banco;
- retornar resumo da importação.

## 12. Resumo esperado após importação

```json
{
  "arquivo": "Plano de Contas - Contabilidade.xls",
  "contas_importadas": 4953,
  "contas_sinteticas": 197,
  "contas_analiticas": 4756,
  "linhas_ignoradas": 1,
  "alertas": []
}
```

## 13. Observação para a IA

Ao enviar contas candidatas para a IA, priorizar contas analíticas. Contas sintéticas podem aparecer apenas como contexto hierárquico, nunca como conta final do lançamento.
