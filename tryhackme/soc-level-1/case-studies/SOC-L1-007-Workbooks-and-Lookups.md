# SOC Workbooks and Lookups — Enriquecimento e guias de investigação

**Plataforma:** TryHackMe  
**Data:** 29/11/2026  
**Modalidade:** exercícios educacionais guiados, interpretação individual e revisão conceitual  
**Ambiente:** cenários e construtor de fluxos simulados

## 1. Objetivo

Nesta sala, pratiquei o enriquecimento de alertas por meio de inventários de identidades e ativos, interpretação de diagramas de rede e construção de fluxos de investigação. Meu objetivo foi desenvolver autonomia para correlacionar informações e justificar decisões antes de estabelecer um veredito.

## 2. Fundamentos

| Conceito | Aplicação |
| --- | --- |
| Enrichment | Complementar o alerta com contexto de identidades, ativos e ameaças. |
| Lookup | Consultar uma fonte de informação complementar. |
| Identity Inventory | Identificar funções, departamentos e grupos de acesso. |
| Asset Inventory | Identificar finalidade, localização e responsáveis por recursos tecnológicos. |
| Network Diagram | Compreender segmentos, serviços e relações entre redes. |
| Workbook | Organizar verificações e decisões de investigação. |

## 3. Caso 007-A — Compartilhamento de registros financeiros

Consultei os inventários apresentados no exercício para interpretar o acesso de um diretor financeiro a um servidor de arquivos e o compartilhamento de um documento com um consultor financeiro dos EUA.

| Evidência | Interpretação |
| --- | --- |
| Origem: Chief Financial Officer | Função compatível com acesso a registros financeiros. |
| Destino: US Financial Adviser | Função compatível com a finalidade do documento. |
| Grupos VPN e FINANCE presentes nos dois perfis | Contexto de acesso compatível; não comprova autorização específica. |
| Servidor HQ-FINFS-02 | Servidor de arquivos destinado a registros financeiros. |

Inicialmente, consultei a tabela de fontes de inventário, em vez dos registros de ativos. Corrigi a consulta e localizei a finalidade do servidor. Correlacionei de forma individual os cargos, os grupos e a natureza dos dados.

Concluí que o compartilhamento parecia legítimo e esperado no cenário apresentado. Em produção, eu confirmaria a autorização específica, a classificação do documento, o destino real e a política de compartilhamento. Não realizei essas verificações externas.

## 4. Caso 007-B — Varredura de rede após acesso VPN

### Linha do tempo

| Horário do cenário | Evidência |
| --- | --- |
| 08:00 | Conexões repetidas de um IP público à porta TCP/10443 do firewall. |
| 08:23 | Associação registrada entre o IP público e o endereço privado 10.10.0.53. |
| 08:25 | Varredura da sub-rede 172.16.15.0/24, sem portas abertas identificadas. |
| 08:32 | Nova varredura, desta vez na sub-rede 172.16.23.0/24. |

O endereço público do cenário foi omitido por não ser necessário à demonstração do raciocínio.

### Contexto de rede

| Segmento | Rede |
| --- | --- |
| Database Subnet | 172.16.15.0/24 |
| VPN Subnet | 10.10.0.0/16 |
| Office Subnet | 172.16.23.0/24 |

Pesquisei a porta TCP/10443 e interpretei sua possível associação com HTTPS ou VPN. O diagrama do exercício permitiu identificar a função configurada, sem assumir que o número da porta define universalmente o serviço.

Revisei o conceito de CIDR (Classless Inter-Domain Routing): em IPv4, um prefixo /24 reserva 24 dos 32 bits para a rede e deixa oito bits para endereços de host, totalizando 256 endereços, normalmente 254 utilizáveis. A máscara correspondente é 255.255.255.0.

### Análise e veredito

Minha hipótese inicial foi a de um funcionário acessando a rede remotamente. A associação do IP privado sugeriu uma sessão VPN, mas não demonstrou a identidade real da pessoa. Quando observei a varredura sucessiva em segmentos distintos, reavaliei a hipótese: o comportamento sugeria reconhecimento da infraestrutura e procura por serviços acessíveis, em vez de acesso dirigido a um recurso conhecido.

Classifiquei a atividade como True Positive no contexto do exercício. Uma varredura de rede não comprova exploração, movimentação lateral ou exfiltração. Ferramentas corporativas autorizadas também podem realizar varreduras; o contexto precisa ser validado.

Em produção, eu correlacionaria os logs de autenticação e sessão VPN, firewall, inventário, escopo de varreduras autorizadas e registros de alterações. Essas verificações são recomendações, não ações executadas.

## 5. Workbooks: teoria e construção

Estudei a utilização de guias padronizados por analistas L1, incluindo enriquecimento, investigação e escalonamento. O exemplo de inventário de identidades utilizava uma plataforma de RH, BambooHR.

Concluí três exercícios de organização de etapas em fluxogramas:

| Guia | Competência praticada |
| --- | --- |
| Email Analysis | Contexto do destinatário, autenticação de e-mail, análise de anexos e documentação. |
| PowerShell Analysis | Contexto do ativo, reputação de origem, análise estática e árvore de processos. |
| Network Analysis | Contexto de IPs, portas observadas, escopo de ferramentas autorizadas e coleta de evidências. |

No primeiro guia, precisei de orientação para distinguir a atribuição inicial do alerta da análise técnica. Nos seguintes, apliquei a estrutura de forma mais autônoma: assumir, enriquecer, investigar, documentar e encaminhar ou encerrar conforme o resultado.

Como complemento, organizei [guias próprios de consulta](../workbooks/README.md), com critérios de decisão, tratamento de incerteza e recomendações de segurança. São modelos educacionais, não reprodução dos fluxogramas ou gabaritos da plataforma.

## 6. Revisão e evolução

Concluí a sala e acertei cinco de cinco questões de revisão sobre enriquecimento, comportamento de rede, sub-redes, procedimentos de investigação e tomada de decisão.

Na última questão, considerei que uma varredura originada de uma ferramenta corporativa pode ocorrer fora do padrão devido a manutenção ou atividade excepcional. Propus confirmar a programação, o escopo e a autorização antes de emitir um veredito.

Ainda preciso ampliar meu repertório de protocolos, redes e sistemas operacionais. Durante a revisão de CIDR, corrigi a distinção entre bits de rede e bits de host. Também identifiquei que alternativas muito evidentes limitam a avaliação da minha autonomia; pretendo praticar cenários com hipóteses concorrentes.

## 7. Limitações

A atividade foi realizada com cenários simulados e exercícios de construção de fluxos, sem coleta independente de logs, análise de arquivos reais, acesso a sistemas corporativos ou contenção. A conclusão dos workbooks foi registrada durante a prática, sem preservar todas as telas finais. Não publico flags, gabaritos ou identificadores pessoais desnecessários.

## Referência

TryHackMe — SOC Workbooks and Lookups, trilha SOC Level 1.
