# Comandos de verificação

Todos são executados no modo privilegiado (`Switch#`).

| Objetivo | Comando |
|----------|---------|
| Tabela MAC | `show mac-address-table` |
| VLANs e portas | `show vlan brief` |
| Trunks | `show interfaces trunk` |
| Configuração atual | `show running-config` |
| Resumo das interfaces | `show ip interface brief` |
| Tabela de rotas | `show ip route` |
| EtherChannel | `show etherchannel summary` |
| Spanning Tree de uma VLAN | `show spanning-tree vlan 100` |
| HSRP resumido | `show standby brief` |
| Tabela NAT (roteadores) | `show ip nat translations` |
| ACLs | `show access-lists` |
| Salvar | `write memory` (ou `wr`) |

Dica: dentro do modo de configuração, use `do` na frente do comando, por exemplo `do show vlan brief`.

## Testes nos PCs

```
ping 172.16.0.1     (gateway da VLAN)
ping 10.0.0.20      (servidor DHCP)
ping 8.8.8.8        (internet simulada)
tracert 8.8.8.8     (caminho percorrido)
ipconfig /renew     (renovar IP por DHCP)
```
