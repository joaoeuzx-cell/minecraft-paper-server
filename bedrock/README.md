# Servidor Minecraft Bedrock

Configuração separada do servidor Paper (Java) deste repositório. O servidor Bedrock usa seu próprio mundo e não altera o servidor Paper.

## Antes de começar

Você precisa de uma máquina ou hospedagem com Docker e Docker Compose, conexão de rede e suporte a Linux x86-64. Este repositório apenas guarda a configuração; o GitHub não mantém o servidor ligado. O mundo fica em um volume Docker chamado `bedrock_data`: faça backups desse volume e não o apague ao atualizar ou reinstalar.

Leia os [termos da Minecraft](https://www.minecraft.net/eula). O servidor não iniciará enquanto você não aceitar os termos por conta própria. Depois de copiar `.env.example` para `.env`, defina `EULA=TRUE` nesse arquivo se concordar.

## Iniciar

1. Na pasta `bedrock`, copie `.env.example` para `.env`.
2. No `.env`, escolha o nome do servidor. Para jogar na rede local, coloque em `SERVER_ADDRESS` o IP local da máquina que roda o servidor. Para acesso pela internet, mantenha `<public_ip>` ou informe o IP público acessível da máquina.
3. Se concordar com os termos, altere `EULA` para `TRUE`.
4. Inicie com `docker compose up -d` e acompanhe com `docker compose logs -f`.
5. Para parar com segurança, use `docker compose stop`.

Os comandos acima são executados na pasta `bedrock` da máquina que hospeda o servidor. Na primeira execução a imagem baixa o servidor oficial, então pode demorar. A imagem busca a versão mais recente ao iniciar; confirme que seus jogadores usam uma versão compatível. Atualizações podem alterar o mundo: faça backup antes.

## Conexão

No Minecraft Bedrock, adicione um servidor usando o IP da máquina na rede local ou seu IP público para amigos na internet, com porta **19132**. Conforme a rede e a versão do jogo, alguns consoles não permitem adicionar servidores externos diretamente.

Para acesso externo, a hospedagem ou o roteador/firewall precisa permitir **TCP 19132** e **UDP 19140–19155** e encaminhá-los à máquina do servidor. Pode ser necessário configurar IP público, encaminhamento de portas e um domínio ou IP fixo. Algumas redes, CGNAT e hospedagens não permitem isso. Não publique portas nem compartilhe o endereço sem considerar a segurança da rede. A configuração usa o transporte NetherNet das versões recentes; confira a [documentação da imagem](https://github.com/itzg/docker-minecraft-bedrock-server#quickstart) se precisar de outro transporte ou configuração de rede.

Se o servidor não iniciar, confira o aceite dos termos, a arquitetura da máquina e os logs. Este projeto prepara a configuração, mas não garante hospedagem nem que o servidor esteja ativo.
