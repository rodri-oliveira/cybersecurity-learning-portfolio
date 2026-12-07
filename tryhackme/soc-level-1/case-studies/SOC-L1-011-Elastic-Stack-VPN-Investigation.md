# SOC-L1-011 — Elastic Stack: VPN Investigation

> Laboratório educacional guiado — TryHackMe | SOC Level 1  
> Data: 07/12/2026 · Rodrigo de Oliveira

## 1. Resumo executivo

Neste laboratório, utilizei o Kibana para investigar registros históricos de VPN no Elastic Stack. Pratiquei consultas KQL, filtragem temporal, agregações e visualização de eventos. Identifiquei dois cenários relevantes para triagem: uma concentração de falhas associada a uma única conta e origem, compatível com uma hipótese de força bruta, e uma conexão estabelecida após a data de desligamento de um funcionário fictício.

Separei os fatos observados das hipóteses e das ações recomendadas. O exercício foi guiado e não representa atuação em um SOC de produção.

## 2. Ambiente e arquitetura

| Componente | Responsabilidade |
| --- | --- |
| Beats | Data Collection (Coleta de dados) |
| Logstash | Data Processing (Processamento de dados): Input (Entrada), Filter (Filtro), Output (Saída) |
| Elasticsearch | Data Indexing, Storage and Search (Indexação, armazenamento e pesquisa) |
| Kibana | Data Analysis and Visualization (Análise e visualização) |

Utilizei o Discover (Exploração de dados) com o índice `vpn_connections` e intervalo absoluto de 31/12/2021 a 02/02/2022. Os registros já estavam disponíveis no ambiente; não realizei a instalação ou configuração de agentes de coleta.

## 3. Metodologia e validação

- Configurei o Time Range (Intervalo de tempo) para abranger os dados históricos.
- Utilizei KQL — Kibana Query Language (Linguagem de consulta do Kibana).
- Comparei resultados com e sem filtros para isolar eventos de interesse.
- Diferenciei a amostra do Fields Pane (Painel de campos), limitada a 500 registros neste laboratório, das agregações do Lens (Editor de visualizações).
- Conferi contagens e valores na interface antes de interpretar os resultados.
- Omiti identificadores, credenciais e respostas específicas do desafio na publicação.

### Consultas representativas

```text
NOT action: "failed"
```

Utilizei NOT (Negação) para excluir eventos classificados como falha. Confirmei a contagem complementar com uma consulta positiva:

```text
action: "failed"
```

O campo action (Ação) identifica a classificação registrada no evento. A consulta positiva permitiu confirmar que a diferença entre os conjuntos correspondia às falhas naquele intervalo.

```text
Source_Country: "<pais>" AND (UserName: "<usuario_A>" OR UserName: "<usuario_B>")
```

Combinei AND (E) e OR (OU) com parênteses para tornar explícito o agrupamento das condições. Também pratiquei a exclusão de uma localização com NOT e a filtragem por usuário e IP. Os valores entre sinais de menor e maior são marcadores ilustrativos, não consultas prontas para execução.

Utilizei Top Values (Valores mais frequentes) e Count of Records (Contagem de registros) no Lens para comparar origens e contas. A quantidade de registros não equivale necessariamente ao número de sessões distintas.

## 4. Caso A — Possível Brute Force Attack (Ataque de força bruta)

### Contexto e evidências

Ao explorar a Timeline (Linha do tempo), observei um pico concentrado em 11/01/2022. O pico desapareceu após excluir eventos de falha. Confirmei as falhas em uma pesquisa exclusiva e agrupei os registros por endereço IP e usuário.

| Evidence (Evidência) | Observação |
| --- | --- |
| Ação | failed (Falha) |
| Distribuição temporal | Concentração em um único dia |
| Source IP (Endereço IP de origem) | Uma origem associada às falhas |
| Username (Nome de usuário) | Uma conta associada às falhas |
| Proporção de falhas | Aproximadamente 9,58% dos registros do intervalo, calculada a partir das contagens verificadas |
| Destination IP (Endereço IP de destino) | Não identificado |
| Successful Login (Autenticação bem-sucedida) | Não verificada |
| IP Reputation (Reputação do IP) | Não verificada |

### Análise e hipóteses

Levantei a hipótese de força bruta devido ao volume concentrado de falhas contra uma conta. Considerei também possíveis explicações legítimas, como credenciais desatualizadas em um cliente VPN ou reconexões automáticas.

Não confirmei comprometimento da conta, identidade do responsável ou intenção maliciosa. A distribuição temporal diária não permite, por si só, determinar a frequência exata das tentativas.

### Veredito e resposta recomendada

- Verdict (Veredito): atividade suspeita, investigação inconclusiva quanto à natureza maliciosa.
- Severity (Severidade): prioridade preliminar de investigação, condicionada ao contexto e aos privilégios da conta.
- Em um cenário real, eu verificaria horários individuais, frequência, IP de destino, serviço, histórico da conta e eventuais autenticações bem-sucedidas durante ou após as falhas.
- Consultaria reputação da origem, registros de autenticação e MFA (Multi-Factor Authentication — Autenticação multifator), e escalaria conforme o procedimento do SOC.

## 5. Caso B — VPN Access After Termination (Acesso VPN após desligamento)

### Contexto e evidências

O cenário do exercício informava que um funcionário havia sido desligado em 01/01/2022. Filtrei os registros pela conta e examinei a ação registrada. Identifiquei um evento de conexão estabelecida seis dias após a data de desligamento.

```text
UserName: "<conta_investigada>"
```

| Evidence (Evidência) | Observação |
| --- | --- |
| Termination Date (Data de desligamento) | Premissa fornecida pelo exercício |
| Event Date (Data do evento) | Posterior ao desligamento |
| Action (Ação) | built (Conexão estabelecida) |
| Identidade de quem utilizou a conta | Não verificada |
| Recursos acessados e impacto | Não determinados |

### Análise e hipóteses

Interpretei o evento como um possível problema de Offboarding (Processo de desligamento e remoção de acessos), relacionado a IAM — Identity and Access Management (Gerenciamento de identidades e acessos).

A existência do registro indica uma conexão estabelecida segundo a semântica do laboratório, mas não comprova quem utilizou a conta, se havia autorização excepcional ou quais recursos foram acessados.

### Veredito e resposta recomendada

- Verdict (Veredito): possível acesso não autorizado, dependente de validação da política e do contexto.
- Severity (Severidade): potencialmente alta se confirmada a ausência de autorização, especialmente para uma conta privilegiada.
- Eu verificaria o registro oficial de desligamento, o estado da conta, sessões e tokens remanescentes, registros de MFA e atividades posteriores.
- Recomendaria escalonamento à equipe IAM e revogação de acessos ou encerramento de sessões conforme autorização e procedimento aplicável.

Não executei medidas de contenção no laboratório.

## 6. Visualização e monitoramento

Criei e salvei o Dashboard (Painel) **VPN Security Monitoring**, com uma visualização de distribuição de eventos por país e o intervalo histórico configurado. Explorei visualizações por usuário e IP. O salvamento da tabela de tentativas malsucedidas não foi confirmado, portanto não o apresento como entrega concluída.

## 7. Checklist de investigação

Ao revisar o aprendizado, defini uma sequência de consulta para futuras investigações:

- [ ] Identification (Identificação): alerta, fonte e horário.
- [ ] Evidence Collection (Coleta de evidências): origem, destino, usuário, dispositivo, ação e campos pertinentes.
- [ ] Enrichment (Enriquecimento): reputação, histórico, frequência e correlação.
- [ ] Analysis (Análise): hipóteses alternativas, evidências e impacto.
- [ ] Verdict (Veredito): confirmado, falso positivo ou inconclusivo conforme a evidência.
- [ ] Response (Resposta): severidade, recomendação, escalonamento e documentação.

O checklist é um apoio à investigação, não uma exigência de preencher campos indisponíveis. Pretendo utilizá-lo nas próximas práticas e adaptar os itens ao tipo de alerta.

## 8. Competências e lições aprendidas

Desenvolvi prática guiada em Log Analysis (Análise de registros), consultas KQL, operadores lógicos, agregação, análise temporal, triagem de falhas de autenticação e investigação de acesso após desligamento. Reforcei que uma anomalia não comprova um ataque e que a conclusão deve ser sustentada por evidências.

**Referência:** TryHackMe — Elastic Stack: The Basics, trilha SOC Level 1. Relato educacional de laboratório guiado, sem publicação de gabaritos ou credenciais.
