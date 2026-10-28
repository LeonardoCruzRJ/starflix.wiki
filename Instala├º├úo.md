English version: [Installation](EN-Installation)

Instale o StarFlix em Debian ou Ubuntu com **um único comando**. O instalador baixa o projeto, instala as dependências, cria o serviço systemd e confere se o servidor respondeu.

> [!NOTE]
> Outra distribuição, ou quer controlar cada passo? Use a [Instalação Manual](Instalação-Manual).

## Antes de começar

- Servidor Debian ou Ubuntu com systemd e acesso `root` (veja [Requisitos](Requisitos))
- Acesso à internet no servidor (apt, GitHub e PyPI)
- Para instalar em `/data/starflix` (padrão), nada a preparar: a pasta é criada

## Instalar

Execute no servidor:

```bash
curl -fsSL https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/install.sh | sudo bash
```

Ao terminar, o instalador mostra algo como:

```text
✔ StarFlix 1.0.697 instalado e rodando.
  Acesse:  http://192.168.0.10:32000
  Logs:    journalctl -u starflix -f
  Atualizar: execute este instalador novamente.
```

Abra o endereço mostrado no navegador e siga [Primeiros Passos](Primeiros-Passos).

> [!TIP]
> Prefere ler o script antes de executar? Baixe, leia e só então rode:
> ```bash
> curl -fsSL -o install.sh https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/install.sh
> ```
> ```bash
> less install.sh
> ```
> ```bash
> sudo bash install.sh
> ```

## Opções

Defina as variáveis **depois do `sudo`**, para que cheguem ao script:

| Variável | Padrão | Descrição |
|-|-|-|
| `STARFLIX_DIR` | `/data/starflix` | Pasta de instalação |
| `STARFLIX_BRANCH` | `main` | Branch a instalar |
| `STARFLIX_REPO` | `https://github.com/LeonardoCruzRJ/starflix.git` | Repositório (use para instalar de um *fork*) |

Exemplo, instalando em `/opt/starflix`:

```bash
curl -fsSL https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/install.sh | sudo STARFLIX_DIR=/opt/starflix bash
```

> [!IMPORTANT]
> Escreva `sudo STARFLIX_DIR=... bash`. Com `STARFLIX_DIR=... curl ... | sudo bash` a variável vale só para o `curl` e é ignorada pelo instalador.

## O que o instalador faz

| # | Etapa | Detalhe |
|-|-|-|
| 1 | Confere o ambiente | Precisa de `root`, `apt-get` e `systemctl`; senão para com uma mensagem de erro |
| 2 | Instala pacotes | `git`, `python3`, `python3-pip`, `ffmpeg`, `curl`, `ca-certificates` |
| 3 | Baixa o projeto | `git clone` em `STARFLIX_DIR`, **sem** a pasta `imagens/` (usada só pelo README no GitHub). Se a pasta já for um repositório StarFlix, apenas atualiza ([Atualização](Atualização)) |
| 4 | Instala dependências Python | `pip3 install -r requirements.txt`. Tenta primeiro com `--break-system-packages` (exigido no Debian 12+ e Ubuntu 24.04+) e, se o pip não aceitar a opção, repete sem ela |
| 5 | Prepara pastas | Cria `data/posters`, `data/transcode`, `data/subs`, `data/avatars`, `data/backups` e um `scripts/.env` vazio, se não existir |
| 6 | Cria o serviço | Grava `/etc/systemd/system/starflix.service` com o caminho da instalação, ativa no boot e (re)inicia |
| 7 | Verifica | Espera até 30 s o `GET /health` responder, na porta salva no banco (ou 32000) |
| 8 | Resume | Mostra versão, endereço de acesso e comandos úteis |

### Onde ficam as coisas

| O quê | Onde |
|-|-|
| Código | `/data/starflix` (ou `STARFLIX_DIR`) |
| Banco, capas, legendas, backups | `/data/starflix/data/` |
| Variáveis de ambiente | `/data/starflix/scripts/.env` |
| Serviço | `/etc/systemd/system/starflix.service` |

> [!NOTE]
> A unidade systemd não define `User=`, então o StarFlix roda como **root**. Isso garante leitura de qualquer pasta de mídia, inclusive montagens de rede. Veja [Segurança](Segurança).

A unidade usa `After=network-online.target remote-fs.target`: o StarFlix só sobe depois da rede e dos sistemas de arquivos remotos (NFS, SMB) montados, o que evita bibliotecas "vazias" no boot.

## Verificação

```bash
systemctl status starflix
```

O estado esperado é `active (running)`. Para checar a resposta HTTP:

```bash
curl -s http://127.0.0.1:32000/health
```

```json
{"boot":"3f9c1a7e2b4d","status":"ok"}
```

O valor de `boot` muda a cada partida do processo. Se você trocou a porta em **Configurações → Servidor**, use a porta nova. A versão instalada aparece em:

```bash
curl -s http://127.0.0.1:32000/api/server-info
```

## Comandos úteis

| Para... | Comando |
|-|-|
| Ver o estado | `systemctl status starflix` |
| Acompanhar os logs | `journalctl -u starflix -f` |
| Reiniciar | `sudo systemctl restart starflix` |
| Parar | `sudo systemctl stop starflix` |
| Teste de fumaça | `python3 /data/starflix/scripts/smoke_test.py` |

O teste de fumaça usa dados temporários e **não** toca em `data/`.

## Liberar a porta no firewall

Se o servidor usa `ufw`:

```bash
sudo ufw allow 32000/tcp
```

Para a descoberta automática (mDNS) funcionar entre aparelhos, a rede precisa permitir multicast; veja [Servidor e Rede](Servidor-e-Rede).

## Problemas comuns

| Mensagem ou sintoma | Causa | O que fazer |
|-|-|-|
| `Erro: execute como root (sudo).` | Rodou sem `sudo` | Rode com `sudo` |
| `Erro: este instalador suporta Debian/Ubuntu (apt).` | Distribuição sem `apt` | [Instalação Manual](Instalação-Manual) |
| `Erro: systemd não encontrado.` | Sem systemd (ex.: contêiner simples) | [Instalação Manual](Instalação-Manual) |
| `Erro: <pasta> já existe e não é um repositório do StarFlix.` | A pasta de destino tem outros arquivos | Escolha outra com `STARFLIX_DIR` ou esvazie a pasta |
| `Erro: o serviço não respondeu.` | O serviço não subiu em 30 s | `journalctl -u starflix -n 50` e veja [Solução de Problemas](Solução-de-Problemas) |
| Página não abre de outro computador | Firewall ou porta diferente | Libere a porta; confira `ss -ltnp \| grep 32000` |

## Próximos passos

[Primeiros Passos](Primeiros-Passos) · [Configuração](Configuração) · [App Android](App-Android)
