# Introduction to EDR — Detecção e resposta em endpoints

**Plataforma:** TryHackMe  
**Data:** 30/11/2026  
**Modalidade:** estudo conceitual, investigação simulada guiada e revisão conceitual  
**Ambiente:** painel educacional de EDR (Endpoint Detection and Response)

## 1. Objetivo

Nesta sala, estudei a arquitetura de uma solução EDR, os tipos de telemetria, as técnicas de detecção e as possibilidades de resposta. Pratiquei a navegação por alertas e árvores de processos, buscando relacionar o comportamento observado com o contexto do dispositivo.

## 2. Fundamentos e arquitetura

| Conceito | Aplicação |
| --- | --- |
| Visibility | Visibilidade sobre atividades do endpoint. |
| Detection | Identificação de comportamentos ou indicadores suspeitos. |
| Response | Investigação e ações de resposta conforme autorização. |
| Agent / Sensor | Componente instalado no dispositivo para coletar telemetria e, conforme o produto, executar detecções e ações locais. |
| Console | Plataforma central de gestão, investigação e correlação. |

Estudei exemplos de soluções comerciais apresentados no material, incluindo CrowdStrike Falcon e Microsoft Defender for Endpoint. A prática foi realizada em um simulador, não em uma instalação desses produtos.

O EDR complementa a proteção antivírus ao oferecer contexto investigativo, histórico de atividades e recursos de resposta. Antivírus modernos também podem utilizar detecção comportamental; a distinção não é absoluta.

## 3. Telemetria e detecção

| Telemetria | Utilidade investigativa |
| --- | --- |
| Execução e encerramento de processos | Reconstruir relações entre processos e eventos. |
| Conexões de rede | Identificar destinos, portas e possíveis comunicações C2. |
| Linha de comando | Compreender argumentos e finalidade de execuções. |
| Arquivos e diretórios | Identificar criação, modificação e exclusão de arquivos. |
| Registro do Windows | Investigar alterações de configuração e possíveis mecanismos de persistência. |

C2 (Command and Control) descreve a comunicação entre um dispositivo comprometido e uma infraestrutura de controle. Uma conexão externa isolada não comprova esse comportamento.

Revisei as diferenças entre detecção comportamental, detecção de anomalias, correspondência de IOCs (Indicators of Compromise), aprendizado de máquina e mapeamento MITRE ATT&CK. Uma anomalia representa um desvio do comportamento esperado; a ausência de um IOC conhecido não exclui uma ameaça.

No exemplo conceitual de phishing com macro, analisei a cadeia envolvendo Word, PowerShell, download de conteúdo e injeção de código em um processo legítimo. Compreendi que a assinatura digital de um processo não garante a legitimidade de todas as atividades realizadas em seu contexto.

## 4. Caso 009-A — Initial Access via Malicious Office Document

### Evidências do painel

| Campo | Observação |
| --- | --- |
| Host | DESKTOP-HR01 |
| Gravidade | High |
| Confiança apresentada pelo simulador | 95 |
| Documento | invoice.docm |
| Tática indicada | Initial Access |
| Técnica indicada | T1566.001 — Spearphishing Attachment |

O resumo apresentava a abertura de um documento com macros, seguida da execução do interpretador de comandos e do download de um executável externo. Inicialmente, precisei de orientação para localizar a aba Process Info. Após acessá-la, examinei a relação entre os processos.

```text
WINWORD.EXE
└── CMD.EXE
    └── cURL.EXE
        [download de arquivo executável]
```

O arquivo baixado foi apresentado separadamente como artefato associado. Segundo o resumo, não havia execução registrada desse arquivo. Por isso, não o trato como processo filho comprovadamente executado.

### Interpretação

A execução de ferramentas legítimas em uma sequência incomum, associada ao download após a abertura do documento, sustenta a hipótese de preparação de malware (Malware Staging). O próprio alerta é evidência de uma detecção, não confirmação independente de comprometimento integral.

Completei a consulta do caminho do arquivo no exercício, mas não preservei o valor exato neste relatório. Em produção, eu investigaria a origem, o hash, a assinatura, a reputação do arquivo e os eventos posteriores, além de preservar as evidências e escalonar conforme o risco.

## 5. Caso 009-B — Credential Dumping via LSASS Memory Access

### Contexto e investigação

Consultei o alerta associado ao host WIN-ENG-LAPTOP03. A atividade solicitava localizar o caminho de um executável suspeito e o destino de uma tentativa de transferência de dados. Concluí as consultas no painel, sem registrar aqui os valores exatos.

LSASS (Local Security Authority Subsystem Service) é um processo do Windows responsável por funções de autenticação e segurança. O acesso à sua memória por um executável desconhecido pode indicar tentativa de extração de credenciais, mas também exige avaliação do contexto e das permissões utilizadas.

A presença de uma atividade de rede relacionada aumenta a relevância da investigação. Não disponho de evidências preservadas suficientes para confirmar quais credenciais foram acessadas, se houve transferência bem-sucedida ou qual foi o impacto.

### Recomendações

Eu correlacionaria a árvore de processos, a identidade de execução, os eventos de acesso à memória e a telemetria de rede. Também verificaria a reputação dos artefatos, os registros de autenticação posteriores e a necessidade de contenção, conforme a autorização e o procedimento interno.

## 6. Caso 009-C — Execution from AppData Directory

### Evidências do painel

| Campo | Observação |
| --- | --- |
| Host | DESKTOP-DEV01 |
| Processo | UpdateAgent.exe |
| Localização | Diretório AppData |
| Assinatura digital | Ausente, segundo o painel |
| Processo pai | explorer.exe |
| Destino de rede | 10.10.20.5 (IP privado do laboratório) |
| Porta e protocolo | 8080 / HTTP |
| Contexto da inteligência de ameaças | Classificado no painel como utilitário interno conhecido de TI |

### Interpretação

AppData é um diretório legítimo para armazenamento de dados de aplicativos. A ausência de assinatura digital e a conexão de rede merecem contextualização, mas não comprovam atividade maliciosa. Da mesma forma, um IP privado e uma classificação favorável de Threat Intelligence não garantem legitimidade.

Na revisão conceitual, inicialmente me inclinei a classificar o alerta como falso positivo, considerando a identificação da ferramenta interna. Ao reavaliar a decisão, compreendi que deveria validar o hash, consultar o inventário de softwares autorizados e confirmar se a atividade corresponde à finalidade esperada antes de encerrar o alerta.

Não executei essas verificações adicionais nem registrei um veredito final no painel. A hipótese de legitimidade permanece condicionada à validação das evidências.

## 7. Capacidades de resposta

Estudei as seguintes ações, sem executá-las no simulador:

- Isolamento de endpoint para restringir a comunicação de rede.
- Encerramento de processos suspeitos.
- Quarentena de arquivos.
- Investigação remota autorizada.
- Coleta de logs, memória e outros artefatos.

A escolha depende da criticidade, da atividade em andamento, das permissões e da política de resposta. Em um cenário de ransomware ativo, reconheci que uma contenção expressamente autorizada pode ser prioritária, acompanhada de comunicação imediata ao L2 e preservação das evidências disponíveis.

## 8. Revisão e aprendizados

Concluí a sala e realizei uma revisão complementar de cinco questões, com quatro acertos (80%). Revisei análise comportamental, acesso à memória do LSASS, inteligência de ameaças, contenção e correlação de indícios de injeção de código com comunicações de rede.

Meu principal aprendizado foi transformar dúvidas sobre a legitimidade de um processo em verificações adicionais antes de emitir o veredito. Reforcei a distinção entre um processo legítimo e seu possível uso malicioso, bem como entre ausência de indicadores conhecidos e ausência de ameaças.

## 9. Escopo

A investigação ocorreu em ambiente educacional simulado, com orientação. Não realizei análise independente de malware, captura de memória, coleta de logs de produção ou ações de contenção. Nem todos os valores consultados e estados finais foram preservados; por isso, não atribuo conclusões ou resultados que não estejam sustentados pelas evidências registradas.

## Referência

TryHackMe — Introduction to EDR, trilha SOC Level 1. Documentação própria dos conceitos e das investigações; flags, gabaritos, credenciais e identificadores pessoais desnecessários omitidos.
