# 09 — Instruções para Antigravity

## Objetivo

Usar este documento como prompt mestre para iniciar a implementação da aplicação em Streamlit.

## Premissas

- O usuário final não é desenvolvedor.
- Priorizar simplicidade operacional.
- Gerar código modular, legível e com validações.
- Não criar arquitetura exagerada.
- Não expor senhas, tokens ou chaves no código.
- Usar `.env` para configurações.
- Usar SQLite no MVP.
- Usar Streamlit para interface.

## Instrução mestre

```text
Você é um agente de desenvolvimento Python/Streamlit. Implemente uma aplicação chamada "Classificador Contábil com IA" seguindo estritamente os documentos markdown da pasta de arquitetura.

Não implemente tudo em um único arquivo.
Crie a estrutura de pastas especificada.
Implemente em etapas.
Após cada etapa, garanta que a aplicação execute com `streamlit run app.py`.

Prioridades:
1. estrutura do projeto;
2. banco SQLite;
3. login admin;
4. cadastros base;
5. importação do plano de contas;
6. cadastro de tipos de documento;
7. regras/orientações;
8. integração BrasilAPI com cache;
9. motor LLM com provider isolado;
10. upload e processamento;
11. aprovação de lançamento;
12. exportação CSV;
13. histórico/auditoria;
14. testes mínimos.
```

## Etapa 1 — Criar estrutura base

Criar:

```text
app.py
requirements.txt
.env.example
src/
data/
tests/
```

Critério de aceite:

```text
streamlit run app.py
```

deve abrir uma tela inicial.

## Etapa 2 — Banco e schema

Criar:

```text
src/db/connection.py
src/db/init_db.py
src/db/schema.sql
```

Implementar criação das tabelas descritas em `03_MODELO_DE_DADOS.md`.

Critério de aceite:

- banco `data/app.sqlite3` criado;
- tabelas criadas;
- execução repetida não quebra.

## Etapa 3 — Login admin

Criar:

```text
src/auth/password_utils.py
src/auth/auth_service.py
src/auth/session.py
src/ui/components/login_form.py
```

Regras:

- criar admin inicial se não existir;
- usuário padrão local: `admin`;
- senha padrão local: variável `ADMIN_INITIAL_PASSWORD`;
- fallback local permitido: `admin`, somente em ambiente local;
- salvar hash, nunca senha pura.

Critério de aceite:

- sem login, usuário não acessa menu;
- login correto libera aplicação.

## Etapa 4 — Cadastros base

Criar telas:

```text
src/ui/pages/page_cadastros_base.py
src/ui/pages/page_tipos_documento.py
```

Implementar:

- empresas do escritório;
- clientes;
- tipos de documento;
- campos por tipo;
- prompts por tipo.

Critério de aceite:

- cadastrar, listar, editar e inativar registros.

## Etapa 5 — Plano de contas

Criar:

```text
src/services/chart_account_importer.py
src/repositories/chart_account_repository.py
src/ui/pages/page_plano_contas.py
```

Regras de importação:

- aceitar `.xls` e `.xlsx`;
- detectar linhas válidas por código de classificação;
- `T = S` significa conta sintética;
- conta sintética não aceita lançamento;
- conta analítica aceita lançamento;
- importar orientação de uso em branco;
- ignorar rodapés e linhas sem classificação válida.

Critério de aceite:

- importar o arquivo `Plano de Contas - Contabilidade.xls`;
- mostrar resumo: contas importadas, sintéticas e analíticas;
- permitir editar orientação de uso.

## Etapa 6 — Regras e orientações

Criar:

```text
src/services/rule_engine.py
src/repositories/rule_repository.py
src/ui/pages/page_regras.py
```

Critério de aceite:

- cadastrar regra;
- filtrar regras aplicáveis por cliente, fornecedor, tipo, CNAE e texto;
- respeitar prioridade.

## Etapa 7 — BrasilAPI

Criar:

```text
src/integrations/brasilapi_client.py
src/services/cnpj_service.py
```

Regras:

- normalizar CNPJ;
- consultar cache antes da API;
- timeout 5 segundos;
- 1 retry;
- salvar cache;
- se falhar, retornar alerta sem quebrar o fluxo.

Critério de aceite:

- CNPJ válido retorna dados;
- falha simulada retorna alerta controlado.

## Etapa 8 — LLM Provider

Criar:

```text
src/integrations/llm_provider.py
src/integrations/gemini_provider.py
src/services/llm_service.py
```

Regras:

- usar variável `GEMINI_API_KEY`;
- validar JSON;
- não espalhar dependência Gemini pelo projeto;
- retornar erro amigável quando chave ausente.

Critério de aceite:

- provider pode ser substituído;
- resposta JSON validada.

## Etapa 9 — Processamento de documento

Criar:

```text
src/services/document_diagnosis_service.py
src/services/extraction_service.py
src/services/classification_service.py
src/services/accounting_engine.py
src/services/document_processor.py
src/ui/pages/page_upload_processamento.py
```

Critério de aceite:

- upload salva arquivo;
- diagnóstico retorna tipo;
- extração retorna campos;
- classificação retorna lançamento completo;
- usuário consegue aprovar, editar ou rejeitar.

## Etapa 10 — Exportação

Criar:

```text
src/services/export_service.py
src/ui/pages/page_layout_exportacao.py
```

Critério de aceite:

- cadastrar layout;
- gerar CSV com `;`;
- permitir download;
- bloquear lançamento não aprovado.

## Regras de qualidade para o agente

- Não inventar campos fora da especificação sem justificar.
- Validar entrada do usuário.
- Tratar exceções.
- Mostrar mensagens amigáveis no Streamlit.
- Criar funções pequenas.
- Não criar arquivos enormes.
- Não hardcodar chaves de API.
- Criar testes para importador, CNPJ, regras e exportação.
- Ao gerar código, explicar como executar.

## Comando esperado

```bash
streamlit run app.py
```

## Resultado esperado ao fim do MVP

O usuário deve conseguir:

1. logar como admin;
2. cadastrar cliente;
3. importar plano de contas;
4. editar orientação de uso de uma conta;
5. cadastrar tipo de documento;
6. cadastrar regra;
7. enviar documento;
8. receber lançamento sugerido;
9. aprovar lançamento;
10. exportar CSV.
