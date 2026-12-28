# Redes: Mão na Massa (Packet Tracer)

> **Laboratório de estudos:** estou me preparando para o CCNA e ainda não sou certificado. Os cenários são do curso básico de Packet Tracer (créditos no fim deste README), refeitos por mim para praticar.

Documentação própria do **Curso de Rede Básico - Mão na massa**, de Gustavo Kalau, com a topologia completa montada no Cisco Packet Tracer e as configurações organizadas por equipamento.

> Este repositório **não contém** os PDFs nem qualquer material original do curso. Todo o texto foi escrito para fins de estudo e consulta. O conteúdo oficial e os créditos pertencem a Gustavo Kalau: https://gustavokalau.com.br

## O que você encontra aqui

| Pasta | Conteúdo |
|-------|----------|
| `docs/` | Resumo de cada aula (12 aulas), visão geral da topologia, comandos de verificação e observações |
| `configs/` | Configuração final de cada equipamento, pronta para colar no Packet Tracer |
| `topologia/` | Arquivo `.pkt` da topologia completa (Aula 12) |

## A topologia em resumo

```
                 Internet (8.8.8.8)
                 /               \
        ISP Batata               ISP Brócolis
        1.1.1.0/30               2.2.2.0/30
               \                   /
                \    VLAN 500     /
              [ CORE 1 ]==[ CORE 2 ]    HSRP nas VLANs 100 a 400
               /  |  \  \  /  /  |  \
            AC1  AC2  AC3  AC4      DC (VLAN 400)
            PCs por VLAN            Server WEB + Server DHCP
```

Detalhes completos em [`docs/00-topologia-e-enderecamento.md`](docs/00-topologia-e-enderecamento.md).

## Roteiro das aulas

| Aula | Tema | Documento |
|------|------|-----------|
| 01 | Apresentação do curso e instalação do Packet Tracer | [aula-01](docs/aula-01-introducao-packet-tracer.md) |
| 02 | Protocolos, modelo TCP/IP e switching | [aula-02](docs/aula-02-tcpip-e-switching.md) |
| 03 | VLANs, trunk e tagging | [aula-03](docs/aula-03-vlan-trunk-tagging.md) |
| 04 | Portas de acesso, trunks e gateways (SVI) | [aula-04](docs/aula-04-gateways-e-svi.md) |
| 05 | DHCP e DHCP Relay | [aula-05](docs/aula-05-dhcp-e-relay.md) |
| 06 | Rota default e saída para o ISP | [aula-06](docs/aula-06-rota-default.md) |
| 07 | NAT, rotas de retorno e roteador Internet | [aula-07](docs/aula-07-nat-e-rotas-de-retorno.md) |
| 08 | EtherChannel (LACP) entre os cores | [aula-08](docs/aula-08-etherchannel.md) |
| 09 | Spanning Tree e eleição do root | [aula-09](docs/aula-09-spanning-tree.md) |
| 10 | HSRP entre CORE 1 e CORE 2 | [aula-10](docs/aula-10-hsrp.md) |
| 11 | Integração: HSRP em todas as VLANs e segundo ISP | [aula-11](docs/aula-11-integracao.md) |
| 12 | Revisão e ACL | [aula-12](docs/aula-12-acl.md) |

Material extra: [comandos de verificação](docs/comandos-de-verificacao.md) e [observações e pontos de atenção](docs/observacoes.md).

## Como usar o lab

1. Instale o Packet Tracer (a versão usada no curso é a 7.3).
2. Abra `topologia/aula-12-topologia-completa.pkt`.
3. Se preferir montar do zero, siga as aulas em ordem e use os arquivos de `configs/` como referência final.

## Como rodar

Abra o arquivo `.pkt` em `topologia/` no Cisco Packet Tracer e confira as configs em `configs/` e os resumos em `docs/` (detalhes em "Como usar").

## O que este projeto prova

Prática de VLAN, DHCP, NAT, EtherChannel, STP, HSRP e ACL em laboratório simulado, com configs por equipamento.

## Como funciona

Topologia com dois cores, HSRP nas VLANs 100 a 400 e saída para dois ISPs simulados, conforme o resumo acima.

## Evidências

Arquivo `.pkt` da topologia completa, configs finais por equipamento e documentação aula a aula neste repositório.

## Limitações

Ambiente simulado no Packet Tracer, não é rede de produção; cenários de curso básico refeitos para estudo.

## Status

Laboratório de estudos em evolução, ligado à minha preparação para o CCNA (ainda não certificado).

## Créditos

Curso original: **Gustavo Kalau** (https://gustavokalau.com.br).
Documentação, organização das configs e observações: **Luciano Veiga**.

## Autor

Feito por **Luciano Veiga** — Redes, Cloud e Segurança.

*Redes inteligentes. Pessoas conectadas.*

