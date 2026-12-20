![OpenVCP — Open Virtual Compute Platform, feito no Brasil](https://raw.githubusercontent.com/OpenVCP/.github/main/profile/assets/openvcp.svg)

# Virtualização brasileira para quem opera a própria infraestrutura

**Nossa ambição é construir o primeiro virtualizador 100% brasileiro.** Para nós, isso significa desenvolver no Brasil a arquitetura, o código de gestão e a experiência de operação. A base é o ecossistema internacional de software livre, a começar pelo Linux.

Criado por [Ranlens Denck](https://github.com/rsdenck), o OpenVCP reúne máquinas virtuais e contêineres de sistema em uma plataforma pensada para rodar no seu próprio servidor. Queremos que você consiga instalar um único appliance, operar pelo terminal ou pela interface web e adicionar novos servidores à medida que a infraestrutura crescer.

## Um projeto, quatro frentes

| Projeto | O que estamos construindo |
| --- | --- |
| **Openvcp** | Appliance baseado em Alpine Linux, com painel web, plano de controle em Go e motor de virtualização em Rust. |
| **`ovc`** | CLI nativa do Openvcp. O comando `ovc health` consulta a saúde do serviço. |
| **OpenVCP Provider** | Integração com Terraform para definir infraestrutura em código. Em fase inicial. |
| **OpenVCP Backup** | Plataforma de proteção de dados para planejar cópias e recuperar cargas de trabalho. Em desenvolvimento. |

## Do primeiro boot ao primeiro cluster

O primeiro marco é operar um servidor independente, com métricas reais e ações auditáveis. Depois, queremos que a mesma experiência acompanhe a expansão para vários nós, com comunicação autenticada e distribuição de cargas.

**Em desenvolvimento** · Os repositórios de implementação ainda são privados. Acompanhe esta organização para saber quando o código e as imagens de instalação estiverem disponíveis publicamente.
