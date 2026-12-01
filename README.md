# Avaliação 06 — Configurações de VLANs tipo Acesso

## 1. Identificação
Curso: Curso Superior de Tecnologia em Redes de Computadores
Disciplina: Comutação de Redes Locais
Atividade: Avaliação 06 — Prática de Simulação de Ambiente Hierárquico: Configurações de VLANs tipo Acesso
Aluno: Valderlany de Castro
Ferramenta utilizada: Cisco Packet Tracer 9.0.1
Arquivo da simulação: [`atividade-6-vlans-acesso.pkt`](atividade-6-vlans-acesso.pkt)

## 2. Objetivo
Configurar duas VLANs nos switches da **camada de acesso** (SW-EDGE-01 a SW-EDGE-04) do ambiente hierárquico:

* **VLAN 10 — Alunos:** atribuída às portas **ímpares** de acesso, ligadas aos computadores.
* **VLAN 20 — Visitantes:** atribuída às portas **pares** de acesso, ligadas aos notebooks.

As portas que interligam os switches (uplinks) **não** fazem parte desta etapa. Elas ficam para a atividade seguinte (trunk).

## 3. Topologia

![Topologia](evidencias/topologia.png)

```mermaid
flowchart TB
    R[Router0] --- C1[SW-CORE-01] & C2[SW-CORE-02]
    C1 === C2
    C1 --- D1[SW-DIST-01]
    C2 --- D2[SW-DIST-02]
    D1 --- E1[SW-EDGE-01] & E2[SW-EDGE-02]
    D2 --- E3[SW-EDGE-03] & E4[SW-EDGE-04]
    E1 -- "Fa0/1 · VLAN 10" --- PC1
    E1 -- "Fa0/2 · VLAN 20" --- L1[Laptop1]
    E2 -- "Fa0/1 · VLAN 10" --- PC2
    E2 -- "Fa0/2 · VLAN 20" --- L2[Laptop2]
    E3 -- "Fa0/1 · VLAN 10" --- PC3
    E3 -- "Fa0/2 · VLAN 20" --- L3[Laptop3]
    E4 -- "Fa0/1 · VLAN 10" --- PC4
    E4 -- "Fa0/2 · VLAN 20" --- L4[Laptop4]
    E1 -- "Gig0/2" --- S[Server0]
```

## 4. Pesquisa: o que é uma VLAN

Uma **VLAN (Virtual LAN)** divide um switch físico em vários domínios de broadcast lógicos. Dispositivos em VLANs diferentes não se comunicam na camada 2, mesmo ligados ao mesmo switch. Para isso precisariam de um roteador ou de um switch de camada 3.

* **Porta de acesso (`switchport mode access`):** pertence a uma única VLAN e transmite quadros sem tag. É o tipo usado para ligar dispositivos finais.
* **Criação e nomeação:** a VLAN é criada com `vlan <id>` e recebe um nome com `name <nome>`. Ela fica gravada no arquivo `vlan.dat` (flash) do switch.
* **Associação da porta:** feita com `switchport access vlan <id>`.

## 5. Documentação técnica

### 5.1 VLANs

| ID | Nome | Uso | Portas (em cada switch de acesso) |
|----|------|-----|-----------------------------------|
| 10 | Alunos | Computadores | Fa0/1 (porta ímpar) |
| 20 | Visitantes | Notebooks | Fa0/2 (porta par) |
| 1 | default | Uplinks e portas livres | demais portas |

### 5.2 Mapeamento das interfaces

| Switch | Interface | Modo | VLAN | Dispositivo | IP |
|--------|-----------|------|------|-------------|----|
| SW-EDGE-01 | Fa0/1 | access | 10 | PC1 | 192.168.1.1/24 |
| SW-EDGE-01 | Fa0/2 | access | 20 | Laptop1 | 192.168.1.2/24 |
| SW-EDGE-02 | Fa0/1 | access | 10 | PC2 | 192.168.1.3/24 |
| SW-EDGE-02 | Fa0/2 | access | 20 | Laptop2 | 192.168.1.4/24 |
| SW-EDGE-03 | Fa0/1 | access | 10 | PC3 | 192.168.1.5/24 |
| SW-EDGE-03 | Fa0/2 | access | 20 | Laptop3 | 192.168.1.6/24 |
| SW-EDGE-04 | Fa0/1 | access | 10 | PC4 | 192.168.1.7/24 |
| SW-EDGE-04 | Fa0/2 | access | 20 | Laptop4 | 192.168.1.8/24 |
| SW-EDGE-01 | Gig0/2 | — | 1 | Server0 | 192.168.1.9/24 |

### 5.3 Uplinks (fora do escopo desta etapa)

| Origem | Destino |
|--------|---------|
| SW-EDGE-01 Gig0/1 | SW-DIST-01 Gig5/1 |
| SW-EDGE-02 Gig0/1 | SW-DIST-01 Gig6/1 |
| SW-EDGE-03 Gig0/1 | SW-DIST-02 Gig5/1 |
| SW-EDGE-04 Gig0/1 | SW-DIST-02 Gig6/1 |

## 6. Comandos Cisco IOS (sequência completa)

Os comandos abaixo são aplicados em **cada** switch de acesso: SW-EDGE-01, SW-EDGE-02, SW-EDGE-03 e SW-EDGE-04.

```
enable
configure terminal

! Criação e nomeação das VLANs
vlan 10
 name Alunos
exit
vlan 20
 name Visitantes
exit

! Porta ímpar -> VLAN 10 (Alunos / computador)
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
exit

! Porta par -> VLAN 20 (Visitantes / notebook)
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
exit

end
copy running-config startup-config
```

Validação:

```
show vlan brief
show interfaces FastEthernet0/1 switchport
show interfaces FastEthernet0/2 switchport
```

O `running-config` completo de cada equipamento está na pasta [`configs/`](configs).

## 7. Evidências

### 7.1 `show vlan brief` no SW-EDGE-01
A VLAN 10 (Alunos) contém Fa0/1 e a VLAN 20 (Visitantes) contém Fa0/2:

![show vlan brief](evidencias/show-vlan-brief-sw-edge-01.jpg)

### 7.2 Teste de isolamento (PC1)
* `ping 192.168.1.2` (Laptop1, VLAN 20, mesmo switch): **falha**, porque as VLANs separam os domínios de broadcast.
* `ping 192.168.1.3` (PC2, VLAN 10, outro switch): **falha**, porque os uplinks ainda não são trunk e não transportam a VLAN 10. Isso é resolvido na Avaliação 07.

![ping PC1](evidencias/ping-pc1-isolamento.jpg)

## 8. Conclusão
As VLANs 10 (Alunos) e 20 (Visitantes) foram criadas e nomeadas nos quatro switches de acesso. As portas ímpares foram associadas à VLAN 10 e as pares à VLAN 20. Os testes confirmam o isolamento entre as VLANs. A comunicação entre switches diferentes depende da configuração de trunks, feita na próxima atividade.
