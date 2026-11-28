# Humans as Attack Vectors — SOC Level 1

**Plataforma:** TryHackMe  
**Data:** 28/11/2026  
**Modalidade:** laboratório educacional simulado, com atividades guiadas e decisões individuais  
**Foco:** engenharia social, triagem de alertas, contenção e mitigação de riscos

## 1. Objetivo

Nesta sala, estudei como atacantes exploram o comportamento humano para obter acesso a contas, sistemas e informações. Meu objetivo foi identificar sinais de engenharia social, avaliar evidências de atividades suspeitas e relacionar as decisões de segurança a medidas preventivas.

## 2. Fundamentos técnicos

| Conceito | Aplicação |
| --- | --- |
| Social engineering | Manipulação de pessoas para obter informações ou induzir ações que comprometam a segurança. |
| Phishing | Uso de mensagens fraudulentas para induzir a entrega de dados ou a execução de arquivos. |
| Impersonation | Falsificação de identidade para conquistar confiança. |
| Deepfake | Conteúdo sintético ou manipulado que simula a identidade de uma pessoa. |
| Detection | Identificação de atividades potencialmente maliciosas. |
| Mitigation | Redução da probabilidade ou do impacto de uma ameaça. |
| Containment | Limitação da atuação de uma ameaça durante a resposta ao incidente. |

## 3. Employees at Risk — análise dos casos

### 3.1 Instalador suspeito

Um engenheiro de software precisava instalar o 7-Zip, mas o antivírus bloqueou seis tentativas de execução do arquivo `Setup.exe`. O download havia sido realizado a partir de um site não oficial, `best-freeapps-2025[.]top`.

Considerei a origem do arquivo e os bloqueios do antivírus como sinais de risco. A urgência da instalação não justificava reduzir os controles de segurança.

A medida adequada no exercício foi colocar o instalador em quarentena e orientar a utilização da versão oficial do software. Não havia evidência suficiente para confirmar uma infecção ou classificar definitivamente o arquivo como malware.

### 3.2 E-mail financeiro suspeito

Analisei um alerta de anexo suspeito apresentado pelo SIEM (Security Information and Event Management). A mensagem simulava uma confirmação de pagamento da Stripe destinada ao diretor financeiro.

| Evidência | Observação |
| --- | --- |
| Domínio do remetente | `stripe-payments[.]xyz`, semelhante à marca legítima. |
| Contexto | Suposta confirmação de pagamento de US$ 23.650,00. |
| Anexo | `Invoice.rar`, protegido por senha. |

Identifiquei sinais compatíveis com phishing: imitação de marca, contexto financeiro e um arquivo compactado cuja proteção por senha poderia dificultar a inspeção automatizada.

Resolvi este caso individualmente. Minha avaliação foi de suspeita elevada de phishing; não tenho registro preservado da alternativa exata selecionada. O conteúdo do anexo não foi analisado, portanto não confirmei a presença de malware.

Em produção, recomendaria preservar a mensagem, verificar cabeçalhos e autenticação do remetente, consultar a transação por um canal oficial e encaminhar o anexo para análise em ambiente apropriado. Essas verificações não foram executadas no laboratório.

### 3.3 Falsificação de identidade do CEO

Uma funcionária do suporte de TI recebeu uma ligação às 21h, de um número oculto, solicitando a redefinição da senha do CEO. A solicitação havia sido aprovada. O cenário apresentava um registro de autenticação nos Estados Unidos, país onde o executivo residia, mas não foi possível confirmar sua identidade por telefone ou mensagem.

Avaliei que a localização geográfica do acesso não era suficiente para estabelecer sua legitimidade. A impossibilidade de confirmar a identidade e as circunstâncias da solicitação justificavam uma intervenção preventiva.

O laboratório validou a decisão e informou que a ligação utilizava um deepfake e que o roubo dos e-mails foi impedido. Não preservei o texto exato da alternativa escolhida.

Como medidas adicionais em produção, recomendaria revisar a redefinição de senha, verificar sessões e eventos de autenticação, confirmar a identidade por um canal confiável e escalar o caso conforme os procedimentos da organização.

### 3.4 Página fraudulenta de autenticação

Investiguei um alerta de localização anômala de login em uma conta Microsoft 365. A funcionária trabalhava habitualmente em Oxford e o acesso foi registrado em Londres, ambas no Reino Unido.

O histórico de navegação apresentado pela simulação incluía os seguintes endereços (neutralizados para evitar acesso acidental):

- `http://login[.]micrsoft365-online[.]ru`
- `https://hroyhiqtspqgkp[.]info`
- `https://mail[.]tryhackme[.]thm`

Identifiquei a grafia `micrsoft` como um sinal de typosquatting (uso de nomes semelhantes aos de marcas legítimas). Considerei a sequência de navegação mais relevante do que a diferença geográfica isolada.

Minha decisão foi desabilitar temporariamente a conta para limitar o possível acesso indevido. O exercício validou a decisão e confirmou que a funcionária havia sido vítima de uma página falsa de autenticação.

O bloqueio da conta representa contenção, não comprovação de que todas as sessões foram encerradas ou de que a ameaça foi eliminada.

## 4. Security Policy — mitigação de riscos

Na segunda atividade prática, selecionei quatro medidas para reduzir a exposição a ataques de engenharia social, considerando também o impacto operacional dos controles.

| Medida | Finalidade |
| --- | --- |
| Security Awareness Program | Conscientizar funcionários sobre mensagens fraudulentas, solicitações suspeitas e canais de denúncia. |
| Antivirus Solution | Detectar e bloquear arquivos e atividades potencialmente maliciosos nos dispositivos. |
| Anti-Phishing Solution | Identificar e filtrar mensagens fraudulentas antes que alcancem os destinatários. |
| Access Management Policy | Estabelecer procedimentos de verificação de identidade e gerenciamento de solicitações de acesso. |

Não priorizei a aprovação manual de todos os logins nem restrições generalizadas de navegação, devido ao impacto operacional. A varredura diária de vulnerabilidades é relevante para a segurança técnica, mas não era a medida mais diretamente relacionada aos riscos humanos apresentados neste exercício.

A seleção combina pessoas, processos e tecnologia, aplicando o princípio de defesa em profundidade: utilizar controles complementares para reduzir a dependência de uma única barreira de proteção.

## 5. Resultados e limitações

Concluí as atividades Employees at Risk e Security Policy. Os quatro casos permitiram praticar a interpretação de alertas, a avaliação de riscos e a escolha de medidas proporcionais ao contexto. A conclusão da segunda atividade não está acompanhada de uma captura final neste registro.

As evidências e os resultados pertencem a um ambiente simulado. Não realizei análise independente de cabeçalhos de e-mail, arquivos maliciosos, logs brutos ou reputação externa de domínios. As recomendações para ambientes corporativos não representam ações executadas em produção.

## 6. Aprendizados

O principal aprendizado foi entender que uma autenticação bem-sucedida ou uma solicitação aparentemente legítima não é suficiente para estabelecer confiança. Aprendi a avaliar o contexto, correlacionar evidências e distinguir suspeita de comprometimento confirmado.

Também compreendi que o trabalho do SOC envolve não apenas detectar e investigar alertas, mas identificar oportunidades de mitigação que reduzam a recorrência de incidentes. Pretendo aprofundar esses conhecimentos em laboratórios de análise de e-mail, autenticação e monitoramento de endpoints.

## Referência

TryHackMe — Humans as Attack Vectors, trilha SOC Level 1. Atividades educacionais e cenários simulados da sala. Flags e credenciais omitidas.
