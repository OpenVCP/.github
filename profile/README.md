![OpenVCP — Open Virtual Compute Platform, feito no Brasil](https://raw.githubusercontent.com/OpenVCP/.github/main/profile/assets/openvcp.png)

# Virtualização brasileira para quem opera a própria infraestrutura

**Nossa ambição é construir o primeiro virtualizador 100% brasileiro.** Para nós, isso significa desenvolver no Brasil a arquitetura, o código de gestão e a experiência de operação. A base é o ecossistema internacional de software livre, a começar pelo Linux.

Criado por [Ranlens Denck](https://github.com/rsdenck), o OpenVCP reúne máquinas virtuais e contêineres de sistema em uma plataforma pensada para rodar no seu próprio servidor. Queremos que você consiga instalar um único appliance, operar pelo terminal ou pela interface web e adicionar novos servidores à medida que a infraestrutura crescer.

## Arquitetura da plataforma

![Arquitetura proposta do OpenVCP. Console, CLI e Terraform acessam o plano de controle, que coordena os nós de computação e integra backup e observabilidade.](https://raw.githubusercontent.com/OpenVCP/.github/main/profile/assets/arq-openvcp.png)

[Ver diagrama em tamanho original](https://raw.githubusercontent.com/OpenVCP/.github/main/profile/assets/arq-openvcp.png) · [Consultar o roadmap](https://github.com/OpenVCP/.github/blob/main/ROADMAP.md)

O diagrama mostra a arquitetura planejada. No modo independente, o mesmo servidor reúne a gestão e a execução das cargas. No cluster, o Manager se comunica com os nós de computação por gRPC com autenticação mútua. A console web, a CLI e o provedor Terraform oferecem formas de administrar a mesma infraestrutura.

## Quatro appliances sobre o OpenVCP OS

| Produto | Objetivo |
| --- | --- |
| **OpenVCP** | Operar máquinas virtuais, contêineres de sistema, redes e armazenamento em um appliance Alpine Linux. |
| **OpenVCP Backup** | Proteger e restaurar cargas em um appliance independente, com políticas definidas no Manager. |
| **OpenVCP Observability** | Reunir métricas, logs, traces e alertas do Manager e dos nós em um appliance dedicado. |
| **OpenCCP** | Oferecer cloud, multi-tenancy e recursos (IaaS) como appliance dedicado, consumindo a computação do OpenVCP. |

A **ovc** é a CLI interna do OpenVCP e do OpenVCP Backup. O perfil Observability, o [OpenCCP](https://github.com/OpenVCP/openccp) e a interface de terminal VCPUI estão no roadmap. O provedor Terraform opera em estações externas.

### Infraestrutura hiperconvergente

A [arquitetura HCI planejada](https://github.com/OpenVCP/.github/blob/main/ROADMAP.md#6-openvcp-hci--infraestrutura-hiperconvergente) integra armazenamento distribuído (SDS) e redes definidas por software (SDN) ao OpenVCP. A camada de armazenamento também servirá ao Backup, com domínio de recuperação independente. O plano começa pela descoberta de discos e interfaces locais e avança para Ceph e redes distribuídas com Open vSwitch e OVN.

## Primeiro marco

Estamos validando o **appliance OpenVCP em um único servidor**. O appliance já inicia em memória com o kernel 6.18.68-openvcp com aceleração KVM confirmada no servidor de laboratório. Também validamos o boot de uma segunda instância dentro do appliance e a execução de um contêiner LXC não privilegiado. O instalador de laboratório gera uma imagem UEFI persistente. Validamos dois boots com a mesma conta administrativa e identidade do nó. A integração das operações de carga ao plano de controle segue em desenvolvimento.
