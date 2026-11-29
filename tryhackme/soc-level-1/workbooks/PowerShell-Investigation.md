# PowerShell Investigation — Workbook SOC L1

## Objetivo e gatilho

Investigar execução suspeita de PowerShell, incluindo downloads e processos incomuns. PowerShell é uma ferramenta administrativa legítima; a detecção deve considerar o contexto.

## Fontes e conceitos

| Fonte | Informação |
| --- | --- |
| Inventário de ativos e identidades | Função do host, criticidade e contexto da conta. |
| SIEM / EDR | Árvore de processos, argumentos, conta e horários. |
| Logs Windows | Criação de processos (4688, quando habilitado) e Script Block Logging (4104, quando habilitado). |
| Proxy, DNS e firewall | Destinos e conexões relacionadas. |
| Repositório de software autorizado | Origem esperada, assinatura e mudanças aprovadas. |

Análise estática examina um arquivo sem executá-lo. Uma árvore de processos permite rastrear os processos pai e filho. SYSTEM é uma identidade privilegiada, não um processo.

## Procedimento

1. Assumir o alerta e obter contexto do host, conta, função e criticidade.
2. Consultar os registros de execução e preservar linha de comando, caminhos, horários e identificadores dos processos.
3. Investigar a árvore de processos e a origem da execução; correlacionar autenticações e mudanças autorizadas.
4. Se houver download, consultar reputação e origem, verificar hash e assinatura e encaminhar o arquivo para análise controlada autorizada. Não executar o conteúdo suspeito.
5. Correlacionar eventos de rede e endpoint, procurando confirmar o comportamento detectado e possíveis efeitos.
6. Registrar evidências, hipóteses, lacunas e veredito; encaminhar conforme a necessidade.

## Fluxo de decisão

```mermaid
flowchart TD
 A[Assumir e consultar inventário] --> B[Consultar execução e árvore de processos]
 B --> C[Validar origem e contexto do arquivo]
 C --> D{Evidências suficientes?}
 D -->|Não| E[Solicitar telemetria ou apoio]
 D -->|Sim| F{Comportamento suspeito sustentado?}
 F -->|Sim| G[Documentar e escalonar conforme risco]
 F -->|Não| H[Justificar atividade esperada e encerrar]
```

## Critérios

- TP: evidências combinadas sustentam execução ou download suspeito, por exemplo origem não confiável associada a processo anômalo.
- FP: atividade administrativa corroborada por contexto, autorização e registros.
- Inconclusivo: ausência de telemetria suficiente; manter pendente ou encaminhar.
- Escalonar diante de execução suspeita privilegiada, indícios de comprometimento ou necessidade de análise forense. Não confundir detecção com confirmação de infecção.
- Sugerir revisão de regras somente após justificar falsos positivos recorrentes; não criar exclusões amplas sem validação.


## Registro e encaminhamento

Utilizar o [modelo de registro do manual](README.md#modelo-de-registro). Preservar evidências em armazenamento autorizado, registrar origem e horário e separar observações de hipóteses. Não realizar contenção sem autorização; comunicar urgências conforme a cadeia de escalonamento.

**Estado:** guia educacional v1.0 — 29/11/2026, não validado em produção.
