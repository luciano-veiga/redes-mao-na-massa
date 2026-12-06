# Aula 04: Portas de acesso, trunks e gateways (SVI)

## Conceito: gateway

O **gateway** é o IP que os hosts usam para enviar pacotes destinados a outras redes. Quem exerce esse papel precisa saber encaminhar pacotes entre redes diferentes (roteamento). Normalmente é um roteador, mas pode ser um switch layer 3, um firewall ou até um computador.

Nesta topologia, o gateway de cada VLAN é uma **interface VLAN (SVI)** criada no CORE 1.

## Switches de acesso

Cada switch cria suas VLANs e coloca as portas dos PCs em modo access.

```
! AC1
hostname AC1
vlan 100
 name FINANCEIRO
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 100
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 100
```

| Switch | VLANs criadas | Fa0/1 | Fa0/2 |
|--------|---------------|-------|-------|
| AC1 | 100 FINANCEIRO | 100 | 100 |
| AC2 | 200 RH | 200 | 200 |
| AC3 | 300 DIRETORIA | 300 | 300 |
| AC4 | 100 e 200 | 100 | 200 |

## CORE 1

```
hostname CORE1
vlan 100
 name FINANCEIRO
vlan 200
 name RH
vlan 300
 name DIRETORIA
ip routing

interface range GigabitEthernet1/0/3 - 6
 switchport trunk encapsulation dot1q
 switchport mode trunk

interface Vlan100
 ip address 172.16.0.1 255.255.255.0
interface Vlan200
 ip address 172.16.10.1 255.255.255.0
interface Vlan300
 ip address 172.16.20.1 255.255.255.0
```

Pontos importantes:

- `ip routing` liga o roteamento no switch layer 3.
- O trunk pode ser configurado em só uma das pontas. Aqui foi no CORE, e os switches de acesso formam o trunk automaticamente.
- As interfaces VLAN funcionam como gateway de cada rede.
- Configure nos PCs IP, máscara e gateway corretos.

## Verificação

Execute no modo privilegiado (`#`), não no modo de configuração:

```
show vlan brief
show running-config
show interfaces trunk
```
