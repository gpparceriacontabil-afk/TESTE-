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
