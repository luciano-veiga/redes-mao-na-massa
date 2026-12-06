# Aula 06: Rota default e saída para o ISP

## Conceito

A **rota default** (ou "gateway de último recurso") é usada quando o roteador não tem nenhuma rota mais específica para o destino de um pacote. Tudo o que é desconhecido segue para o próximo salto definido nela, que repete o raciocínio até chegar a alguém que saiba o caminho.

Nesta aula ela é configurada **somente no CORE 1**.

## Passos

### 1. Completar o acesso nos switches

Adicionar a porta Fa0/3 de AC2 e AC3 nas suas VLANs (para os PCs extras):

```
! AC2
interface FastEthernet0/3
 switchport access vlan 200
! AC3
interface FastEthernet0/3
 switchport access vlan 300
```

### 2. DHCP relay nas VLANs 200 e 300

```
! CORE1
interface Vlan200
 ip helper-address 10.0.0.20
interface Vlan300
 ip helper-address 10.0.0.20
```

### 3. Interface do ISP Batata

```
hostname ISP-BATATA
interface GigabitEthernet6/0
 ip address 10.99.99.1 255.255.255.0
 no shutdown
```

### 4. VLAN 500 e rota default no CORE 1

```
interface Vlan500
 ip address 10.99.99.10 255.255.255.0
 no shutdown
interface GigabitEthernet1/0/9
 switchport mode access
 switchport access vlan 500
ip route 0.0.0.0 0.0.0.0 10.99.99.1
```

Leitura do comando de rota: `ip route <rede destino> <máscara> <próximo salto>`. Com `0.0.0.0 0.0.0.0` significa "qualquer rede, qualquer máscara", e o último valor é o IP para onde o tráfego é enviado.
