# SOC-L1-010 — Splunk: VPN Log Analysis

> Laboratório educacional guiado — TryHackMe | SOC Level 1  
> Data: 03/12/2026 · Rodrigo de Oliveira

## 1. Resumo executivo

Neste laboratório, utilizei o Splunk para importar, indexar e analisar registros históricos de VPN em JSON. Meu objetivo foi desenvolver habilidades de triagem, identificação de contas associadas a IPs e análise de origens geográficas utilizando SPL (Search Processing Language).

Validei a ingestão de 2.862 eventos e realizei pesquisas por usuário, IP e país. O exercício não apresentou um alerta real de comprometimento; pratiquei técnicas de investigação e enriquecimento, não a confirmação de um incidente.

## 2. Ambiente e escopo

- Plataforma: TryHackMe, SOC Level 1.
- Ferramenta: Splunk, Search & Reporting.
- Fonte: logs de VPN em JSON delimitado por linhas.
- Período: registros históricos de 2022 observados na prévia; pesquisas em All Time.
- Modalidade: laboratório guiado, sem interação com sistemas externos.

## 3. Ingestão e preparação das evidências

Estudei as diferenças entre Upload (importação manual), Monitor (monitoramento contínuo de fontes locais) e Forward (recebimento de dados encaminhados). Escolhi Upload para importar o arquivo fornecido.

| Etapa | Configuração aplicada |
| --- | --- |
| Select Source | Arquivo JSON de VPN |
| Set Source Type | `_json` |
| Input Settings | Índice dedicado `vpn_logs`, tipo Events, host padrão |
| Review / Done | Importação confirmada pela interface |
| Search & Reporting | All Time |

Mantive os padrões do laboratório, inclusive Data Integrity Check desabilitado, sem recomendar essa configuração para produção. Aprendi a importância de evitar importações duplicadas, que podem distorcer as contagens.

### Campos relevantes

| Campo | Utilidade investigativa |
| --- | --- |
| `_time` / `EventTime` | Horário interpretado e horário original do evento |
| `action` | Estabelecimento (built) ou encerramento (teardown) |
| `UserName` | Conta associada |
| `Source_ip` | IP de origem registrado |
| `Source_Country` / `source_state` | Origem geográfica registrada |
| `port` / `protocol` | Contexto da comunicação |
| `host` | Metadado atribuído na ingestão; não equivale ao IP do cliente |

## 4. Investigação e evidências

### 4.1 Validação da ingestão

```spl
index=vpn_logs
| stats count
```

Selecionei o índice e utilizei o pipe para encaminhar os eventos a `stats count`. Observei 2.862 eventos na interface. Essa contagem estabeleceu a referência inicial. Eventos não equivalem necessariamente a sessões únicas, pois uma sessão pode gerar registros de abertura e encerramento.

### 4.2 Pesquisa centrada em uma conta

```spl
index=vpn_logs
| spath
| search UserName="<usuario>"
| stats count
```

Utilizei `spath` para extrair campos JSON e `search` para restringir a pesquisa à conta solicitada. Concluí a contagem no laboratório. Interpretei essa técnica como um recurso para isolar registros de uma conta durante a triagem; o volume de eventos isoladamente não comprova comprometimento.

### 4.3 Identificação de contas associadas a um IP

```spl
index=vpn_logs
| spath
| search Source_ip="<ip_de_origem>"
| stats values(UserName) as UserName count
```

Inverti a perspectiva da pesquisa, partindo do IP para identificar a conta associada. Usei `values(UserName)` para retornar nomes distintos, `as` para nomear a coluna e `count` para contar eventos. Identifiquei a conta solicitada, mas reconheço que essa associação não comprova a identidade da pessoa que utilizou a conexão.

### 4.4 Análise geográfica

```spl
index=vpn_logs
| spath
| search Source_Country!="<pais>"
| stats count
```

Apliquei o operador de desigualdade para excluir um país e contar os registros restantes com o campo preenchido. Concluí a questão e compreendi como esse filtro pode auxiliar na identificação de acessos fora de regiões habituais. Campos ausentes e limitações de geolocalização precisam ser considerados.

### 4.5 Isolamento de eventos por IP

```spl
index=vpn_logs
| spath
| search Source_ip="<ip_de_origem>"
| stats count
```

Utilizei a filtragem por endereço IP para concluir a atividade. Não registrei o resultado numérico da última questão neste relatório, portanto não o apresento como evidência verificada.

> Omiti os valores específicos das respostas do desafio, exceto a contagem geral de validação da ingestão. Os parâmetros entre `< >` são ilustrativos e precisam ser substituídos antes da execução.

## 5. Hipóteses e avaliação de falsos positivos

| Hipótese possível | Explicação legítima | Evidência adicional necessária |
| --- | --- | --- |
| Origem geográfica incomum | Viagem, proxy ou saída corporativa | Histórico e contexto do usuário |
| Volume elevado de eventos | Reconexões ou atividade habitual | Frequência histórica e horários |
| IP associado a uma conta | NAT, rede compartilhada ou IP dinâmico | Logs de autenticação e contexto de rede |

Considerei essas hipóteses como aplicações possíveis das técnicas estudadas, não como anomalias comprovadas no laboratório. Não identifiquei evidências suficientes para emitir um veredito de verdadeiro ou falso positivo.

## 6. Conclusão e resposta recomendada

Validei a ingestão e pratiquei consultas SPL para segmentar registros de VPN.

**Severidade:** não aplicável — exercício educacional sem alerta confirmado.

Em um cenário real com alerta associado, eu recomendaria:

1. Validar origem, integridade e intervalo temporal dos logs.
2. Correlacionar IP, conta, horário e ações de abertura e encerramento.
3. Consultar registros de autenticação, MFA, firewall e outras fontes disponíveis.
4. Comparar os eventos com o comportamento habitual da conta.
5. Documentar evidências, avaliar severidade e escalar conforme os procedimentos da organização, caso existam indícios suficientes.

Não executei ações de contenção neste laboratório.

## 7. Competências desenvolvidas

- Fundamentos de SIEM, ingestão e indexação de logs.
- Configuração de índices e interpretação de campos JSON.
- SPL: `search`, `spath`, `stats count` e `values()`.
- Triagem por conta, IP e origem geográfica.
- Distinção entre evento, sessão, evidência contextual e incidente confirmado.
- Reconhecimento das limitações das evidências.

---

**Referência:** TryHackMe, trilha SOC Level 1, módulo Splunk, atividade Adding Data. Este relato documenta minha experiência prática educacional guiada, não atuação profissional em um SOC de produção.
