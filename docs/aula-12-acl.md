# Aula 12: Revisão e ACL

## Conceito

**ACL** (Access Control List) é uma lista de regras que permite ou nega pacotes IP. Como tudo na rede viaja em pacotes IP, a ACL consegue controlar praticamente qualquer tipo de acesso, inclusive o acesso Telnet ao próprio equipamento.

Existem só dois verbos: `permit` e `deny`. Eles são seguidos do que será avaliado:

- `any` (tudo)
- `host <ip>` (um host)
- `<rede> <wildcard>` (uma sub-rede)
- o protocolo (ip, tcp, udp, icmp) e, quando cabe, a porta

**Atenção:** toda ACL Cisco termina com um `deny any` implícito. Se a ACL for mal planejada, pode isolar redes inteiras e até impedir o acesso de gerência ao roteador, dificultando a reversão.

## Cenário

Impedir que a rede Financeiro (172.16.0.0/24) acesse o servidor WEB por HTTP e HTTPS, liberando todo o restante.

## Configuração

```
! CORE 1
access-list 100 deny   tcp 172.16.0.0 0.0.0.255 host 10.0.0.30 eq www
access-list 100 deny   tcp 172.16.0.0 0.0.0.255 host 10.0.0.30 eq 443
access-list 100 permit ip any any

interface Vlan400
 ip access-group 100 out
```

```
! DC2: porta do servidor WEB na VLAN 400
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 400
```

| Trecho | Significado |
|--------|-------------|
| `0.0.0.255` | Wildcard: casa qualquer final dentro de 172.16.0.0/24 |
| `eq www` / `eq 443` | Portas 80 e 443 |
| `permit ip any any` | Libera o resto, evitando o deny implícito |
| `ip access-group 100 out` | Aplica a ACL na saída da interface VLAN 400 |

## Teste

Do PC da VLAN 100, tentar abrir a página do servidor WEB. Deve falhar. De um PC das VLANs 200 ou 300 deve funcionar.

Veja as [observações](observacoes.md) sobre o IP do servidor e o uso de ACL com dois cores.
