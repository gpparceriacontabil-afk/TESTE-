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
