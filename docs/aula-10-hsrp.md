# Aula 10: HSRP entre CORE 1 e CORE 2

## Conceito

Para alta disponibilidade do gateway, usam-se os **FHRPs** (First Hop Redundancy Protocols), que fazem dois ou mais equipamentos físicos agirem como um só roteador lógico.

| Protocolo | Origem |
|-----------|--------|
| HSRP | Cisco |
| GLBP | Cisco |
| VRRP | IEEE |

No **HSRP**, o grupo compartilha um **IP virtual** e um **MAC virtual**. Um equipamento é o **Active** (encaminha os pacotes) e outro é o **Standby** (assume somente se o Active falhar). O HSRP não substitui protocolos de roteamento dinâmico.

## Configuração da VLAN 100

```
! CORE 1
interface Vlan100
 ip address 172.16.0.2 255.255.255.0
 standby 100 ip 172.16.0.1
 standby 100 priority 120
 standby 100 preempt

! CORE 2
interface Vlan100
 ip address 172.16.0.3 255.255.255.0
 standby 100 ip 172.16.0.1
```

| Comando | Função |
|---------|--------|
| `ip address ...` | O IP "real" da interface deixa de ser o `.1` |
| `standby 100 ip 172.16.0.1` | Define o IP virtual que flutua entre os membros |
| `standby 100 priority 120` | Maior prioridade vira Active (o padrão é 100) |
| `standby 100 preempt` | Permite retomar o papel de Active ao voltar de uma queda |

O IP virtual `172.16.0.1` é o gateway configurado nos PCs. O IP `.1` que era do CORE 1 passa a ser o VIP.

## Verificação

```
show standby brief
```

No CORE 1, a saída mostra `Active` com `local`, Standby `172.16.0.3` e IP virtual `172.16.0.1`.
