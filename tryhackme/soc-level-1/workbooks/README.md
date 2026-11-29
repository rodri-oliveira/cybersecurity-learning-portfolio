# SOC L1 — Manual de investigação

Organizei estes guias próprios para consulta durante meus estudos e laboratórios Blue Team. Eles complementam os [estudos de caso](../README.md): os relatórios descrevem atividades realizadas; os workbooks orientam investigações futuras.

| Guia | Aplicação |
| --- | --- |
| [Phishing Investigation](Phishing-Investigation.md) | Mensagens suspeitas, autenticação e anexos. |
| [PowerShell Investigation](PowerShell-Investigation.md) | Execução suspeita, downloads e contexto de processos. |
| [Network Scanning Investigation](Network-Scanning-Investigation.md) | Varreduras, contexto de rede e autorização. |

## Como utilizar

Assumir o alerta conforme a fila, registrar a hora e o identificador, consultar as fontes disponíveis, correlacionar evidências e documentar a decisão. Se os dados forem insuficientes, manter a investigação pendente e solicitar apoio; não forçar um veredito binário.

True Positive indica que a condição suspeita detectada foi sustentada pelas evidências; não implica necessariamente comprometimento confirmado. False Positive exige justificativa contextual. Gravidade, urgência e escalonamento dependem do impacto, da confiança e do procedimento da organização.

## Modelo de registro

- Identificador, horário e fuso, regra, gravidade e responsável.
- Who, What, When, Where, Why (cinco Ws).
- Evidências, fontes e lacunas; hipóteses separadas dos fatos.
- Veredito, justificativa, ações realizadas e recomendações pendentes.
- Destinatário do escalonamento e estado do atendimento.

## Escopo e manutenção

Versão inicial 1.0 — 29/11/2026. Material educacional elaborado a partir dos conceitos estudados; ainda não validado em produção. Não substitui procedimentos internos, autorização de resposta a incidentes ou políticas de preservação de evidências. Utilizar apenas ambientes autorizados. Não enviar dados corporativos a serviços públicos sem autorização. Revisar os guias conforme novos laboratórios e manter as mudanças no histórico Git.
