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
- [ ] Gerar identidade e credenciais na primeira inicialização. Iniciar serviços via OpenRC e aplicar migrações preservando os dados.
- [ ] Reiniciar o servidor e conferir inventário, discos, configuração de rede, permissões e histórico de operações.
- [ ] Validar atualização assinada e recuperação da versão anterior em ambiente de teste.

## 2. Administração e automação

Entregar paridade entre console, API e CLI nas operações essenciais. Manter a CLI exclusivamente nos appliances OpenVCP e OpenVCP Backup, com comandos específicos para cada produto e testar o provedor Terraform com criação, leitura, atualização e remoção em laboratório. A etapa termina quando uma operação autorizada deixa registro auditável e a repetição da mesma solicitação não duplica recursos.

## 3. Cluster de computação

Registrar dois nós em um Manager com certificados individuais. Testar heartbeat, seleção por capacidade, manutenção, perda de conectividade e reconciliação após retorno. A console deve exibir os três servidores com dados reais. Essa topologia mantém um ponto único de falha no Manager.

## 4. OpenVCP Backup

Entregar um appliance independente para cópias locais e em armazenamento compatível com S3. Validar retenção, deduplicação e restauração em outro nó. Medir o tempo de recuperação e conferir a integridade dos dados restaurados em um exercício documentado.

## 5. OpenVCP Observability

Coletar telemetria via OpenTelemetry e integrar VictoriaMetrics, Loki, Tempo e Grafana. Simular uma indisponibilidade controlada e verificar se o operador consegue correlacionar alerta, métricas, logs e traces da mesma operação.

## 6. Transição e distribuição

Remover Java e Incus por módulo após comprovar paridade com testes de contrato, regressão, migração e recuperação. Publicar instruções reproduzíveis, inventário de componentes, verificações de segurança e artefatos assinados.

Os marcos indicam ordem de entrega. A integração de segurança, telemetria e automação acompanha cada etapa. Uma caixa marcada registra apenas o cenário testado.
