![OpenVCP: Open Virtual Compute Platform, feito no Brasil](https://raw.githubusercontent.com/OpenVCP/.github/main/profile/assets/openvcp.png)

# OpenVCP

## Virtualização brasileira para quem opera a própria infraestrutura

O OpenVCP é um projeto brasileiro de infraestrutura aberta para virtualização e operação de workloads em servidores próprios. A meta é construir uma plataforma independente para máquinas virtuais e contêineres de sistema, com um sistema operacional appliance baseado em Alpine Linux.

Criado por [Ranlens Denck](https://github.com/rsdenck), o projeto está em desenvolvimento. Esta página distingue o que já existe no código do que continua sendo objetivo de roadmap. Os nomes de componentes e funcionalidades planejadas não significam que estejam prontos para produção.

## Ecossistema

| Projeto | Responsabilidade | Repositório |
| --- | --- | --- |
| **OpenVCP** | Appliance de computação, máquinas virtuais, contêineres de sistema, armazenamento e rede para workloads. | [OpenVCP/openvcp](https://github.com/OpenVCP/openvcp) |
| **OVC** | CLI administrativa nativa compartilhada pelos appliances OpenVCP. | [OpenVCP/ovc](https://github.com/OpenVCP/ovc) |
| **OVSH** | Shell administrativo e experiência de terminal em Rust para os appliances. | [OpenVCP/ovsh](https://github.com/OpenVCP/ovsh) |
| **OpenVNP** | Appliance planejado para SDN, conectividade e políticas de rede. | [OpenVCP/openvnp](https://github.com/OpenVCP/openvnp) |
| **OpenCCP** | Appliance planejado para cloud, multi-tenancy e virtual datacenters. | [OpenVCP/openccp](https://github.com/OpenVCP/openccp) |
| **OpenDPP** | Plataforma planejada de proteção de dados, backup e disaster recovery. | [OpenVCP/opendpp](https://github.com/OpenVCP/opendpp) |
| **Terraform Provider** | Integração de infraestrutura como código para OpenVCP. | [OpenVCP/provider-openvcp](https://github.com/OpenVCP/provider-openvcp) |
| **OpenVCP Crypto** | Componentes criptográficos e contratos de segurança do ecossistema. | [OpenVCP/openvcp-crypto](https://github.com/OpenVCP/openvcp-crypto) |

Os appliances têm como direção arquitetural Alpine Linux, OpenRC e OVC. Cada repositório mantém seu próprio escopo, ciclo de desenvolvimento e critérios de prontidão. O OpenVCP deverá operar como nó independente; OpenDPP, OpenVNP e OpenCCP serão produtos separados que poderão integrar-se por contratos documentados.

## Arquitetura

![Arquitetura proposta do OpenVCP. A console, a CLI e as integrações de automação acessam os serviços de gestão, que coordenam os nós e os serviços do ecossistema.](https://raw.githubusercontent.com/OpenVCP/.github/main/profile/assets/arq-openvcp.png)

[Abrir o diagrama em tamanho original](https://raw.githubusercontent.com/OpenVCP/.github/main/profile/assets/arq-openvcp.png) · [Consultar o roadmap da organização](https://github.com/OpenVCP/.github/blob/main/ROADMAP.md)

O diagrama representa a direção arquitetural. A arquitetura final, a disponibilidade de cada integração e o nível de suporte devem ser conferidos nos repositórios e na documentação de cada componente. Não há promessa de alta disponibilidade ou failover automático sem testes de cluster que comprovem esses comportamentos.

## OpenVCP OS

O OpenVCP OS está sendo desenvolvido como appliance baseado em Alpine Linux para arquitetura x86_64. A distribuição pretende reunir kernel, serviços OpenRC, OVC, OVSH, interface web e os componentes de computação necessários.

O trabalho inclui boot UEFI, ambiente gráfico de instalação, configuração de rede e armazenamento, bootstrap seguro e geração de imagens para laboratório. A instalação persistente, suporte amplo a hardware, recuperação, atualização e experiência gráfica ainda precisam de homologação reproduzível antes de serem anunciados como prontos.

Uma imagem gerada ou um boot até o GRUB, isoladamente, não comprova a instalação funcional. O critério esperado é instalar em disco vazio, reiniciar sem mídia de instalação, preservar a configuração e validar os serviços e a recuperação.

## Tecnologias e direção de desenvolvimento

| Área | Direção |
| --- | --- |
| Sistema operacional | Alpine Linux, musl, APK e OpenRC |
| Control plane | Go |
| Engine de computação | Rust |
| Interface web | React e TypeScript |
| Shell do appliance | OVSH em Rust |
| CLI administrativa | OVC |
| Máquinas virtuais | KVM e QEMU |
| Contêineres de sistema | liblxc e recursos do kernel Linux |
| Persistência | PostgreSQL |
| Interfaces | REST/OpenAPI e gRPC/Protocol Buffers, conforme os contratos implementados |

Esta é a direção técnica do ecossistema. Consulte cada repositório para identificar a implementação e a compatibilidade realmente disponíveis em cada revisão.

## Princípios

- Código aberto e desenvolvimento público.
- Operação local e controle dos próprios dados.
- Segurança por padrão, privilégio mínimo e auditoria.
- APIs documentadas e compatibilidade tratada explicitamente.
- Dados de infraestrutura reais nas interfaces de produção.
- Recursos anunciados somente quando implementados e testados.
- Componentes modulares antes de criar serviços distribuídos sem necessidade comprovada.
- Compatibilidade com Alpine Linux e musl considerada desde o desenvolvimento.

## Como acompanhar e contribuir

1. Leia o README, o roadmap e as instruções de contribuição do repositório escolhido.
2. Confira issues, pull requests e workflows antes de iniciar uma alteração.
3. Reproduza os testes documentados no ambiente indicado pelo projeto.
4. Descreva limitações, logs e passos de reprodução junto com a contribuição.
5. Não inclua segredos, chaves privadas, tokens ou dados de infraestrutura nos commits.

Comece pelo [repositório OpenVCP](https://github.com/OpenVCP/openvcp), consulte os [repositórios da organização](https://github.com/orgs/OpenVCP/repositories) ou veja o [roadmap institucional](https://github.com/OpenVCP/.github/blob/main/ROADMAP.md).

## Identidade

OpenVCP significa **Open Virtual Compute Platform**. O projeto é criado no Brasil e se apoia em software livre mantido por comunidades internacionais. A expressão “feito no Brasil” identifica a origem e a iniciativa do projeto, sem sugerir que todas as dependências tenham origem brasileira.

**OpenVCP: infraestrutura aberta, feita no Brasil.**
