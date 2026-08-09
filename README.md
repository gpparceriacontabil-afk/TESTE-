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
