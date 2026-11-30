# Laboratório Zabbix — monitoramento de serviço com alerta e validação do ciclo de incidente

Ambiente de monitoramento montado do zero, com um item que mede o tempo de resposta do SSH, um gatilho que dispara quando o serviço para de responder e um teste em que eu derrubei o serviço de propósito para conferir se o alerta saía, quanto tempo levava e o que o Zabbix registrava.

Esta é a segunda montagem do laboratório. Na primeira eu segui os passos sem entender bem cada peça, então desinstalei tudo e refiz do zero, consultando só a documentação oficial.

## Objetivo

Vagas de suporte N1 e NOC pedem experiência com Zabbix. O objetivo foi praticar o ciclo que essas funções executam no dia a dia:

**coletar → alertar → triar → restaurar → registrar quanto tempo durou**

## Ambiente

| Item | Versão |
|---|---|
| Sistema | Ubuntu 24.04 no WSL (Windows) |
| Zabbix | 7.0.32 LTS |
| Banco de dados | MariaDB 10.11 |
| Servidor web | Apache |

Escolhi a 7.0 LTS, e não a 8.0, que tinha acabado de sair, porque é a versão em uso nas empresas hoje e tem mais documentação e discussão em fórum para consultar quando algo dá errado.

## Arquitetura

| Componente | Pacote | Papel | Porta |
|---|---|---|---|
| Servidor | `zabbix-server-mysql` | Recebe os dados, avalia os gatilhos e gera os eventos | 10051 |
| Agente | `zabbix-agent` | Responde ao servidor o que é medido na máquina | 10050 |
| Frontend | `zabbix-frontend-php` | Interface web, servida pelo Apache em `/zabbix` | 80 |
| Configuração do Apache | `zabbix-apache-conf` | Publica o frontend no Apache | — |
| Schema | `zabbix-sql-scripts` | Scripts que criam as tabelas do banco | — |
| Banco | MariaDB | Guarda configuração e histórico | socket local |

O frontend não é o Zabbix: é um site em PHP que lê o mesmo banco onde o servidor grava. A tela pode abrir normalmente com o servidor parado.

O servidor roda com o usuário de sistema `zabbix`, que tem o shell `/usr/sbin/nologin`: é dono dos arquivos e executa o serviço, mas ninguém consegue fazer login com ele.

## Instalação

Segui o guia oficial de pacotes para Ubuntu 24.04 + MySQL + Apache:
https://www.zabbix.com/download

Antes, removi a instalação anterior com `apt purge`, e não `apt remove`, para apagar também os arquivos de configuração antigos. O `purge` não apaga o banco: removi o banco e o usuário `zabbix` no MariaDB à parte, para a instalação nova não encontrar tabelas antigas.

![Painel inicial depois da instalação](img/01-painel-inicial.png)

### Onde deu errado, e como resolvi

**1. Instalei o arquivo antigo do repositório.** O `wget` não sobrescreve um arquivo que já existe: ele salvou o download novo como `.deb.1`, e o `dpkg -i` instalou o `.deb` que tinha ficado da instalação anterior. Os dois eram a mesma versão, então não houve problema, mas a lição ficou: conferir o nome do arquivo que o `wget` salvou antes de usar.

**2. O banco não tinha sido criado.** Eu achei que estava pronto, mas a verificação no catálogo do banco voltou vazia:

```sql
SELECT schema_name FROM information_schema.schemata WHERE schema_name = 'zabbix';
-- Empty set
```

Provavelmente um comando se perdeu quando colei vários de uma vez. Refiz um por vez, lendo a resposta de cada um, e conferi o resultado no `information_schema` antes de seguir.

**3. O servidor estava `active (running)` e não funcionava.** O log mostrava a mesma linha a cada 10 segundos:

```
connection to database 'zabbix' failed: [1045] Access denied for user 'zabbix'@'localhost' (using password: NO)
```

`using password: NO` não quer dizer senha errada: quer dizer que **nenhuma senha foi enviada**. A linha `DBPassword` do `/etc/zabbix/zabbix_server.conf` tinha ficado comentada. Corrigi, reiniciei o serviço e a conexão funcionou.

Enquanto isso, o `systemctl` mostrava o serviço como ativo, porque o servidor Zabbix não encerra quando o banco falha: ele fica tentando reconectar. O processo estava de pé e a aplicação não funcionava, que é exatamente o tipo de falha que um monitoramento precisa pegar.

## Monitoramento configurado

### O que monitorar

Escolhi o **SSH** por dois critérios: precisa dar para desligar e religar à vontade, para provocar a falha, e não pode ser algo de que o próprio monitoramento depende.

| Alvo | Serve? | Motivo |
|---|---|---|
| SSH | Sim | Independente do Zabbix |
| Apache | Não | O frontend roda nele: desligado, eu perderia a tela onde veria o alerta |
| MariaDB | Não | O servidor Zabbix grava nele: desligado, eu derrubaria o próprio monitoramento |

Antes do teste conferi com `ss -tlnp` que o dono da porta 22 era o processo `sshd`, e não o `ssh.socket` do systemd. Se fosse o socket, parar o serviço não fecharia a porta.

### Qual chave

A documentação do agente tem quatro chaves para testar um serviço de rede, e cada uma prova mais que a anterior:

| Chave | O que prova |
|---|---|
| `net.tcp.listen` | Existe algo escutando na porta (consulta ao kernel, sem conectar) |
| `net.tcp.port` | A porta aceita conexão TCP |
| `net.tcp.service` | O serviço responde com o protocolo certo |
| `net.tcp.service.perf` | O serviço responde, e em quanto tempo |

Escolhi **`net.tcp.service.perf[ssh]`**: uma porta pode estar aberta com o programa travado, e essa chave só devolve valor se o SSH realmente responder. Além disso, ela mede o tempo de resposta.

### Item

| Campo | Valor |
|---|---|
| Chave | `net.tcp.service.perf[ssh]` |
| Tipo | Agente Zabbix, interface `127.0.0.1:10050` |
| Tipo de informação | Numérico (fracionário), porque o retorno é um número decimal |
| Unidade | `s` |
| Intervalo de coleta | 30 s |
| Tempo limite | 3 s (padrão global): sem resposta nesse tempo, o item devolve 0 |

Retorno: o tempo de resposta em segundos com o SSH de pé, e **0** com ele fora.

**Linha de base:** em cerca de 15 minutos de coleta, o SSH respondeu entre **9 e 23 ms**. Mesmo sem sair da máquina, o tempo fica na casa dos milissegundos porque o `sshd` cria um processo para cada conexão: o número mede o serviço, não a rede.

### Gatilho

```
last(/Zabbix server/net.tcp.service.perf[ssh])=0
```

- **Nome:** `SSH sem resposta {HOST.NAME}`. A macro é trocada pelo nome do host, então o mesmo gatilho serviria para vários servidores.
- **Severidade:** Alta. Sem SSH os serviços continuam rodando, mas se perde o acesso administrativo à máquina. Desastre ficaria para quando o serviço do cliente para.

## Validação

Parei o SSH, confirmei pelo `ss` que a porta 22 tinha fechado de fato, esperei o alerta, religuei o serviço e esperei a resolução.

| Evento | Hora (Brasília) | Origem |
|---|---|---|
| SSH parado | 12:47:17 | `date` no terminal |
| Problema registrado | 12:47:25 | Zabbix |
| SSH religado | 12:52:10 | `date` no terminal |
| Resolução registrada | 12:52:25 | Zabbix |
| **Duração registrada** | **5 min** | Zabbix |
| Duração real | 4 min 53 s | terminal |

> As capturas abaixo mostram os horários em UTC (15:47 e 15:52), porque o fuso do usuário no frontend ainda não estava configurado. Corrigi depois do teste.

![Alerta disparado no painel](img/02-alerta-disparado.png)

![Gráfico do tempo de resposta caindo a zero](img/03-grafico-queda.png)

![Evento resolvido, com duração de 5 minutos](img/04-evento-resolvido.png)

![Gráfico voltando à faixa normal depois da restauração](img/05-grafico-recuperacao.png)

O que o teste mostrou:

- **O alerta saiu em 8 segundos.** O tempo de detecção depende de onde a falha cai no ciclo de coleta: com intervalo de 30 s, pode ser quase imediato ou levar até 30 s.
- **O Zabbix registrou 5 minutos para uma queda real de 4 min 53 s.** Ele só enxerga o estado do serviço nos instantes de coleta, então cada ponta do registro pode atrasar até um intervalo. Um relatório de disponibilidade nunca é mais preciso que o intervalo de coleta que o produziu.
- **O PID do `sshd` mudou de 282 para 24412.** Um PID diferente do anterior indica que o serviço reiniciou.
- **A média mente quando há queda.** Como o mesmo item devolve 0 quando o SSH está fora, a média do período caiu de 13,35 para 11,89 ms enquanto o serviço estava parado: os zeros puxam a média para baixo e o serviço parece mais rápido do que é.

## Triagem: o que era ruído

Logo depois da instalação, o painel mostrou **11 itens não suportados**. Eram itens do template de automonitoramento do próprio servidor, feitos para subsistemas que vêm desligados por padrão (IPMI, Java, SNMP trapper, coletor VMware).

Confirmei por dois caminhos:

- o log do servidor dizia, por exemplo, `No "ipmi poller" processes started`;
- a árvore de processos no `systemctl status zabbix-server` não tinha nenhum desses coletores.

Os itens estavam corretos, mas não exigiam ação. Triagem é separar o alerta que está certo do alerta que exige ação.

## O que aprendi

- Processo no ar não é serviço funcionando.
- A mensagem de erro inteira importa: `using password: NO` aponta para um lugar diferente de "senha errada".
- Não se monitora algo de que o próprio monitoramento depende.
- Antes de esperar um alerta, provar que a falha provocada é real.
- Linha de base se tira com tempo, não com duas medições.
- Antes de comparar horários de fontes diferentes, conferir o fuso de cada uma.

## Próximos passos

- Gatilho de **lentidão** no mesmo item, com limite acima da oscilação normal e abaixo do tempo limite de 3 s.
- Exigir mais de uma coleta com falha antes de alertar, para um pico isolado não virar incidente.
- Congelar o `sshd` com `kill -STOP`, sem derrubá-lo, para comparar o que `net.tcp.listen`, `net.tcp.port` e `net.tcp.service` mostram quando a porta está aberta e o serviço não responde.

### Runbook

O procedimento de resposta a este alerta — confirmação, causas prováveis, correção e critério de escalonamento — está em [runbook/alerta-ssh-indisponivel.md](runbook/alerta-ssh-indisponivel.md).