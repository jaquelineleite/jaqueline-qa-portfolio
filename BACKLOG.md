# Backlog mestre — evolução do portfólio QA/IA

Fonte: planejamento consolidado P0–P3 recuperado dos prints da conversa sobre a vaga CI&T de Analista de Automação e IA Sênior. Os IDs são de planejamento, não números de PR. Preservar os 24 itens e suas prioridades. Revisão GitHub: 04/12/2026.

## Estado da revisão

8 itens com merge confirmado (7 P2 e P0-01); P0-02 aberto com CI aprovado; 15 demais itens em reconciliação. Isso não significa que os 15 precisem de PR novo: auditar código, branches e evidências antes de implementar. Integrações reais e benchmarks reais são validações distintas dos mocks e do merge.

## AI Quality Engineering Lab (11 itens)

[Repositório](https://github.com/jaquelineleite/ai-quality-engineering-lab). Foco: IA aplicada à engenharia de qualidade, não automação genérica de processos de TI.

| ID | Escopo original | Estado / evidência |
|---|---|---|
| P0-05 | Agente inteligente com Tool Calling e orquestração MCP | Revisar: seis ferramentas MCP existentes; verificar encadeamento autônomo controlado |
| P0-06 | Guardrails, validação estruturada e Human-in-the-Loop | Revisar: sugestões sem alteração automática; verificar aprovação efetiva e schemas |
| P0-07 | Sanitização de logs, dados sensíveis e tratamento seguro de exceções | Revisar cobertura; P2-04 remove corpos de erro HTTP, não comprova sanitização integral |
| P1-03 | Integração com Claude API | Revisar; integração nativa e validação autorizada |
| P1-04 | Integração com Gemini | Revisar; integração nativa e validação autorizada |
| P1-05 | Integração com Vertex AI, autenticação GCP e IAM | Revisar; credenciais e menor privilégio |
| P2-01 | Comparação entre provedores LLM utilizando o Golden Dataset existente | Merge [#2](https://github.com/jaquelineleite/ai-quality-engineering-lab/pull/2); benchmark real pendente |
| P2-02 | Métricas de consumo de tokens, custo e latência | Merge [#4](https://github.com/jaquelineleite/ai-quality-engineering-lab/pull/4); evidência local informada: 6 unitários, 9 Playwright, auditoria zero; benchmark real pendente |
| P2-03 | Testes de prompt injection e resistência a instruções maliciosas | Merge [#5](https://github.com/jaquelineleite/ai-quality-engineering-lab/pull/5) |
| P2-04 | Estratégia de fallback entre provedores LLM | Merge [#6](https://github.com/jaquelineleite/ai-quality-engineering-lab/pull/6); modelos no mesmo endpoint, não integração nativa multiprovedor |
| P3-01 | Architecture Decision Records das integrações de IA | Revisar ADRs existentes; registrar decisões reais |

P2-01: reutilizar dataset, mesmos prompts/parâmetros/critérios, isolar falhas por modelo, relatório JSON, mocks determinísticos, preservar comando original e gate de 80%, sem credenciais, separar resultados reais e simulados. PRs extras #1 (zero flaky) e #3 (Security Gate) não substituem itens originais.

## Data Quality & ETL Engineering (10 itens)

[Repositório](https://github.com/jaquelineleite/qa-data-quality-etl-engineering). Foco primário: testes e qualidade de dados. Foco complementar: automação do processo operacional de incidentes originados pela auditoria ETL. Distinguir testes que validam o processo do processo automatizado em si.

| ID | Escopo original | Estado / evidência |
|---|---|---|
| P0-01 | Mapeamento Lean — AS-IS, TO-BE e identificação de desperdícios | Merge [#4](https://github.com/jaquelineleite/qa-data-quality-etl-engineering/pull/4); CI #27 aprovado; TO-BE proposto, ganhos não medidos |
| P0-02 | Automação do gerenciamento de incidentes com Python | PR [#5](https://github.com/jaquelineleite/qa-data-quality-etl-engineering/pull/5) aberto; [CI #29 aprovado](https://github.com/jaquelineleite/qa-data-quality-etl-engineering/actions/runs/47388806423); aguarda autorização de merge; revisão por digest não autentica revisor |
| P0-03 | Recebimento e processamento de incidentes por webhooks | Revisar entrada, validação e encaminhamento |
| P0-04 | Métricas de eficiência operacional e testes do novo fluxo | Revisar; métricas de qualidade de dados não equivalem a eficiência operacional |
| P1-01 | Orquestração de incidentes com n8n | Revisar; depende do fluxo de incidentes |
| P1-02 | Integração REST com Jira para abertura e atualização de chamados | Revisar; matriz de rastreabilidade não é integração real |
| P2-05 | Integração com ServiceNow em ambiente de desenvolvimento | Merge [#1](https://github.com/jaquelineleite/qa-data-quality-etl-engineering/pull/1); instância real não validada |
| P2-06 | Geração inteligente de documentação de incidentes | [#2](https://github.com/jaquelineleite/qa-data-quality-etl-engineering/pull/2) incorporado à main, CI success [47233402225](https://github.com/jaquelineleite/qa-data-quality-etl-engineering/actions/runs/47233402225); classificador simulado não comprova LLM real |
| P2-07 | Política de retry e backoff aplicada às integrações externas | Merge [#3](https://github.com/jaquelineleite/qa-data-quality-etl-engineering/pull/3), CI [#25](https://github.com/jaquelineleite/qa-data-quality-etl-engineering/actions/runs/47299430586) aprovado; retry GET apenas, sem retry POST; instância real pendente |
| P3-02 | Runbook operacional e procedimentos de recuperação de incidentes | Revisar após fluxo operacional |

## Banking App Mock Compose (2 itens)

[Repositório](https://github.com/jaquelineleite/Banking-App-Mock-Compose). Foco: QA financeiro, mobile, API, mensageria e segurança. App Android é fork; contribuição própria é QA e laboratório independente de API, não autoria do app original.

| ID | Escopo original | Estado |
|---|---|---|
| P0-08 | OAuth 2.0 com provedor de identidade e controle de escopos | Revisar; autenticação por token não comprova OAuth |
| P3-03 | Documentação de ameaças e controles de segurança complementares | Revisar documentação OWASP existente antes de ampliar |

## QA Portfolio (1 item)

| ID | Escopo original | Estado |
|---|---|---|
| P3-04 | Matriz centralizada de competências e evidências técnicas dos repositórios | Em preparação neste PR documental; evidências adicionais precisam de auditoria |

## Ordem e regras

Etapa P2 incorporada à main; reconciliar P0, P1 e P3 por prioridade e dependências. P0 = obrigatórios; P1 = diferenciais; P2 = maturidade; P3 = governança. Não refazer FastAPI, REST, idempotência, contratos, secrets, Security Gate, MCP, Golden Dataset, prompts, testes integrados, métricas de qualidade, CI/CD, PostgreSQL, Kafka ou frameworks já existentes. Estimativa histórica: 71–112h (P0 26–41h; P1 17–28h; P2 21–32h; P3 7–11h), não estimativa restante.
