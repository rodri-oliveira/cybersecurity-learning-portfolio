# Network Scanning Investigation — Workbook SOC L1

## Objetivo e gatilho

Investigar alertas de varredura de portas e descoberta de rede a partir de registros existentes, distinguindo atividades autorizadas de comportamentos suspeitos.

## Fontes e conceitos

| Fonte | Informação |
| --- | --- |
| Firewall / IDS / SIEM | Origem, destinos, portas, horário, volume e ação registrada. |
| Diagrama de rede e inventário | Segmentos, função dos ativos e criticidade. |
| VPN / autenticação | Identidade declarada, sessão e associação de endereços. |
| Registro de mudanças | Janela, escopo e autorização de varreduras. |
| EDR e logs de ativos | Atividade relacionada no dispositivo, quando disponível. |

TCP utiliza portas para identificar endpoints de comunicação; o número da porta não comprova o serviço configurado. CIDR indica o tamanho do prefixo de rede. Autenticação bem-sucedida não garante que a pessoa seja a proprietária legítima da conta.

## Procedimento

1. Assumir o alerta; registrar regra, origem, destino, horário, fuso e gravidade.
2. Enriquecer os IPs com inventário e diagrama; identificar segmentos afetados e possíveis associações de sessão VPN.
3. Consultar registros existentes para identificar portas e destinos examinados, resultados permitidos ou bloqueados e padrão temporal. Não iniciar nova varredura como parte automática da triagem.
4. Verificar se a origem corresponde a ferramenta autorizada (por exemplo Nessus ou Zabbix); confirmar finalidade, janela, escopo e responsável. Uma origem catalogada não basta.
5. Correlacionar mudanças autorizadas, autenticações e eventos de endpoint. Preservar evidências relevantes e lacunas.
6. Justificar o veredito e decidir o encaminhamento conforme criticidade e política.

## Fluxo de decisão

```mermaid
flowchart TD
 A[Assumir e enriquecer IPs] --> B[Analisar registros de varredura]
 B --> C[Consultar escopo e autorização]
 C --> D{Contexto suficiente?}
 D -->|Não| E[Solicitar dados ou apoio]
 D -->|Sim| F{Atividade autorizada e esperada?}
 F -->|Sim| G[Justificar falso positivo conforme regra]
 F -->|Não| H[Documentar atividade suspeita e escalonar]
```

## Critérios

- TP: comportamento de descoberta suspeito sustentado pelos registros e contexto; não significa exploração confirmada.
- FP: varredura compatível com ferramenta, escopo, janela e autorização confirmados, quando a regra pretendia detectar atividade maliciosa.
- Inconclusivo: origem, contexto ou autorização não confirmados; obter dados adicionais.
- Escalonar quando houver atividade não autorizada, indícios de conta comprometida, ativos críticos afetados ou necessidade de contenção. Não esperar confirmação de dano se a urgência exigir comunicação.
- Ajustar detecções somente com aprovação, evitando exclusões indiscriminadas de ferramentas corporativas.


## Registro e encaminhamento

Utilizar o [modelo de registro do manual](README.md#modelo-de-registro). Preservar evidências em armazenamento autorizado, registrar origem e horário e separar observações de hipóteses. Não realizar contenção sem autorização; comunicar urgências conforme a cadeia de escalonamento.

**Estado:** guia educacional v1.0 — 29/11/2026, não validado em produção.
