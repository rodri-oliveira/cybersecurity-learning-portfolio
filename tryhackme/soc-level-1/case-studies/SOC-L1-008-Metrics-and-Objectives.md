# SOC Metrics and Objectives — Métricas e objetivos operacionais

**Plataforma:** TryHackMe  
**Data:** 30/11/2026  
**Modalidade:** estudo conceitual e exercícios de simulação guiados  
**Ambiente:** cenários educacionais de gestão de SOC

## 1. Objetivo

Nesta sala, estudei os indicadores utilizados para avaliar a eficiência de um Security Operations Center (SOC). Meu objetivo foi compreender como o volume de alertas, a qualidade das detecções e os tempos de atendimento influenciam a capacidade de proteger a confidencialidade, a integridade e a disponibilidade das informações.

## 2. Métricas fundamentais

| Sigla | Indicador | Interpretação |
| --- | --- | --- |
| AC | Alerts Count | Quantidade de alertas em determinado período. |
| FPR | False Positive Rate | Proporção de alertas classificados como falsos positivos, segundo a convenção da sala. |
| AER | Alert Escalation Rate | Proporção de alertas escalonados. |
| TDR | Threat Detection Rate | Proporção de ameaças reais detectadas. |

### Fórmulas estudadas

- FPR (convenção do laboratório) = falsos positivos / total de alertas × 100.
- AER = alertas escalonados / total de alertas × 100.
- TDR = ameaças detectadas / total de ameaças reais × 100.

A definição de FPR utilizada na sala descreve a proporção de falsos positivos entre os alertas. Em uma matriz de confusão, a taxa estatística de falsos positivos é calculada como FP / (FP + TN), em que TN representa verdadeiros negativos. É importante explicitar o denominador ao comparar indicadores.

A ausência de alertas durante um período prolongado não é, por si só, evidência de segurança. Ao interpretar esse cenário, identifiquei a necessidade de verificar a cobertura de monitoramento, a coleta de logs e o funcionamento das regras de detecção.

Também estudei a relação entre falsos positivos, sobrecarga e fadiga de alertas (Alert Fatigue). A redução do ruído deve preservar a capacidade de detectar ameaças; não se deve reduzir o escalonamento simplesmente para melhorar uma métrica.

## 3. Métricas de triagem e SLA

SLA (Service Level Agreement) é um acordo de nível de serviço que estabelece expectativas e prazos operacionais. MSSP (Managed Security Service Provider) é um provedor de serviços gerenciados de segurança.

| Sigla | Definição adotada na sala | Intervalo medido |
| --- | --- | --- |
| MTTD | Mean Time to Detect | Do início da atividade maliciosa à detecção. |
| MTTA | Mean Time to Acknowledge | Do recebimento do alerta ao início do atendimento. |
| MTTR | Mean Time to Respond | Do recebimento do alerta à mitigação da ameaça. |

O MTTR, nesta definição, inclui o tempo de reconhecimento e as etapas posteriores de resposta, mas não o MTTD. Em outros ambientes, MTTR pode ter definições diferentes, como tempo de resolução ou recuperação.

### Exemplo ilustrativo de cálculo

Considerei uma linha do tempo fictícia, distinta dos dados do exercício:

| Marco | Horário |
| --- | --- |
| Início da atividade | 09:00 |
| Detecção e recebimento do alerta | 09:08 |
| Início da triagem | 09:12 |
| Mitigação | 09:42 |

Nesse exemplo, o tempo de detecção é de 8 minutos, o de reconhecimento é de 4 minutos e o de resposta é de 34 minutos. O intervalo total entre o início da atividade e a mitigação é de 42 minutos. Para calcular uma média operacional, é necessário agregar os intervalos de múltiplas ocorrências segundo o mesmo critério.

### Cobertura operacional

Comparei regimes de atendimento 24/7 e 8/5. Uma equipe que opera somente em horário comercial pode deixar alertas críticos pendentes durante o fim de semana, se não existir plantão ou mecanismo de acionamento fora do expediente. A cobertura deve ser compatível com a criticidade dos ativos e os compromissos de serviço.

## 4. Melhoria dos indicadores

| Indicador | Possível causa de desempenho inadequado | Ação de melhoria proposta |
| --- | --- | --- |
| FPR | Regras excessivamente abrangentes e ruído recorrente. | Validar falsos positivos, ajustar regras e avaliar automação controlada. |
| MTTD | Atraso na ingestão de logs ou na execução das detecções. | Revisar latência da coleta e periodicidade das regras. |
| MTTA | Falhas nas notificações ou distribuição desigual de alertas. | Melhorar acionamento, filas e distribuição de trabalho. |
| MTTR | Procedimentos de resposta pouco claros ou escalonamento demorado. | Padronizar procedimentos, definir responsabilidades e agilizar encaminhamentos. |

Os valores de referência apresentados no material são parâmetros didáticos. Metas reais devem considerar o risco, a complexidade dos alertas, a cobertura e os recursos da organização.

## 5. Cenários práticos de gestão

Na etapa prática, concluí três cenários simulados de seleção de métricas problemáticas, ações de melhoria e responsáveis. As análises a seguir registram o raciocínio operacional estudado, sem reproduzir as alternativas ou os gabaritos da plataforma.

### 008-A — Comprometimento de identidade corporativa

O cenário descrevia o comprometimento da conta de correio eletrônico e da identidade Microsoft Entra ID de um executivo. A demora na recuperação das credenciais e dos fatores de autenticação permitiu que o incidente se agravasse.

Analisei a diferença entre o atraso no início do atendimento e o atraso durante a mitigação. A recuperação de uma identidade comprometida demanda procedimentos coordenados, incluindo revisão das sessões, credenciais e métodos de MFA (Multi-Factor Authentication).

Como proposta, considero relevante documentar um procedimento de resposta a comprometimento de identidade, com participação do L2 e dos responsáveis pela administração de acessos. Em produção, seria necessário verificar a linha do tempo para identificar os pontos de atraso, preservar evidências e validar a eficácia da contenção.

### 008-B — Atraso na detecção

Estudei a relação entre a periodicidade de execução das regras do SIEM (Security Information and Event Management) e o atraso na identificação de atividades suspeitas.

Uma possível melhoria é revisar a frequência das detecções e a latência da coleta de eventos, com apoio dos engenheiros SOC. A redução do intervalo precisa considerar a capacidade de processamento, a cobertura das consultas e o risco de duplicidade de alertas.

Para avaliar a eficácia da mudança, compararia os tempos de detecção antes e depois da alteração, mantendo critérios consistentes de medição.

### 008-C — Excesso de falsos positivos

Analisei um cenário de ruído operacional e a necessidade de revisar as regras que geram alertas associados a atividades legítimas de sistemas e equipes de TI.

A proposta é identificar padrões recorrentes, validar o contexto com os responsáveis e encaminhar ajustes específicos aos engenheiros SOC. Exclusões indiscriminadas podem criar pontos cegos. Ignorar alertas de baixa gravidade também não elimina a causa do problema.

Acompanhar o volume de alertas, a proporção de falsos positivos e a cobertura de detecção permite avaliar se a mudança trouxe benefício sem comprometer a segurança.

## 6. Responsabilidades e aplicação ao SOC L1

| Função | Contribuição para melhoria contínua |
| --- | --- |
| SOC L1 | Triagem consistente, documentação, identificação de ruído e escalonamento oportuno. |
| SOC L2 | Investigação aprofundada, revisão de procedimentos e coordenação técnica da resposta. |
| Engenheiro SOC | Coleta de logs, manutenção das ferramentas e ajuste de detecções. |
| Gestor SOC | Definição de metas, cobertura, prioridades e acompanhamento dos resultados. |

Relacionei a melhoria do tempo de resposta aos [workbooks de investigação](../workbooks/README.md) desenvolvidos anteriormente. Guias estruturados ajudam a organizar verificações e encaminhamentos, sem substituir a análise contextual nem os procedimentos internos.

## 7. Aprendizados e escopo

Concluí a sala e compreendi a relação entre os indicadores técnicos e a qualidade operacional de um SOC. Aprendi que uma métrica deve ser interpretada considerando suas causas, seu denominador e seus efeitos sobre as demais dimensões da operação.

Os exercícios foram realizados em cenários educacionais simulados, com orientação. As propostas de melhoria não foram implementadas em infraestrutura real, e não há medições de desempenho antes e depois das mudanças. Os valores de referência são didáticos, não metas universais.

## Referência

TryHackMe — SOC Metrics and Objectives, trilha SOC Level 1. Documentação própria dos conceitos e das análises; sem flags, gabaritos ou credenciais.
