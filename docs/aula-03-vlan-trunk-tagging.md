# Aula 03: VLANs, trunk e tagging

## O que é uma LAN

Uma LAN é o conjunto de dispositivos que compartilham o mesmo **domínio de broadcast**. Quando um host envia um broadcast, todos os outros do mesmo domínio recebem uma cópia. Dois domínios de broadcast separados, sem nenhum dispositivo de camada 3 entre eles, não se comunicam.

## O que é uma VLAN

Uma VLAN permite dividir um mesmo switch físico em vários domínios de broadcast lógicos.

### Por que criar domínios menores

- Menos broadcast chegando em cada host, o que reduz o consumo de CPU.
- Menos hosts recebendo frames inundados (broadcast, multicast e unicast desconhecido), o que melhora a segurança.
- Possibilidade de aplicar políticas de segurança diferentes por VLAN.
- Projetos mais flexíveis: agrupar usuários por departamento, e não por local físico.
- Diagnóstico mais rápido, pois o domínio de falha de muitos problemas é o próprio domínio de broadcast.

## Trunk

Quando a mesma VLAN existe em mais de um switch, os switches se ligam por um **trunk**, um link que transporta várias VLANs ao mesmo tempo.

## Tagging (802.1Q)

Para a outra ponta saber a qual VLAN um frame pertence, o frame recebe uma **tag** ao entrar no trunk. Ao chegar no outro switch, a tag é lida, removida e o frame é entregue só aos dispositivos daquela VLAN.

## Mapa mental

```
SW1 [VLAN 10, VLAN 20] ==== trunk (tag 10 / tag 20) ==== [VLAN 10, VLAN 20] SW2
```
