# SOC Level 1 — Estudos de caso

Aqui registro meus laboratórios educacionais da trilha SOC Level 1 do TryHackMe. Meu foco é documentar evidências, hipóteses, triagem, decisões e limitações, sem confundir exercícios guiados com experiência profissional.

| ID | Estudo de caso | Competências | Modalidade |
| --- | --- | --- | --- |
| 001 | [Security Analyst Intro](case-studies/SOC-L1-001-Security-Analyst-Intro.md) | Priorização, reputação de IP, escalonamento, falso positivo e contenção de acesso SSH | Simulação guiada |
| 003 | [Humans as Attack Vectors](case-studies/SOC-L1-003-Humans-as-Attack-Vectors.md) | Engenharia social, phishing, contenção e políticas de segurança | Simulação guiada e decisões individuais |
| 004 | [Systems as Attack Vectors](case-studies/SOC-L1-004-Systems-as-Attack-Vectors.md) | Vulnerabilidades, configurações inseguras, cadeia de suprimentos e remediação | Simulação guiada e decisões individuais |
| 005 | [SOC L1 Alert Triage](case-studies/SOC-L1-005-Alert-Triage.md) | Priorização, análise contextual, veredito e encerramento | Simulação guiada e revisão conceitual |
| 006 | [SOC L1 Alert Reporting](case-studies/SOC-L1-006-Alert-Reporting.md) | Cinco Ws, phishing, árvore de processos, escalonamento e comunicação | Simulação guiada e interpretação individual |
| 007 | [SOC Workbooks and Lookups](case-studies/SOC-L1-007-Workbooks-and-Lookups.md) | Inventários, diagramas de rede, enriquecimento e construção de workbooks | Simulação guiada e interpretação individual |
| 008 | [SOC Metrics and Objectives](case-studies/SOC-L1-008-Metrics-and-Objectives.md) | Indicadores, SLA, tempos de triagem e melhoria operacional | Estudo conceitual e simulação guiada |
| 009 | [Introduction to EDR](case-studies/SOC-L1-009-Introduction-to-EDR.md) | Telemetria, processos, inteligência de ameaças e resposta | Simulação guiada e revisão conceitual |
| 010 | [Splunk — VPN Log Analysis](case-studies/SOC-L1-010-Splunk-VPN-Log-Analysis.md) | Ingestão, indexação, SPL e análise de logs VPN | Laboratório guiado |
| 011 | [Elastic Stack — VPN Investigation](case-studies/SOC-L1-011-Elastic-Stack-VPN-Investigation.md) | KQL, agregações, análise temporal, força bruta e acesso após desligamento | Laboratório guiado |
| 012 | [Introduction to SOAR](case-studies/SOC-L1-012-Introduction-to-SOAR.md) | Orquestração, automação, playbooks, validação humana e inteligência de ameaças | Simulação guiada e revisão conceitual |

## Workbooks de consulta

[Manual de investigação SOC L1](workbooks/README.md) — guias próprios, separados dos estudos de caso.

## Padrão

Utilizo o [modelo de investigação](TEMPLATE-INVESTIGATION.md) quando a atividade apresentar evidências suficientes. Salas conceituais podem receber notas breves, sem criar investigações fictícias. Sigo o [padrão de evidências](../../docs/EVIDENCIAS.md) e a [convenção de commits](../../docs/COMMITS.md). Não publico flags, credenciais ou gabaritos.
