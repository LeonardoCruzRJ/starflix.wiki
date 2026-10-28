English version: [Monitoring and Logs](EN-Monitoring-and-Logs)

Esta página mostra como ver o que o StarFlix está fazendo agora (Painel e ícone de atividade), como ler o log do servidor, o que cada linha significa e como montar um aviso simples quando o servidor cair.

## Antes de começar

- Conta de **administrador** para o Painel e para a atividade do servidor
- Acesso `sudo` ao servidor para o log (`journalctl`)
- O serviço do instalador se chama `starflix` ([Instalação](Instalação))

## O que o StarFlix mostra no site

### Painel

Em **Configurações → Painel**, o topo mostra a situação do servidor:

| Item | O que mostra |
|-|-|
| **Usuários**, **Bibliotecas**, **Filmes**, **Séries**, **Episódios** | Totais do banco. **Usuários** e **Bibliotecas** abrem as telas de gerenciamento |
| Lista de bibliotecas | Nome e quantidade de itens, com o botão **Examinar arquivos da biblioteca** (o de cima examina todas; o ícone de atualizar examina uma). Durante um exame, o botão mostra **Examinando…** |
| Cartão **Backup** | Último e próximo backup, e a lista de backups ([Backup e Restauração](Backup-e-Restauração)) |
| Cartão **Aparelhos** | Navegadores, celulares e TVs que já tocaram algo, com o que cada um decodifica ([Reprodução](Reprodução)) |
| Cartão **Versões otimizadas** | Andamento da conversão, com **Pausar** e **Apagar todas** ([Versões Otimizadas](Versões-Otimizadas)) |

O Painel também mostra **avisos** quando falta algo no servidor. Cada aviso aponta para o que instalar:

| Aviso | Significa | O que fazer |
|-|-|-|
| **Detecção automática de aberturas desligada** | Falta o `fpcalc` (chromaprint) | `sudo apt install libchromaprint-tools`. Sem isso, só valem os capítulos do arquivo e a marcação manual ([Pular Abertura e Créditos](Pular-Abertura-e-Créditos)) |
| **Conversão de HDR para SDR indisponível** | O `ffmpeg` não tem `tonemapx` nem `zscale`+`tonemap` | Instale ffmpeg 7.0 ou mais novo, ou uma build com libzimg. Sem isso, HDR em tela SDR fica com cores lavadas ([Reprodução](Reprodução#hdr-e-dolby-vision)) |
| **N arquivos em Dolby Vision perfil 5** | A conversão para SDR não garante cores corretas (precisa de libplacebo) | Informativo |

### Atividade em tempo real

No computador, passe o mouse sobre o ícone **Painel** na barra: aparece **Agora no servidor**, atualizado **a cada segundo** enquanto o mouse está em cima.

| Linha | Quando aparece |
|-|-|
| *Biblioteca*: *etapa*… e o tempo decorrido | Há um exame em andamento (etapas como **Analisando arquivos**, **Identificando filmes**, **Baixando pôsteres**) |
| **Otimizando** *título* e a porcentagem | Há uma versão otimizada sendo gerada |
| **Fazendo o backup…** | Há um backup em andamento |
| **Transcodificando para N reproduções** | Há sessões de transcode ativas |
| **Preparando o próximo episódio** | O servidor adianta o episódio seguinte de uma série ([Reprodução](Reprodução#próximo-episódio-já-pronto)) |
| **Nenhuma atividade** | O servidor está ocioso |

> [!NOTE]
> A atividade só aparece para administradores e em telas com mouse. No celular e na TV, use o Painel.

### Exame de biblioteca

Em **Editar** na biblioteca, a linha **Última atualização** mostra quando o último exame terminou. Só roda **um exame por vez** ([Desempenho e Ajustes](Desempenho-e-Ajustes)).

## O log do servidor

O serviço escreve no **journal** do systemd. Para ler:

| Comando | Uso |
|-|-|
| `sudo journalctl -u starflix -f` | Acompanha ao vivo (Ctrl+C sai) |
| `sudo journalctl -u starflix -n 100` | Últimas 100 linhas |
| `sudo journalctl -u starflix --since "1 hour ago"` | Última hora |
| `sudo journalctl -u starflix --since today` | Desde a meia-noite |
| `sudo journalctl -u starflix -p warning` | Só avisos e erros |
| `sudo journalctl -u starflix -b` | Desde a última inicialização do servidor físico |
| `sudo systemctl status starflix` | Estado do serviço e as últimas linhas |

### Prefixos das linhas

| Linha começa com | De onde vem | Exemplo |
|-|-|-|
| `AAAA-MM-DD HH:MM:SS,mmm starflix.scan:` | Exame de bibliotecas, miniaturas e detecção de aberturas | `biblioteca 1: Analisando arquivos…` |
| `[play]` | Decisão de cada reprodução: modo e motivo | `[play] movie 12: transcode: HDR para SDR` |
| `[stream]` | Falha ao iniciar um remux ou transcode, com o fim do log do `ffmpeg` | `[stream] falha ao iniciar movie 7 (transcode): …` |
| `[warm]` | Falha ao preparar o próximo episódio | |
| `[optimize]` | Falha na versão otimizada | `[optimize] movie 12: …` |
| `[devices]` | Falha ao guardar o perfil de decodificação do aparelho | |
| `Erro não tratado em GET /…` | Erro inesperado de uma página ou API, seguido do traceback | Aparece ao usuário como **Algo deu errado** |
| Outras linhas de aviso e erro (backup, legendas, mDNS) | Mensagens no formato simples do Python, sem data | `falha ao fazer o backup` |

### Linhas do exame

Cada etapa registra o início e o fim com o tempo gasto:

```text
2026-10-27 04:01:12,345 starflix.scan: biblioteca 1: Procurando arquivos…
2026-10-27 04:01:14,872 starflix.scan: biblioteca 1: Procurando arquivos concluído em 2.5 s
2026-10-27 04:01:14,873 starflix.scan: biblioteca 1: Processando itens…
```

Na detecção de aberturas, cada temporada registra linhas como `aberturas: temporada 1 do item 45 — 8 arquivo(s)` e `aberturas: comparação concluída em 12.3 s (7 achada(s))`.

### Linhas de reprodução

`[play] <tipo> <id>: <modo>: <motivo>` explica **por que** o servidor escolheu direct play, remux ou transcode:

| Motivo | Significa |
|-|-|
| `contêiner`, `vídeo`, `10 bits`, `áudio` | O aparelho não aceita aquela parte do arquivo |
| `HDR` | HDR em tela SDR |
| `qualidade` | Uma qualidade foi escolhida no player |
| `faixa de áudio escolhida` | Outra faixa de áudio que não a padrão |

Mais em [Reprodução](Reprodução#ver-o-que-o-servidor-decidiu).

### O que **não** aparece no log

- **Não há registro de acessos.** O servidor não escreve quem abriu qual página nem quando. Para isso, use o log do **proxy reverso** ([Segurança](Segurança))
- **Mensagens de informação de backup e mDNS** (como `backup feito` e `mDNS: anunciando`) não chegam ao journal; só os **avisos e erros** chegam. Para confirmar um backup, olhe o cartão **Backup** no Painel ou a pasta `data/backups/`
- **Logins**, sejam certos ou errados, não são registrados

### Log do ffmpeg de cada sessão

Cada transcode ou remux grava seu próprio `ffmpeg.log` em `data/transcode/<id da sessão>/`. Quando o início falha, o fim desse log vai para o journal e o player mostra **Falha ao iniciar o transcode**. A pasta é apagada com a sessão (parada por mais de `STARFLIX_TRANSCODE_TTL`), então olhe logo:

```bash
sudo ls -t /data/starflix/data/transcode | head
```

```bash
sudo tail -n 30 /data/starflix/data/transcode/<id>/ffmpeg.log
```

## Verificar se o servidor está de pé

### `/health`

`/health` responde sem login:

```bash
curl -fsS http://127.0.0.1:32000/health
```

```json
{"boot":"a1b2c3d4e5f6","status":"ok"}
```

O campo `boot` **muda a cada reinício** do servidor: quem vigia pode detectar reinícios inesperados comparando o valor entre uma checagem e a seguinte.

### Monitor externo

Em ferramentas como Uptime Kuma, crie um monitor **HTTP(s)** para `http://servidor:32000/health` com a palavra-chave `ok`. Se o servidor estiver atrás de proxy, use o endereço do proxy (`https://seu-dominio/health`).

### Aviso simples por script

Um script para o `cron` que dispara um comando quando o servidor não responde:

```bash
#!/bin/bash
# /usr/local/bin/starflix-vigia.sh
if ! curl -fsS --max-time 10 http://127.0.0.1:32000/health | grep -Eq '"status": ?"ok"'; then
    logger -t starflix-vigia "StarFlix não respondeu ao /health"
    # coloque aqui o seu aviso (e-mail, Telegram, ntfy...)
fi
```

```bash
sudo chmod +x /usr/local/bin/starflix-vigia.sh
```

```bash
echo '*/5 * * * * root /usr/local/bin/starflix-vigia.sh' | sudo tee /etc/cron.d/starflix-vigia
```

## Espaço, processos e carga

Quatro comandos respondem à maioria das dúvidas ([Desempenho e Ajustes](Desempenho-e-Ajustes)):

```bash
df -h /data/starflix/data                              # espaço livre onde o StarFlix grava
du -sh /data/starflix/data/*                           # quem ocupa o espaço
pgrep -c ffmpeg                                        # quantos ffmpeg estão rodando
top -b -n 1 | head -n 15                               # CPU e memória agora
```

## O tamanho do journal

O journal tem limite de espaço e apaga as linhas mais antigas. Para ver e limitar:

```bash
journalctl --disk-usage
sudo journalctl --vacuum-size=200M
```

Para guardar o log do StarFlix por mais tempo, ajuste `SystemMaxUse` em `/etc/systemd/journald.conf`.

## Verificação

- [ ] O Painel mostra os totais e nenhum aviso inesperado
- [ ] `sudo journalctl -u starflix -n 20` mostra linhas recentes
- [ ] Ao iniciar uma reprodução, aparece uma linha `[play] …` no journal
- [ ] Durante um exame, o ícone **Painel** mostra a etapa e o tempo
- [ ] `curl http://127.0.0.1:32000/health` responde `"status":"ok"`

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| O journal não mostra nada do StarFlix | O nome do serviço é outro, ou o serviço não subiu | `systemctl list-units | grep -i starflix`; `sudo systemctl status starflix` |
| Não encontro `backup feito` no log | Mensagens de informação do backup não chegam ao journal | Confira o cartão **Backup** no Painel ou `data/backups/` |
| Não sei quem acessou o servidor | O StarFlix não registra acessos | Use o log do proxy reverso |
| O ícone de atividade não aparece | A conta não é de administrador, ou o aparelho não tem mouse | Entre como administrador em um computador |
| Aviso **Conversão de HDR para SDR indisponível** | `ffmpeg` sem `tonemapx` e sem `zscale`+`tonemap` | Instale ffmpeg 7.0 ou mais novo |
| Aviso **Detecção automática de aberturas desligada** | Falta o `fpcalc` | `sudo apt install libchromaprint-tools` |
| **Falha ao iniciar o transcode** no player | O `ffmpeg` falhou ou não gerou o primeiro trecho em 90 s | Veja a linha `[stream] falha ao iniciar …` no journal e o `ffmpeg.log` da sessão |
| **ffmpeg não instalado** | O `ffmpeg` não está no `PATH` do serviço | `sudo apt install ffmpeg` ([Requisitos](Requisitos)) |
| **Algo deu errado** em uma página | Erro inesperado no servidor | Procure `Erro não tratado em` no journal, logo antes do traceback |
| `/health` não responde, mas o serviço está ativo | A porta mudou ou o proxy aponta para o endereço errado | Confira a porta em **Configurações → Servidor** ([Servidor e Rede](Servidor-e-Rede)) |

## Próximos passos

[Desempenho e Ajustes](Desempenho-e-Ajustes) · [Reprodução](Reprodução) · [Backup e Restauração](Backup-e-Restauração) · [Segurança](Segurança) · [Servidor e Rede](Servidor-e-Rede) · [Solução de Problemas](Solução-de-Problemas)
