# Topologia e endereçamento

## Camadas

- **Acesso:** AC1, AC2, AC3, AC4 (switches que recebem os PCs)
- **Core:** CORE 1 e CORE 2 (switches layer 3, gateways das VLANs com HSRP)
- **Data Center:** DC1 e DC2 (servidores WEB e DHCP)
- **Borda:** ISP Batata e ISP Brócolis (roteadores com NAT) e o roteador Internet

## VLANs

| VLAN | Nome | Rede | Onde vive |
|------|------|------|-----------|
| 100 | FINANCEIRO | 172.16.0.0/24 | AC1, AC4 |
| 200 | RH | 172.16.10.0/24 | AC2, AC4 |
| 300 | DIRETORIA | 172.16.20.0/24 | AC3 |
| 400 | DC | 10.0.0.0/24 | DC1, DC2 |
| 500 | INTERNET | 10.99.99.0/24 | Ligação dos cores com os ISPs |

## Gateways

| VLAN | VIP HSRP (gateway dos hosts) | CORE 1 (real) | CORE 2 (real) |
|------|------------------------------|---------------|---------------|
| 100 | 172.16.0.1 | 172.16.0.2 | 172.16.0.3 |
| 200 | 172.16.10.1 | 172.16.10.2 | 172.16.10.3 |
| 300 | 172.16.20.1 | 172.16.20.2 | 172.16.20.3 |
| 400 | 10.0.0.1 | 10.0.0.2 | 10.0.0.3 |
| 500 | sem HSRP | 10.99.99.10 | 10.99.99.11 |

Antes do HSRP (aula 4), o CORE 1 usava o final `.1` direto em cada VLAN.

## Hosts

| Equipamento | IP | VLAN |
|-------------|----|------|
| PC1 | 172.16.0.10/24 | 100 |
| PC2 | 172.16.0.20/24 | 100 |
| PC3 | 172.16.10.10/24 | 200 |
| PC4 | 172.16.10.20/24 | 200 |
| PC5 | 172.16.20.10/24 | 300 |
| PC6 | 172.16.20.20/24 | 300 |
| PC7 | 172.16.0.30/24 | 100 |
| PC8 | 172.16.10.30/24 | 200 |
| Server WEB | 10.0.0.10/24 | 400 |
| Server DHCP | 10.0.0.20/24 | 400 |

## Links externos

| Link | Rede | Pontas |
|------|------|--------|
| CORE 1 / CORE 2 <-> ISP Batata | 10.99.99.0/24 (VLAN 500) | Batata 10.99.99.1 |
| CORE 1 / CORE 2 <-> ISP Brócolis | 10.99.99.0/24 (VLAN 500) | Brócolis 10.99.99.2 |
| ISP Batata <-> Internet | 1.1.1.0/30 | Batata 1.1.1.1, Internet 1.1.1.2 |
| ISP Brócolis <-> Internet | 2.2.2.0/30 | Brócolis 2.2.2.1, Internet 2.2.2.2 |
| Internet (loopback) | 8.8.8.8 | Destino de teste |

## Portas principais

| Equipamento | Porta | Liga em |
|-------------|-------|---------|
| CORE 1 / CORE 2 | Gi1/0/1 e 1/0/2 | Entre si (EtherChannel) |
| CORE 1 / CORE 2 | Gi1/0/3 a 1/0/6 | AC1 a AC4 (trunks) |
| CORE 1 / CORE 2 | Gi1/0/7 e 1/0/8 | Switches do DC |
| CORE 1 / CORE 2 | Gi1/0/9 | ISP (VLAN 500) |
| AC1 a AC4 | Gi0/1 e Gi0/2 | CORE 1 e CORE 2 |
| AC1 a AC4 | Fa0/1, Fa0/2 (e Fa0/3) | PCs |
| DC1 / DC2 | Fa0/1 (e Fa0/2) | Servidores |
