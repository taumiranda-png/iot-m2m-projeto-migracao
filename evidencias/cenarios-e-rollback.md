# 🧪 Cenários de Teste e Estudo de Caso — Migração Claro Connect

## 📋 Cenários Positivos e Negativos por Fase

| Fase | ID | Tipo | Cenário de Teste | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| **MKT DE-PARA** | CT-01 | Positivo | Validar mapeamento completo de planos, valores, APN, SMS Broker, SCHAR e SMS entre base legada e Claro Connect. | Todos os parâmetros correspondem 100% à tabela DE-PARA aprovada, sem perda de atributos técnicos. |
| **MKT DE-PARA** | CT-02 | Negativo | Submeter arquivo DE-PARA com código de APN ou plano inexistente/divergente na Claro Connect. | Planilha/validação bloqueia o registro e sinaliza inconsistência antes do input. |
| **Sanitização de Base** | CT-03 | Positivo | Filtrar base de 300k+ linhas mantendo apenas linhas ativas e elegíveis para a migração. | Apenas linhas aptas seguem para a criação de conta e input na nova plataforma. |
| **Sanitização de Base** | CT-04 | Negativo | Tentar incluir linhas com status suspenso, cancelado ou em planos não elegíveis no lote de virada. | Linhas inelegíveis são barradas na sanitização e não geram erro na carga. |
| **Input** | CT-05 | Positivo | Criar conta corporativa na Claro Connect e realizar o input massivo das informações cadastrais e técnicas. | Conta criada com sucesso, estrutura validada no mobile e 100% das linhas associadas corretamente. |
| **Input** | CT-06 | Negativo | Realizar input com campos obrigatórios ausentes ou duplicidade de identificadores (MSISDN/ICCID). | Carga rejeita os registros inválidos e gera chamado no Jira para correção pré-janela. |
| **Migração & Freezing** | CT-07 | Positivo | Executar migração na madrugada respeitando freezing (7d antes / 2d depois), monitorar tráfego por 24h e cancelar base antiga. | Tráfego estabilizado na Claro Connect após 24h e linhas encerradas na base legada sem impacto ao cliente. |
| **Migração & Freezing** | CT-08 | Negativo | Cliente ou operação envia comando/reenvio de provisionamento na base legada durante o freezing pós-migração (D+1). | Conflito de roteamento/estado detectado no monitoramento; acionamento do plano de rollback e abertura de incidente no Jira. |

---

## ⚠️ Estudo de Caso: Rollback por Quebra de Freezing (D+1)

* **Contexto:** Após a execução bem-sucedida da migração na madrugada para a Claro Connect, o cliente reportou falha de tráfego em parte das linhas no dia seguinte (D+1), exigindo o acionamento do **rollback**.
* **Causa Raiz:** Mesmo dentro da janela acordada de **freezing de 2 dias pós-migração**, o cliente disparou um reenvio de comandos/dados diretamente na **base legada**, gerando dessincronização de status e conflito de tráfego entre as plataformas.
* **Ação Corretiva e Preventiva:**
  * Acionamento imediato do protocolo de rollback para restabelecer a operação do cliente.
  * Registro de evidências e rastreabilidade via chamado no **Jira**.
  * Reforço no checklist de **Sala de Crise (War Room)** e bloqueio preventivo de comandos na base legada durante todo o período de freezing (D-7 a D+2) até o cancelamento definitivo das linhas antigas após 24h.
