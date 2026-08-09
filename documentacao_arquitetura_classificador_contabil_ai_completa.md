# Documentação de Arquitetura — Classificador Contábil com IA

Esta pasta contém a documentação base para iniciar a implementação no IDE agentic Antigravity.

## Objetivo

Desenvolver uma aplicação em Streamlit para apoiar o escritório contábil na geração de lançamentos contábeis completos a partir de documentos diversos, usando IA, plano de contas enriquecido, regras/orientações e integração com dados cadastrais de CNPJ.

## Decisões principais

- Interface inicial: Streamlit.
- Banco inicial: SQLite local.
- Autenticação inicial: login simples com usuário admin.
- Motor IA: arquitetura por adaptador, com Gemini como provedor inicial sugerido.
- Entrada: documentos de diferentes tipos, diagnosticados pela IA.
- Saída: lançamento contábil completo, justificativa, evidências e nível de confiança.
- Exportação: CSV configurável, padrão com separador ponto e vírgula.
- Plano de contas: usar o arquivo `Plano de Contas - Contabilidade.xls` como modelo inicial.

## Documentos

1. `00_RESUMO_EXECUTIVO.md` — visão geral do produto e escopo.
2. `01_ESPECIFICACAO_FUNCIONAL.md` — requisitos, regras de negócio e fluxos.
3. `02_ARQUITETURA_TECNICA.md` — arquitetura Streamlit, módulos e estrutura de pastas.
4. `03_MODELO_DE_DADOS.md` — entidades, tabelas e relacionamentos.
5. `04_MOTOR_IA_PROMPTS.md` — arquitetura do motor LLM, prompts e schemas JSON.
6. `05_INTEGRACOES_BRASILAPI.md` — integração CNPJ, cache, timeout e fallback.
7. `06_PLANO_DE_CONTAS_IMPORTACAO.md` — modelo do plano de contas e estratégia de importação.
8. `07_TELAS_E_FLUXOS.md` — telas do sistema e navegação.
9. `08_BACKLOG_IMPLEMENTACAO.md` — fases, épicos e tarefas para execução.
10. `09_INSTRUCOES_ANTIGRAVITY.md` — instruções detalhadas para o IDE agentic gerar o código.
11. `10_TESTES_VALIDACAO.md` — plano de testes, critérios de aceite e homologação.
12. `11_DECISOES_TECNICAS.md` — registro das decisões arquiteturais.

## Estado do projeto

Estado atual: especificação funcional e arquitetura técnica inicial.

Próximo estado recomendado: implementação incremental do MVP em Streamlit.

## Observação importante

A IA deve sugerir classificações, mas a validação humana permanece obrigatória quando houver baixa confiança, falta de evidência, conflito de regras ou ausência de dados fiscais/cadastrais.


---

# 00 — Resumo Executivo

## 1. Nome provisório

Classificador Contábil com IA.

## 2. Dor principal

O escritório contábil recebe lançamentos originados de ERPs de clientes com classificações contábeis incorretas ou incompletas. Isso gera retrabalho de conferência, reclassificação manual, inconsistência entre clientes e risco de erro contábil.

## 3. Objetivo do produto

Criar uma aplicação capaz de:

1. receber documentos contábeis/fiscais/financeiros;
2. identificar o tipo de documento usando IA;
3. aplicar orientações específicas cadastradas para aquele tipo de documento;
4. extrair os dados principais;
5. consultar dados de CNPJ/CNAE/Simples Nacional/MEI quando houver CNPJ;
6. cruzar os dados com o plano de contas e regras/orientações cadastradas;
7. gerar um lançamento contábil completo;
8. apresentar justificativa e evidências para validação humana;
9. permitir aprovação, edição, rejeição e transformação da correção em regra;
10. exportar lançamentos em CSV conforme layout configurável.

## 4. Escopo do MVP

O MVP deve nascer genérico por tipo de documento, mas a implementação deve ser incremental.

### Tipos de documento iniciais recomendados

| Código | Tipo | Observação |
|---|---|---|
| XML_NFE | XML de NF-e | Melhor estrutura inicial para validação do motor. |
| EXTRATO_BANCARIO | Extrato bancário | Pode iniciar com CSV/XLSX/texto; PDF escaneado fica fora do MVP. |
| BOLETO | Boleto | Inicialmente com extração textual ou campos manuais complementares. |
| RELATORIO_BAIXA_TITULOS | Relatório de baixa de títulos | Priorizar CSV/XLSX. |
| OUTRO | Documento não classificado | Sempre exigir revisão humana. |

## 5. Fora do escopo do MVP

- OCR avançado para documentos escaneados.
- Integração direta com ERP contábil via API.
- Múltiplos perfis de permissão.
- Treinamento/fine-tuning de modelo.
- Classificação 100% automática sem validação.
- Apuração fiscal completa.
- Controle societário ou fiscal além dos dados usados como contexto da classificação.

## 6. Usuários

| Usuário | Descrição |
|---|---|
| Admin | Usuário inicial único para cadastrar regras, plano de contas, tipos de documento, processar documentos e exportar lançamentos. |
| Contador/Analista | Na primeira versão, usa o mesmo perfil Admin. Perfis separados ficam para evolução. |

## 7. Entidades operacionais principais

- Empresas do escritório.
- Clientes.
- Usuários.
- Tipos de documento.
- Campos esperados por tipo de documento.
- Prompts/orientações por tipo de documento.
- Plano de contas enriquecido.
- Regras e exceções.
- Documentos processados.
- Dados extraídos.
- Cache de CNPJ.
- Lançamentos contábeis.
- Layouts de exportação.
- Auditoria.

## 8. Resultado esperado do processamento

A aplicação deve retornar:

- tipo de documento identificado;
- dados extraídos;
- dados enriquecidos;
- lançamento contábil completo;
- conta débito;
- conta crédito;
- valor;
- histórico;
- centro de custo, quando houver;
- justificativa;
- evidências;
- nível de confiança;
- status de revisão/exportação.

## 9. Regra central de qualidade

A IA não deve ser tratada como fonte única da verdade. Ela deve operar com:

- prompts específicos;
- plano de contas enriquecido;
- regras/orientações cadastradas;
- evidências extraídas;
- justificativa auditável;
- validação humana;
- bloqueio de exportação em baixa confiança.

## 10. Marco de sucesso do MVP

O MVP será considerado útil quando o usuário conseguir:

1. fazer login;
2. importar o plano de contas;
3. cadastrar orientação de uso de contas;
4. cadastrar ao menos 3 tipos de documento;
5. enviar documento;
6. visualizar dados extraídos;
7. visualizar lançamento sugerido;
8. aprovar ou editar o lançamento;
9. exportar CSV com separador ponto e vírgula;
10. consultar histórico e justificativa da IA.


---

# 01 — Especificação Funcional

## 1. Visão geral do fluxo

```text
Documento enviado
  ↓
Diagnóstico do tipo de documento por IA
  ↓
Carregamento do cadastro do tipo de documento
  ↓
Extração dos campos esperados
  ↓
Enriquecimento com CNPJ/CNAE/Simples/MEI quando aplicável
  ↓
Consulta ao plano de contas enriquecido
  ↓
Consulta às regras/orientações
  ↓
Geração do lançamento contábil completo
  ↓
Cálculo/validação do nível de confiança
  ↓
Revisão humana
  ↓
Aprovação, edição ou rejeição
  ↓
Geração de regra a partir da correção, quando solicitado
  ↓
Exportação CSV conforme layout
```

## 2. Requisitos funcionais

| Código | Requisito |
|---|---|
| RF01 | O sistema deve permitir login simples com usuário e senha. |
| RF02 | O sistema deve criar um usuário inicial admin. |
| RF03 | O sistema deve permitir cadastro de empresas do escritório. |
| RF04 | O sistema deve permitir cadastro de clientes. |
| RF05 | O sistema deve permitir upload de documentos. |
| RF06 | O sistema deve diagnosticar o tipo de documento usando IA. |
| RF07 | O sistema deve permitir cadastro de tipos de documento. |
| RF08 | O sistema deve permitir cadastrar campos esperados por tipo de documento. |
| RF09 | O sistema deve permitir cadastrar prompts/orientações por tipo de documento. |
| RF10 | O sistema deve extrair dados principais conforme o tipo identificado. |
| RF11 | O sistema deve consultar CNPJ via BrasilAPI quando houver CNPJ. |
| RF12 | O sistema deve armazenar cache de CNPJ. |
| RF13 | O sistema deve importar plano de contas. |
| RF14 | O sistema deve permitir enriquecimento do plano de contas com orientação de uso. |
| RF15 | O sistema deve permitir cadastrar regras gerais e exceções. |
| RF16 | O sistema deve gerar lançamento contábil completo. |
| RF17 | O sistema deve gerar justificativa e evidências. |
| RF18 | O sistema deve atribuir nível de confiança. |
| RF19 | O sistema deve permitir aprovação, edição ou rejeição do lançamento. |
| RF20 | O sistema deve permitir transformar correções humanas em regras/orientações. |
| RF21 | O sistema deve permitir cadastro de layout de exportação. |
| RF22 | O sistema deve exportar CSV com separador ponto e vírgula. |
| RF23 | O sistema deve manter histórico e auditoria dos processamentos. |

## 3. Requisitos não funcionais

| Código | Requisito |
|---|---|
| RNF01 | A primeira versão deve usar Streamlit como interface. |
| RNF02 | O banco inicial deve ser SQLite local. |
| RNF03 | A IA deve retornar JSON estruturado. |
| RNF04 | A aplicação deve registrar justificativa da classificação. |
| RNF05 | A aplicação deve bloquear exportação quando status for baixa confiança. |
| RNF06 | A aplicação deve tratar falhas da BrasilAPI sem interromper todo o fluxo. |
| RNF07 | A aplicação deve usar variáveis de ambiente para chaves de API. |
| RNF08 | A aplicação não deve salvar senhas em texto puro. |
| RNF09 | Logs não devem conter chaves, senhas ou dados sensíveis desnecessários. |
| RNF10 | O sistema deve ser modular para futura migração parcial para FastAPI/microserviços. |

## 4. Regras de negócio

### RN01 — Diagnóstico do tipo de documento

A IA deve identificar o tipo de documento com base no conteúdo, nome do arquivo, extensão e estrutura textual.

Se a confiança no tipo de documento for baixa, o sistema deve permitir seleção manual do tipo.

### RN02 — Cadastro do tipo de documento

Cada tipo de documento deve conter:

- nome;
- descrição;
- extensões aceitas;
- campos a extrair;
- prompt de diagnóstico;
- prompt de extração;
- prompt de classificação;
- exemplos e orientações;
- status ativo/inativo.

### RN03 — Plano de contas

O plano de contas deve distinguir contas sintéticas de contas analíticas.

Somente contas analíticas devem aceitar lançamento.

### RN04 — Orientação de uso da conta

Cada conta contábil poderá ter uma explicação sucinta de uso. A IA deve usar essa explicação como referência prioritária.

Quando uma conta não possuir orientação de uso, o nível de confiança deve ser reduzido.

### RN05 — Prioridade de regras

A prioridade recomendada é:

1. regra específica por cliente + fornecedor + tipo de documento;
2. regra por cliente;
3. regra por fornecedor/CNPJ;
4. regra por tipo de documento;
5. regra por CNAE/regime;
6. regra por texto;
7. orientação da conta;
8. conhecimento geral contábil da IA;
9. revisão humana.

### RN06 — Simples Nacional/MEI

Quando disponível, a condição de Simples Nacional ou MEI deve influenciar a classificação e constar no contexto da IA.

### RN07 — Justificativa obrigatória

Toda sugestão de lançamento deve trazer justificativa clara, com evidências extraídas do documento, regras aplicadas e motivo da conta sugerida.

### RN08 — Nível de confiança

| Faixa | Status | Ação |
|---:|---|---|
| 90 a 100 | ALTA_CONFIANCA | Pode ser aprovado com menor esforço, mas ainda deve mostrar justificativa. |
| 70 a 89 | REVISAR | Exige validação humana antes da exportação. |
| 0 a 69 | BAIXA_CONFIANCA | Não pode ser exportado sem edição/aprovação humana. |

### RN09 — Correção humana

Quando o usuário editar uma classificação, o sistema deve perguntar se deseja salvar a correção como regra.

A regra não deve ser criada automaticamente sem confirmação.

### RN10 — Exportação

A exportação padrão deve ser CSV com separador `;`.

Somente lançamentos aprovados podem ser exportados.

## 5. Critérios de aceite

### CA01 — Login

Dado que existe usuário admin cadastrado, quando o usuário informar login e senha corretos, então o sistema deve liberar o acesso às telas.

### CA02 — Importação do plano de contas

Dado que o usuário envia o arquivo de plano de contas, quando o sistema processar o arquivo, então deve importar contas sintéticas e analíticas, marcando como lançáveis somente as contas analíticas.

### CA03 — Diagnóstico de documento

Dado que o usuário envia um XML de NF-e, quando o sistema processar o arquivo, então deve identificar o tipo como XML_NFE ou solicitar confirmação manual se houver baixa confiança.

### CA04 — Geração de lançamento

Dado que há documento processado, plano de contas importado e prompts cadastrados, quando o usuário solicitar classificação, então o sistema deve retornar lançamento contábil completo em estrutura JSON.

### CA05 — Justificativa

Dado que a IA sugere uma classificação, quando o resultado for exibido, então deve conter justificativa e evidências utilizadas.

### CA06 — Exportação

Dado que há lançamentos aprovados, quando o usuário gerar CSV, então o sistema deve respeitar o layout cadastrado e usar separador ponto e vírgula.

## 6. Casos de erro

| Situação | Tratamento |
|---|---|
| Arquivo não suportado | Informar erro amigável e pedir outro arquivo. |
| Tipo de documento não identificado | Permitir seleção manual e marcar baixa confiança. |
| CNPJ inválido | Continuar sem enriquecimento e reduzir confiança. |
| BrasilAPI indisponível | Usar cache, se houver; caso contrário seguir com alerta. |
| Plano de contas vazio | Bloquear classificação. |
| Conta sugerida não analítica | Bloquear aprovação e pedir nova conta. |
| Resposta da IA fora do JSON | Tentar correção automática uma vez; se falhar, mostrar erro. |
| Exportação sem lançamento aprovado | Bloquear e informar motivo. |


---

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


---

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


---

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


---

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


---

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


---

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


---

# 08 — Backlog de Implementação

## Fase 0 — Preparação do projeto

| ID | Tarefa | Prioridade | Critério de conclusão |
|---|---|---|---|
| T00.01 | Criar estrutura de pastas | Alta | Pastas e arquivos base criados. |
| T00.02 | Criar ambiente Python | Alta | `requirements.txt` instalado sem erro. |
| T00.03 | Criar `.env.example` | Alta | Variáveis documentadas. |
| T00.04 | Criar app Streamlit mínimo | Alta | `streamlit run app.py` abre a aplicação. |

## Fase 1 — Banco, login e sessão

| ID | Tarefa | Prioridade | Critério de conclusão |
|---|---|---|---|
| T01.01 | Criar schema SQLite | Alta | Banco criado com tabelas principais. |
| T01.02 | Criar usuário admin inicial | Alta | Usuário criado na primeira execução. |
| T01.03 | Implementar hash de senha | Alta | Senha não fica em texto puro. |
| T01.04 | Criar tela de login | Alta | Acesso bloqueado sem login. |
| T01.05 | Criar logout | Média | Sessão encerrada corretamente. |

## Fase 2 — Cadastros base

| ID | Tarefa | Prioridade | Critério de conclusão |
|---|---|---|---|
| T02.01 | CRUD empresas do escritório | Alta | Criar, listar, editar e inativar. |
| T02.02 | CRUD clientes | Alta | Criar, listar, editar e inativar. |
| T02.03 | CRUD tipos de documento | Alta | Campos e prompts cadastráveis. |
| T02.04 | CRUD campos por tipo | Alta | Campos esperados por tipo. |

## Fase 3 — Plano de contas

| ID | Tarefa | Prioridade | Critério de conclusão |
|---|---|---|---|
| T03.01 | Criar importador `.xls/.xlsx` | Alta | Arquivo modelo importado. |
| T03.02 | Normalizar contas | Alta | Sintéticas e analíticas identificadas. |
| T03.03 | Criar tela de plano de contas | Alta | Contas listadas e filtráveis. |
| T03.04 | Editar orientação de uso | Alta | Orientação salva por conta. |
| T03.05 | Validar contas lançáveis | Alta | Sintéticas bloqueadas para lançamento. |

## Fase 4 — Regras e orientações

| ID | Tarefa | Prioridade | Critério de conclusão |
|---|---|---|---|
| T04.01 | CRUD regras | Alta | Regras cadastráveis. |
| T04.02 | Implementar prioridade | Alta | Regra mais específica vence. |
| T04.03 | Buscar regras aplicáveis | Alta | Rule Engine retorna regras relevantes. |
| T04.04 | Criar regra a partir de correção | Média | Usuário confirma criação. |

## Fase 5 — Integração CNPJ

| ID | Tarefa | Prioridade | Critério de conclusão |
|---|---|---|---|
| T05.01 | Criar BrasilApiClient | Alta | Consulta CNPJ com sucesso. |
| T05.02 | Criar CnpjService com cache | Alta | Cache consultado antes da API. |
| T05.03 | Implementar timeout/retry | Alta | Falha externa não quebra fluxo. |
| T05.04 | Registrar alertas | Média | Alertas salvos e exibidos. |

## Fase 6 — Motor IA

| ID | Tarefa | Prioridade | Critério de conclusão |
|---|---|---|---|
| T06.01 | Criar LlmProvider abstrato | Alta | Provider substituível. |
| T06.02 | Criar GeminiProvider | Alta | Chamada usando variável de ambiente. |
| T06.03 | Diagnóstico de documento | Alta | Retorna JSON válido. |
| T06.04 | Extração de campos | Alta | Retorna campos conforme cadastro. |
| T06.05 | Classificação contábil | Alta | Retorna lançamento completo. |
| T06.06 | Validação de JSON | Alta | Respostas inválidas tratadas. |

## Fase 7 — Upload e processamento

| ID | Tarefa | Prioridade | Critério de conclusão |
|---|---|---|---|
| T07.01 | Tela de upload | Alta | Documento salvo. |
| T07.02 | Orquestrador DocumentProcessor | Alta | Pipeline completo executa. |
| T07.03 | Exibir resultado | Alta | Dados, lançamento e justificativa exibidos. |
| T07.04 | Aprovar/editar/rejeitar | Alta | Status atualizado. |
| T07.05 | Auditoria do processamento | Média | Eventos registrados. |

## Fase 8 — Exportação

| ID | Tarefa | Prioridade | Critério de conclusão |
|---|---|---|---|
| T08.01 | CRUD layout de exportação | Alta | Layout criado e editado. |
| T08.02 | Gerar CSV `;` | Alta | Arquivo baixável. |
| T08.03 | Bloquear não aprovados | Alta | Apenas aprovados exportam. |
| T08.04 | Histórico de exportação | Média | Exportação registrada. |

## Fase 9 — Testes e documentação

| ID | Tarefa | Prioridade | Critério de conclusão |
|---|---|---|---|
| T09.01 | Testes do importador | Alta | Plano modelo importado corretamente. |
| T09.02 | Testes do CNPJ Service | Alta | Cache/falha funcionam. |
| T09.03 | Testes do Rule Engine | Alta | Prioridade respeitada. |
| T09.04 | Testes do Export Service | Alta | CSV correto. |
| T09.05 | README de execução | Alta | Usuário não técnico consegue rodar. |


---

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


---

# 10 — Testes e Validação

## 1. Objetivo

Garantir que o MVP seja confiável antes de uso operacional.

## 2. Testes mínimos por módulo

## 2.1 Login

### Cenário 1 — Login correto

Dado que existe usuário admin, quando informar usuário e senha corretos, então a aplicação deve liberar o acesso.

### Cenário 2 — Login incorreto

Dado que existe usuário admin, quando informar senha errada, então a aplicação deve negar acesso.

### Cenário 3 — Senha não salva em texto puro

Dado que o usuário admin foi criado, quando consultar o banco, então não deve existir senha pura armazenada.

## 2.2 Plano de contas

### Cenário 1 — Importar arquivo modelo

Dado o arquivo `Plano de Contas - Contabilidade.xls`, quando importar, então o sistema deve criar contas sintéticas e analíticas.

Resultado esperado aproximado:

- 4953 contas válidas;
- 197 contas sintéticas;
- 4756 contas analíticas.

### Cenário 2 — Conta sintética bloqueada

Dado uma conta sintética, quando tentar usá-la em lançamento, então o sistema deve bloquear.

### Cenário 3 — Conta analítica permitida

Dado uma conta analítica ativa, quando usá-la em lançamento, então o sistema deve permitir.

## 2.3 Tipos de documento

### Cenário 1 — Cadastro de tipo

Dado usuário autenticado, quando cadastrar tipo XML_NFE, então o tipo deve ficar disponível para processamento.

### Cenário 2 — Campo obrigatório

Dado tipo de documento com campo obrigatório, quando a extração não retornar esse campo, então o sistema deve gerar alerta.

## 2.4 BrasilAPI

### Cenário 1 — CNPJ válido

Dado CNPJ válido, quando consultar, então retornar dados cadastrais e salvar cache.

### Cenário 2 — API indisponível com cache

Dado CNPJ com cache, quando API falhar, então usar cache e registrar alerta.

### Cenário 3 — API indisponível sem cache

Dado CNPJ sem cache, quando API falhar, então seguir sem dados e reduzir confiança.

## 2.5 Rule Engine

### Cenário 1 — Regra específica vence

Dado uma regra geral e uma exceção por cliente/fornecedor, quando ambas forem aplicáveis, então a exceção deve vencer.

### Cenário 2 — Regra inativa ignorada

Dado uma regra inativa, quando buscar regras aplicáveis, então ela não deve ser considerada.

## 2.6 Motor IA

### Cenário 1 — JSON válido

Dado resposta da IA em JSON válido, quando validar, então o sistema deve aceitar.

### Cenário 2 — JSON inválido

Dado resposta inválida, quando validar, então o sistema deve tentar corrigir uma vez e, se falhar, exigir revisão.

### Cenário 3 — Conta inexistente

Dado resposta com conta inexistente, quando validar lançamento, então bloquear aprovação.

### Cenário 4 — Conta sintética

Dado resposta com conta sintética, quando validar lançamento, então bloquear aprovação.

## 2.7 Lançamento contábil

### Cenário 1 — Lançamento completo

Dado documento com dados suficientes, quando classificar, então gerar data, débito, crédito, valor, histórico, confiança e justificativa.

### Cenário 2 — Baixa confiança

Dado classificação com confiança abaixo de 70, quando tentar exportar, então bloquear.

### Cenário 3 — Edição e aprovação

Dado lançamento sugerido, quando o usuário editar e aprovar, então status deve ser `EDITED_APPROVED`.

## 2.8 Exportação

### Cenário 1 — CSV padrão

Dado lançamento aprovado, quando exportar no layout padrão, então gerar CSV com separador `;`.

### Cenário 2 — Ordenação de campos

Dado layout com ordem configurada, quando exportar, então campos devem seguir essa ordem.

### Cenário 3 — Não aprovado

Dado lançamento não aprovado, quando exportar, então bloquear.

## 3. Checklist de homologação

Antes de considerar MVP pronto:

- [ ] Login funciona.
- [ ] Plano de contas importa.
- [ ] Contas sintéticas são bloqueadas.
- [ ] Orientação de uso pode ser editada.
- [ ] Tipo de documento pode ser cadastrado.
- [ ] Prompt pode ser cadastrado.
- [ ] Regra pode ser cadastrada.
- [ ] CNPJ é consultado e cacheado.
- [ ] Documento pode ser enviado.
- [ ] IA retorna JSON válido.
- [ ] Lançamento é exibido.
- [ ] Justificativa aparece.
- [ ] Baixa confiança bloqueia exportação.
- [ ] Aprovação funciona.
- [ ] CSV é gerado.
- [ ] Histórico fica salvo.

## 4. Dados de teste recomendados

Criar pasta:

```text
data/samples/
```

Com:

- exemplo de XML_NFE;
- exemplo de extrato bancário CSV;
- exemplo de boleto texto/PDF;
- exemplo de relatório de baixa XLSX;
- plano de contas modelo.

## 5. Métrica de qualidade inicial

A cada 50 documentos processados manualmente, medir:

- percentual aprovado sem edição;
- percentual aprovado com edição;
- percentual rejeitado;
- principais motivos de baixa confiança;
- contas sem orientação de uso mais utilizadas;
- fornecedores com maior volume de correções.

Essas métricas devem orientar o enriquecimento das regras.


---

# 11 — Decisões Técnicas

## DT01 — Usar Streamlit no MVP

### Decisão

Usar Streamlit como interface inicial.

### Justificativa

O usuário não é desenvolvedor e precisa de uma aplicação operacional simples, com telas rápidas para upload, cadastros, validação e exportação.

### Impacto

Reduz complexidade inicial e acelera validação do produto.

## DT02 — Usar SQLite no MVP

### Decisão

Usar SQLite local.

### Justificativa

Evita infraestrutura inicial e é suficiente para protótipo e operação controlada.

### Evolução

Migrar para PostgreSQL quando houver múltiplos usuários simultâneos, deploy em servidor ou volume maior.

## DT03 — Monólito modular

### Decisão

Criar aplicação única, mas com serviços e repositórios separados.

### Justificativa

Evita complexidade de microserviços no início, mas preserva caminho de evolução.

## DT04 — IA com adaptador

### Decisão

Criar `LlmProvider` abstrato e `GeminiProvider` como implementação inicial.

### Justificativa

Permite trocar o provedor de IA sem alterar o restante do sistema.

## DT05 — Plano de contas enriquecido

### Decisão

Importar o plano de contas e permitir orientação de uso por conta.

### Justificativa

O plano informa quais contas existem, mas a IA precisa de orientação sobre quando usar cada conta.

## DT06 — Regras não criadas automaticamente

### Decisão

Correções humanas só viram regras após confirmação do usuário.

### Justificativa

Evita que uma correção específica contamine classificações futuras de forma indevida.

## DT07 — BrasilAPI com cache

### Decisão

Consultar BrasilAPI por CNPJ, sempre usando cache local.

### Justificativa

Reduz latência, dependência externa e risco de falha durante classificação.

## DT08 — Exportação apenas de aprovados

### Decisão

Somente lançamentos aprovados podem ser exportados.

### Justificativa

Reduz risco de envio de classificação incorreta para o sistema contábil.

## DT09 — Perfil único no MVP

### Decisão

Criar apenas perfil Admin.

### Justificativa

Simplifica autenticação e permissões na primeira versão.

### Evolução

Criar perfis separados: Admin, Contador, Revisor, Operador.

## DT10 — JSON estruturado obrigatório

### Decisão

Todas as respostas da IA usadas operacionalmente devem ser JSON validável.

### Justificativa

Permite validação, auditoria, exportação e redução de erro.


---

