# Roadmap do OpenVCP

[Arquitetura da plataforma](https://github.com/OpenVCP#arquitetura-da-plataforma)

## 1. Appliance OpenVCP independente

**Em desenvolvimento.** A primeira entrega deve permitir que um operador instale o OpenVCP em um servidor x86_64, administre cargas locais e recupere o ambiente após reinicializar. O ponto de partida é Alpine Linux com musl, OpenRC e APK.

### Laboratório

- [x] Iniciar em memória com kernel Alpine de referência e verificar PostgreSQL, Manager, console web e `ovc health`.
- [x] Consultar o monitor de uma máquina emulada e o estado de uma definição LXC parada pela CLI.
- [x] Compilar o kernel 6.18.68-openvcp, iniciar o appliance em emulação e conferir a versão dos módulos Intel, AMD e de rede no pacote.
- [x] Iniciar o appliance com aceleração KVM real no host de laboratório, confirmada pelo monitor QMP antes da execução da vCPU.
- [x] Iniciar uma segunda instância do OpenVCP com KVM aninhado, consultar seu estado pela CLI e verificar o boot completo.
- [x] Iniciar e parar um contêiner LXC não privilegiado em memória e verificar limites de CPU, memória e processos.
- [x] Criar a definição de uma máquina pela CLI, iniciar, pausar e retomar pelo Engine Rust. Verificar pelo monitor o disco RAW apresentado via VirtIO.
- [x] Registrar uma definição a partir de um rootfs preparado e controlar contêineres pela liblxc, inclusive desligamento normal, novo início e parada forçada.
- [ ] Integrar o controle das cargas ao Manager e à console com autorização, tarefas idempotentes e auditoria. Validar rede, armazenamento persistente e métricas por carga.

### Instalação persistente

- [x] Inicializar a ISO de diagnóstico em RAM via BIOS e UEFI em laboratório.
- [ ] Produzir o instalador com seleção explícita do disco e confirmação antes de gravar.
- [x] Gerar uma imagem RAW UEFI em arquivo novo, ativar uma conta administrativa local e validar serviços OpenRC, login, auditoria e identidade do nó em dois boots de laboratório.
- [ ] Validar migração de uma instalação existente, preservação dos dados e recuperação de uma interrupção do primeiro boot.
- [ ] Reiniciar o servidor e conferir inventário, discos, configuração de rede, permissões e histórico de operações.
- [ ] Validar atualização assinada e recuperação da versão anterior em ambiente de teste.

## 2. Administração e automação

Entregar paridade entre console, API e CLI nas operações essenciais. Estender a CLI interna dos perfis OpenVCP e OpenVCP Backup ao OpenVCP Observability. Restringir os comandos por produto e oferecer VCPUI, interface de terminal com a paleta Mineral Iris. Testar o provedor Terraform com criação, leitura, atualização e remoção em laboratório. A etapa termina quando uma operação autorizada deixa registro auditável e a repetição da mesma solicitação não duplica recursos.

## 3. Cluster de computação

Registrar dois nós em um Manager com certificados individuais. Testar heartbeat, seleção por capacidade, manutenção, perda de conectividade e reconciliação após retorno. A console deve exibir os três servidores com dados reais. Essa topologia mantém um ponto único de falha no Manager.

## 4. OpenVCP Backup

Entregar um appliance independente para cópias locais e em armazenamento compatível com S3. Validar retenção, deduplicação e restauração em outro nó. Medir o tempo de recuperação e conferir a integridade dos dados restaurados em um exercício documentado.

## 5. OpenVCP Observability

Coletar telemetria via OpenTelemetry e integrar VictoriaMetrics, Loki, Tempo e Grafana. Simular uma indisponibilidade controlada e verificar se o operador consegue correlacionar alerta, métricas, logs e traces da mesma operação.

## 6. OpenVCP HCI — infraestrutura hiperconvergente

**Em desenvolvimento.** O projeto reúne computação, armazenamento definido por software (OpenVCP SDS) e redes definidas por software (OpenVCP SDN) no mesmo appliance. O operador usará a console web, a API e a CLI interna `ovc`. SDS e SDN são subsistemas nativos. A implantação continua com três produtos independentes sobre OpenVCP OS e OpenVCP Kernel, Linux LTS personalizado para x86_64, e passa a prever o OpenCCP como quarto produto planejado na seção 8.

As tabelas especificam o escopo pretendido. Os comandos são contratos de desenvolvimento. A disponibilidade depende de implementação, compatibilidade no Alpine, autorização e testes em cada perfil.

- [x] Consultar o inventário local pelo console instalado. A [validação de dois boots UEFI](https://github.com/OpenVCP/openvcp/actions/runs/50667296174) conferiu `ovc st disk list`, `ovc st disk info vda`, `ovc net interface list` e `ovc net interface info lo`. Use o nome local retornado por list. Essas consultas são de leitura e não determinam se o dispositivo está livre para reutilização.

### 6.1. OpenVCP SDS e Ceph

O OpenVCP SDS Controller em Go administra pools, políticas, API e monitoramento. O OpenVCP Storage Engine em Rust executa operações e integra os drivers. Os componentes são módulos lógicos.

| Componente | Tecnologia | Responsabilidade |
| --- | --- | --- |
| openvcp-sds-controller | Go | Administração do cluster de storage |
| openvcp-storage-engine | Rust | Operações e drivers de storage |
| Ceph MON | Ceph | Quorum e estado do cluster |
| Ceph MGR | Ceph | Gerenciamento e métricas |
| Ceph OSD | Ceph | Armazenamento e replicação |
| Ceph MDS | Ceph | Metadados do CephFS, quando utilizado |
| RBD | Ceph | Volumes em bloco |
| CephFS | Ceph | Sistema de arquivos distribuído |
| CRUSH | Ceph | Distribuição de dados |
| BlueStore | Ceph | Backend dos OSDs |

#### Seleção de armazenamento

| Workload | Storage recomendado |
| --- | --- |
| VM KVM | Ceph RBD |
| LXC com volume exclusivo | Ceph RBD com ext4 ou XFS |
| Arquivos compartilhados | CephFS |
| Imagens e templates | Storage local ou distribuído |
| ISO | CephFS ou storage local |
| VM standalone | LVM-Thin ou ZFS |
| LXC standalone | ZFS ou filesystem sobre LVM |
| Snapshots distribuídos | Ceph RBD |

#### Capacidade e replicação

- [ ] Exibir capacidade bruta, útil, reservada, ocupada e disponível por pool. Distinguir provisionamento lógico de alocação física.
- [ ] Definir e validar fator de replicação, mínimo de réplicas, domínios de falha CRUSH e margem para recuperação antes de admitir cargas. Os valores dependem da topologia.
- [ ] Exercitar falta de espaço, perda de OSD e nó, perda e recuperação de quorum, rebalanceamento e restauração com verificação dos dados. Medir o efeito sobre as cargas. Réplicas não substituem cópias independentes.

#### Contrato da CLI de armazenamento

```sh
ovc st disk list
ovc st disk info
ovc st pool list
ovc st pool create
ovc st pool status

ovc st cluster init
ovc st cluster health
ovc st cluster quorum
ovc st cluster rebalance

ovc st osd list
ovc st osd add
ovc st osd remove

ovc st volume list
ovc st volume create
ovc st volume resize

ovc st snapshot create
ovc st snapshot list
ovc st snapshot restore

ovc st replication status
ovc st usage
```

### 6.2. Armazenamento do OpenVCP Backup

Compartilhar a abstração SDS e manter o domínio de armazenamento do Backup independente do cluster principal. Separar credenciais, políticas, capacidade e recuperação. Validar restauração com o cluster de produção indisponível.

| Funcionalidade | Tecnologia recomendada |
| --- | --- |
| Datastore local | ZFS ou ext4 |
| Storage distribuído | Cluster Ceph independente, opcional |
| Backup incremental | Engine Rust |
| Deduplicação | Engine Rust, baseado em chunks |
| Hash de integridade | SHA-256 |
| Compressão | Zstandard |
| Criptografia | AES-256-GCM |
| Replicação entre appliances | Serviço próprio |
| Object Storage | S3 compatível |
| Retenção | Backup Manager |
| Imutabilidade | Políticas protegidas de retenção e backend apropriado |

### 6.3. OpenVCP SDN

Começar pelas redes locais com Linux Networking, bridges e filtragem de VLANs. Para redes distribuídas e multi-tenant, integrar Open vSwitch e OVN. O OpenVCP SDN Controller em Go gerencia IPAM, políticas e API. O OVN Central mantém as bases Northbound e Southbound para switches e roteadores lógicos, ACLs, DHCP e DNS. Validar a convergência entre a configuração solicitada e a efetivamente aplicada.

| Tecnologia | Finalidade | Prioridade |
| --- | --- | --- |
| Linux Bridge | Switching virtual local | Inicial |
| Netlink | Controle programático do kernel | Inicial |
| VLAN 802.1Q | Segmentação de redes | Inicial |
| nftables | Firewall e NAT | Inicial |
| Open vSwitch | Switching virtual avançado | HCI |
| OVN | Controle distribuído de redes virtuais | HCI |
| Geneve | Overlay para OVN | HCI |
| VXLAN | Overlay alternativo | Interoperabilidade |
| FRRouting | BGP, OSPF e EVPN | Avançado |
| WireGuard | Túneis criptografados | Avançado |
| eBPF/XDP | Processamento e telemetria de rede | Futuro |
| DPDK | Aceleração de processamento de pacotes | Futuro |
| SR-IOV | Acesso virtualizado ao hardware de rede | Futuro |

#### Funcionalidades

| Funcionalidade | Descrição |
| --- | --- |
| Virtual Switch | Switch virtual para VMs e LXCs |
| Distributed Switch | Switch lógico distribuído entre hosts |
| Virtual Router | Roteamento entre redes virtuais |
| VLAN | Segmentação física e lógica |
| Overlay Network | Redes virtuais independentes da topologia física |
| IPAM | Gerenciamento de endereços IP |
| DHCP | Distribuição automática de endereços |
| DNS | Resolução de nomes |
| Security Groups | Políticas por workload |
| Distributed Firewall | Controle distribuído de tráfego |
| NAT | Tradução de endereços |
| Floating IP | Endereços externos associados a workloads |
| QoS | Controle de banda |
| BGP | Integração com roteadores físicos |
| Microsegmentação | Isolamento granular entre workloads |
| Load Balancer | Distribuição de conexões entre instâncias |

#### Contrato da CLI de rede

```sh
ovc net interface list
ovc net interface info

ovc net switch list
ovc net switch create
ovc net switch status

ovc net vlan list
ovc net vlan create

ovc net network list
ovc net network create

ovc net router list
ovc net router create

ovc net ipam pool list
ovc net ipam address list

ovc net firewall rule list
ovc net firewall rule create

ovc net security-group list
ovc net qos list

ovc net tunnel status
ovc net bgp neighbor list
```

#### Exemplo futuro de integração entre SDN, SDS e Compute

Criar uma rede lógica com DHCP e associá-la a uma máquina com disco no pool HCI. Os dois exemplos são especificações futuras. Não executar em produção.

```sh
ovc net network create producao \
    --type overlay \
    --cidr 10.200.10.0/24 \
    --gateway 10.200.10.1 \
    --dhcp enabled

```

```sh
ovc mc create web01 \
    --image alpine \
    --cpu 4 \
    --memory 4096 \
    --disk 50G \
    --storage hci-pool \
    --network producao
```

### 6.4. Separação lógica das redes físicas

Sugestão de planejamento. Confirmar endereçamento, trunks, MTU, isolamento, redundância e acesso de recuperação antes de aplicar qualquer alteração. As VLANs dependem da instalação.

| Rede | VLAN sugerida | Finalidade |
| --- | --- | --- |
| Management | 100 | Manager, API e administração |
| Cluster | 110 | Heartbeat e comunicação dos nós |
| Storage Public | 120 | Acesso dos workloads ao storage |
| Storage Replication | 130 | Replicação e recuperação Ceph |
| Migration | 140 | Migração de máquinas |
| Overlay | 150 | Túneis Geneve ou VXLAN |
| Backup | 160 | Transferência de backups |
| Observability | 170 | Métricas, logs e traces |
| Workloads | Variáveis | Redes dos clientes |

### 6.5. Classificação dos componentes do ecossistema

| Componente | Tipo | Localização |
| --- | --- | --- |
| OpenVCP | Appliance | Independente |
| OpenVCP Backup | Appliance | Independente |
| OpenVCP Observability | Appliance | Independente |
| OpenCCP | Appliance | Independente |
| OpenVCP OS | Base compartilhada | Todos os appliances |
| OpenVCP Kernel | Kernel compartilhado | Todos os appliances |
| OpenVCP Compute Engine | Motor nativo | OpenVCP |
| OpenVCP SDS | Subsistema de storage | OpenVCP e Backup |
| OpenVCP SDN | Subsistema de rede | OpenVCP |
| OpenVCP Manager | Serviço | OpenVCP |
| OpenVCP Agent | Serviço | Nós de computação |
| OpenVCP Firewall | Módulo ou serviço | OpenVCP |
| OpenVCP IPAM | Módulo ou serviço | OpenVCP |
| OpenVCP HA | Módulo ou serviço | OpenVCP |
| OpenVCP Backup Engine | Serviço | Backup |
| OpenVCP Collector | Serviço | Observability e agentes locais |
| ovc | CLI | Todos os appliances |
| Terraform Provider | Integração | Estações externas |

### 6.6. Ordem de implantação e critérios de aceite

1. Inventariar discos e interfaces em modo de leitura, com dados do Linux. Identificar dispositivos do sistema e a rede de gestão antes de permitir mudanças.
2. Validar drivers locais, uso de espaço, Linux Bridge, VLAN, IPAM e firewall em ambiente isolado. Declarar somente capacidades verificadas.
3. Integrar Ceph e comprovar quorum, persistência de volumes de VM e LXC, snapshots e restauração. Exigir confirmação auditada antes de reutilizar discos ou remover OSDs.
4. Integrar Open vSwitch, OVN e Geneve. Testar isolamento entre tenants, continuidade da gestão, MTU e recuperação de falhas.
5. Validar a criação de uma máquina com pool e rede através de API, console e CLI. Cobrir RBAC, idempotência, tarefas, auditoria, métricas, falhas parciais e reversão.
6. Restaurar em domínio independente, correlacionar eventos no Observability e documentar limites de capacidade. Exigir quorum e fencing comprovados antes de anunciar alta disponibilidade.

## 7. Transição e distribuição

Remover Java e Incus por módulo após comprovar paridade com testes de contrato, regressão, migração e recuperação. Publicar instruções reproduzíveis, inventário de componentes, verificações de segurança e artefatos assinados.

## 8. OpenCCP — Open Cloud Computing Platform

**Planejado.** Quarto appliance independente do ecossistema, dedicado à camada de cloud, multi-tenancy e recursos: Cloud Computing, Multi-Tenancy e IaaS. O repositório é [OpenVCP/openccp](https://github.com/OpenVCP/openccp), inicializado com [README](https://github.com/OpenVCP/openccp/blob/main/README.md) e [ROADMAP próprios](https://github.com/OpenVCP/openccp/blob/main/ROADMAP.md). A implantação passa a prever quatro produtos independentes sobre OpenVCP OS e OpenVCP Kernel, com a mesma regra do ecossistema: Alpine Linux endurecido, `ovc` como CLI interna e VCPUI como interface de terminal.

Somente o OpenCCP expõe cloud e multi-tenancy. OpenVCP, OpenVCP Backup e OpenVCP Observability permanecem sem modelo de tenants. O OpenCCP não executa diretamente as máquinas virtuais dos clientes e não substitui a camada de computação: ele consome as APIs dos demais appliances por contrato definido com o Manager e o Engine, gerenciando a distribuição, a disponibilidade, a comercialização e o isolamento dos recursos, e oferece catálogo, quotas, recursos e self-service por tenant. A identificação usa `/etc/os-release` com `ID=openccp` e a CLI carrega apenas o perfil compatível, com recusa por padrão para perfis desconhecidos.

### 8.1. Escopo pretendido

As tabelas especificam o escopo pretendido. A disponibilidade depende de implementação, autorização e testes em cada perfil.

| Domínio | Responsabilidade |
| --- | --- |
| Tenants | Organizações, usuários, papéis e isolamento por tenant |
| Catálogo | Ofertas de máquina, contêiner, disco, rede e imagem por tenant |
| Quotas | Limites e reserva de CPU, memória, armazenamento e IPs por tenant |
| Recursos | Medição de uso, alocação e histórico por tenant |
| Self-service | Console, API e `ovc` consumindo o mesmo contrato |

### 8.2. Hierarquia de recursos

```text
Cloud Provider             (ovc provider)
 └─ Region                 (ovc region)
     └─ Availability Zone  (ovc zone)
         └─ Provider VDC   (ovc pvdc) — agrega recursos de múltiplos clusters compatíveis
             └─ Virtual Datacenter (ovc vdc) — pertence a uma organização (tenant)
```

A hierarquia representa o modelo lógico de alocação. Uma organização poderá possuir diversos VDCs. O OpenCCP descobre nos clusters cadastrados CPU, memória, armazenamento, redes, GPUs e capacidade de alta disponibilidade. Os 39 namespaces da OVC no OpenCCP (`ovc ccp`, `provider`, `org`, `pvdc`, `vdc`, `pool`, `quota`, `iam`, `role`, `policy`, `mc`, `ct`, `net`, `st`, `meter`, `billing`, `plan`, `task`, `ev`, `audit` e demais) ficam na raiz da CLI, no padrão do OpenVCP, sem duplicar comandos existentes.

### 8.3. Versões planejadas

| Versão | Nome | Escopo |
| --- | --- | --- |
| v0.1.0 | Cloud Foundation | Perfil OpenCCP, API, autenticação, clusters, organizações, PVDCs, VDCs e quotas |
| v0.2.0 | Cloud Compute | Provisionamento de VMs, agendamento, imagens e políticas de recursos |
| v0.3.0 | Cloud Networking | Redes isoladas, IPAM, Edge Gateway, firewall e NAT |
| v0.4.0 | Cloud Services | Catálogos, backup, observabilidade e políticas de proteção |
| v0.5.0 | Cloud Commerce | Metering, planos comerciais e faturamento |
| v1.0.0 | Enterprise Cloud | Alta disponibilidade, federação, DR e validação de segurança e isolamento |

Os dez papéis de RBAC com escopo de tenant (SUPER_ADMIN até READ_ONLY), os contratos de comando e os critérios de aceite detalhados estão no [ROADMAP do OpenCCP](https://github.com/OpenVCP/openccp/blob/main/ROADMAP.md).

### 8.4. Marcos

- [ ] Congelar o contrato de integração com o OpenVCP antes de expor qualquer recurso de tenant.
- [ ] Modelo de tenants com autenticação, papéis e isolamento comprovado entre dois tenants.
- [ ] Catálogo IaaS: criar, listar e remover máquinas, contêineres, discos e redes de um tenant sobre computação OpenVCP real.
- [ ] Quotas por tenant com recusa auditada ao exceder o limite.
- [ ] Perfil `openccp` na CLI `ovc` e na VCPUI, negando por padrão comandos fora do perfil.

### 8.5. Critérios de aceite

- [ ] Dois tenants criam e isolam cargas sem sobreposição visível ou de recursos.
- [ ] Revogação de acesso e esgotamento de quota impedem novas operações sem afetar as existentes.
- [ ] Toda operação autorizada deixa registro auditável e a repetição da mesma solicitação não duplica recursos.
- [ ] A indisponibilidade de um nó de computação não vaza estado nem capacidade entre tenants.

Os marcos indicam ordem de entrega. A integração de segurança, telemetria e automação acompanha cada etapa. Uma caixa marcada registra apenas o cenário testado.
