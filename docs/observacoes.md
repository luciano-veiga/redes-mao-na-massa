# Observações e pontos de atenção

Anotações de estudo feitas ao reconstruir o lab. **Não fazem parte do material original do curso.** São pontos em que o material tem detalhes inconsistentes ou em que uma melhoria vale a pena. Confira sempre no seu próprio Packet Tracer.

## Inconsistências encontradas no material

1. **Roteador Internet na aula 11.** O bloco "Internet" lista as rotas `10.0.0.0/24 via 10.99.99.11` e `0.0.0.0/0 via 2.2.2.2`. Esses IPs pertencem ao lado do ISP Brócolis (10.99.99.11 é o CORE 2 e 2.2.2.2 é a ponta da Internet), e o bloco do ISP Brócolis não tem rota default. Provável erro de diagramação do slide. Nos arquivos de `configs/`, essas duas rotas foram colocadas no **ISP-BROCOLIS**.
2. **IP do servidor WEB na aula 12.** O diagrama mostra o servidor WEB em `10.0.0.10`, mas a ACL bloqueia o host `10.0.0.30`. Ou o servidor tem outro IP no lab, ou a ACL deve apontar para `10.0.0.10`. Ajuste conforme o seu lab.
3. **DC1 e DC2 na aula 12.** O diagrama da aula 12 mostra só o DC1 com os dois servidores (portas F0/1 e F0/2), mas a configuração fala em `FastEthernet0/2` do **DC2**. Nas aulas anteriores, o servidor WEB estava no DC1 e o DHCP no DC2.
4. **Interface VLAN 400 do DC2 (aula 5).** O DC2 recebeu `10.0.0.1` na SVI da VLAN 400. Na aula 11, `10.0.0.1` passa a ser o **IP virtual do HSRP** da VLAN 400. Para evitar conflito de IP, remova a SVI do DC2 (ou use outro endereço, como `10.0.0.4`).
5. **HSRP "VLAN 100 a 500" no diagrama.** O desenho indica HSRP até a VLAN 500, mas as configurações só cobrem as VLANs 100 a 400. A VLAN 500 usa IPs reais diferentes em cada core (10.99.99.10 e 10.99.99.11).
6. **Máscara da loopback 8.8.8.8.** O material usa `255.255.255.0`. Funciona no lab, mas uma loopback costuma usar `/32`.

## Melhorias sugeridas

1. **Trunk no Port-channel.** O material cria o Port-channel 1 entre os cores, mas não mostra o trunk nele. Para as VLANs e o HSRP funcionarem entre os dois cores, configure:
   ```
   interface Port-channel1
    switchport trunk encapsulation dot1q
    switchport mode trunk
   ```
2. **DHCP relay no CORE 2.** Só o CORE 1 tem `ip helper-address`. Se o CORE 1 cair e o CORE 2 virar Active, os PCs deixam de receber IP por DHCP. Replique o `ip helper-address 10.0.0.20` nas SVIs 100, 200 e 300 do CORE 2.
3. **ACL nos dois cores.** A ACL da aula 12 está só no CORE 1. Se o CORE 2 assumir o gateway da VLAN 400, o bloqueio deixa de valer. Aplique também no CORE 2.
4. **STP e HSRP alinhados.** O STP root foi definido só para as VLANs 100 e 200. Considere incluir 300 e 400, e mantenha o root igual ao Active do HSRP.
5. **Gi1/0/8 dos cores.** O diagrama mostra as portas 1/0/7 e 1/0/8 ligadas aos switches do DC, mas o material configura trunk apenas na 1/0/7 do CORE 1.
6. **Trunk explícito nos switches de acesso.** O curso explica que o switch de acesso forma o trunk sozinho. No Packet Tracer isso funciona. Em equipamento real, prefira configurar `switchport mode trunk` dos dois lados.
7. **Saída para a internet sem failover.** O CORE 1 aponta para o Batata e o CORE 2 para o Brócolis, e nada troca de ISP automaticamente se um deles cair. Um próximo passo natural seria usar rotas flutuantes (distância administrativa maior) ou monitoramento com IP SLA.
