# Dia 08 — Instalação e configuração do Linux

## Objetivo

Criar meu próprio ambiente virtual de estudos para realizar os próximos laboratórios de cibersegurança.

## Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| VirtualBox | Criar a máquina virtual |
| Ubuntu Server | Sistema operacional do laboratório |
| OpenSSH | Disponibilizar acesso remoto |
| PuTTY | Conectar ao Linux via SSH |

## Configuração da máquina virtual

| Recurso | Configuração |
|---|---|
| Memória RAM | 4 GB |
| Processadores virtuais | 2 |
| Armazenamento | 30 GB |
| Rede | NAT |

## Comandos utilizados

| Comando | Função |
|---|---|
| `ip a` | Consultar endereços IP |
| `sudo apt update` | Atualizar a lista de pacotes |
| `sudo apt install openssh-server -y` | Instalar o servidor SSH |
| `sudo systemctl start ssh` | Iniciar o serviço SSH |
| `sudo systemctl enable --now ssh` | Habilitar e iniciar o serviço |
| `sudo ss -lntp` | Verificar portas TCP em escuta |
| `ssh -4 localhost` | Testar a conexão SSH local |
| `exit` | Encerrar a sessão |

## Configuração SSH

| Parâmetro | Configuração |
|---|---|
| Endereço do hospedeiro | 127.0.0.1 |
| Porta do hospedeiro | 2222 |
| Porta da máquina virtual | 22 |
| Protocolo | TCP |

## Dificuldades encontradas

Após a instalação, tive dificuldades com a inicialização da máquina virtual e posteriormente com a conexão SSH.

Verifiquei a ordem de inicialização, o funcionamento do serviço SSH e o redirecionamento de portas no VirtualBox.

Após os ajustes, consegui acessar o Ubuntu pelo PuTTY.

## O que aprendi

Aprendi a configurar uma máquina virtual Linux e estabelecer uma conexão remota utilizando SSH.

Esse ambiente passou a ser utilizado nos meus laboratórios de terminal Linux, análise de logs e gerenciamento de usuários.

## Estudos complementares

Curso Santander Cibersegurança: do Zero à Prática, com conteúdos introdutórios de Linux e máquinas virtuais.

## Evidências

Capturas da máquina virtual e da conexão SSH serão adicionadas posteriormente.
