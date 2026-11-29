# SOC L1 Alert Reporting — Relatórios e escalonamento

**Plataforma:** TryHackMe  
**Data:** 28/11/2026  
**Modalidade:** laboratório educacional guiado, interpretação individual e revisão conceitual  
**Ambiente:** interface simulada de SIEM (Security Information and Event Management)

## 1. Objetivo

Nesta sala, pratiquei a documentação de alertas, a transferência de evidências ao SOC L2 e a comunicação operacional. Meu foco foi construir relatórios que permitam ao próximo analista continuar a investigação sem repetir a triagem inicial.

## 2. Metodologia de investigação e documentação

Utilizei os cinco Ws (Five Ws):

| Elemento | Informação registrada |
| --- | --- |
| Who — Quem? | Identidade ou conta associada à atividade. |
| What — O quê? | Atividade detectada e evidências relevantes. |
| When — Quando? | Data e horário registrados no alerta, considerando o fuso quando disponível. |
| Where — Onde? | Host, conta, aplicação ou recurso afetado. |
| Why — Por quê? | Justificativa técnica do veredito e contexto da detecção. |

Aprendi a separar evidência, interpretação, veredito e recomendação. O horário também serve como referência para a correlação de eventos anteriores e posteriores. A ocorrência fora do expediente pode ser relevante, mas depende da confirmação da rotina e do fuso horário.

Consultei alertas existentes no painel, incluindo um compartilhamento de documento sensível com destino externo, para localizar a informação solicitada pela atividade. Esse alerta já estava atribuído ao L2; não o trato como investigação própria.

## 3. Caso 006-A — Email Marked as Phishing after Delivery

### Evidências observadas

| Campo | Resultado |
| --- | --- |
| Data e horário | 27/03/2025, 19:25 |
| Gravidade inicial | Medium |
| Destinatário | Conta corporativa de um gestor de TI (identificador omitido) |
| Remetente declarado | Endereço que aparentava pertencer ao domínio microsoft.com |
| Conteúdo | Suposto aumento de 600% no preço do Microsoft Teams |
| Anexo | REPORT.rar |
| SPF | Fail |
| DKIM | Fail |

SPF (Sender Policy Framework) verifica a autorização do servidor de envio para o domínio avaliado. DKIM (DomainKeys Identified Mail) permite verificar a assinatura digital e a integridade das partes assinadas da mensagem.

### Análise e relatório

Identifiquei a combinação de falhas de autenticação, conteúdo alarmista e anexo compactado. As evidências sustentam a suspeita de phishing e possível spoofing (falsificação do remetente). Não comprovam, isoladamente, que o anexo contém malware ou que foi executado.

Elaborei um comentário no SIEM e o refinei utilizando os cinco Ws, acrescentando o horário, a justificativa técnica e as limitações da análise. A atividade de reporting exigia atribuição ao L1 e status In Progress; na etapa seguinte, o fluxo passou a exigir escalonamento ao L2.

O veredito adotado na análise foi True Positive para a condição suspeita detectada. A confirmação de comprometimento do destinatário permanece pendente.

### Recomendações (não executadas)

Eu examinaria os cabeçalhos completos, a origem da mensagem, a reputação e o conteúdo do anexo em ambiente isolado, além dos registros de interação do destinatário. Encaminharia as evidências ao L2 para aprofundamento, conforme o procedimento da organização.

## 4. Caso 006-B — Spike of Domain Discovery Commands

### Evidências observadas

| Campo | Resultado |
| --- | --- |
| Data e horário | 27/03/2025, 19:56 |
| Gravidade inicial | Medium |
| Host | DMZ-MSEXCHANGE-2013 |
| Sistema operacional | Windows Server 2012 R2 |
| Identidade | NT AUTHORITY\SYSTEM |
| Processo de origem | C:\Windows\System32\cmd.exe |
| Processo pai | C:\Users\Public\revshell.exe |
| Processo avô | C:\Windows\System32\inetsrv\w3wp.exe |

### Comandos registrados no alerta

| Comando | Finalidade |
| --- | --- |
| dir | Listar arquivos e diretórios. |
| hostname | Identificar o nome do computador. |
| whoami /priv | Consultar os privilégios do contexto de segurança atual. |
| net group "Domain Admins" /domain | Consultar os integrantes do grupo de administradores do domínio. |
| nltest /dclist:tryhackme.thm | Consultar a lista de controladores do domínio do laboratório. |

Interpretei os comandos como atividades de reconhecimento do ambiente (Discovery). São utilitários legítimos, mas a sequência e a origem da execução são relevantes para a classificação. Não executei esses comandos: analisei os registros apresentados pelo simulador.

### Árvore de processos

```text
w3wp.exe (IIS Worker Process)
└── revshell.exe (executável suspeito)
    └── cmd.exe (interpretador de comandos do Windows)
```

Inicialmente, concentrei minha análise nos privilégios da conta SYSTEM e na finalidade dos comandos. Identifiquei a necessidade de consultar registros de eventos e, com orientação durante a prática, aprofundei a análise da árvore de processos.

Compreendi que NT AUTHORITY\SYSTEM é uma identidade de segurança, não um processo. Serviços legítimos podem utilizar essa conta. O elemento mais relevante neste caso é a relação entre o processo de aplicações web do IIS (Internet Information Services), um executável suspeito em uma pasta pública e o interpretador de comandos.

O nome do host sugere um servidor Microsoft Exchange em uma DMZ (zona desmilitarizada). Essa função e a topologia precisariam ser confirmadas no inventário de ativos.

### Veredito e síntese do relatório

Classifiquei a atividade como True Positive no contexto do exercício. Em 27/03/2025, às 19:56, foram registrados comandos de reconhecimento no host DMZ-MSEXCHANGE-2013 sob a identidade privilegiada NT AUTHORITY\SYSTEM. A árvore de processos indica que w3wp.exe iniciou revshell.exe, que iniciou cmd.exe. A combinação dessas evidências sustenta a hipótese de comprometimento do servidor e possível reverse shell (shell reversa).

Não confirmei uma conexão externa, a função efetiva do executável, o vetor inicial de acesso ou movimentação lateral. A classificação do alerta não equivale à confirmação integral do incidente.

Recomendei escalonamento ao SOC L2, considerando os privilégios envolvidos e a necessidade de investigação aprofundada.

### Recomendações (não executadas)

Em produção, eu encaminharia os horários, caminhos e comandos ao L2 para correlação com logs do IIS, eventos de criação de processos, telemetria de rede e registros de segurança. Recomendaria validar o executável por hash, assinatura e análise controlada, além de avaliar a necessidade de isolamento do host conforme o procedimento de resposta a incidentes.

## 5. Escalonamento e comunicação operacional

Estudei os critérios de escalonamento: necessidade de investigação especializada, ações de remediação, comunicação com outras áreas e situações que excedem o conhecimento ou a autorização do L1.

Aprendi a comunicar imediatamente uma possível falha de triagem, a priorizar alertas conforme os procedimentos e a utilizar um canal alternativo confiável quando houver suspeita de comprometimento da conta de comunicação. Em casos críticos, a cadeia de contato deve seguir o procedimento da equipe, sem aguardar confirmação definitiva quando as evidências justificarem a comunicação.

## 6. Resultados e revisão conceitual

Concluí a sala e realizei uma revisão de cinco questões sobre investigação de processos, autenticação de e-mails, documentação, escalonamento e comunicação. Acertei as cinco questões e justifiquei minhas escolhas.

| Caso | Veredito adotado na análise | Encaminhamento |
| --- | --- | --- |
| 006-A | True Positive | Investigação aprofundada de phishing pelo L2 |
| 006-B | True Positive | Investigação de possível comprometimento pelo L2 |

A conclusão da sala foi registrada, mas não preservei neste relatório a confirmação visual do estado final de cada alerta. Os encaminhamentos acima descrevem as decisões de análise, não a comprovação de ações de contenção.

## 7. Aprendizados e limitações

Nesta atividade, desenvolvi uma primeira versão do relatório de reconhecimento de domínio com minhas próprias interpretações e refinei sua redação técnica de forma guiada. Percebi que consigo interpretar a finalidade de comandos e justificar o escalonamento, mas ainda preciso ampliar meu repertório de processos Windows, serviços, protocolos e padrões de comportamento, além de ganhar autonomia investigativa e de documentação.

Realizei a prática em ambiente simulado. Não fiz coleta independente de logs brutos, análise de malware, captura de conexões externas ou contenção de infraestrutura real. As ações de aprofundamento são recomendações, não procedimentos executados.

Meu próximo objetivo é reduzir gradualmente a dependência de orientação, praticando a identificação de evidências e a construção de relatórios em novos cenários.

## Referência

TryHackMe — SOC L1 Alert Reporting, trilha SOC Level 1. Evidências do ambiente educacional; flags, gabaritos, credenciais e identificadores pessoais desnecessários omitidos.
