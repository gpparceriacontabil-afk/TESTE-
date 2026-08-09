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
