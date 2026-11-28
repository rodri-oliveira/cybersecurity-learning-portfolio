# Systems as Attack Vectors — SOC Level 1

**Plataforma:** TryHackMe  
**Data:** 28/11/2026  
**Modalidade:** laboratório educacional simulado, com decisões individuais e revisão dos conceitos  
**Foco:** vulnerabilidades, configurações inseguras, análise de risco e remediação

## 1. Objetivo

Nesta sala, estudei como sistemas podem ser comprometidos por falhas de software, configurações inseguras, credenciais fracas e ataques à cadeia de suprimentos. Meu objetivo foi identificar a causa provável de cada cenário, distinguir exposição de comprometimento e selecionar medidas de segurança proporcionais ao risco.

## 2. Fundamentos técnicos

| Conceito | Aplicação |
| --- | --- |
| Vulnerability | Fraqueza de segurança que pode ser explorada. |
| Exploit | Código ou técnica que explora uma vulnerabilidade. |
| CVE (Common Vulnerabilities and Exposures) | Identificador padronizado de uma vulnerabilidade divulgada. |
| Zero-day | Falha desconhecida pelo fornecedor quando descoberta ou explorada, frequentemente sem correção disponível naquele momento. |
| Patch | Atualização destinada a corrigir uma falha de software. |
| Misconfiguration | Configuração insegura que aumenta a exposição de um sistema, mesmo quando o software está atualizado. |
| Supply chain attack | Ataque que compromete um fornecedor, software ou componente confiável para atingir seus usuários. |
| Hardening | Fortalecimento da segurança de um sistema pela redução de sua superfície de ataque. |
| Remediation | Correção da causa de um problema de segurança. |

Aprendi que um sistema pode ser atacado sem interação direta da vítima e que a criticidade do ativo influencia a avaliação de risco. Também estudei o caso ToolShell, associado à vulnerabilidade CVE-2025-53770 no SharePoint Server, como exemplo da importância das correções de segurança. Não realizei testes de exploração dessa vulnerabilidade.

## 3. Systems at Risk — análise dos casos

### 3.1 Servidor de e-mail exposto à internet

| Evidência apresentada | Observação |
| --- | --- |
| Ativo | `HQ-MAIL-02` |
| Serviço | Microsoft Exchange |
| Identificador informado | `CVE-2024-49040` |
| Fonte | Relato da equipe de testes de invasão no cenário |
| Exposição | Servidor acessível pela internet |

O exercício informou que a equipe de testes de invasão conseguiu comprometer o servidor por meio da vulnerabilidade indicada. Tratei esse relato como uma evidência do cenário simulado, sem inferir o mecanismo técnico da CVE ou confirmar sua exploração por terceiros.

Minha decisão foi solicitar à equipe de TI a aplicação da correção e a atualização do Exchange. Identifiquei que a aplicação de um patch era a medida mais diretamente relacionada à falha de software apresentada.

Em produção, recomendaria validar a aplicabilidade da atualização, investigar possíveis sinais de exploração anterior e verificar a eficácia da correção. Restringir o acesso ao serviço poderia reduzir temporariamente a exposição, mas não substituiria a remediação. Essas ações adicionais não foram executadas.

### 3.2 Site WordPress comprometido

O cenário descrevia um ataque de força bruta contra o painel administrativo do WordPress. Os atacantes conseguiram acesso e substituíram a página principal por links maliciosos e anúncios de jogos de azar, caracterizando uma alteração não autorizada do conteúdo (defacement).

Inicialmente, considerei atualizar todos os componentes do site, supondo que uma nova versão eliminaria as alterações maliciosas. Também identifiquei a necessidade de alterar a senha administrativa.

Ao revisar meu raciocínio, reconheci que uma atualização de software não garante a remoção de arquivos maliciosos, alterações de conteúdo ou mecanismos de persistência. A causa apresentada era o comprometimento de uma credencial por força bruta, não uma vulnerabilidade de software identificada.

Corrigi minha decisão para priorizar a troca da senha administrativa por uma mais segura, conforme a alternativa esperada no exercício.

Em produção, essa medida isolada não seria suficiente para declarar o incidente resolvido. Eu recomendaria preservar evidências, revogar sessões, investigar possíveis mecanismos de persistência, restaurar conteúdo a partir de uma cópia confiável, verificar a integridade do ambiente e implementar MFA (autenticação multifator), conforme os procedimentos da organização. Essas ações não foram realizadas no exercício.

**Lição aprendida:** preciso distinguir a correção da causa do incidente da recuperação do sistema já comprometido.

### 3.3 Inteligência de ameaças — firewalls Cisco

Uma empresa vizinha havia sofrido um ataque de ransomware após a exploração de um firewall Cisco antigo. O alerta recomendava auditar os dispositivos da organização para evitar uma situação semelhante.

Identifiquei que o alerta tinha caráter preventivo: não havia evidências apresentadas de um ataque direto aos nossos sistemas. Optei por verificar a segurança dos firewalls corporativos e aplicar as atualizações necessárias, reduzindo a exposição a vulnerabilidades conhecidas.

Não considerei necessário substituir todos os dispositivos de um fabricante ou desativar os firewalls durante a auditoria. A escolha foi validada pelo avanço no exercício.

Em produção, recomendaria conferir o inventário de equipamentos, versões de firmware, suporte do fabricante e vulnerabilidades aplicáveis, priorizando falhas exploradas ativamente. Também verificaria os registros de eventos em busca de possíveis sinais de exploração anterior. Não realizei essas verificações em equipamentos reais.

### 3.4 Suspeita de ataque à cadeia de suprimentos

| Evidência apresentada | Observação |
| --- | --- |
| Ativo | `LPT-01518` |
| Aplicação | Software de design 3D considerado confiável |
| Evento | Aumento incomum de eventos de segurança |
| Comportamento | Execução de comandos maliciosos no CMD (interpretador de comandos do Windows) |
| Contexto temporal | Comportamento observado após uma atualização recente |

Identifiquei uma possível relação entre a atualização recente do aplicativo e a execução de comandos maliciosos. Optei por investigar um possível ataque à cadeia de suprimentos, buscando registros recentes de segurança relacionados ao produto.

A proximidade temporal entre a atualização e os eventos suspeitos sustenta a hipótese, mas não comprova que o fornecedor ou o pacote de atualização tenha sido comprometido.

Como próximos passos em produção, eu consultaria os comunicados do fornecedor, verificaria a origem e a versão da atualização, analisaria a árvore de processos e buscaria ocorrências semelhantes em outros dispositivos. Também avaliaria o isolamento do notebook conforme as autorizações e os procedimentos internos.

Não realizei essas consultas ou análises externas durante o exercício.

## 4. Remediation Plan — medidas de proteção

Selecionei quatro medidas complementares para reduzir a exposição dos sistemas:

| Medida | Justificativa |
| --- | --- |
| Treinamento de segurança para TI | Reduzir erros de configuração e fortalecer práticas de administração segura. |
| Proteção antivírus | Detectar e bloquear atividades potencialmente maliciosas nos sistemas corporativos críticos. |
| Política de gerenciamento de patches | Estabelecer um processo para identificar, testar e aplicar correções de software. |
| Política de senhas seguras | Exigir senhas fortes e geradas automaticamente para contas administrativas e de serviço. |

A atividade validou as quatro medidas selecionadas. Priorizei controles que combinam pessoas, processos e tecnologia, aplicando o princípio de defesa em profundidade.

Não priorizei o bloqueio generalizado do site público, o uso de uma conta compartilhada pela equipe de TI ou a adoção de nomes obscuros para servidores. Contas compartilhadas prejudicam a rastreabilidade individual, e nomes pouco intuitivos não substituem controles efetivos de segurança.

## 5. Resultados e limitações

Completei os quatro cenários de Systems at Risk e o plano de remediação. Nas minhas respostas iniciais, identifiquei corretamente as medidas nos casos do Exchange, dos firewalls Cisco e da aplicação de design 3D. No caso do WordPress, revisei e corrigi minha decisão após identificar a diferença entre uma falha de software e uma credencial comprometida.

A conclusão do plano de remediação foi registrada sem uma captura final preservada neste relatório.

As atividades consistiram na avaliação de evidências e decisões dentro de uma interface simulada. Não executei patches, alterações de senhas, testes de invasão, varreduras de vulnerabilidades ou ações de contenção em sistemas reais. As recomendações adicionais representam procedimentos que eu avaliaria em um ambiente autorizado, não resultados de ações executadas.

## 6. Aprendizados

Aprendi a relacionar a medida corretiva à causa do problema e a distinguir vulnerabilidade, exposição, tentativa de exploração e comprometimento. Reforcei também que a recuperação de um sistema exige mais do que uma atualização ou troca de senha quando já ocorreu acesso indevido.

A análise de inteligência de ameaças mostrou como informações externas podem orientar ações preventivas. O cenário de cadeia de suprimentos reforçou a necessidade de avaliar o comportamento de aplicações mesmo quando elas são consideradas confiáveis.

Pretendo aprofundar esses conhecimentos em laboratórios de análise de logs, gerenciamento de vulnerabilidades e monitoramento de dispositivos.

## Referência

TryHackMe — Systems as Attack Vectors, trilha SOC Level 1. Atividades educacionais e cenários simulados da sala. Flags e credenciais omitidas.
