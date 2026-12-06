# Aula 08: EtherChannel (LACP) entre os cores

## Conceito

O EtherChannel reúne várias interfaces físicas em uma **interface lógica**. O resultado:

- mais banda entre os switches;
- o Spanning Tree enxerga um único link, então nenhum dos caminhos fica bloqueado.

Só é possível entre **um par de switches** (para três ou mais existe o VPC, que pertence ao universo de Data Center).

### Protocolos de negociação

| Protocolo | Padrão | Observação |
|-----------|--------|------------|
| LACP | IEEE | Disponível na maioria dos switches gerenciáveis |
| PAgP | Cisco | Só em equipamentos Cisco |

As duas pontas precisam usar o **mesmo protocolo**, senão o canal não negocia.

## Configuração (CORE 1 e CORE 2)

```
interface range GigabitEthernet1/0/1 - 2
 channel-group 1 mode active
```

- `channel-group 1` cria a interface **Port-channel 1**.
- `mode active` usa **LACP**.

## Verificação

```
show etherchannel summary
```

Veja a [observação sobre trunk no Port-channel](observacoes.md) para o uso com várias VLANs entre os cores.
