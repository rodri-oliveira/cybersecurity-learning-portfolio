# SOC-L1-012 — Introduction to SOAR

> Laboratório educacional guiado — TryHackMe | SOC Level 1  
> Data: 08/12/2026 · Rodrigo de Oliveira

## 1. Resumo executivo

Neste laboratório, estudei SOAR — Security Orchestration, Automation and Response (Orquestração, automação e resposta de segurança). Analisei os desafios de um SOC tradicional, interpretei procedimentos de phishing e correção de vulnerabilidades e configurei um simulador de fluxo de inteligência de ameaças.

Meu objetivo foi compreender quais atividades podem ser automatizadas e quais exigem julgamento humano, preservação de evidências e autorização. Concluí o exercício após revisar uma configuração rejeitada pelo simulador.

## 2. Conceitos e contexto operacional

Identifiquei quatro desafios do SOC — Security Operations Center (Centro de operações de segurança): Alert Fatigue (Fadiga de alertas), Disconnected Tools (Ferramentas desconectadas), Manual Processes (Processos manuais) e Talent Shortage (Escassez de profissionais qualificados).

| Conceito | Interpretação |
| --- | --- |
| Orchestration (Orquestração) | Integra ferramentas e coordena atividades. |
| Automation (Automação) | Executa tarefas conforme regras predefinidas. |
| Response (Resposta) | Executa ações de segurança conforme autorização e política. |
| Playbook (Procedimento predefinido de resposta) | Organiza etapas, condições, decisões e ações manuais ou automatizadas. |

Diferenciei o SIEM — Security Information and Event Management (Gerenciamento de informações e eventos de segurança), voltado à coleta, análise e detecção, do SOAR, voltado à integração e execução coordenada dos procedimentos. As tecnologias são complementares.

## 3. Análise dos procedimentos apresentados

### 3.1 Phishing Playbook (Procedimento de resposta a phishing)

Interpretei o fluxo de investigação de um e-mail suspeito. O material apresenta a criação de um Case Ticket (Chamado de investigação), a identificação de URLs (Endereços eletrônicos) e anexos, o cálculo de hashes (Resumos criptográficos) e consultas de reputação ao VirusTotal.

Observei que a ausência de detecção não encerra necessariamente a investigação: o fluxo prevê Manual Analysis (Análise manual) em Sandbox (Ambiente isolado). Quando há confirmação de conteúdo malicioso, o procedimento prevê remoção de mensagens e atualização do chamado com IOCs — Indicators of Compromise (Indicadores de comprometimento).

Em um ambiente real, eu verificaria a autorização, preservaria evidências antes de remover mensagens e avaliaria as políticas de compartilhamento de dados com serviços externos.

### 3.2 CVE Patching Playbook (Procedimento de correção de vulnerabilidades)

Estudei o fluxo de tratamento de CVEs — Common Vulnerabilities and Exposures (Vulnerabilidades e exposições comuns). Identifiquei etapas de monitoramento de avisos de segurança, avaliação de aplicabilidade, abertura de chamado, identificação de ativos, teste de correções, implantação e verificação posterior.

Compreendi que Patch Deployment (Aplicação de correções) não comprova, por si só, a eliminação de uma vulnerabilidade. A validação posterior é necessária. Caso o risco permaneça, deve-se avaliar um Mitigation Plan (Plano de mitigação).

Esses procedimentos foram interpretados a partir dos diagramas da sala; não executei análises de malware, correções de sistemas ou ações de contenção reais.

## 4. Prática — Threat Intelligence Workflow (Fluxo de trabalho de inteligência de ameaças)

Configurei cinco grupos de atividades no simulador educacional. A tabela resume os critérios de decisão utilizados, sem reproduzir um gabarito de interruptores.

| Grupo | Critério aplicado |
| --- | --- |
| Case Management (Gerenciamento de casos) | Automatizar tarefas repetitivas de registro e comunicação, protegendo o histórico de investigação. |
| Threat Intelligence Feeds (Fontes de inteligência de ameaças) | Priorizar coleta periódica e notificações de falhas, com cuidado no descarte de informações. |
| Incident Data Extraction (Extração de dados do incidente) | Automatizar a obtenção de indicadores conhecidos e preservar a análise de ameaças novas. |
| Reputation Checks (Verificações de reputação) | Separar obtenção de resultados, análise em ambiente isolado e validação humana. |
| Course of Action (Plano de ação) | Distinguir execução técnica de medidas e aprovação pelo analista. |

### Validação e correção

Na primeira execução, o simulador retornou uma mensagem de erro no grupo Reputation Checks (Verificações de reputação). Revisei a configuração de Sandbox Testing (Testes em ambiente isolado), alterando somente essa atividade para execução manual. Após executar novamente, confirmei a conclusão da atividade.

Aprendi a utilizar o retorno do simulador para localizar e corrigir uma configuração específica, sem modificar indiscriminadamente os demais grupos. A exigência de análise manual nesse exercício não significa que testes em ambientes isolados nunca possam ser automatizados em produção.

## 5. Riscos, decisões e limitações

| Risco operacional | Controle recomendado |
| --- | --- |
| Bloqueio indevido de origem legítima | Validação contextual, critérios de aprovação e possibilidade de reversão. |
| Perda de evidências | Preservação de registros, controle de exclusão e política de retenção. |
| Resultado de reputação inconclusivo | Análise complementar e revisão pelo analista. |
| Falha de integração | Notificações, monitoramento e tratamento de erros. |
| Exposição de dados em serviços externos | Verificação de autorização e classificação da informação. |

Não houve incidente real confirmado no exercício. Verdict (Veredito) e Severity (Severidade) de incidente não se aplicam. O resultado observado foi a validação do fluxo simulado, não a eficácia comprovada de uma contenção em produção.

## 6. Checklist de revisão de um fluxo SOAR

Para futuras práticas, utilizarei esta lista como apoio, adaptando-a à natureza do alerta:

- [ ] Trigger (Gatilho): identificar a origem e condição de início.
- [ ] Evidence Collection (Coleta de evidências): definir dados necessários e preservar os registros.
- [ ] Enrichment (Enriquecimento): identificar consultas e integrações autorizadas.
- [ ] Decision Points (Pontos de decisão): definir critérios e tratamento de resultados inconclusivos.
- [ ] Human Approval (Aprovação humana): identificar ações que exigem autorização.
- [ ] Response (Resposta): definir medidas proporcionais e reversíveis quando possível.
- [ ] Validation (Validação): verificar o resultado, tratar falhas e documentar alterações.

## 7. Avaliação e competências desenvolvidas

Na revisão posterior à sala, acertei cinco de cinco questões de múltipla escolha (10/10), em avaliação complementar de aprendizagem, não certificação oficial do TryHackMe. Reforcei a distinção entre Playbook (Procedimento predefinido) e Automation (Automação), conceitos que inicialmente confundi.

Desenvolvi conhecimentos introdutórios sobre orquestração, automação de tarefas repetitivas, inteligência de ameaças, gerenciamento de casos e aprovação humana. A prática foi guiada em simulador; não configurei integrações reais por API, firewalls ou plataformas SOAR corporativas.

**Referência:** TryHackMe — Introduction to SOAR, trilha SOC Level 1. Não publico flags, credenciais ou gabaritos.
