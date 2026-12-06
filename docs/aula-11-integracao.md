# Aula 11: Integração (juntando todas as peças)

## Objetivo

Estender o HSRP para todas as VLANs de usuário e para o Data Center, acrescentar o **segundo ISP (Brócolis)** e testar tudo junto.

## CORE 1 (Active em todas as VLANs)

```
interface Vlan100
 ip address 172.16.0.2 255.255.255.0
 ip helper-address 10.0.0.20
 standby version 2
 standby 100 ip 172.16.0.1
 standby 100 priority 120
 standby 100 preempt
! mesmo padrão para Vlan200 (172.16.10.x, grupo 200)
! e Vlan300 (172.16.20.x, grupo 300)
interface Vlan400
 ip address 10.0.0.2 255.255.255.0
 standby version 2
 standby 400 ip 10.0.0.1
 standby 400 priority 120
 standby 400 preempt
```

## CORE 2 (Standby)

```
interface Vlan100
 ip address 172.16.0.3 255.255.255.0
 standby version 2
 standby 100 ip 172.16.0.1
! mesmo padrão para as VLANs 200, 300 e 400

interface Vlan500
 ip address 10.99.99.11 255.255.255.0
interface GigabitEthernet1/0/9
 switchport mode access
 switchport access vlan 500
ip routing
ip route 0.0.0.0 0.0.0.0 10.99.99.2
```

O CORE 2 sai pelo ISP Brócolis (10.99.99.2), enquanto o CORE 1 sai pelo Batata (10.99.99.1).

## ISP Brócolis

```
interface GigabitEthernet3/0
 ip address 2.2.2.1 255.255.255.252
 ip nat outside
interface GigabitEthernet4/0
 ip address 10.99.99.2 255.255.255.0
 ip nat inside

access-list 1 permit any
ip nat inside source list 1 interface GigabitEthernet3/0 overload

ip route 172.16.0.0  255.255.255.0 10.99.99.11
ip route 172.16.10.0 255.255.255.0 10.99.99.11
ip route 172.16.20.0 255.255.255.0 10.99.99.11
```

## Roteador Internet

```
interface GigabitEthernet6/0
 ip address 2.2.2.2 255.255.255.252
```

## Testes sugeridos

1. `ping` de um PC para o gateway virtual da sua VLAN.
2. `ping` de um PC para `8.8.8.8`.
3. `show standby brief` nos dois cores.
4. Derrubar o CORE 1 (ou suas interfaces) e repetir os pings para ver o CORE 2 assumir.

Há alguns pontos do material desta aula que merecem atenção, descritos em [observações](observacoes.md).
