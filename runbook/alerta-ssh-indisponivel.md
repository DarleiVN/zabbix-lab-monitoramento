# Runbook — SSH sem resposta

| Campo | Valor |
|---|---|
| Gatilho | `SSH sem resposta {HOST.NAME}` |
| Expressão | `last(/Zabbix server/net.tcp.service.perf[ssh])=0` |
| Item | `net.tcp.service.perf[ssh]` — tempo de resposta do SSH, coletado a cada 30 s |
| Severidade | Alta |
| Valor normal | 9 a 23 ms |

## O que o alerta significa

A última coleta devolveu **0**: o agente tentou conectar na porta 22 e o SSH não respondeu com a saudação do protocolo em até **3 segundos** (tempo limite do item).

Isso cobre três situações diferentes, que a confirmação abaixo separa:

- o serviço parou;
- a porta está aberta, mas o processo não responde (travado ou sobrecarregado);
- o serviço responde, mas demorou mais de 3 s — para o item, lentidão acima do tempo limite vira 0.

## Impacto

Sem SSH, os serviços da máquina continuam funcionando, mas **ninguém consegue acesso administrativo remoto** para diagnosticar ou corrigir nada. Por isso a severidade é Alta, e não Desastre.

## 1. Confirmar

```bash
systemctl status ssh
ss -tlnp | grep :22
```

| Resultado | Leitura |
|---|---|
| `inactive` ou `failed` e porta 22 ausente | O serviço parou → ir para a correção |
| `active` e porta 22 com dono `sshd` | Está de pé agora: pode ter voltado sozinho, estar travado ou lento → ver os logs |
| Porta 22 com dono `systemd` | O `ssh.socket` está segurando a porta → o serviço sobe sob demanda; ver os logs |

Conferir se o problema já resolveu no Zabbix antes de agir: **Monitoramento → Problemas**.

## 2. Ver o que aconteceu

```bash
journalctl -u ssh --since "15 min ago"
```

Procurar a última linha antes da parada: encerramento manual, erro de configuração ou falha.

Se o serviço estiver `active` e mesmo assim sem resposta, conferir se o processo está travado ou se a máquina está sobrecarregada:

```bash
top
```

## 3. Causas prováveis

| Causa | Como reconhecer |
|---|---|
| Serviço parado por alguém | `journalctl` mostra encerramento normal, sem erro |
| Configuração inválida após mudança | O serviço não sobe; `sshd -t` aponta o erro |
| Processo travado | `active`, porta aberta, mas sem resposta |
| Máquina sobrecarregada | CPU ou memória no limite no `top`; o tempo de resposta vinha subindo antes do alerta |

## 4. Corrigir

Validar a configuração antes de subir o serviço — se ela estiver com erro, o serviço não vai subir:

```bash
sudo sshd -t
```

Sem saída = configuração válida. Então:

```bash
sudo systemctl start ssh
```

Se o processo estiver travado (ativo, mas sem responder):

```bash
sudo systemctl restart ssh
```

## 5. Validar

```bash
systemctl status ssh
ss -tlnp | grep :22
```

O serviço tem que estar `active (running)` e a porta 22 tem que ter o `sshd` como dono. Um **PID diferente** do anterior confirma que o processo foi reiniciado.

Depois, no Zabbix:

- **Monitoramento → Dados recentes**: o tempo de resposta voltou para a faixa de 9 a 23 ms;
- **Monitoramento → Problemas**: o evento passou para **Resolvido** — pode levar até um intervalo de coleta (30 s).

## 6. Escalar quando

- o serviço não sobe depois da correção;
- o `sshd -t` aponta erro que você não sabe corrigir com segurança;
- o serviço cai de novo logo depois de restaurado;
- a máquina está sobrecarregada e a causa não é o SSH;
- não foi possível restaurar em **15 minutos**.

Ao escalar, levar: horário do alerta, saída do `systemctl status` e do `ss`, as linhas relevantes do `journalctl` e o que já foi tentado.

## Registro

No chamado: horário do alerta e da resolução registrados pelo Zabbix, causa identificada, ação tomada e duração.

A duração registrada é aproximada: o Zabbix só enxerga o serviço nos instantes de coleta, então cada ponta pode ter até 30 s de diferença. No teste do laboratório, ele registrou 5 min para uma queda real de 4 min 53 s.

## Observações

- **Se o agente parar**, o item deixa de coletar e este alerta **não dispara** — o Zabbix não recebe 0, recebe nada. Falha do agente é outro problema, com outro alerta.
- Cada coleta abre uma conexão no SSH. Conexões repetidas de `127.0.0.1` a cada 30 s no log do SSH são o monitoramento, não um ataque.
