# 02 — Arquitetura Técnica

## 1. Estratégia arquitetural

A primeira versão será um monólito modular em Streamlit, com separação clara entre interface, serviços, repositórios, modelos e integrações.

A escolha por monólito modular reduz complexidade inicial e permite evolução futura para FastAPI/microserviços sem reescrever a regra de negócio.

## 2. Visão em camadas

```text
Streamlit UI
  ↓
Controllers / Page handlers
  ↓
Services de aplicação
  ↓
Repositórios
  ↓
SQLite
```

Integrações externas:

```text
Services
  ├── LLM Provider Adapter
  └── BrasilAPI Client
```

## 3. Componentes

| Componente | Responsabilidade |
|---|---|
| Auth Service | Login, sessão e senha hash. |
| Document Type Service | Cadastro de tipos de documento, campos e prompts. |
| Document Processor | Orquestra diagnóstico, extração, enriquecimento e classificação. |
| LLM Service | Comunicação com provedor de IA e validação de JSON. |
| CNPJ Service | Consulta BrasilAPI, cache e fallback. |
| Chart Account Service | Importação e manutenção do plano de contas. |
| Rule Engine | Seleção de regras/orientações relevantes. |
| Accounting Engine | Montagem do lançamento contábil completo. |
| Export Service | Geração de CSV conforme layout. |
| Audit Service | Registro de eventos e decisões. |

## 4. Estrutura de pastas recomendada

```text
classificador-contabil-ai/
  app.py
  requirements.txt
  .env.example
  README.md

  data/
    app.sqlite3
    uploads/
    exports/
    samples/

  docs/
    arquitetura/

  src/
    __init__.py

    config/
      settings.py

    auth/
      auth_service.py
      password_utils.py
      session.py

    db/
      connection.py
      init_db.py
      schema.sql

    models/
      user.py
      company.py
      client.py
      document_type.py
      chart_account.py
      rule.py
      document.py
      accounting_entry.py
      export_layout.py
      audit.py

    repositories/
      user_repository.py
      company_repository.py
      client_repository.py
      document_type_repository.py
      chart_account_repository.py
      rule_repository.py
      document_repository.py
      accounting_entry_repository.py
      export_layout_repository.py
      audit_repository.py

    services/
      document_diagnosis_service.py
      extraction_service.py
      classification_service.py
      accounting_engine.py
      cnpj_service.py
      llm_service.py
      rule_engine.py
      chart_account_importer.py
      export_service.py
      audit_service.py

    integrations/
      brasilapi_client.py
      llm_provider.py
      gemini_provider.py

    prompts/
      base_system_prompt.md
      document_diagnosis_prompt.md
      extraction_prompt_template.md
      classification_prompt_template.md

    ui/
      components/
        sidebar.py
        login_form.py
        result_viewer.py
        json_viewer.py
      pages/
        page_login.py
        page_dashboard.py
        page_upload_processamento.py
        page_tipos_documento.py
        page_plano_contas.py
        page_regras.py
        page_layout_exportacao.py
        page_historico.py
        page_cadastros_base.py

    utils/
      file_utils.py
      json_utils.py
      validators.py
      logger.py

  tests/
    test_chart_account_importer.py
    test_cnpj_service.py
    test_rule_engine.py
    test_accounting_engine.py
    test_export_service.py
```

## 5. Fluxo técnico do processamento

```text
1. UI recebe upload
2. file_utils salva arquivo em data/uploads
3. document_diagnosis_service chama LLM para identificar tipo
4. document_type_repository carrega configuração do tipo
5. extraction_service extrai campos conforme prompt e tipo
6. validators valida campos obrigatórios
7. cnpj_service consulta CNPJ, cache e BrasilAPI quando aplicável
8. rule_engine busca regras aplicáveis
9. chart_account_repository busca contas elegíveis
10. classification_service chama LLM com contexto completo
11. accounting_engine valida e normaliza lançamento
12. audit_service registra processamento
13. UI exibe resultado para aprovação/edição
14. export_service gera CSV somente após aprovação
```

## 6. Banco de dados

Banco inicial: SQLite.

Motivos:

- simples para MVP local;
- não exige infraestrutura;
- suficiente para protótipo operacional;
- fácil migração futura para PostgreSQL.

## 7. Dependências recomendadas

```text
streamlit
python-dotenv
pydantic
requests
pandas
openpyxl
xlrd
google-genai
```

Observações:

- `xlrd` será necessário para ler arquivos `.xls`.
- `openpyxl` será útil para `.xlsx`.
- `google-genai` deve ficar encapsulado no `gemini_provider.py`.
- A aplicação não deve depender diretamente do Gemini fora do adaptador LLM.

## 8. Variáveis de ambiente

Criar `.env` local com:

```text
APP_ENV=local
APP_NAME=Classificador Contabil AI
DATABASE_URL=sqlite:///data/app.sqlite3
GEMINI_API_KEY=coloque_sua_chave_aqui
ADMIN_USERNAME=admin
ADMIN_INITIAL_PASSWORD=admin
BRASILAPI_BASE_URL=https://brasilapi.com.br
```

A senha `admin` deve ser usada apenas no ambiente local inicial. Em produção, a senha deve ser alterada e armazenada apenas como hash no banco.

## 9. Login inicial

Na primeira execução, o sistema deve:

1. verificar se existe usuário;
2. se não existir, criar usuário admin;
3. gerar hash da senha inicial;
4. salvar no banco;
5. nunca salvar a senha em texto puro.

## 10. Padrão de serviços

Cada serviço deve receber dados claros e retornar objetos estruturados.

Exemplo conceitual:

```python
resultado = DocumentProcessor.process(
    file_path=file_path,
    cliente_id=cliente_id,
    empresa_escritorio_id=empresa_id
)
```

O retorno deve conter:

- documento;
- tipo identificado;
- dados extraídos;
- dados enriquecidos;
- lançamento sugerido;
- justificativa;
- evidências;
- confiança;
- alertas.

## 11. Estratégia para evolução

Fase futura:

```text
Streamlit UI
  ↓
FastAPI Backend
  ↓
Services
  ↓
Banco PostgreSQL
```

O MVP deve ser escrito de forma modular para que os serviços possam ser reutilizados em FastAPI.
