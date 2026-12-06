# Aula 05: DHCP e DHCP Relay

## Conceito

O **DHCP** entrega configuração de rede automaticamente aos dispositivos: IP, máscara, gateway, DNS e outros parâmetros. Sem ele, seria preciso configurar tudo à mão em cada máquina.

Para descobrir o servidor DHCP, o host envia um **broadcast**. O problema: roteadores não repassam broadcast entre redes, e na prática o servidor costuma ficar no Data Center, em outra rede.

A solução é o **DHCP Relay**. Na Cisco, o comando é `ip helper-address`, que converte o broadcast do host em **unicast** para o servidor DHCP. Assim um único servidor atende todas as VLANs, sem precisar de um servidor por rede.

## Configuração da aula

### DC2

```
hostname DC2
vlan 400
 name DC
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 400
interface Vlan400
 ip address 10.0.0.1 255.255.255.0
```

### CORE 1

```
interface GigabitEthernet1/0/7
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface Vlan100
 ip helper-address 10.0.0.20
```

O trunk para o DC é configurado só no CORE, e o switch DC2 forma o trunk sozinho.

## Tarefa proposta

Configurar os relays das demais VLANs, criar os escopos DHCP no servidor e adicionar mais um PC em cada VLAN, recebendo IP por DHCP. Isso é concluído na [aula 06](aula-06-rota-default.md).

## Escopos sugeridos para o servidor DHCP

O material não detalha os escopos. Uma sugestão coerente com a topologia (ajuste conforme seu lab):

| Pool | Rede | Gateway | DNS | Início |
|------|------|---------|-----|--------|
| FINANCEIRO | 172.16.0.0/24 | 172.16.0.1 | 8.8.8.8 | 172.16.0.100 |
| RH | 172.16.10.0/24 | 172.16.10.1 | 8.8.8.8 | 172.16.10.100 |
| DIRETORIA | 172.16.20.0/24 | 172.16.20.1 | 8.8.8.8 | 172.16.20.100 |
