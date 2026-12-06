# Aula 09: Spanning Tree e eleição do root

## Conceito

O **STP** evita loops em redes com ligações redundantes entre switches. Ele permite ter caminhos alternativos, bloqueando alguns enquanto o principal está de pé e liberando-os automaticamente numa falha.

O switch com **menor prioridade** vira o **root bridge**. Nesta aula, o CORE 1 é escolhido como root das VLANs 100 e 200, e o CORE 2 fica como segunda opção.

## Configuração

```
! CORE 1
spanning-tree vlan 100,200 priority 0

! CORE 2
spanning-tree vlan 100,200 priority 4096
```

A prioridade 0 é a melhor possível. 4096 é a segunda melhor opção usada aqui (as prioridades vão em múltiplos de 4096).

## Verificação

```
show spanning-tree vlan 100
```

Na saída do CORE 1 aparece `This bridge is the root`. A prioridade mostrada é 100 porque o switch soma o ID da VLAN à prioridade configurada (extended system ID): 0 + 100 = 100.

As portas do root aparecem como *Desg* (designated) em estado *FWD* (forwarding), como esperado para o root.

## Boa prática

Alinhar o root do STP com o **HSRP active** da mesma VLAN, para que o caminho L2 e o caminho L3 coincidam. Veja a [aula 10](aula-10-hsrp.md).
