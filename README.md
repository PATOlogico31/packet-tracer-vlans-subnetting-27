# packet-tracer-vlans-subnetting-27

Projeto prático em evolução contínua de uma rede corporativa segmentada por setores, desenvolvido integralmente pela interface gráfica do **Cisco Packet Tracer**.

## Arquivos do repositório

* **`2.pkt`** — **Versão atual (v2):** topologia em estrela com 5 switches `2960-24TT`, VLANs `10`–`40`, enlaces `Trunk` e DHCP com gateway reservado.
* **`1.pkt`** — **Versão inicial (v1):** mantida para histórico e comparação da evolução (4 switches `2950-24` isolados com 2 VLANs por setor).

## Evolução do projeto (v1 → v2)

| Aspecto | Versão inicial (`1.pkt` — v1) | Versão atual (`2.pkt` — v2) |
| :--- | :--- | :--- |
| **Switches** | 4 switches Catalyst `2950-24` (1 por setor) | 5 switches Catalyst `2960-24TT` (4 de setor + `Switch0` central) |
| **Topologia** | Setores independentes | Topologia em estrela com enlaces `Trunk` até o `Switch0` |
| **Dispositivos finais** | 80 PCs, 8 servidores e 8 impressoras (96 no total) | 80 PCs, 4 servidores DHCP e 4 impressoras (88 no total) |
| **Segmentação (VLANs)** | 2 VLANs por setor (`VLAN 1` e `VLAN 2`, 12 portas cada) | 1 VLAN dedicada por setor (`VLAN 10`, `20`, `30` e `40`) |
| **DHCP e Gateway** | Servidor DHCP apontado como gateway | 1º IP útil reservado para futuro gateway (L3) e 2º IP fixo no servidor DHCP |

## Estrutura dos setores e endereçamento (`/27` — `255.255.255.224`)

Cada setor possui 20 PCs, 1 impressora e 1 servidor DHCP dedicado, com `Maximum Number of Users: 28` nos pools dinâmicos.

| Setor | VLAN | Switch / Servidor | Sub-rede | Gateway reservado (L3) | IP do Servidor DHCP | Faixa dinâmica (DHCP) | Broadcast |
| :--- | :---: | :--- | :--- | :---: | :---: | :--- | :---: |
| **Engenharia** | `10` (`VLAN10`) | `Switch2` / `Server2` | `192.168.0.0/27` | `192.168.0.1` | `192.168.0.2` | `192.168.0.3` – `.30` | `192.168.0.31` |
| **TI Interno** | `20` (`VLAN20`) | `Switch4` / `Server0` | `192.168.0.32/27` | `192.168.0.33` | `192.168.0.34` | `192.168.0.35` – `.62` | `192.168.0.63` |
| **Compras** | `30` (`VLAN30`) | `Switch3` / `Server6` | `192.168.0.64/27` | `192.168.0.65` | `192.168.0.66` | `192.168.0.67` – `.94` | `192.168.0.95` |
| **Infraestrutura** | `40` (`VLAN40`) | `Switch5` / `Server1` | `192.168.0.96/27` | `192.168.0.97` | `192.168.0.98` | `192.168.0.99` – `.126` | `192.168.0.127` |

## Configuração de portas (Camada 2)

* **Switches dos setores (`Switch2`, `Switch4`, `Switch3`, `Switch5`):**
  * `FastEthernet0/1` a `FastEthernet0/23`: modo **Access** na VLAN correspondente ao setor (`10`, `20`, `30` ou `40`).
  * `FastEthernet0/24`: modo **Trunk** conectada ao switch central (`Switch0`).
* **Switch central (`Switch0`):**
  * VLANs `10`, `20`, `30` e `40` criadas no `VLAN Database`.
  * `FastEthernet0/2` a `FastEthernet0/5`: modo **Trunk** (`1-1005` liberadas) interligando os quatro setores.

## Evidências visuais (v2)

### 1. Topologia completa em estrela
![Topologia completa](01-topologia-completa.png)

### 2. VLANs configuradas no switch central (`Switch0`)
![VLANs no switch central](02-vlans-switch-central.png)

### 3. Exemplo de servidor DHCP (`Server2` — Engenharia)
Serviço ativo (`On`), gateway `192.168.0.1` reservado, início do pool em `.3` e máscara `/27` para até `28` hosts.
![Servidor DHCP Engenharia](03-servidor-dhcp-engenharia.png)

### 4. Exemplo de cliente recebendo IP via DHCP (`PC4(2)` — Engenharia)
![Cliente DHCP PC4(2)](04-cliente-dhcp-pc4.png)

## Testes e validação

Testes realizados com a ferramenta **Add Simple PDU** no modo **Realtime**:

* **Dentro do mesmo setor** (PC ↔ Servidor DHCP e PC ↔ PC): **`Successful`** nos quatro setores.
* **Entre setores diferentes**: **`Failed`**, confirmando o isolamento intencional em Camada 2 (o `2960-24TT` não realiza roteamento entre VLANs e os gateways `.1`, `.33`, `.65` e `.97` ficam reservados para a próxima etapa).

## Troubleshooting registrado

Durante a validação do setor de **Infraestrutura (`VLAN 40`)**, o computador `PC0(1)(3)` (porta `FastEthernet0/23` do `Switch5`) retornou `DHCP request failed.` e o aviso `No Functional Ports.` no teste com o envelope. Após voltar do modo `Simulation` para `Realtime` e confirmar que a porta estava em `Access / VLAN 40`, a falha persistia em `Desktop → IP Configuration`; o problema foi corrigido alternando `Static` → `DHCP` em `Config → FastEthernet0` e renovando novamente em `Desktop → IP Configuration`.

## Próximo passo (v3)

Ativar o roteamento entre VLANs em **Camada 3** (substituindo o `Switch0` por um switch Layer 3 `3560-24PS` ou adicionando um roteador no formato *Router-on-a-Stick*), assumindo os gateways já reservados (`.1`, `.33`, `.65` e `.97`) para permitir comunicação entre os setores sem alterar os servidores DHCP.
