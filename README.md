# Cybersecurity Learning Portfolio

Portfólio de estudos e laboratórios para minha transição a **Analista de Segurança da Informação Júnior / SOC Analyst L1 (Blue Team)**.

Registro meu aprendizado com o método **conceito → comando → execução → interpretação → relatório**. Distingo o que observei em laboratório das hipóteses que ainda preciso verificar. Minha prática em SOC até aqui é de laboratório.

## Relatos de estudo e laboratório

Nestes relatos, descrevo o que estudei, o que testei em laboratório e o que aprendi com os resultados.

| Relato | Tema |
| --- | --- |
| [Active Directory Basics](tryhackme/cyber-security-101/active-directory-basics.md) | Domínios, OUs, GPOs, autenticação e delegação |
| [Linux Shells](tryhackme/cyber-security-101/Linux-Shells.md) | Bash, permissões e investigação de logs |
| [Networking](tryhackme/cyber-security-101/Networking.md) | Protocolos de rede e análise de tráfego |
| [Cryptography](tryhackme/cyber-security-101/Cryptography-TryHackMe.md) | Hashing e segurança de senhas |
| [Exploitation Basics](tryhackme/cyber-security-101/Exploitation-Basics.md) | Fundamentos de exploração e implicações defensivas |
| [Web Hacking](tryhackme/cyber-security-101/Web-Hacking.md) | HTTP, aplicações web e segurança no navegador |
| [Offensive Security Tooling — Devie](tryhackme/cyber-security-101/Offensive-Security-Tooling-Devie.md) | Revisão de código, permissões Linux e riscos em rotinas de backup |
| [Defensive Security](tryhackme/cyber-security-101/Defensive-Security.md) | Triagem em SOC, forense, resposta a incidentes e logs |
| [Snort Challenge — Live Attacks](tryhackme/cyber-security-101/Snort-Challenge-Live-Attacks.md) | Análise de tráfego e regras de detecção e prevenção |
| [Defensive Security Tooling](tryhackme/cyber-security-101/Defensive-Security-Tooling.md) | Análise estática, triagem de executáveis e investigação de memória |
| [Build Your Cyber Security Career](tryhackme/cyber-security-101/Build-Your-Cyber-Security-Career.md) | Princípios de segurança e carreira em Blue Team |
| [Security Analyst Intro](tryhackme/soc-level-1/case-studies/SOC-L1-001-Security-Analyst-Intro.md) | SOC Level 1, triagem e investigação simulada |
| [Humans as Attack Vectors](tryhackme/soc-level-1/case-studies/SOC-L1-003-Humans-as-Attack-Vectors.md) | SOC Level 1, engenharia social, triagem e mitigação |
| [Systems as Attack Vectors](tryhackme/soc-level-1/case-studies/SOC-L1-004-Systems-as-Attack-Vectors.md) | SOC Level 1, vulnerabilidades, análise de risco e remediação |
| [SOC L1 Alert Triage](tryhackme/soc-level-1/case-studies/SOC-L1-005-Alert-Triage.md) | SOC Level 1, priorização, classificação e encerramento de alertas |
| [SOC L1 Alert Reporting](tryhackme/soc-level-1/case-studies/SOC-L1-006-Alert-Reporting.md) | SOC Level 1, cinco Ws, phishing, árvore de processos e escalonamento |
| [SOC Workbooks and Lookups](tryhackme/soc-level-1/case-studies/SOC-L1-007-Workbooks-and-Lookups.md) | SOC Level 1, enriquecimento, redes e guias de investigação |
| [SOC Metrics and Objectives](tryhackme/soc-level-1/case-studies/SOC-L1-008-Metrics-and-Objectives.md) | SOC Level 1, métricas, SLA e melhoria operacional |
| [Introduction to EDR](tryhackme/soc-level-1/case-studies/SOC-L1-009-Introduction-to-EDR.md) | SOC Level 1, telemetria, árvores de processos e resposta em endpoints |
| [Splunk — VPN Log Analysis](tryhackme/soc-level-1/case-studies/SOC-L1-010-Splunk-VPN-Log-Analysis.md) | SOC Level 1, SIEM, ingestão e investigação de logs VPN com SPL |
| [Elastic Stack — VPN Investigation](tryhackme/soc-level-1/case-studies/SOC-L1-011-Elastic-Stack-VPN-Investigation.md) | SOC Level 1, KQL, análise de anomalias, força bruta e acesso após desligamento |
| [Introduction to SOAR](tryhackme/soc-level-1/case-studies/SOC-L1-012-Introduction-to-SOAR.md) | SOC Level 1, orquestração, automação, playbooks e inteligência de ameaças |

## Manual de investigação SOC L1

[Workbooks próprios de consulta](tryhackme/soc-level-1/workbooks/README.md) — guias educacionais para phishing, PowerShell e varreduras de rede.

## Trilhas de estudo

- **TryHackMe:** [perfil de aprendizado](https://tryhackme.com/p/rodrigoleao.ci).
- **Pre Security:** concluída, conforme registro de progresso.
- **Cyber Security 101:** relatórios de fundamentos publicados; conclusão integral não verificada.
- **SOC Level 1:** em andamento — [índice dos estudos de caso](tryhackme/soc-level-1/README.md).
- **Laboratório pessoal:** [Blue Team SOC Lab](https://github.com/rodri-oliveira/blue-team-soc-lab), com foco inicial em auditoria de dispositivo próprio via ADB.

## Competências em desenvolvimento

- Fundamentos de redes e protocolos; análise de tráfego.
- Windows, PowerShell, Linux, Bash e permissões.
- Autenticação, Active Directory e conceitos de controle de acesso.
- Documentação de evidências e interpretação inicial de eventos.
- Fundamentos de detecção e resposta a incidentes.

**SIEM e EDR:** fundamentos, exercícios guiados e prática de ingestão e consultas SPL no Splunk, análise de registros com KQL e visualizações no Kibana em laboratório. **SOAR:** fundamentos de orquestração, automação e resposta, interpretação de playbooks e configuração de fluxos em simulador educacional.

Utilizo o [modelo de relatório técnico](TEMPLATE-RELATORIO.md) para fundamentos e o [modelo de investigação SOC](tryhackme/soc-level-1/TEMPLATE-INVESTIGATION.md) para estudos de caso. Sigo também a [convenção de commits](docs/COMMITS.md).

## Padrão dos relatórios

Nos meus relatórios, documento em primeira pessoa minhas ações e decisões, mantendo a linguagem técnica impessoal para conceitos e resultados objetivos. Distingo exercícios guiados de atividades independentes. Registro, quando aplicável:

1. Objetivo e escopo do exercício.
2. Ambiente autorizado e ferramentas.
3. Conceitos e significado dos comandos e parâmetros.
4. Procedimentos realizados e observações.
5. Interpretação, limitações e lições aprendidas.

Não publico flags, gabaritos, credenciais ou dados de terceiros. Evidências brutas devem ser sanitizadas antes de qualquer commit. O arquivo [`.gitignore`](.gitignore) é apenas uma proteção adicional e não substitui revisão manual.

## Próximos passos

Continuar a trilha SOC Level 1, documentar investigações conforme as evidências disponíveis, revisar relatórios anteriores quando necessário e ampliar práticas de laboratório Blue Team.

---

**Objetivo profissional:** SOC Analyst Júnior / Analista de Segurança da Informação Júnior.


## Segurança e qualidade das evidências

- [Política de segurança e divulgação responsável](SECURITY.md)
- [Padrão de evidências para relatórios SOC L1](docs/EVIDENCIAS.md)

Os materiais publicados são exercícios de aprendizado e não constituem prova de experiência profissional em um SOC.
