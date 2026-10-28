English version: [Manual Installation](EN-Manual-Installation)

Instale o StarFlix passo a passo, sem o `install.sh`. Use esta página em distribuições sem `apt`, para controlar cada etapa ou para entender o que o [instalador](Instalação) faz.

## Antes de começar

- Linux com Python 3.10+, `git`, `pip`, `ffmpeg` e `ffprobe` ([Requisitos](Requisitos))
- Acesso `root` ou `sudo`
- Para rodar como serviço: systemd

## 1. Instalar os pacotes do sistema

Debian e Ubuntu:

```bash
sudo apt install -y git python3 python3-pip ffmpeg
```

Em outras distribuições, instale os equivalentes de `git`, `python3`, `pip` e `ffmpeg` pelo gerenciador de pacotes da sua distribuição.

Confira as versões:

```bash
python3 --version
```

```bash
ffmpeg -version
```

## 2. Baixar o projeto

```bash
sudo git clone https://github.com/LeonardoCruzRJ/starflix.git /data/starflix
```

```bash
cd /data/starflix
```

> [!NOTE]
> `/data/starflix` é a pasta padrão do instalador. Você pode usar outra; só mantenha o mesmo caminho nos passos seguintes. Todos os caminhos do StarFlix partem da pasta do projeto.

## 3. Instalar as dependências Python

```bash
sudo pip3 install --break-system-packages -r requirements.txt
```

O StarFlix não usa ambiente virtual: as dependências ficam no Python do sistema. A opção `--break-system-packages` é exigida em distribuições recentes (Debian 12+, Ubuntu 24.04+); se o seu `pip` não reconhecer a opção, rode o comando sem ela.

## 4. Testar

```bash
python3 run.py
```

O servidor inicia na porta **32000**. Em outro terminal:

```bash
curl -s http://127.0.0.1:32000/health
```

```json
{"boot":"3f9c1a7e2b4d","status":"ok"}
```

Pare com `Ctrl+C`. Na primeira execução o StarFlix cria sozinho `data/` e seus arquivos (banco `starflix.db` e `secret.key`).

## 5. Criar o serviço systemd

O arquivo `scripts/starflix.service` usa `@DIR@` no lugar da pasta do projeto. Gere a unidade já com o caminho certo:

```bash
sed "s|@DIR@|$(pwd)|g" scripts/starflix.service | sudo tee /etc/systemd/system/starflix.service >/dev/null
```

```bash
sudo systemctl daemon-reload
```

```bash
sudo systemctl enable --now starflix
```

A unidade resultante:

```ini
[Unit]
Description=StarFlix - servidor de vídeo (porta padrão 32000)
After=network-online.target remote-fs.target
Wants=network-online.target

[Service]
Type=simple
WorkingDirectory=/data/starflix
EnvironmentFile=-/data/starflix/scripts/.env
ExecStart=/usr/bin/python3 run.py
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

| Linha | Efeito |
|-|-|
| `EnvironmentFile=-.../scripts/.env` | Carrega as variáveis de [Configuração](Configuração). O `-` faz o arquivo ser opcional |
| `ExecStart=/usr/bin/python3 run.py` | Usa o Python do sistema; se o seu `python3` fica em outro lugar, ajuste o caminho |
| `Restart=on-failure` | Reinicia 5 s depois de uma falha |

## 6. (Opcional) Criar o arquivo de variáveis

```bash
touch scripts/.env
```

O arquivo não é versionado (está no `.gitignore`) e o serviço funciona sem ele. Veja [Configuração](Configuração) para o que colocar nele.

## Verificação

```bash
systemctl status starflix
```

Abra `http://IP-DO-SERVIDOR:32000` no navegador: deve aparecer a tela de criação do administrador ([Primeiros Passos](Primeiros-Passos)).

## Rodar sem systemd

Para um teste rápido, ou em um sistema sem systemd, rode direto da pasta do projeto:

```bash
cd /data/starflix && python3 run.py
```

Nesse modo o processo morre ao fechar o terminal e não inicia no boot. Use `tmux`, `screen` ou o gerenciador de serviços da sua distribuição para mantê-lo ativo.

## Docker

O projeto **não** inclui `Dockerfile`. Se você criar um contêiner por conta própria, use `network_mode: host`: sem isso o multicast do mDNS não sai do contêiner e os apps não encontram o servidor sozinhos ([Servidor e Rede](Servidor-e-Rede)).

## Problemas comuns

| Sintoma | Causa | O que fazer |
|-|-|-|
| `error: externally-managed-environment` | `pip` recusa instalar no Python do sistema | Use `--break-system-packages` (passo 3) |
| `ModuleNotFoundError: No module named 'flask'` | Dependências não instaladas ou instaladas para outro Python | Rode o passo 3 com o mesmo `python3` do `ExecStart` |
| `Address already in use` | Outro processo usa a porta 32000 | `ss -ltnp \| grep 32000`; pare o outro processo ou troque a porta ([Servidor e Rede](Servidor-e-Rede)) |
| Serviço em `failed` | Caminho errado em `WorkingDirectory` ou `ExecStart` | `journalctl -u starflix -n 50` e confira a unidade |

## Próximos passos

[Primeiros Passos](Primeiros-Passos) · [Atualização](Atualização)
