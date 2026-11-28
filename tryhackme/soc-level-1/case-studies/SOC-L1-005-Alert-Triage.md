# SOC L1 Alert Triage — Triagem de alertas

**Plataforma:** TryHackMe  
**Data:** 28/11/2026  
**Modalidade:** laboratório educacional guiado e revisão conceitual  
**Ambiente:** interface simulada de SIEM (Security Information and Event Management)

## 1. Objetivo

Nesta sala, pratiquei o fluxo de triagem de alertas: seleção por prioridade, atribuição de responsabilidade, interpretação dos campos, classificação, documentação e encerramento. Meu objetivo foi compreender a relação entre as evidências e o veredito, sem confundir um alerta com um incidente confirmado.

## 2. Fundamentos

| Conceito | Significado |
| --- | --- |
| Event | Acontecimento em um sistema. |
| Log | Registro de informações sobre um evento. |
| Alert | Notificação gerada quando critérios de detecção são atendidos. |
| Severity | Gravidade inicial do alerta. |
| Status | Estado do tratamento do alerta. |
| Assignee | Responsável pelo tratamento. |
| Verdict | Classificação resultante da análise. |
| True Positive (TP) | Condição de segurança detectada corretamente, sem necessariamente comprovar comprometimento. |
| False Positive (FP) | Atividade legítima incorretamente interpretada como ameaça. |

Aprendi a distinguir a gravidade inicial do veredito final. Um alerta crítico pode ser um falso positivo. Antes de concluir uma investigação, é necessário interpretar as evidências e seu contexto.

## 3. Priorização e revisão dos alertas existentes

Identifiquei cinco alertas no painel interativo. Inicialmente, consultei imagens ilustrativas do conteúdo teórico, que não correspondiam integralmente ao ambiente da atividade. Corrigi essa abordagem utilizando o painel interativo como fonte dos dados solicitados.

| Alerta | Gravidade | Estado inicial | Ordem de atendimento |
| --- | --- | --- | --- |
| Potential Data Exfiltration | Critical | Awaiting action | 1 |
| Double-Extension File Creation | High | Awaiting action | 2 |
| Unusual VPN Login Location | Medium | Closed | Já encerrado |
| Bruteforce Attack from External | Medium | Closed | Já encerrado |
| Download from GitHub Repository | Low | Awaiting action | 3 |

Apliquei a sequência de priorização: filtrar os alertas pendentes, ordenar pela gravidade e, em caso de empate, selecionar o mais antigo. Não reabri os dois alertas médios já encerrados.

### Revisão de um falso positivo previamente encerrado

Consultei o alerta Unusual VPN Login Location. Os campos mostravam uma autenticação VPN originada do Japão, enquanto o país esperado era os Estados Unidos. O comentário do analista registrava que a diretora financeira confirmou estar de férias no Japão e ter realizado o acesso para tratar de uma questão urgente.

O veredito existente era False Positive. Revisei a justificativa já documentada; não fui responsável pela investigação original nem pela confirmação de identidade.

## 4. Caso 005-A — Potential Data Exfiltration

### Evidências

| Campo | Resultado |
| --- | --- |
| Gravidade | Critical |
| Destino | `*.zoom.us` |
| IP de origem | `192.168.45.66` (endereço privado do laboratório) |
| Rede de origem | `UK04/MEETINGROOM` |
| Dados enviados | 5,8 GB |
| Dados recebidos | 5,2 GB |
| Critério da regra | Envio de pelo menos 5 GB de um dispositivo para um destino durante um dia |

Atribuí o alerta a mim mesmo (You — L1), alterei o status para In Progress e mantive inicialmente o veredito sem classificação.

A regra foi acionada porque o volume enviado ultrapassou o limite definido. Entretanto, o destino e a identificação da rede eram compatíveis com o uso de uma plataforma de videoconferência. O volume recebido também era significativo.

Classifiquei o alerta como False Positive no contexto da simulação. Registrei um comentário técnico indicando que o tráfego era compatível com uma videoconferência legítima e encerrei o alerta. O exercício liberou o código de conclusão, omitido deste relatório.

Em produção, eu verificaria o dispositivo, a sessão de reunião, a resolução dos domínios, os registros de conexão e a natureza dos dados transferidos. Não realizei essas verificações externas. O volume de tráfego e o domínio, isoladamente, não comprovam a legitimidade da atividade.

## 5. Caso 005-B — Double-Extension File Creation

### Evidências

| Campo | Resultado |
| --- | --- |
| Gravidade | High |
| Host | `LPT-HR-009` |
| Processo associado | `chrome.exe` |
| Arquivo | `cats2025.mp4.exe` |
| Diretório de destino | Pasta Downloads do perfil de usuário |
| Origem indicada no Mark of the Web (MotW) | `freecatvideoshd[.]monster` |
| Identificador de arquivo | MD5 disponível no painel |

O MotW é uma marcação que pode registrar a origem de arquivos obtidos da internet. MD5 é uma função de hash que gera um identificador a partir dos dados de um arquivo, útil para buscas de reputação, embora não seja adequada para garantir integridade criptográfica contra colisões.

### Análise e decisão

Identifiquei a extensão final `.exe`, precedida por `.mp4`, que poderia induzir o usuário a interpretar um executável como vídeo. Correlacionei o nome do arquivo, o processo Chrome e a origem apresentada no alerta.

Conferi o caminho do arquivo para identificar o diretório Downloads. Aprendi que esse diretório é uma informação contextual, não um indicador de ameaça por si só. Não havia evidência de execução do arquivo ou de infecção do computador.

Classifiquei a condição detectada como True Positive no exercício e documentei a necessidade de investigação aprofundada. Não confirmei a existência de malware por análise do arquivo ou consulta externa de hash.

### Correção do procedimento operacional

Inicialmente, transferi a responsabilidade para um analista L2 e mantive o alerta em andamento. A atividade não liberou o código de conclusão. Tentei encerrar o alerta ainda atribuído ao L2, mas a validação permaneceu pendente.

Corrigi a atribuição para meu próprio usuário L1, mantendo o veredito True Positive e o status Closed. A atividade então liberou o código de conclusão.

Compreendi que o fluxo exigido nesta etapa do laboratório era concluir a triagem como L1. Em uma organização real, o escalonamento e o encerramento devem seguir o procedimento operacional da equipe; a conclusão da triagem não equivale ao encerramento do incidente.

### Recomendações para produção (não executadas)

Eu verificaria a reputação do hash e do domínio, a árvore de processos, os eventos de execução e as conexões posteriores à criação do arquivo. Avaliaria a necessidade de contenção e encaminharia as evidências ao nível responsável, conforme autorização.

## 6. Caso 005-C — Download from GitHub Repository

| Campo | Resultado |
| --- | --- |
| Gravidade | Low |
| URL | `github.com/facebook/react` |
| Host | `LPT-IT-063` |
| Rede | `VPN/DEVELOPERS` |

A regra monitorava downloads do GitHub de maneira abrangente. Identifiquei o endereço como correspondente ao projeto React, uma biblioteca de desenvolvimento de interfaces. O identificador do equipamento e a rede de desenvolvedores eram compatíveis com uma atividade de desenvolvimento de software.

Classifiquei o alerta como False Positive no cenário educacional, com base nas informações disponíveis, e concluí a atividade. Não preservei uma captura final do encerramento desse terceiro alerta.

Em produção, eu confirmaria a finalidade do download, a origem e a versão do conteúdo e a política de uso de software da organização. A reputação de uma plataforma ou projeto não garante, isoladamente, a segurança de todos os arquivos distribuídos.

## 7. Resultados e revisão conceitual

Concluí os três exercícios de triagem. O primeiro e o segundo tiveram a validação registrada durante a prática; o terceiro integra a conclusão da sala, sem captura final preservada neste relatório.

| Caso | Veredito no exercício | Resultado |
| --- | --- | --- |
| 005-A | False Positive | Triagem encerrada e validada |
| 005-B | True Positive | Triagem encerrada e validada após correção da atribuição |
| 005-C | False Positive | Conclusão registrada sem captura final |

Após a prática, revisei os conceitos em um questionário de cinco questões. Na tentativa inicial, priorizei incorretamente um alerta crítico já encerrado por não observar o campo de status. Reiniciei a revisão e acertei as cinco questões, incluindo priorização, relação entre evento e log, estado e veredito, análise contextual e classificação de arquivo suspeito.

Esse resultado representa uma revisão conceitual, não uma certificação ou avaliação de desempenho em produção.

## 8. Aprendizados e limitações

Aprendi a interpretar os campos de um alerta antes de alterar seu veredito, a justificar decisões com evidências e a distinguir uma condição detectada de um comprometimento confirmado. Também identifiquei a importância de verificar a origem de cada informação e de seguir os requisitos específicos do fluxo de atendimento.

Realizei as atividades em uma interface simulada e guiada. Não fiz coleta independente de logs brutos, análise de malware, investigação externa de reputação ou contenção em infraestrutura real. As recomendações de produção são ações propostas, não executadas.

Pretendo aprofundar a triagem em laboratórios com registros originais, regras de detecção e ferramentas de SIEM e EDR.

## Referência

TryHackMe — SOC L1 Alert Triage, trilha SOC Level 1. Cenários e campos apresentados na interface educacional. Flags, credenciais e identificadores pessoais desnecessários omitidos.
