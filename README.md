# packet-tracer-vlans-subnetting-27

Laboratório de segmentação lógica em Camada 2 (VLANs) com sub-redes `/27` e DHCP no Cisco Packet Tracer.

## 1. Arquitetura Lógica

* **Equipamentos:** 4 switches **Cisco Catalyst 2950-24** (1 por setor), 80 PCs, 8 servidores e 8 impressoras (24 dispositivos por switch / 96 no total).
* **Divisão de VLANs (em todos os switches):**
  * **VLAN 1 (`default`):** portas `FastEthernet0/1` a `0/12` (10 PCs + 1 impressora + 1 servidor).
  * **VLAN 2 (`VLAN2`):** portas `FastEthernet0/13` a `0/24` (10 PCs + 1 impressora + 1 servidor).
* **Escopo:** isolamento em Camada 2 dentro de cada switch, sem enlaces *trunk* e sem roteamento inter-VLAN.

## 2. Cálculo CIDR `/27`

* **Máscara:** `255.255.255.224` (`/27`)
* **Tamanho do bloco:** 32 endereços (salto de 32 no último octeto)
* **Hosts utilizáveis por sub-rede:** 30

## 3. Plano de Endereçamento por Setor

| Setor | Switch | Bloco `/27` | Broadcast | Modo | VLAN 1 (`Fa0/1`–`0/12`) | VLAN 2 (`Fa0/13`–`0/24`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Engenharia** | `Switch2` | `192.168.0.0/27` | `.31` | Estático | `Server2` `.1` (`Fa0/11`), `Printer7` `.2` (`Fa0/12`), PCs `.3`–`.12` (`Fa0/1`–`0/10`) | `Server3` `.13` (`Fa0/23`), `Printer6` `.14` (`Fa0/24`), PCs `.15`–`.24` (`Fa0/13`–`0/22`) |
| **TI Interno** | `Switch0` | `192.168.0.32/27` | `.63` | Estático | `Server0` `.33` (`Fa0/11`), `Printer0` `.34` (`Fa0/12`), PCs `.35`–`.44` (`Fa0/1`–`0/10`) | `Server1` `.45` (`Fa0/23`), `Printer1` `.46` (`Fa0/24`), PCs `.47`–`.56` (`Fa0/13`–`0/22`) |
| **Compras** | `Switch3` | `192.168.0.64/27` | `.95` | DHCP | `Server6` `.65` (`Fa0/1`), `Printer5` (`Fa0/2`) + 10 PCs (`Fa0/3`–`0/12`) | `Server7` `.77` (`Fa0/13`), `Printer4` (`Fa0/14`) + 10 PCs (`Fa0/15`–`0/24`) |
| **Infraestrutura** | `Switch1` | `192.168.0.96/27` | `.127` | DHCP | `Server4` `.97` (`Fa0/11`), `Printer2` (`Fa0/12`) + 10 PCs (`Fa0/1`–`0/10`) | `Server5` `.109` (`Fa0/23`), `Printer3` (`Fa0/24`) + 10 PCs (`Fa0/13`–`0/22`) |

> Nota: no `Switch0`, a porta `Fa0/13` também possui `switchport mode access` declarado explicitamente; as demais portas de VLAN 2 usam `switchport access vlan 2`.

## 4. Configuração DHCP (Compras e Infraestrutura)

Cada VLAN possui um servidor dedicado com IP fixo e pool dimensionado para os 11 clientes dinâmicos (10 PCs + 1 impressora), evitando conflito com o IP do próprio servidor:

| Setor / VLAN | Servidor | IP Fixo | Máscara | Faixa do Pool (11 clientes) |
| :--- | :--- | :--- | :--- | :--- |
| **Compras / VLAN 1** | `Server6` | `192.168.0.65` | `255.255.255.224` | `192.168.0.66` – `192.168.0.76` |
| **Compras / VLAN 2** | `Server7` | `192.168.0.77` | `255.255.255.224` | `192.168.0.78` – `192.168.0.88` |
| **Infraestrutura / VLAN 1** | `Server4` | `192.168.0.97` | `255.255.255.224` | `192.168.0.98` – `192.168.0.108` |
| **Infraestrutura / VLAN 2** | `Server5` | `192.168.0.109` | `255.255.255.224` | `192.168.0.110` – `192.168.0.120` |

No Packet Tracer, tanto o `serverPool` quanto o pool associado à VLAN devem ficar alinhados com o mesmo `Start IP` e limite de usuários para que as máquinas não recebam IPs fora da faixa da própria VLAN.

## 5. Verificação e Persistência

* **Portas e VLANs nos switches:** execute `show vlan brief` e confirme `Fa0/1`–`0/12` na `VLAN 1` e `Fa0/13`–`0/24` na `VLAN 2`.
* **Conectividade (ICMP / Simulation Mode):** o `ping` deve responder entre dispositivos da mesma VLAN no mesmo switch e falhar entre `VLAN 1` e `VLAN 2`.
* **DHCP:** confirme em cada estação de **Compras** e **Infraestrutura** o recebimento automático de IP dentro da faixa do respectivo servidor.
* **Persistência na NVRAM:** antes de encerrar, execute `write memory` (ou `copy running-config startup-config`) em cada switch para gravar as alterações na `startup-config`.

## 6. Evidências

### Topologia geral
![Topologia do laboratório](topologia.png)

### Portas e banco de VLANs
![Portas e VLANs no Switch2](switch2-portas-vlan.png)
![Banco de VLANs no Switch3](switch3-vlan-database.png)

### Servidores DHCP (Compras)
![Configuração DHCP - Server6](compras-dhcp-server6.png)
![Configuração DHCP - Server7](compras-dhcp-server7.png)

## 7. Limitações Atuais e Evolução Planejada

* **Limitação intencional:** os switches estão isolados (todas as 24 portas de cada `2950-24` estão ocupadas) e cada par de VLANs no mesmo switch compartilha o mesmo bloco `/27`, atendendo ao escopo básico de segmentação L2 deste laboratório.
* **Próximo passo:** liberar portas ou adotar switches com *uplinks*, configurar enlaces *trunk* (`802.1Q`) e adicionar um roteador ou switch L3 para roteamento inter-VLAN, atribuindo uma sub-rede exclusiva para cada uma das 8 VLANs (por exemplo, 8 blocos `/27` ou `/28`).

## Estrutura de Arquivos

* `1.pkt` — topologia no Cisco Packet Tracer
* `README.md` — documentação do laboratório
* `topologia.png`, `switch2-portas-vlan.png`, `switch3-vlan-database.png`, `compras-dhcp-server6.png`, `compras-dhcp-server7.png` — capturas de tela
