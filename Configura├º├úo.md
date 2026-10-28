English version: [Configuration](EN-Configuration)

Ajuste o StarFlix em dois lugares: **variáveis de ambiente** no arquivo `scripts/.env` (limites, pastas e intervalos do servidor) e a tela **Configurações** do site (porta, chaves de API, backup, reprodução). Todas as variáveis são opcionais: sem elas valem os padrões abaixo.

## Onde cada ajuste fica

| O que você quer mudar | Onde |
|-|-|
| Pasta de dados, chave de sessão, limite de transcodes, threads, intervalos de varredura e limpeza, espaço livre mínimo, tamanho das capas | Variáveis de ambiente em `scripts/.env` (esta página) |
| Porta, nome do servidor, endereço externo, anúncio mDNS | **Configurações → Servidor** ([Servidor e Rede](Servidor-e-Rede)) |
| Chaves do TMDB, TheTVDB, OMDb e SubDL | **Configurações → Agentes** ([Agentes de Metadados](Agentes-de-Metadados)) |
| Frequência e quantidade de backups | **Configurações → Painel** ([Backup e Restauração](Backup-e-Restauração)) |
| HDR, direct play, altura máxima, versões otimizadas | **Configurações → Reprodução** ([Reprodução](Reprodução)) |
| Bibliotecas, usuários, acesso e destaques do Início | **Configurações → Bibliotecas, Usuários, Acesso à biblioteca, Destaques do Início** |

> [!NOTE]
> A **porta** não é uma variável de ambiente: ela fica salva no banco e só muda em **Configurações → Servidor** (faixa de 1024 a 65535, padrão 32000). O servidor escuta em todas as interfaces (`0.0.0.0`).

## Antes de começar

- Acesso `root` ao servidor (o arquivo `.env` pertence ao `root`)
- Saber qual é a pasta de instalação (padrão `/data/starflix`, veja [Instalação](Instalação))

## Variáveis de ambiente

| Variável | Padrão | Efeito |
|-|-|-|
| `STARFLIX_DATA` | `data/` dentro da instalação | Pasta de dados: banco, capas, transcode, legendas, avatares, backups e versões otimizadas |
| `STARFLIX_SECRET` | gerada em `data/secret.key` | Chave que assina as sessões (cookies) do site |
| `STARFLIX_MAX_TRANSCODES` | `3` | Máximo de transcodes ffmpeg simultâneos. `0` = sem limite |
| `STARFLIX_MIN_FREE_GB` | `5` | Espaço livre mínimo, em GB, para iniciar um transcode ou gerar uma versão otimizada. `0` = sem verificação. Aceita decimais (`2.5`) |
| `STARFLIX_THREADS` | `64` | Threads do servidor HTTP |
| `STARFLIX_SCAN_INTERVAL` | `3600` | Segundos entre varreduras automáticas das bibliotecas. `0` = desativa |
| `STARFLIX_TRANSCODE_TTL` | `600` | Segundos sem atividade até uma sessão de transcode ser encerrada e apagada |
| `STARFLIX_TRANSCODE_CLEAN_INTERVAL` | `60` | Segundos entre as passagens de limpeza. `0` = desativa (veja o aviso abaixo) |
| `TMDB_IMG_SIZE` | `w500` | Tamanho das capas baixadas do TMDB |

### Detalhes de cada variável

**`STARFLIX_DATA`.** O banco de dados fica em `starflix.db` dentro dela, e as subpastas `posters`, `transcode`, `subs`, `avatars` e `backups` são criadas na partida. Use um caminho **absoluto**: um caminho relativo é resolvido a partir da pasta de instalação. Ao trocar a pasta, mova antes o conteúdo da antiga, senão o StarFlix sobe com um banco novo e vazio (veja [Mudar a pasta de dados](#mudar-a-pasta-de-dados)).

**`STARFLIX_SECRET`.** Sem ela, o StarFlix cria `data/secret.key` (permissão `600`) na primeira partida e reutiliza o arquivo depois. Definir a variável faz o servidor usar o valor dela no lugar do arquivo. Trocar a chave **desconecta** todos os navegadores. As sessões do site duram 30 dias.

**`STARFLIX_MAX_TRANSCODES`.** Ao atingir o limite, um novo transcode recebe a resposta "servidor ocupado" (HTTP 503). Antes disso, o StarFlix encerra as sessões ativas do **próprio usuário** que pediu (é o que acontece ao trocar de áudio ou de qualidade). O pré-carregamento do próximo episódio nunca tira a vaga de ninguém. Direct play não usa ffmpeg e não conta.

**`STARFLIX_MIN_FREE_GB`.** A verificação olha o espaço livre do disco onde ficam `data/transcode` (transcodes) e `data/optimized` (versões otimizadas). Sem o mínimo livre, o transcode é recusado com erro 503 e a otimização espera.

**`STARFLIX_THREADS`.** Cada reprodução direta e cada espera por um segmento HLS (até 30 s) ocupa uma thread. O padrão `64` atende a maioria das instalações domésticas; só aumente se vir pedidos presos com muitos usuários simultâneos.

**`STARFLIX_SCAN_INTERVAL`.** A primeira varredura roda assim que o servidor sobe; as seguintes, a cada intervalo. Com `0`, nenhuma varredura automática acontece, mas você ainda pode varrer manualmente nas **Bibliotecas**.

**`STARFLIX_TRANSCODE_TTL`.** Uma sessão de transcode parada há mais tempo que o TTL tem o ffmpeg encerrado e os arquivos apagados. Pasta de transcode deixada por uma execução anterior é removida na partida.

**`TMDB_IMG_SIZE`.** Vale para as capas (pôsteres) **novas** baixadas do TMDB; as já salvas não mudam.

> [!WARNING]
> `STARFLIX_TRANSCODE_CLEAN_INTERVAL=0` desativa **todo** o laço periódico do servidor, não só a limpeza de sessões. Param juntos: a limpeza de sessões de transcode, a janela de versões otimizadas, a limpeza do cache de legendas, a renovação das listas do TMDB e a **checagem de backup automático** (feita de hora em hora). Só use `0` se souber o que está fazendo.

> [!CAUTION]
> Os valores numéricos são lidos na partida, e um valor que não seja número (`STARFLIX_THREADS=muitas`, ou a variável vazia `STARFLIX_THREADS=`) faz o serviço **falhar ao subir**. Veja [Problemas comuns](#problemas-comuns).

## Alterar uma variável

1. Edite o arquivo:

```bash
sudo nano /data/starflix/scripts/.env
```

2. Escreva uma variável por linha, no formato `NOME=valor`:

```text
STARFLIX_MAX_TRANSCODES=2
STARFLIX_SCAN_INTERVAL=7200
STARFLIX_MIN_FREE_GB=10
```

3. Reinicie o serviço, porque as variáveis só são lidas na partida:

```bash
sudo systemctl restart starflix
```

> [!IMPORTANT]
> O formato é o do `EnvironmentFile` do systemd: **sem** `export`, sem espaços ao redor do `=` e com `#` no começo da linha para comentários. Aspas são desnecessárias para estes valores.

O serviço lê o arquivo por `EnvironmentFile=-<pasta>/scripts/.env`. O `-` faz o arquivo ser opcional: se ele não existir, o StarFlix sobe com os padrões. O instalador cria um `.env` vazio e a [Atualização](Atualização) **não** o altera.

> [!TIP]
> Se o `.env` guardar `STARFLIX_SECRET`, restrinja a leitura:
> ```bash
> sudo chmod 600 /data/starflix/scripts/.env
> ```

### Scripts executados à mão

Comandos que você roda no terminal, como `scripts/restore_backup.py`, **não** leem o `.env`: só o serviço systemd o carrega. Se você mudou `STARFLIX_DATA`, exporte a variável na sessão antes de rodar o script:

```bash
export STARFLIX_DATA=/mnt/dados/starflix
```

## Mudar a pasta de dados

1. Pare o serviço:

```bash
sudo systemctl stop starflix
```

2. Mova a pasta atual para o novo lugar (mesmo sistema de arquivos ou outro):

```bash
sudo mv /data/starflix/data /mnt/dados/starflix
```

3. Adicione ao `scripts/.env`:

```text
STARFLIX_DATA=/mnt/dados/starflix
```

4. Inicie o serviço:

```bash
sudo systemctl start starflix
```

## Chaves de API

As chaves do TMDB, TheTVDB, OMDb e SubDL ficam **no banco**, em **Configurações → Agentes**, e valem assim que você salva, sem reiniciar. Elas **não** vão no `.env`.

Uma instalação antiga que ainda tenha `TMDB_API_KEY`, `TVDB_API_KEY`, `OMDB_API_KEY` ou `SUBDL_API_KEY` no ambiente tem essas chaves copiadas para o banco **uma única vez**, na partida em que a chave nunca tinha sido configurada pelo site. Depois disso o banco manda: remover uma chave na tela Agentes a mantém removida, mesmo que o `.env` ainda a contenha. Detalhes em [Agentes de Metadados](Agentes-de-Metadados).

> [!WARNING]
> O banco e os backups guardam as chaves de API. Não publique nem compartilhe `starflix.db` ou os `.zip` de `data/backups/`.

## Verificação

Confirme que o serviço subiu:

```bash
systemctl status starflix
```

Veja as variáveis que o processo **realmente recebeu**:

```bash
sudo cat /proc/$(systemctl show -p MainPID --value starflix)/environ | tr '\0' '\n' | grep -E 'STARFLIX|TMDB'
```

```text
STARFLIX_MAX_TRANSCODES=2
STARFLIX_SCAN_INTERVAL=7200
STARFLIX_MIN_FREE_GB=10
```

Só aparecem as variáveis presentes no `.env`. As que você não definiu usam o padrão da tabela.

## Problemas comuns

| Sintoma | Causa | O que fazer |
|-|-|-|
| O serviço não sobe depois de editar o `.env`; o log mostra `ValueError` | Valor numérico inválido ou variável vazia (`STARFLIX_THREADS=`) | Corrija ou apague a linha e reinicie. Veja o erro com `journalctl -u starflix -n 30` |
| A mudança não surtiu efeito | O serviço não foi reiniciado, ou a variável foi escrita com `export` ou com espaços | Use `NOME=valor` e rode `sudo systemctl restart starflix` |
| Login perdido em todos os navegadores | `STARFLIX_SECRET` definida, trocada ou removida | Esperado: entre de novo |
| Banco vazio, bibliotecas sumiram, tela de primeiro acesso | `STARFLIX_DATA` aponta para uma pasta nova sem o conteúdo antigo | Pare o serviço, mova os dados ou corrija a variável |
| Erro 503 "servidor ocupado" ao reproduzir | `STARFLIX_MAX_TRANSCODES` atingido | Aumente o limite ou prefira [direct play](Reprodução) |
| Erro 503 de espaço em disco ao transcodificar | Menos de `STARFLIX_MIN_FREE_GB` livres | Libere espaço no disco de `data/transcode` ou reduza o valor |
| Nenhuma biblioteca é varrida sozinha | `STARFLIX_SCAN_INTERVAL=0` | Defina um intervalo em segundos |
| Backup automático parou | `STARFLIX_TRANSCODE_CLEAN_INTERVAL=0` | Restaure o valor padrão (`60`) |

## Próximos passos

[Servidor e Rede](Servidor-e-Rede) · [Bibliotecas](Bibliotecas) · [Desempenho e Ajustes](Desempenho-e-Ajustes)
