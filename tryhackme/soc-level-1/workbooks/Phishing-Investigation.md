# Phishing Investigation — Workbook SOC L1

## Objetivo e gatilho

Investigar alertas de mensagens externas suspeitas, anexos ou links potencialmente maliciosos, sem presumir comprometimento do destinatário.

## Fontes e conceitos

| Fonte | Informação |
| --- | --- |
| SIEM e gateway de e-mail | Identificador da mensagem, entrega, bloqueio e destinatários. |
| Inventário de identidades | Função e contexto esperado dos destinatários. |
| Cabeçalhos EML | Remetente declarado, cadeia de entrega, SPF, DKIM e DMARC. |
| Threat Intelligence | Reputação de domínios, URLs e hashes. |
| EDR e sandbox autorizada | Interação com anexos e comportamento observado. |

SPF verifica a autorização da origem de envio para o domínio avaliado; DKIM valida assinatura e integridade das partes assinadas; DMARC avalia alinhamento do domínio visível com SPF ou DKIM. Falhas são indícios, não comprovação isolada de fraude.

## Procedimento

1. Assumir o alerta e preservar a mensagem original em local autorizado; registrar horários e escopo.
2. Consultar o perfil dos destinatários, verificar se a comunicação é esperada e identificar mensagens relacionadas.
3. Examinar cabeçalhos, autenticação, links, linguagem de urgência e divergências de identidade. Não clicar em links suspeitos.
4. Identificar tipo real do anexo, extensão, hash e reputação; solicitar análise estática ou sandbox aprovada, sem executar no equipamento de trabalho.
5. Correlacionar entrega, abertura, execução e eventos de endpoint quando disponíveis. Registrar o que não foi possível verificar.
6. Justificar o veredito e encaminhar evidências ao responsável adequado.

## Fluxo de decisão

```mermaid
flowchart TD
 A[Assumir e preservar mensagem] --> B[Enriquecer identidades e cabeçalhos]
 B --> C[Analisar links e anexos com segurança]
 C --> D{Evidências suficientes?}
 D -->|Não| E[Solicitar dados ou apoio]
 D -->|Sim| F{Atividade suspeita sustentada?}
 F -->|Sim| G[Documentar e escalonar conforme impacto]
 F -->|Não| H[Justificar legitimidade e encerrar conforme política]
```

## Critérios

- TP: combinação de evidências sustenta phishing, falsificação ou conteúdo malicioso.
- FP: origem, conteúdo e finalidade corroborados como legítimos.
- Inconclusivo: cabeçalhos, anexo ou telemetria ausentes; solicitar apoio e não encerrar prematuramente.
- Escalonar com prioridade quando houver execução suspeita, credenciais possivelmente expostas, múltiplos destinatários ou conta privilegiada. Recomendar contenção conforme autorização, sem afirmar que foi executada.


## Registro e encaminhamento

Utilizar o [modelo de registro do manual](README.md#modelo-de-registro). Preservar evidências em armazenamento autorizado, registrar origem e horário e separar observações de hipóteses. Não realizar contenção sem autorização; comunicar urgências conforme a cadeia de escalonamento.

**Estado:** guia educacional v1.0 — 29/11/2026, não validado em produção.
