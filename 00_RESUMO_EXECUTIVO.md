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
