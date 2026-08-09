# 05 — Integração BrasilAPI

## 1. Objetivo

Consultar dados cadastrais do CNPJ para enriquecer a classificação contábil.

A integração deve buscar:

- razão social;
- nome fantasia;
- situação cadastral;
- CNAE principal;
- CNAEs secundários;
- UF;
- município;
- porte;
- opção pelo Simples Nacional;
- opção pelo MEI.

## 2. Endpoint externo principal

```text
GET https://brasilapi.com.br/api/cnpj/v1/{cnpj}
```

## 3. Contrato interno recomendado

No MVP Streamlit, não é obrigatório criar API HTTP. O contrato deve existir como serviço interno:

```python
CnpjService.get_cnpj(cnpj: str) -> CnpjLookupResult
```

Se no futuro houver backend FastAPI, esse mesmo contrato pode virar:

```text
GET /api/cnpj/{cnpj}
```

## 4. Campos esperados da BrasilAPI

```json
{
  "cnpj": "19131243000197",
  "razao_social": "EMPRESA EXEMPLO LTDA",
  "nome_fantasia": "EXEMPLO DIGITAL",
  "descricao_situacao_cadastral": "ATIVA",
  "cnae_fiscal": "6201501",
  "cnae_fiscal_descricao": "Desenvolvimento de programas de computador sob encomenda",
  "cnaes_secundarios": [],
  "uf": "MG",
  "municipio": "UBERLANDIA",
  "porte": "DEMAIS",
  "opcao_pelo_simples": true,
  "data_opcao_pelo_simples": "2020-01-01",
  "data_exclusao_do_simples": null,
  "opcao_pelo_mei": false,
  "data_opcao_pelo_mei": null,
  "data_exclusao_do_mei": null
}
```

## 5. Estratégia de timeout

- Timeout por chamada: 5 segundos.
- Retry: 1 nova tentativa curta para erro transitório.
- Intervalo entre tentativas: 1 segundo.

## 6. Quando usar cache

Sempre consultar cache antes da API.

Fluxo:

```text
1. Normalizar CNPJ
2. Verificar cache válido
3. Se cache válido, retornar cache
4. Se cache vencido, tentar API
5. Se API falhar e houver cache vencido, usar cache vencido com alerta
6. Se não houver cache, retornar falha controlada
```

## 7. Validade do cache

- Dados cadastrais: 30 dias.
- Simples/MEI: revisar a cada 7 dias quando influenciar classificação sensível.
- Se a API estiver fora e houver cache vencido, pode usar o cache, mas a classificação deve indicar alerta e reduzir confiança.

## 8. Quando acionar fallback

Fallback deve ser acionado quando ocorrer:

- timeout;
- HTTP 429;
- HTTP 403;
- HTTP 5xx;
- JSON inválido;
- CNPJ não encontrado;
- resposta sem CNAE.

## 9. Estratégia de fallback

No MVP, implementar a estrutura de adaptador, mas ativar inicialmente somente BrasilAPI.

Estrutura sugerida:

```text
CnpjService
  ├── BrasilApiClient
  ├── CnpjWsClient       [futuro]
  ├── ReceitaWsClient    [futuro]
  └── MinhaReceitaClient [futuro]
```

## 10. Se a API cair

Se houver cache:

- usar cache;
- marcar `source = CACHE`;
- registrar alerta;
- reduzir confiança.

Se não houver cache:

- seguir sem dados de CNPJ;
- marcar `cnpj_lookup_status = FAILED`;
- exigir revisão humana;
- reduzir confiança.

## 11. Se CNPJ não retornar CNAE

- prosseguir com dados disponíveis;
- registrar alerta `CNAE_NAO_ENCONTRADO`;
- reduzir confiança;
- informar na justificativa.

## 12. Influência de Simples/MEI

Simples Nacional e MEI devem entrar no contexto da IA porque influenciam a interpretação contábil/fiscal de determinadas situações.

A IA deve receber:

```json
{
  "opcao_pelo_simples": true,
  "opcao_pelo_mei": false,
  "data_opcao_pelo_simples": "2020-01-01",
  "data_exclusao_do_simples": null
}
```

## 13. Tratamento de erros

| Erro | Ação |
|---|---|
| CNPJ inválido | Não consultar API; retornar erro controlado. |
| Timeout | Retry uma vez; depois cache/falha controlada. |
| HTTP 429 | Não insistir; usar cache/fallback. |
| HTTP 403 | Usar cache/fallback e registrar alerta. |
| HTTP 5xx | Retry; depois cache/fallback. |
| JSON inválido | Tratar como falha de integração. |
| Sem CNAE | Prosseguir com baixa confiança. |

## 14. Logs

Registrar:

- CNPJ consultado;
- origem: API ou cache;
- status;
- tempo de resposta;
- erro técnico, se houver.

Não registrar chaves, senhas ou dados sensíveis desnecessários.
