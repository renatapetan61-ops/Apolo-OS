# PRD.md — Apolo OS

**Versão:** 2.0
**Data:** 2026-11-28
**Status:** Fase 1 concluída; Fase 2 iniciada com arquivos executáveis iniciais.
**Responsável pela execução:** Agente autônomo de terminal (Claude Code ou equivalente).

## 1. Visão do produto

**Apolo OS** é um sistema operacional Linux construído a partir do manual oficial **Linux From Scratch (LFS)**, destinado a programadores de todos os níveis — júnior, pleno e sênior.

O objetivo do Apolo OS é oferecer um sistema leve, auditável, reprodutível e completo para desenvolvimento de software, com:

- Kernel Linux compilado a partir do código-fonte, seguindo o manual LFS.
- Sistema base compilado peça por peça, conforme o livro LFS.
- Ferramentas complementares instaladas conforme o manual **Beyond Linux From Scratch (BLFS)**.
- Desktop gráfico moderno baseado em **KDE Plasma**.
- Terminal nativo próprio, **Apolo Terminal**, construído com tecnologias utilizadas em terminais Linux reais.
- Shell padrão **Bash**, o mesmo shell padrão do Ubuntu LTS.
- Docker Engine real, Docker Compose v2 real, Node.js LTS real e um ecossistema amplo de ferramentas CLI.
- Multiusuário Linux real, com `useradd`, `passwd`, `su`, `sudo`, `/home/<usuario>`, permissões POSIX e grupo `docker`.
- Aplicativos gratuitos pré-instalados ou facilmente instaláveis, incluindo VS Code, Firefox e Steam.

**O Apolo OS deve ser construído usando o Livro LFS como fonte primária de instruções.** O agente autônomo deve baixar, ler, seguir e validar as etapas do livro LFS antes de criar qualquer script de build.

A versão de referência obrigatória é **Linux From Scratch 13.1-systemd**, publicada em 1º de setembro de 2026.

## 2. Fontes obrigatórias

O agente deve usar exclusivamente estas fontes como referência técnica primária:

| Fonte | Uso obrigatório |
|---|---|
| **LFS 13.1-systemd** | Construção do toolchain temporário, kernel Linux, glibc, GCC, Binutils, systemd, Bash, coreutils e sistema base |
| **BLFS** | Instalação de componentes adicionais: desktop, rede, gráficos, áudio, navegadores, ferramentas de desenvolvimento e aplicações |
| Sites oficiais dos projetos | Docker, Node.js, KDE, Mozilla Firefox, Microsoft VS Code, Valve Steam e demais dependências |
| Repositórios oficiais | Código-fonte, assinaturas, checksums e patches |
| Logs reais | Diagnóstico, correção de falhas e evidência de execução |

Links obrigatórios:

- Livro LFS online: https://www.linuxfromscratch.org/lfs/view/stable-systemd/
- Download do livro LFS: https://www.linuxfromscratch.org/lfs/download.html
- Livro LFS 13.1-systemd em PDF: https://www.linuxfromscratch.org/lfs/downloads/stable-systemd/LFS-SYSD-BOOK-13.1.pdf
- Beyond Linux From Scratch: https://linuxfromscratch.org/blfs/view/stable/index.html
- Docker Engine: https://docs.docker.com/engine/install/
- Node.js: https://nodejs.org/
- KDE Plasma: https://kde.org/plasma-desktop/

O LFS é o livro que orienta a construção de um sistema Linux completo a partir do código-fonte; a edição estável systemd atual é a 13.1-systemd. O BLFS complementa o LFS com instruções para instalar software adicional após o sistema base.

## 3. Regra fundamental de construção

**O Apolo OS não pode ser criado como uma cópia do Ubuntu, Debian, Alpine, Arch ou qualquer outra distribuição pronta.**

O sistema deve ser construído seguindo o fluxo do livro LFS:

1. Preparar o host de build.
2. Criar partição, sistema de arquivos e ponto de montagem.
3. Baixar e verificar todas as fontes.
4. Construir o toolchain temporário.
5. Construir o sistema base temporário.
6. Preparar o sistema final.
7. Construir e instalar o kernel Linux.
8. Instalar glibc, GCC, Binutils, Bash, Coreutils, systemd e demais pacotes base.
9. Configurar boot, initramfs, fstab, usuários, rede e serviços.
10. Usar BLFS para instalar desktop, Docker, Node.js e aplicações.
11. Validar todo o sistema com comandos reais.

O agente deve seguir a ordem, versões, patches, flags de compilação, testes e verificações do livro LFS. Se houver divergência entre um script deste PRD e o livro LFS, **o livro LFS prevalece**.

## 4. Requisitos funcionais

### RF-01 — Sistema Linux real construído com LFS

O Apolo OS deve ser um sistema Linux real, inicializável e funcional, construído a partir do código-fonte conforme o manual LFS.

Requisitos:

- Kernel Linux compilado a partir do código-fonte oficial.
- glibc, GCC, Binutils, Make, Bash, Coreutils, systemd, util-linux, e2fsprogs e demais pacotes base compilados e instalados.
- Sistema de arquivos raiz real, com `/bin`, `/etc`, `/home`, `/lib`, `/proc`, `/sys`, `/dev`, `/run`, `/tmp` e `/var`.
- Boot real via GRUB, UEFI ou BIOS.
- Init real via systemd.
- Suporte a syscalls, namespaces, cgroups v2, overlayfs, rede e dispositivos reais.
- Nenhum uso de rootfs pronto de outra distribuição como base final do Apolo OS.

### RF-02 — Terminal Linux real

O **Apolo Terminal** deve executar comandos em um shell Linux real, com acesso direto ao sistema de arquivos, processos, rede, usuários, permissões, syscalls e dispositivos permitidos pelo sistema.

Requisitos:

- PTY real (`/dev/pts/*`), não pseudo-terminal simulado.
- Shell padrão: `bash`.
- Suporte a múltiplas abas.
- Sessões persistentes via `tmux`.
- Execução de comandos como usuário comum ou root, mediante `sudo`.
- Suporte a UTF-8, cores ANSI, scrollback, copiar/colar, busca e redimensionamento.
- Integração com `apoloctl`, a CLI de administração do Apolo OS.

### RF-03 — Docker real

O Apolo OS deve iniciar e operar o daemon `dockerd` real.

Requisitos:

- Docker Engine oficial instalado a partir dos pacotes ou fontes oficiais.
- Docker Compose v2 instalado como plugin `docker-compose-plugin`.
- `docker run`, `docker build`, `docker compose up`, volumes, redes, bind mounts e imagens OCI funcionando.
- Usuários do grupo `docker` podem executar Docker sem `sudo`.
- O daemon deve iniciar automaticamente pelo systemd.
- O sistema deve validar `overlay2`, `cgroup v2`, `br_netfilter`, `ip_forward` e permissões de `/var/run/docker.sock`.

### RF-04 — Node.js LTS real

O Apolo OS deve incluir Node.js LTS funcional, com `node`, `npm`, `npx` e `corepack`.

A versão LTS de referência é **Node.js 26.13.1 “Lithium”**, que é a última LTS listada pelo projeto Node.js.

Requisitos:

- Instalação a partir dos binários oficiais do Node.js.
- Compatibilidade com aplicações Node reais, Express, Fastify, NestJS, Vite, Next.js, TypeScript, ESLint e testes.
- `npm`, `npx` e `corepack` disponíveis no `PATH`.
- Diretório global de pacotes configurado para não exigir `sudo` em instalações de usuário.

### RF-05 — Ecossistema CLI

O Apolo OS deve fornecer acesso a mais de 10.000 ferramentas CLI reais.

Como o Apolo OS é construído via LFS, o gerenciador de pacotes padrão será **APT**, instalado e configurado sobre o sistema base LFS, com repositórios oficiais do Ubuntu. Isso fornece acesso amplo a ferramentas CLI sem transformar o Apolo OS em uma distribuição derivada pronta.

Alternativamente, o agente pode implementar um gerenciador próprio, `apolopkg`, desde que ele:

- Baixe fontes oficiais.
- Verifique checksums e assinaturas.
- Compile e instale pacotes.
- Registre arquivos instalados.
- Permita atualização e remoção.
- Ofereça repositórios oficiais ativos.

Pacotes mínimos obrigatórios:

- Desenvolvimento: `git`, `curl`, `wget`, `jq`, `vim`, `neovim`, `tmux`, `python3`, `python3-pip`, `gcc`, `g++`, `make`, `cmake`, `build-essential`, `ripgrep`, `fd-find`, `fzf`.
- Sistema: `htop`, `btop`, `ncdu`, `tree`, `unzip`, `zip`, `tar`, `rsync`, `openssh-client`, `ca-certificates`, `gnupg`.
- Mídia: `ffmpeg`.
- Containers: Docker Engine, Docker Compose, Buildx.
- Desktop: KDE Plasma, Firefox, VS Code e Steam.

### RF-06 — Multiusuário real

O sistema deve suportar criação e administração de usuários Linux reais.

Requisitos:

- `useradd`, `adduser`, `passwd`, `su`, `sudo`, `usermod`, `groupadd` e `id` funcionais.
- Cada usuário criado deve receber:
  - UID e GID reais.
  - Diretório `/home/<usuario>`.
  - Shell Bash.
  - Grupo primário próprio.
  - Inclusão opcional no grupo `docker`.
  - Permissões POSIX corretas.
- `sudo` deve exigir senha do próprio usuário.
- O usuário administrador inicial não deve executar aplicações gráficas ou Docker como root por padrão.

### RF-07 — Desktop KDE Plasma

O Apolo OS deve utilizar o KDE Plasma mais recente compatível com a base LFS/BLFS.

A versão de referência é **KDE Plasma 6.8**, lançada em outubro de 2026; a correção mais recente listada é a 6.8.3, de novembro de 2026.

Requisitos:

- Sessão gráfica Wayland como padrão.
- Fallback X11 disponível para compatibilidade.
- KDE Plasma como ambiente desktop padrão.
- Firefox como navegador padrão.
- VS Code como editor de código padrão.
- Steam instalável ou pré-instalado, respeitando requisitos de driver e aceleração gráfica.
- Tema visual Apolo, com ícones, wallpaper, esquema de cores e configuração do Plasma.

### RF-08 — Apolo Terminal

O Apolo Terminal deve ser um aplicativo de terminal nativo, não um emulador web isolado.

Arquitetura recomendada:

- Front-end: Qt 6 / QML ou GTK 4.
- Backend: C++ com Qt, ou Rust com GTK 4.
- Emulação de terminal: libvterm, VTE ou equivalente.
- PTY: API POSIX real (`forkpty`, `openpty`, `ioctl`, `epoll`).
- Persistência: `tmux` como camada de sessões.
- Integração: `apoloctl`.

A implementação inicial pode usar **Qt 6 + QML + libvterm**, pois é uma stack madura, nativa e adequada ao ecossistema KDE.

## 5. Requisitos não funcionais

| Requisito | Meta |
|---|---|
| Construção | Todo o sistema base deve ser compilado conforme LFS |
| Boot | Inicialização funcional em hardware x86_64 e VM |
| Segurança | Usuário comum por padrão; `sudo` obrigatório para ações privilegiadas |
| Reprodutibilidade | Todo o sistema deve ser reconstruído por scripts versionados |
| Idempotência | Scripts podem ser executados novamente sem corromper o sistema |
| Observabilidade | Logs de build, validação e falhas persistidos em `/docs` |
| Portabilidade | Build inicial para `x86_64`; `aarch64` como extensão futura |
| Licenciamento | Componentes devem manter suas licenças originais |
| Offline | Instalador pode operar com cache local de fontes e pacotes |
| Atualização | APT, Flatpak e Docker seguem canais estáveis |

## 6. Arquitetura técnica

### 6.1 Visão geral

```text
+------------------------------------------------------------+
|                      Apolo OS Host                         |
|                                                            |
|  Linux Kernel compilado via LFS + systemd + udev           |
|  cgroups v2 + namespaces + overlayfs + iptables/nftables   |
|                                                            |
|  +------------------+     +------------------------------+ |
|  | KDE Plasma 6.8   |     | Apolo Terminal (Qt 6/QML)    | |
|  | Wayland Session  |<--->| PTY real + Bash + tmux       | |
|  +------------------+     +------------------------------+ |
|          |                          |                      |
|          v                          v                      |
|  +------------------+     +------------------------------+ |
|  | Firefox / VS Code|     | apoloctl (Go ou Python)      | |
|  | Steam            |     | usuários, docker, diagnósticos| |
|  +------------------+     +------------------------------+ |
|                                                            |
|  Docker Engine (dockerd) + containerd + runc + BuildKit    |
|  Docker Compose v2                                         |
|                                                            |
|  Node.js 26 LTS + npm + npx + corepack                     |
|  APT + Ubuntu repositories + Flatpak                       |
+------------------------------------------------------------+
```

### 6.2 Camadas do sistema

| Camada | Tecnologia | Origem |
|---|---|---|
| Kernel | Linux kernel compilado do código-fonte | LFS |
| Init | systemd | LFS |
| Biblioteca C | glibc | LFS |
| Compilador | GCC | LFS |
| Linker | Binutils | LFS |
| Shell | Bash | LFS |
| Sistema base | Coreutils, util-linux, e2fsprogs, systemd | LFS |
| Desktop | KDE Plasma 6.8 | BLFS + KDE |
| Terminal | Apolo Terminal | Projeto Apolo OS |
| Containers | Docker Engine + containerd + runc | Docker oficial |
| Orquestração local | Docker Compose v2 | Docker oficial |
| Runtime JavaScript | Node.js 26 LTS | Node.js oficial |
| Pacotes | APT + Flatpak | Ubuntu + Flathub |
| Administração | `apoloctl` | Projeto Apolo OS |

### 6.3 Kernel e pré-requisitos do Docker

O kernel do Apolo OS deve ser configurado durante a etapa de compilação do LFS para incluir suporte nativo aos recursos exigidos pelo Docker.

Configurações mínimas do kernel:

```text
CONFIG_NAMESPACES=y
CONFIG_NET_NS=y
CONFIG_PID_NS=y
CONFIG_IPC_NS=y
CONFIG_UTS_NS=y
CONFIG_USER_NS=y
CONFIG_CGROUPS=y
CONFIG_CGROUP_SCHED=y
CONFIG_CGROUP_PIDS=y
CONFIG_CGROUP_DEVICE=y
CONFIG_CGROUP_CPUACCT=y
CONFIG_MEMCG=y
CONFIG_BLK_CGROUP=y
CONFIG_OVERLAY_FS=y
CONFIG_BRIDGE=y
CONFIG_BRIDGE_NETFILTER=y
CONFIG_NETFILTER=y
CONFIG_NETFILTER_ADVANCED=y
CONFIG_NF_CONNTRACK=y
CONFIG_NF_NAT=y
CONFIG_IP_NF_FILTER=y
CONFIG_IP_NF_NAT=y
CONFIG_IP_NF_MANGLE=y
CONFIG_VETH=y
CONFIG_VXLAN=y
CONFIG_BPF_SYSCALL=y
```

O provisionamento deve garantir:

```bash
# cgroups v2 unificado
mount | grep cgroup2

# overlayfs disponível
modprobe overlay

# módulos de rede exigidos por redes bridge Docker
modprobe br_netfilter
modprobe bridge
modprobe overlay

# encaminhamento IPv4
sysctl -w net.ipv4.ip_forward=1

# regras necessárias para redes Docker
sysctl -w net.bridge.bridge-nf-call-iptables=1
sysctl -w net.bridge.bridge-nf-call-ip6tables=1
```

Persistência em `/etc/sysctl.d/99-apolo-docker.conf`:

```ini
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
```

Persistência de módulos em `/etc/modules-load.d/apolo-docker.conf`:

```ini
overlay
br_netfilter
bridge
```

Importante: o Docker utiliza `overlay2` como storage driver quando o kernel oferece overlayfs; `cgroups v2` é o modo unificado moderno; e `br_netfilter` permite que tráfego de pontes seja processado por iptables/nftables.

### 6.4 Segurança e permissões

Modelo de segurança:

- O primeiro usuário é membro de `sudo` e `docker`.
- O Docker é administrado pelo daemon `dockerd`, executado como root via systemd.
- Usuários no grupo `docker` acessam o socket `/var/run/docker.sock`.
- Aplicações gráficas rodam como usuário comum.
- `root` não deve ser usado para desenvolvimento cotidiano.
- `sudo` permanece habilitado para administração.
- UFW pode ser habilitado opcionalmente, sem bloquear o Docker por padrão.

Aviso técnico: membresia no grupo `docker` concede controle equivalente a root no host. Isso é comportamento padrão do Docker e deve ser documentado ao usuário.

## 7. Estrutura do repositório

```text
apolo-os/
├── PRD.md
├── README.md
├── LICENSE
├── docs/
│   ├── STATUS.md
│   ├── ERROS.md
│   ├── dashboard.html
│   ├── lfs/
│   │   ├── LFS-SYSD-BOOK-13.1.pdf
│   │   ├── lfs-progress.md
│   │   └── sources-manifest.sha256
│   └── validation/
│       └── validate-apolo.sh
├── build/
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── scripts/
│   │   ├── 00-bootstrap.sh
│   │   ├── 01-download-lfs-sources.sh
│   │   ├── 02-prepare-host.sh
│   │   ├── 03-create-partitions.sh
│   │   ├── 04-build-temporary-toolchain.sh
│   │   ├── 05-build-temporary-system.sh
│   │   ├── 06-prepare-final-system.sh
│   │   ├── 07-build-final-system.sh
│   │   ├── 08-build-kernel.sh
│   │   ├── 09-configure-boot.sh
│   │   ├── 10-install-blfs-desktop.sh
│   │   ├── 11-install-docker.sh
│   │   ├── 12-install-nodejs.sh
│   │   ├── 13-install-cli-tools.sh
│   │   ├── 14-create-users.sh
│   │   ├── 15-build-apolo-terminal.sh
│   │   └── 16-create-iso.sh
│   └── config/
│       ├── apolo-release.conf
│       ├── kernel-apolo.config
│       ├── sysctl/99-apolo-docker.conf
│       ├── modules-load/apolo-docker.conf
│       └── sudoers.d/apolo-dev
├── terminal/
│   ├── CMakeLists.txt
│   └── src/
│       └── main.cpp
└── tools/
    └── apoloctl/
        └── apoloctl.sh
```

## 8. Histórias sequenciais

### H01 — Preparação do ambiente

**Objetivo:** preparar host de build, diretórios, dependências e estrutura de documentação.

Tarefas:

- Criar estrutura de diretórios.
- Criar `/docs/STATUS.md`, `/docs/ERROS.md` e `/docs/dashboard.html`.
- Validar host Linux, arquitetura, espaço em disco, memória e acesso à internet.
- Instalar dependências mínimas de build.
- Baixar o livro LFS 13.1-systemd.
- Criar `/docs/lfs/lfs-progress.md`.

Critério de aceite:

- `docs/STATUS.md` existe.
- `docs/ERROS.md` existe.
- `docs/dashboard.html` existe.
- Livro LFS está disponível em `/docs/lfs/`.
- Host possui pelo menos 50 GB livres.
- Scripts executam sem erro.

### H02 — Download e verificação das fontes LFS

**Objetivo:** baixar todas as fontes exigidas pelo livro LFS.

Tarefas:

- Ler o capítulo de fontes do LFS 13.1-systemd.
- Criar `sources` com todos os arquivos exigidos.
- Baixar fontes dos sites oficiais.
- Gerar e validar checksums SHA256.
- Registrar versões, URLs e hashes em `sources-manifest.sha256`.

Critério de aceite:

- Todas as fontes exigidas pelo LFS estão presentes.
- Checksums conferem.
- Nenhum pacote foi obtido de mirror não oficial sem justificativa registrada.

### H03 — Preparação do host e partições

**Objetivo:** preparar ambiente LFS, partições e mount points.

Tarefas:

- Criar partição LFS.
- Formatar sistema de arquivos.
- Criar `/mnt/lfs`.
- Montar partição.
- Configurar variáveis LFS.
- Criar diretórios e permissões exigidos pelo livro.

Critério de aceite:

- `/mnt/lfs` montado.
- Permissões corretas.
- Variáveis LFS configuradas.
- Logs de preparação salvos.

### H04 — Toolchain temporário

**Objetivo:** construir o toolchain temporário conforme LFS.

Tarefas:

- Compilar Binutils.
- Compilar GCC.
- Compilar Linux API Headers.
- Compilar Glibc.
- Compilar libstdc++.
- Executar testes e verificações exigidos pelo livro.

Critério de aceite:

- Toolchain temporário funciona.
- Testes obrigatórios do LFS passam.
- Logs de compilação salvos.

### H05 — Sistema temporário

**Objetivo:** construir o sistema temporário LFS.

Tarefas:

- Compilar e instalar M4, Ncurses, Bash, Coreutils, Diffutils, Findutils, Gawk, Grep, Gzip, Make, Patch, Sed, Tar, Xz, Binutils, GCC e demais pacotes do capítulo.
- Preparar chroot.
- Validar ambiente temporário.

Critério de aceite:

- Chroot temporário funciona.
- Ferramentas base funcionam.
- Testes exigidos passam.

### H06 — Sistema final LFS

**Objetivo:** construir o sistema final Apolo OS.

Tarefas:

- Preparar virtual kernel file systems.
- Entrar no chroot final.
- Criar diretórios, arquivos e usuários base.
- Instalar pacotes finais do LFS.
- Configurar systemd, rede, locale, fuso horário, `/etc/fstab`, `/etc/hosts` e usuários.
- Instalar Bash como shell padrão.

Critério de aceite:

- Sistema final contém systemd.
- Bash é o shell padrão.
- Rede básica funciona.
- Usuários base existem.
- Sistema inicializa em chroot.

### H07 — Kernel Linux Apolo

**Objetivo:** compilar e instalar o kernel Linux.

Tarefas:

- Baixar kernel indicado pelo LFS.
- Aplicar configuração Apolo.
- Habilitar namespaces, cgroups v2, overlayfs, bridge, netfilter, veth, BPF e drivers necessários.
- Compilar kernel, módulos e Device Tree, se aplicável.
- Instalar módulos.
- Gerar initramfs.
- Instalar GRUB.

Critério de aceite:

- Kernel compila.
- Sistema inicia com kernel Apolo.
- `uname -r` retorna versão do kernel compilado.
- Módulos Docker estão disponíveis.

### H08 — Desktop KDE Plasma via BLFS

**Objetivo:** instalar o desktop KDE Plasma e aplicativos gráficos.

Tarefas:

- Seguir BLFS para instalar dependências gráficas.
- Instalar Wayland, Mesa, XDG Desktop Portal, Qt 6 e componentes KDE.
- Instalar KDE Plasma, SDDM, Konsole, Dolphin e Kate.
- Instalar Firefox.
- Instalar VS Code pelo repositório oficial Microsoft.
- Instalar Steam, respeitando dependências gráficas.
- Criar tema Apolo básico.

Critério de aceite:

- Sessão Plasma inicia em VM ou hardware.
- Firefox abre.
- VS Code abre.
- Steam instala ou executa conforme hardware.

### H09 — Docker real

**Objetivo:** instalar e habilitar Docker Engine e Docker Compose v2.

Tarefas:

- Instalar Docker Engine, containerd, runc, Buildx e Compose v2.
- Habilitar `docker.service` no boot.
- Configurar módulos, sysctls e grupo `docker`.
- Validar execução de container real.

Critério de aceite:

- `docker info` retorna sem erro.
- `docker run --rm hello-world` executa.
- `docker compose version` retorna versão v2.
- `dockerd` está ativo via systemd.

### H10 — Node.js LTS real

**Objetivo:** instalar Node.js LTS oficial, npm, npx e corepack.

Tarefas:

- Baixar binário oficial Node.js 26 LTS para a arquitetura correta.
- Verificar integridade do arquivo.
- Instalar em `/usr/local/lib/nodejs`.
- Criar symlinks em `/usr/local/bin`.
- Configurar npm global por usuário.
- Validar `node`, `npm`, `npx` e `corepack`.

Critério de aceite:

- `node --version` retorna `v26.x.x`.
- `npm --version` funciona.
- `npx --version` funciona.
- `corepack --version` funciona.
- Um servidor HTTP simples inicia e responde.

### H11 — Ecossistema de ferramentas CLI

**Objetivo:** instalar ferramentas de desenvolvimento e sistema.

Tarefas:

- Instalar APT sobre o sistema base LFS.
- Configurar repositórios oficiais do Ubuntu.
- Instalar ferramentas essenciais via APT.
- Instalar Flatpak e habilitar Flathub.
- Criar metapacote `apolo-developer-tools`.

Critério de aceite:

- `git`, `curl`, `jq`, `vim`, `tmux`, `python3`, `gcc`, `ffmpeg` e `htop` funcionam.
- `apt search` acessa repositórios oficiais.
- Flatpak lista remoto Flathub.

### H12 — Multiusuário e permissões

**Objetivo:** implementar criação real de usuários e permissões.

Tarefas:

- Criar `apoloctl user create`.
- Criar `/home/<usuario>` com `skel`.
- Definir Bash como shell.
- Adicionar usuário ao grupo `docker`, quando solicitado.
- Configurar `sudo` seguro.
- Validar isolamento de permissões.

Critério de aceite:

- Usuário criado consegue login.
- Diretório home existe.
- Shell é `/usr/bin/bash`.
- Usuário no grupo `docker` executa `docker ps` sem `sudo`.
- Usuário sem grupo `docker` recebe permissão negada.

### H13 — Apolo Terminal

**Objetivo:** implementar o terminal nativo Apolo.

Tarefas:

- Criar projeto Qt 6/QML.
- Implementar PTY real.
- Integrar Bash.
- Implementar abas.
- Integrar tmux.
- Implementar criação de usuário via interface.
- Iniciar Docker automaticamente quando necessário.

Critério de aceite:

- Terminal abre PTY real.
- Comandos são executados no shell Bash.
- Múltiplas abas funcionam.
- `tmux` preserva sessão.
- Criação de usuário funciona.

### H14 — Empacotamento e imagem final

**Objetivo:** gerar artefatos instaláveis.

Tarefas:

- Criar imagem OCI do Apolo OS.
- Criar ISO instalável.
- Criar pacote `.deb` do Apolo Terminal e `apoloctl`.
- Assinar artefatos quando possível.
- Gerar checksums SHA256.

Critério de aceite:

- Imagem OCI é executável.
- ISO inicia em modo live ou instalação.
- Pacotes `.deb` instalam sem erro.
- Checksums são gerados.

### H15 — Validação final

**Objetivo:** provar que todos os requisitos funcionam.

Critério de aceite:

- Checklist completo retorna 100% aprovado.
- Kernel, LFS, Docker, Compose, Node.js, APT, usuários, terminal e desktop funcionam.
- Logs e evidências estão salvos em `/docs`.

## 9. Regras de autonomia do agente

**Instrução obrigatória ao agente autônomo:**

> Leia o PRD, baixe e leia o Livro Linux From Scratch 13.1-systemd, execute cada história via terminal seguindo o LFS, valide o resultado, corrija erros de compilação/dependência lendo os logs sem pedir intervenção humana e só pare quando o checklist final estiver 100% aprovado.

Regras complementares:

- O Livro LFS é a fonte primária e obrigatória para toda a construção do sistema base.
- O BLFS é a fonte primária para desktop, aplicações gráficas e componentes adicionais.
- Nunca declarar sucesso sem execução real do comando de validação.
- Nunca usar simulação, mock, fake shell, fake Docker, fake Node.js ou rootfs pronto como base final.
- Se um comando falhar, capturar stderr, identificar causa, corrigir e repetir.
- Atualizar `/docs/STATUS.md` após cada história.
- Registrar todo erro em `/docs/ERROS.md`.
- Atualizar `/docs/dashboard.html` após cada marco concluído.
- Atualizar `/docs/lfs/lfs-progress.md` após cada capítulo ou etapa do LFS concluída.
- Não modificar arquivos fora do repositório sem necessidade técnica justificada.
- Não executar comandos destrutivos fora do ambiente de build.
- Não usar `--force`, `rm -rf /`, `chmod 777 /` ou configurações inseguras.
- Preferir fontes, checksums, patches e instruções oficiais do LFS.
- Se um recurso depender de hardware específico, como Steam ou GPU, registrar limitação em vez de falsificar sucesso.

## 10. Arquivos iniciais da Fase 2

### 10.1 `build/config/apolo-release.conf`

```bash
# build/config/apolo-release.conf
# Configuração central do Apolo OS

APOLO_OS_NAME="Apolo OS"
APOLO_OS_VERSION="1.0.0"
APOLO_OS_CODENAME="helios"
APOLO_ARCH="x86_64"
APOLO_TIMEZONE="America/Sao_Paulo"
APOLO_LOCALE="pt_BR.UTF-8"

LFS_VERSION="13.1-systemd"
LFS_BOOK_URL="https://www.linuxfromscratch.org/lfs/downloads/stable-systemd/LFS-SYSD-BOOK-13.1.pdf"
LFS_BOOK_ONLINE="https://www.linuxfromscratch.org/lfs/view/stable-systemd/"
LFS_SOURCES_URL="https://www.linuxfromscratch.org/lfs/downloads/stable-systemd/"
BLFS_BOOK_URL="https://linuxfromscratch.org/blfs/view/stable/index.html"

NODE_VERSION="26.13.1"
NODE_DISTRO="linux-x64"

DOCKER_GPG_URL="https://download.docker.com/linux/ubuntu/gpg"
DOCKER_REPO_URL="https://download.docker.com/linux/ubuntu"

APOLO_USER="apolo"
APOLO_USER_PASSWORD=""
APOLO_HOSTNAME="apolo-os"

BUILD_ROOT="${BUILD_ROOT:-/opt/apolo-build}"
LFS_MOUNT="${LFS_MOUNT:-/mnt/lfs}"
SOURCES_DIR="${BUILD_ROOT}/sources"
LOG_DIR="${BUILD_ROOT}/logs"
```

### 10.2 `build/scripts/00-bootstrap.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

APOLO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
export APOLO_ROOT

source "${APOLO_ROOT}/build/config/apolo-release.conf"

log() {
  printf '\033[1;36m[apolo]\033[0m %s\n' "$*"
}

fail() {
  printf '\033[1;31m[apolo][erro]\033[0m %s\n' "$*" >&2
  exit 1
}

require_command() {
  command -v "$1" >/dev/null 2>&1 || fail "Comando obrigatório ausente: $1"
}

log "Inicializando ambiente de build do Apolo OS via LFS ${LFS_VERSION}"

mkdir -p \
  "${BUILD_ROOT}" \
  "${SOURCES_DIR}" \
  "${LOG_DIR}" \
  "${APOLO_ROOT}/docs" \
  "${APOLO_ROOT}/docs/lfs" \
  "${APOLO_ROOT}/docs/validation" \
  "${APOLO_ROOT}/build/config/sysctl" \
  "${APOLO_ROOT}/build/config/modules-load" \
  "${APOLO_ROOT}/build/config/sudoers.d"

require_command sudo
require_command curl
require_command wget
require_command gpg
require_command sha256sum
require_command tar
require_command xz

sudo apt-get update
sudo apt-get install -y \
  build-essential \
  bison \
  flex \
  gawk \
  texinfo \
  curl \
  wget \
  ca-certificates \
  gnupg \
  jq \
  xz-utils \
  file \
  patch \
  perl \
  python3 \
  rsync \
  parted \
  dosfstools \
  e2fsprogs \
  squashfs-tools \
  xorriso \
  grub-pc-bin \
  grub-efi-amd64-bin \
  mtools

log "Baixando Livro LFS ${LFS_VERSION}"

curl -fL "${LFS_BOOK_URL}" \
  -o "${APOLO_ROOT}/docs/lfs/LFS-SYSD-BOOK-${LFS_VERSION}.pdf"

cat > "${APOLO_ROOT}/docs/lfs/lfs-progress.md" <<EOF
# Progresso LFS — Apolo OS

Livro de referência: LFS ${LFS_VERSION}
URL: ${LFS_BOOK_ONLINE}

| Capítulo | Etapa | Status | Evidência |
|---|---|---|---|
| 1 | Introdução | Pendente | — |
| 2 | Preparação do host | Pendente | — |
| 3 | Pacotes e patches | Pendente | — |
| 4 | Preparação final | Pendente | — |
| 5 | Toolchain temporário | Pendente | — |
| 6 | Sistema temporário | Pendente | — |
| 7 | Preparação do sistema final | Pendente | — |
| 8 | Sistema final | Pendente | — |
| 9 | Boot e kernel | Pendente | — |
| 10 | BLFS e aplicações | Pendente | — |
EOF

cat > "${APOLO_ROOT}/docs/STATUS.md" <<'EOF'
# STATUS — Apolo OS

| História | Descrição | Status | Data |
|---|---|---:|---|
| H01 | Preparação do ambiente | Concluída | 2026-11-28 |
| H02 | Download das fontes LFS | Pendente | — |
| H03 | Host e partições | Pendente | — |
| H04 | Toolchain temporário | Pendente | — |
| H05 | Sistema temporário | Pendente | — |
| H06 | Sistema final LFS | Pendente | — |
| H07 | Kernel Apolo | Pendente | — |
| H08 | KDE Plasma via BLFS | Pendente | — |
| H09 | Docker real | Pendente | — |
| H10 | Node.js LTS | Pendente | — |
| H11 | Ecossistema CLI | Pendente | — |
| H12 | Multiusuário | Pendente | — |
| H13 | Apolo Terminal | Pendente | — |
| H14 | Empacotamento | Pendente | — |
| H15 | Validação final | Pendente | — |
EOF

cat > "${APOLO_ROOT}/docs/ERROS.md" <<'EOF'
# ERROS — Apolo OS

| Data | História | Comando | Erro | Causa provável | Correção aplicada |
|---|---|---|---|---|---|
EOF

cat > "${APOLO_ROOT}/docs/dashboard.html" <<'EOF'
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <title>Apolo OS — Dashboard</title>
  <style>
    body { font-family: system-ui, sans-serif; background: #0f1115; color: #e6e6e6; margin: 0; padding: 2rem; }
    h1 { color: #4fc3f7; }
    table { width: 100%; border-collapse: collapse; margin-top: 1rem; }
    th, td { border: 1px solid #2a2f3a; padding: .6rem; text-align: left; }
    th { background: #171b23; }
    .done { color: #4ade80; font-weight: 700; }
    .pending { color: #facc15; font-weight: 700; }
  </style>
</head>
<body>
  <h1>Apolo OS — Dashboard de Build LFS</h1>
  <p>Sistema operacional Linux construído a partir do Linux From Scratch 13.1-systemd.</p>
  <table>
    <tr><th>História</th><th>Entrega</th><th>Status</th></tr>
    <tr><td>H01</td><td>Preparação do ambiente</td><td class="done">Concluída</td></tr>
    <tr><td>H02</td><td>Download das fontes LFS</td><td class="pending">Pendente</td></tr>
    <tr><td>H03</td><td>Host e partições</td><td class="pending">Pendente</td></tr>
    <tr><td>H04</td><td>Toolchain temporário</td><td class="pending">Pendente</td></tr>
    <tr><td>H05</td><td>Sistema temporário</td><td class="pending">Pendente</td></tr>
    <tr><td>H06</td><td>Sistema final LFS</td><td class="pending">Pendente</td></tr>
    <tr><td>H07</td><td>Kernel Apolo</td><td class="pending">Pendente</td></tr>
    <tr><td>H08</td><td>KDE Plasma via BLFS</td><td class="pending">Pendente</td></tr>
    <tr><td>H09</td><td>Docker Engine real</td><td class="pending">Pendente</td></tr>
    <tr><td>H10</td><td>Node.js LTS real</td><td class="pending">Pendente</td></tr>
    <tr><td>H11</td><td>Ecossistema CLI</td><td class="pending">Pendente</td></tr>
    <tr><td>H12</td><td>Multiusuário</td><td class="pending">Pendente</td></tr>
    <tr><td>H13</td><td>Apolo Terminal</td><td class="pending">Pendente</td></tr>
    <tr><td>H14</td><td>Empacotamento</td><td class="pending">Pendente</td></tr>
    <tr><td>H15</td><td>Validação final</td><td class="pending">Pendente</td></tr>
  </table>
</body>
</html>
EOF

log "Ambiente de build LFS inicializado."
log "Livro LFS salvo em: ${APOLO_ROOT}/docs/lfs/"
log "Fontes serão baixadas em: ${SOURCES_DIR}"
log "Logs em: ${LOG_DIR}"
```

### 10.3 `build/scripts/01-download-lfs-sources.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

APOLO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
source "${APOLO_ROOT}/build/config/apolo-release.conf"

log() {
  printf '\033[1;36m[apolo]\033[0m %s\n' "$*"
}

fail() {
  printf '\033[1;31m[apolo][erro]\033[0m %s\n' "$*" >&2
  exit 1
}

[[ "$(id -u)" -eq 0 ]] || fail "Execute como root."

log "Baixando fontes oficiais exigidas pelo LFS ${LFS_VERSION}"

mkdir -p "${SOURCES_DIR}"
cd "${SOURCES_DIR}"

# O agente deve extrair automaticamente a lista oficial de fontes,
# URLs, patches e checksums diretamente do livro LFS 13.1-systemd.
#
# Este script não pode conter uma lista fixa desatualizada.
# A extração deve ser feita a partir do livro baixado em:
# /docs/lfs/LFS-SYSD-BOOK-${LFS_VERSION}.pdf
#
# Após extrair, o agente deve gerar:
# /docs/lfs/sources-manifest.sha256

if [[ ! -s "${APOLO_ROOT}/docs/lfs/sources-manifest.sha256" ]]; then
  fail "O agente deve extrair e gerar sources-manifest.sha256 a partir do livro LFS."
fi

sha256sum -c "${APOLO_ROOT}/docs/lfs/sources-manifest.sha256"

log "Todas as fontes LFS foram baixadas e verificadas."
```

### 10.4 `build/scripts/02-prepare-host.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

APOLO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
source "${APOLO_ROOT}/build/config/apolo-release.conf"

log() {
  printf '\033[1;36m[apolo]\033[0m %s\n' "$*"
}

fail() {
  printf '\033[1;31m[apolo][erro]\033[0m %s\n' "$*" >&2
  exit 1
}

[[ "$(id -u)" -eq 0 ]] || fail "Execute como root."

log "Validando host para build LFS"

AVAILABLE_GB=$(df -BG --output=avail / | tail -n1 | tr -dc '0-9')
if [[ "${AVAILABLE_GB}" -lt 50 ]]; then
  fail "Espaço insuficiente: ${AVAILABLE_GB} GB disponíveis. Mínimo exigido: 50 GB."
fi

mkdir -p "${LFS_MOUNT}"
mountpoint -q "${LFS_MOUNT}" || fail "Monte a partição LFS em ${LFS_MOUNT} antes de continuar."

cat > /etc/profile.d/apolo-lfs.sh <<EOF
export LFS=${LFS_MOUNT}
export LC_ALL=POSIX
export LFS_TGT=\$(uname -m)-lfs-linux-gnu
export PATH=/usr/bin
export CONFIG_SITE=/usr/share/config.site
EOF

source /etc/profile.d/apolo-lfs.sh

log "Host preparado."
log "LFS=${LFS}"
log "LFS_TGT=${LFS_TGT}"
```

### 10.5 `build/scripts/03-create-partitions.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

APOLO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
source "${APOLO_ROOT}/build/config/apolo-release.conf"

log() {
  printf '\033[1;36m[apolo]\033[0m %s\n' "$*"
}

fail() {
  printf '\033[1;31m[apolo][erro]\033[0m %s\n' "$*" >&2
  exit 1
}

[[ "$(id -u)" -eq 0 ]] || fail "Execute como root."

DISK="${APOLO_DISK:-}"
if [[ -z "${DISK}" ]]; then
  fail "Defina APOLO_DISK, por exemplo: sudo APOLO_DISK=/dev/sda ./build/scripts/03-create-partitions.sh"
fi

log "ATENÇÃO: este script apagará dados do disco ${DISK}."
log "O agente deve confirmar que o disco é o dispositivo correto antes de executar."

sgdisk --zap-all "${DISK}"
parted -s "${DISK}" mklabel gpt
parted -s "${DISK}" mkpart ESP fat32 1MiB 513MiB
parted -s "${DISK}" set 1 esp on
parted -s "${DISK}" mkpart root ext4 513MiB 100%

partprobe "${DISK}"
sleep 2

mkfs.vfat -F32 "${DISK}1"
mkfs.ext4 -F "${DISK}2"

mkdir -p "${LFS_MOUNT}"
mount "${DISK}2" "${LFS_MOUNT}"

mkdir -p "${LFS_MOUNT}/boot/efi"
mount "${DISK}1" "${LFS_MOUNT}/boot/efi"

log "Partições criadas e montadas."
log "Root: ${DISK}2 -> ${LFS_MOUNT}"
log "EFI: ${DISK}1 -> ${LFS_MOUNT}/boot/efi"
```

### 10.6 `build/scripts/04-build-temporary-toolchain.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

APOLO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
source "${APOLO_ROOT}/build/config/apolo-release.conf"

log() {
  printf '\033[1;36m[apolo]\033[0m %s\n' "$*"
}

fail() {
  printf '\033[1;31m[apolo][erro]\033[0m %s\n' "$*" >&2
  exit 1
}

[[ "$(id -u)" -eq 0 ]] || fail "Execute como root."

source /etc/profile.d/apolo-lfs.sh

log "Iniciando construção do toolchain temporário LFS"

# O agente deve executar, na ordem e com as opções exatas do livro LFS:
# - Binutils
# - GCC
# - Linux API Headers
# - Glibc
# - libstdc++
#
# Cada compilação deve ser registrada em ${LOG_DIR}.
#
# Exemplo de estrutura de execução:
# build/lfs/chapter05/binutils-pass-1.sh
# build/lfs/chapter05/gcc-pass-1.sh
# build/lfs/chapter05/linux-headers.sh
# build/lfs/chapter05/glibc.sh
# build/lfs/chapter05/libstdc++.sh

if [[ ! -d "${BUILD_ROOT}/lfs/chapter05" ]]; then
  fail "O agente deve gerar as receitas do capítulo 5 a partir do livro LFS antes de executar este script."
fi

for recipe in "${BUILD_ROOT}"/lfs/chapter05/*.sh; do
  log "Executando: ${recipe}"
  bash "${recipe}" 2>&1 | tee "${LOG_DIR}/$(basename "${recipe}").log"
done

log "Toolchain temporário LFS construído."
```

### 10.7 `build/scripts/05-build-temporary-system.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

APOLO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
source "${APOLO_ROOT}/build/config/apolo-release.conf"

[[ "$(id -u)" -eq 0 ]] || { echo "Execute como root." >&2; exit 1; }

source /etc/profile.d/apolo-lfs.sh

log "Construindo sistema temporário LFS"

for recipe in "${BUILD_ROOT}"/lfs/chapter06/*.sh; do
  echo "[apolo] Executando: ${recipe}"
  bash "${recipe}" 2>&1 | tee "${LOG_DIR}/$(basename "${recipe}").log"
done

log "Sistema temporário LFS construído."
```

### 10.8 `build/scripts/06-prepare-final-system.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

APOLO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
source "${APOLO_ROOT}/build/config/apolo-release.conf"

[[ "$(id -u)" -eq 0 ]] || { echo "Execute como root." >&2; exit 1; }

source /etc/profile.d/apolo-lfs.sh

log "Preparando sistema final Apolo OS"

mount -v --bind /dev "${LFS_MOUNT}/dev"
mount -vt devpts devpts -o gid=5,mode=620 "${LFS_MOUNT}/dev/pts"
mount -vt proc proc "${LFS_MOUNT}/proc"
mount -vt sysfs sysfs "${LFS_MOUNT}/sys"
mount -vt tmpfs -o nosuid,nodev,noexec tmpfs "${LFS_MOUNT}/run"

if [[ -h "${LFS_MOUNT}/dev/shm" ]]; then
  install -d -m 1777 "${LFS_MOUNT}$(realpath /dev/shm)"
else
  mount -vt tmpfs -o nosuid,nodev,noexec shm "${LFS_MOUNT}/dev/shm"
fi

chroot "${LFS_MOUNT}" /usr/bin/env -i \
  HOME=/root \
  TERM="$TERM" \
  PATH=/usr/bin:/usr/sbin \
  /bin/bash --login

log "Ambiente chroot do sistema final preparado."
```

### 10.9 `build/scripts/07-build-final-system.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

APOLO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
source "${APOLO_ROOT}/build/config/apolo-release.conf"

[[ "$(id -u)" -eq 0 ]] || { echo "Execute como root." >&2; exit 1; }

source /etc/profile.d/apolo-lfs.sh

log "Construindo sistema final Apolo OS conforme LFS"

for recipe in "${BUILD_ROOT}"/lfs/chapter07/*.sh; do
  echo "[apolo] Executando: ${recipe}"
  bash "${recipe}" 2>&1 | tee "${LOG_DIR}/$(basename "${recipe}").log"
done

for recipe in "${BUILD_ROOT}"/lfs/chapter08/*.sh; do
  echo "[apolo] Executando: ${recipe}"
  bash "${recipe}" 2>&1 | tee "${LOG_DIR}/$(basename "${recipe}").log"
done

log "Sistema final Apolo OS construído."
```

### 10.10 `build/scripts/08-build-kernel.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

APOLO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
source "${APOLO_ROOT}/build/config/apolo-release.conf"

[[ "$(id -u)" -eq 0 ]] || { echo "Execute como root." >&2; exit 1; }

source /etc/profile.d/apolo-lfs.sh

log "Compilando kernel Linux do Apolo OS"

cd "${BUILD_ROOT}/sources/linux-*"

make mrproper
cp "${APOLO_ROOT}/build/config/kernel-apolo.config" .config
make olddefconfig
make -j"$(nproc)"
make modules_install
cp arch/x86/boot/bzImage /boot/vmlinuz-apolo
cp .config /boot/config-apolo
cp System.map /boot/System.map-apolo

log "Kernel Apolo compilado e instalado."
```

### 10.11 `build/scripts/09-configure-boot.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

APOLO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
source "${APOLO_ROOT}/build/config/apolo-release.conf"

[[ "$(id -u)" -eq 0 ]] || { echo "Execute como root." >&2; exit 1; }

source /etc/profile.d/apolo-lfs.sh

log "Configurando boot do Apolo OS"

cat > /etc/fstab <<EOF
/dev/disk/by-label/apolo-root / ext4 defaults 1 1
/dev/disk/by-label/apolo-efi /boot/efi vfat umask=0077 0 1
tmpfs /run tmpfs nosuid,nodev,noexec 0 0
EOF

grub-install --target=x86_64-efi \
  --efi-directory=/boot/efi \
  --bootloader-id=APOLoOS \
  --recheck

cat > /boot/grub/grub.cfg <<'EOF'
set default=0
set timeout=5

menuentry "Apolo OS" {
  linux /boot/vmlinuz-apolo root=LABEL=apolo-root quiet
  initrd /boot/initramfs-apolo.img
}
EOF

log "GRUB configurado para inicializar o kernel Apolo."
```

### 10.12 `build/scripts/10-install-blfs-desktop.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

APOLO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
source "${APOLO_ROOT}/build/config/apolo-release.conf"

[[ "$(id -u)" -eq 0 ]] || { echo "Execute como root." >&2; exit 1; }

source /etc/profile.d/apolo-lfs.sh

log "Instalando KDE Plasma via BLFS"

# O agente deve seguir o BLFS para instalar:
# - Wayland
# - Mesa
# - Qt 6
# - XDG Desktop Portal
# - KDE Frameworks
# - Plasma
# - SDDM
# - Konsole
# - Dolphin
# - Firefox
# - VS Code
# - Steam

for recipe in "${BUILD_ROOT}"/blfs/*.sh; do
  echo "[apolo] Executando: ${recipe}"
  bash "${recipe}" 2>&1 | tee "${LOG_DIR}/$(basename "${recipe}").log"
done

log "KDE Plasma, Firefox, VS Code e Steam instalados."
```

### 10.13 `build/scripts/11-install-docker.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

APOLO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
source "${APOLO_ROOT}/build/config/apolo-release.conf"

[[ "$(id -u)" -eq 0 ]] || { echo "Execute como root." >&2; exit 1; }

source /etc/profile.d/apolo-lfs.sh

log "Instalando Docker Engine real no Apolo OS"

# O agente deve instalar Docker Engine, containerd, runc, Buildx
# e Docker Compose v2 a partir das fontes ou pacotes oficiais.
#
# O método preferencial é compilar a partir das fontes oficiais,
# mantendo compatibilidade com o sistema LFS.
#
# Após instalação:
# systemctl enable docker.service
# systemctl enable containerd.service
# groupadd --system docker

for recipe in "${BUILD_ROOT}"/docker/*.sh; do
  echo "[apolo] Executando: ${recipe}"
  bash "${recipe}" 2>&1 | tee "${LOG_DIR}/$(basename "${recipe}").log"
done

log "Docker Engine, containerd, Buildx e Docker Compose v2 instalados."
```

### 10.14 `build/scripts/12-install-nodejs.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

APOLO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
source "${APOLO_ROOT}/build/config/apolo-release.conf"

[[ "$(id -u)" -eq 0 ]] || { echo "Execute como root." >&2; exit 1; }

source /etc/profile.d/apolo-lfs.sh

NODE_TARBALL="node-v${NODE_VERSION}-${NODE_DISTRO}.tar.xz"
NODE_URL="https://nodejs.org/dist/v${NODE_VERSION}/${NODE_TARBALL}"

log "Instalando Node.js ${NODE_VERSION} LTS"

cd "${BUILD_ROOT}"
curl -fL "${NODE_URL}" -o "${NODE_TARBALL}"
tar -xJf "${NODE_TARBALL}"

rm -rf "${LFS_MOUNT}/usr/local/lib/nodejs"
mkdir -p "${LFS_MOUNT}/usr/local/lib/nodejs"
mv "node-v${NODE_VERSION}-${NODE_DISTRO}" \
  "${LFS_MOUNT}/usr/local/lib/nodejs/node"

ln -sfn /usr/local/lib/nodejs/node/bin/node "${LFS_MOUNT}/usr/local/bin/node"
ln -sfn /usr/local/lib/nodejs/node/bin/npm "${LFS_MOUNT}/usr/local/bin/npm"
ln -sfn /usr/local/lib/nodejs/node/bin/npx "${LFS_MOUNT}/usr/local/bin/npx"
ln -sfn /usr/local/lib/nodejs/node/bin/corepack "${LFS_MOUNT}/usr/local/bin/corepack"

rm -f "${NODE_TARBALL}"

log "Node.js ${NODE_VERSION} LTS, npm, npx e corepack instalados."
```

### 10.15 `build/scripts/13-install-cli-tools.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

APOLO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
source "${APOLO_ROOT}/build/config/apolo-release.conf"

[[ "$(id -u)" -eq 0 ]] || { echo "Execute como root." >&2; exit 1; }

source /etc/profile.d/apolo-lfs.sh

log "Instalando ecossistema de ferramentas CLI"

# O agente deve instalar APT e configurar repositórios oficiais do Ubuntu,
# permitindo acesso a milhares de ferramentas CLI reais.
#
# Ferramentas mínimas:
# git curl wget jq vim neovim tmux python3 gcc g++ make cmake
# build-essential ripgrep fd-find fzf htop btop ncdu tree unzip zip
# tar rsync openssh-client ca-certificates gnupg ffmpeg

for recipe in "${BUILD_ROOT}"/cli-tools/*.sh; do
  echo "[apolo] Executando: ${recipe}"
  bash "${recipe}" 2>&1 | tee "${LOG_DIR}/$(basename "${recipe}").log"
done

log "Ecossistema de ferramentas CLI instalado."
```

### 10.16 `build/scripts/14-create-users.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

APOLO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
source "${APOLO_ROOT}/build/config/apolo-release.conf"

[[ "$(id -u)" -eq 0 ]] || { echo "Execute como root." >&2; exit 1; }

source /etc/profile.d/apolo-lfs.sh

log "Criando usuário padrão do Apolo OS"

chroot "${LFS_MOUNT}" /bin/bash -eux <<CHROOT
set -e

if ! id "${APOLO_USER}" >/dev/null 2>&1; then
  useradd -m -s /usr/bin/bash -G sudo,docker "${APOLO_USER}"
fi

passwd -d "${APOLO_USER}"
chpasswd <<< "${APOLO_USER}:${APOLO_USER_PASSWORD}"

mkdir -p "/home/${APOLO_USER}/.config/apolo"
cat > "/home/${APOLO_USER}/.config/apolo/welcome.conf" <<'CONF'
[apolo]
edition=developer
shell=/usr/bin/bash
docker=true
node=true
CONF

chown -R "${APOLO_USER}:${APOLO_USER}" "/home/${APOLO_USER}"
chmod 750 "/home/${APOLO_USER}"
CHROOT

log "Usuário ${APOLO_USER} criado com Bash, sudo e grupo docker."
```

### 10.17 `build/docker-compose.yml`

```yaml
services:
  apolo-build:
    image: ubuntu:26.04
    container_name: apolo-build
    privileged: true
    working_dir: /apolo
    volumes:
      - ../:/apolo
      - /dev:/dev
      - /sys:/sys
      - /proc:/proc
    command: sleep infinity
```

### 10.18 `docs/validation/validate-apolo.sh`

```bash
#!/usr/bin/env bash
set -uo pipefail

PASS=0
FAIL=0

check() {
  local name="$1"
  shift
  if "$@" >/tmp/apolo-check.out 2>&1; then
    printf '[OK]   %s\n' "$name"
    PASS=$((PASS + 1))
  else
    printf '[FAIL] %s\n' "$name"
    cat /tmp/apolo-check.out
    FAIL=$((FAIL + 1))
  fi
}

check "Kernel Apolo está em execução" uname -r
check "systemd é o init" ps -p 1 -o comm=
check "Bash é o shell padrão" bash -c '[[ "$SHELL" == "/usr/bin/bash" || "$SHELL" == "/bin/bash" ]]'
check "systemd está ativo" systemctl is-system-running
check "cgroups v2 está montado" grep -qs cgroup2 /proc/mounts
check "overlay está carregado" grep -qs overlay /proc/filesystems
check "br_netfilter está carregado" lsmod | grep -qs br_netfilter
check "Docker daemon está ativo" docker info
check "Docker Compose v2 está disponível" docker compose version
check "Container Docker real executa" docker run --rm hello-world
check "Node.js LTS está instalado" node --version
check "npm está disponível" npm --version
check "npx está disponível" npx --version
check "corepack está disponível" corepack --version
check "Git está disponível" git --version
check "APT funciona" apt-get update
check "Usuário comum existe" id apolo
check "Grupo docker existe" getent group docker
check "Home do usuário existe" test -d /home/apolo

printf '\nResultado: %d aprovados, %d falhas\n' "$PASS" "$FAIL"

if [[ "$FAIL" -eq 0 ]]; then
  echo "CHECKLIST APOLO OS: 100% APROVADO"
  exit 0
fi

echo "CHECKLIST APOLO OS: FALHAS DETECTADAS"
exit 1
```

## 11. Checklist final de aceitação

O agente só poderá declarar o Apolo OS concluído quando todos os itens abaixo passarem:

- [ ] Livro LFS 13.1-systemd foi baixado e lido.
- [ ] Todas as fontes LFS foram baixadas e verificadas.
- [ ] Toolchain temporário foi compilado.
- [ ] Sistema temporário foi construído.
- [ ] Sistema final foi construído conforme LFS.
- [ ] Kernel Linux foi compilado a partir do código-fonte.
- [ ] GRUB inicializa o Apolo OS.
- [ ] systemd inicia serviços no boot.
- [ ] KDE Plasma abre sessão gráfica.
- [ ] Firefox abre.
- [ ] VS Code abre.
- [ ] Steam está instalado ou documentado como dependente de hardware/gráficos.
- [ ] Apolo Terminal abre PTY real.
- [ ] Bash é o shell padrão.
- [ ] `tmux` preserva sessões.
- [ ] `docker info` funciona.
- [ ] `docker run --rm hello-world` executa.
- [ ] `docker compose version` retorna Compose v2.
- [ ] `docker compose up` sobe serviço real.
- [ ] `node --version` retorna Node 26 LTS.
- [ ] `npm --version` funciona.
- [ ] `npx --version` funciona.
- [ ] `corepack --version` funciona.
- [ ] `apt update` funciona.
- [ ] `apt install` instala pacote real.
- [ ] `useradd` cria usuário real.
- [ ] Usuário criado possui `/home/<usuario>`.
- [ ] Usuário criado usa Bash.
- [ ] Usuário no grupo `docker` executa `docker ps` sem `sudo`.
- [ ] `/docs/STATUS.md` está atualizado.
- [ ] `/docs/ERROS.md` registra falhas resolvidas.
- [ ] `/docs/dashboard.html` reflete o progresso.
- [ ] `/docs/lfs/lfs-progress.md` registra o progresso do LFS.
- [ ] Checklist final retorna 100% aprovado.

## 12. Próxima etapa

O agente deve iniciar imediatamente a **H01 — Preparação do ambiente**, executando:

```bash
chmod +x build/scripts/*.sh docs/validation/*.sh
sudo ./build/scripts/00-bootstrap.sh
sudo ./build/scripts/01-download-lfs-sources.sh
sudo ./build/scripts/02-prepare-host.sh
```

Depois, o agente deve seguir rigorosamente o Livro **Linux From Scratch 13.1-systemd**, começando pela preparação do host, download e verificação das fontes, construção do toolchain temporário e construção do sistema base.

O agente só poderá usar BLFS depois que o sistema base LFS estiver funcional, inicializável e validado.
