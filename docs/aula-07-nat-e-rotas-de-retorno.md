# Aula 07: NAT e rotas de retorno

## Conceito

Endereços privados (10.0.0.0/8, 172.16.0.0/12 e 192.168.0.0/16) não são roteados na internet. Um pacote saindo com origem privada nunca receberia resposta.

O **NAT** (aqui na forma PAT, com `overload`) resolve isso: o roteador troca o IP de origem pelo seu IP público e guarda numa tabela a relação entre IP interno, porta e o que foi enviado. Quando a resposta volta, ele consulta a tabela e entrega ao host correto da rede privada. Isso também ajudou a adiar o esgotamento dos endereços IPv4.

## Equipamentos

Roteadores do tipo **PT-Router** com módulo **NM-1CGE** (portas Gigabit).

## ISP Batata

```
interface GigabitEthernet6/0
 ip nat inside
interface GigabitEthernet7/0
 ip address 1.1.1.1 255.255.255.252
 ip nat outside

access-list 1 permit any
ip nat inside source list 1 interface GigabitEthernet7/0 overload

ip route 172.16.0.0  255.255.255.0 10.99.99.10
ip route 172.16.10.0 255.255.255.0 10.99.99.10
ip route 172.16.20.0 255.255.255.0 10.99.99.10
ip route 10.0.0.0    255.255.255.0 10.99.99.10
ip route 0.0.0.0     0.0.0.0       1.1.1.2
```

| Trecho | Significado |
|--------|-------------|
| `ip nat inside` | Interface voltada para a rede interna |
| `ip nat outside` | Interface voltada para a internet |
| `access-list 1 permit any` | Define quem pode ser traduzido (qualquer origem) |
| `ip nat inside source list 1 ... overload` | Tudo que vem de dentro sai com o IP da G7/0 |
| rotas `172.16.x.0` e `10.0.0.0` | **Rotas de retorno** para as redes internas, via CORE 1 |
| rota default | Todo o resto vai para o roteador Internet |

## Roteador Internet

```
hostname INTERNET
interface Loopback0
 ip address 8.8.8.8 255.255.255.0
interface GigabitEthernet7/0
 ip address 1.1.1.2 255.255.255.252
```

A loopback 8.8.8.8 serve como destino de teste, simulando a internet.
