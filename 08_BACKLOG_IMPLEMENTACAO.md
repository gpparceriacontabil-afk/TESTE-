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
