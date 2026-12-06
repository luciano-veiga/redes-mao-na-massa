# Aula 02: Protocolos, TCP/IP e switching

## Conceitos

**Protocolo** é um conjunto de regras de comunicação. Sem um padrão comum, redes de fabricantes diferentes não conversam entre si. O padrão que resolveu isso foi o TCP/IP.

### Modelo TCP/IP (camadas usadas no curso)

| Camada | Nome | Exemplos |
|--------|------|----------|
| 7 | Aplicação | Software, serviços |
| 4 | Transporte | TCP e UDP |
| 3 | Rede | IPv4, IPv6, roteador |
| 2 | Enlace | Ethernet, switch, placa de rede |
| 1 | Física | Cabos, conectores |

Dividir o problema em camadas deixa claro o papel de cada parte, e isso facilita projetar redes e diagnosticar falhas.

### O switch

O switch de LAN encaminha **frames Ethernet**. Ele decide a porta de saída olhando o **MAC de origem e de destino** do cabeçalho Ethernet e mantém uma **tabela de endereços MAC** que associa cada MAC à porta onde foi aprendido.

Exemplo da tabela do SW1: o MAC do host B está na porta F0/3, então um frame destinado a B sai somente por F0/3.

## Comandos da aula

```
enable
show mac-address-table
configure terminal
hostname AC1
end
wr
```

| Comando | Função |
|---------|--------|
| `enable` | Entra no modo privilegiado |
| `show mac-address-table` | Mostra a tabela MAC |
| `configure terminal` | Entra no modo de configuração |
| `hostname AC1` | Renomeia o equipamento |
| `end` | Volta ao modo privilegiado |
| `wr` | Salva a configuração |
