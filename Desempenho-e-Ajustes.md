English version: [Performance and Tuning](EN-Performance-and-Tuning)

O StarFlix pesa em quatro lugares: a **CPU** (transcode, tone-map HDR, geração de versões otimizadas e miniaturas), o **disco** (a pasta `data/transcode`, o banco e a leitura dos vídeos), a **rede** (o fluxo de cada reprodução) e as **threads** do servidor HTTP. Esta página mostra como descobrir qual deles está no limite e qual ajuste resolve, na ordem em que vale tentar.

## Antes de começar

- Acesso ao servidor por SSH, com `sudo`
- Saber quantos núcleos de CPU o servidor tem e se `data/` está em SSD ou em HDD
- As variáveis citadas aqui ficam em `scripts/.env` e exigem `sudo systemctl restart starflix` ([Configuração](Configuração))

## Onde o servidor gasta recursos

| Recurso | Quem consome | O que alivia |
|-|-|-|
| **CPU** | Transcode e tone-map HDR (`ffmpeg` com `libx264`, **só em CPU**: o StarFlix não usa GPU); geração de versões otimizadas; miniaturas da barra; detecção de aberturas | Evitar o transcode, limitar as sessões, usar versões otimizadas |
| **Disco** | Segmentos em `data/transcode/`; o banco `starflix.db`; leitura dos vídeos (direct play, remux e transcode) | `data/` em SSD, espaço livre, TTL menor |
| **Rede** | Cada reprodução: o fluxo do arquivo (direct play) ou a taxa da qualidade escolhida | Qualidade menor nos aparelhos remotos |
| **Threads** | Cada reprodução direta e cada espera por um trecho HLS ocupam uma thread | `STARFLIX_THREADS` |

## 1. Evite o transcode

O ajuste que mais poupa CPU é **não recodificar**. A ordem de custo, do mais barato ao mais caro:

| Modo | CPU | Quando acontece |
|-|-|-|
| **Direct play** | Quase nenhuma | O aparelho aceita o arquivo como está |
| **Remux** | Baixa (`-c:v copy`) | O vídeo serve, mas o contêiner não |
| **Transcode** | **Alta** (`libx264 -preset veryfast`) | O vídeo não serve, uma **qualidade** foi escolhida, HDR em tela SDR |

Veja como o servidor decide em [Reprodução](Reprodução). O que fazer para cair menos em transcode:

- **Mantenha os aparelhos informando o que aceitam.** O **Direct play** em **Automático** usa o perfil do aparelho; **Conservador** é mais restrito e manda mais conteúdo para o transcode ([Reprodução](Reprodução#configurações--reprodução))
- **Gere versões otimizadas** (H.264 8 bits e AAC em `mp4`) para os aparelhos que mais caem em transcode, de madrugada ([Versões Otimizadas](Versões-Otimizadas))
- **Deixe a qualidade em Original** quando a rede aguenta: escolher **1080p**, **720p** ou **480p** sempre força o transcode
- **Limite o HDR.** Em **Configurações → Reprodução**, **Altura máxima na conversão** em **1080** (padrão) ou **720** reduz o vídeo **antes** do tone-map, que é a parte cara. Em fonte 4K, é a diferença mais sentida
- **Não conte com Nunca converter para poupar CPU:** a opção só deixa de forçar o tone-map; se o arquivo for recodificado por outro motivo, ele continua. O que reduz CPU é a altura máxima

## 2. Limite o transcode simultâneo

`STARFLIX_MAX_TRANSCODES` (padrão **3**) é o freio principal da CPU. Escolha o valor **medindo**, não chutando:

1. Reproduza um filme em **1080p** (força transcode) e abra `top` ou `htop` em outro terminal
2. Veja o uso de CPU do processo `ffmpeg`
3. Divida a CPU disponível por esse uso: é quantas sessões cabem com folga
4. Deixe uma margem para o resto do servidor (varreduras, miniaturas, outros serviços)

```bash
top -b -n 1 | grep ffmpeg
```

Com o limite atingido, a pessoa que pede um transcode novo recebe **Servidor ocupado: limite de transcodes simultâneos atingido**. Antes disso, o servidor encerra as sessões **do próprio usuário** (trocar áudio ou qualidade não consome uma vaga a mais), e o preparo do próximo episódio nunca tira a vaga de ninguém.

> [!TIP]
> `0` remove o limite. Só faça isso em servidor dedicado e com CPU de sobra: muitos transcodes juntos fazem **todas** as reproduções engasgarem, não só a última.

O `ffmpeg` das sessões lê o arquivo a até **4×** a velocidade de reprodução (`-readrate 4`, quando o ffmpeg aceita) e corta o vídeo em trechos de **6 segundos**. Isso significa que cada sessão trabalha **à frente** de quem assiste e pode terminar o filme inteiro antes do fim da reprodução.

## 3. Cuide do disco do transcode

Os segmentos ficam em `data/transcode/` e **não** são apagados enquanto a sessão existe. A conta é simples:

| Qualidade | Vídeo | Áudio AAC | Por hora de filme |
|-|-|-|-|
| 1080p | 8 000 kbps | 160 kbps | cerca de **3,6 GB** |
| 720p | 4 000 kbps | 160 kbps | cerca de **1,9 GB** |
| 480p | 1 500 kbps | 160 kbps | cerca de **0,75 GB** |
| Original recodificada | sem teto de taxa | 160 kbps | depende do arquivo |

Como a sessão pode adiantar o filme inteiro, **cada sessão em 1080p pode ocupar vários GB**. Os ajustes:

| Ajuste | Padrão | Quando mexer |
|-|-|-|
| `STARFLIX_MIN_FREE_GB` | 5 | O transcode é **recusado** com menos que isso livre em `data/transcode`. Suba (10 ou mais) se o disco é pequeno e o servidor tem outras tarefas |
| `STARFLIX_TRANSCODE_TTL` | 600 s | Segundos parada até a sessão ser apagada. Baixe (por exemplo, **300**) em disco apertado; o custo é refazer o transcode de quem pausa por muito tempo |
| `STARFLIX_TRANSCODE_CLEAN_INTERVAL` | 60 s | **Não use `0`**: desliga também o backup automático e outras rotinas ([Configuração](Configuração)) |
| Local de `data/` | `data/` na instalação | Aponte `STARFLIX_DATA` para um **SSD** com espaço folgado ([Configuração](Configuração#mudar-a-pasta-de-dados)) |

Uma sessão do **próximo episódio** que ninguém reclama é encerrada em **5 minutos**.

> [!NOTE]
> `data/transcode/` e `data/optimized/` ficam dentro de `STARFLIX_DATA`: não há como mandá-las para discos diferentes. Se precisar de mais espaço para as otimizadas, use **Limite das otimizadas** em **Configurações → Reprodução** ([Versões Otimizadas](Versões-Otimizadas)).

## 4. Banco de dados

O StarFlix usa **SQLite** em modo **WAL** (leitores não bloqueiam o escritor), com `synchronous = NORMAL` e espera de até **30 segundos** por uma escrita que encontra o banco ocupado.

- Deixe `data/` em **disco local**, de preferência SSD. SQLite em pasta de **rede (NFS/SMB)** não é recomendado: o travamento de arquivos nesses sistemas é pouco confiável
- Os vídeos, ao contrário, podem ficar em NAS ou em montagem de rede
- O backup tira uma cópia consistente do banco sem parar o servidor ([Backup e Restauração](Backup-e-Restauração))

## 5. Threads do servidor HTTP

`STARFLIX_THREADS` (padrão **64**) é o número de pedidos tratados ao mesmo tempo. **Cada reprodução direta** e **cada espera por um trecho HLS** (até 30 s) ocupam uma thread enquanto dura.

| Sintoma | Provável causa |
|-|-|
| Páginas e capas demoram em horários de muitos usuários, a CPU está folgada | Threads esgotadas |
| Quase tudo funciona, só a reprodução engasga | CPU ou rede, não threads |

Suba o valor em passos (por exemplo, **96**, depois **128**) e observe o resultado. Threads sobrando não resolvem gargalo de disco nem de rede.

## 6. Exames de biblioteca e trabalho em segundo plano

O StarFlix faz **um exame de cada vez** e, em cada biblioteca, as etapas rodam em sequência (procurar arquivos, processar itens, analisar, identificar, baixar capas e legendas, detectar aberturas, gerar miniaturas).

| Tarefa | Como pesa | Como ajustar |
|-|-|-|
| **Exame automático** | Percorre as pastas e analisa o que ainda não tem informação (`ffprobe`, até 60 s por arquivo) | `STARFLIX_SCAN_INTERVAL` (padrão 3600 s). Biblioteca grande em NAS lento: **7200**, **21600** ou `0` (só manual) |
| **Primeiro exame** | O mais pesado: analisa e identifica **todos** os itens, baixando capas | Faça-o em horário calmo e deixe terminar antes de convidar usuários |
| **Exames seguintes** | Só o que mudou ou ainda não foi analisado | Normalmente rápidos |
| **Miniaturas da barra** | `ffmpeg` em `nice 19`, um item por vez | Deixe a geração automática desligada em servidor fraco ([Miniaturas na Barra](Miniaturas-na-Barra)) |
| **Versões otimizadas** | `x264 -preset medium -crf 20` em `nice 19` e `ionice -c3` | Use janela de horário e **Limite das otimizadas** ([Versões Otimizadas](Versões-Otimizadas)) |

- As **versões otimizadas** **esperam** enquanto há um transcode em andamento e param fora da janela de horário, então não competem com quem está assistindo
- Em biblioteca muito grande ou em NAS lento, use `STARFLIX_SCAN_INTERVAL=0` e rode o exame manual só quando adicionar arquivos ([Bibliotecas](Bibliotecas))

## Receitas por tipo de servidor

| Cenário | `MAX_TRANSCODES` | `THREADS` | `SCAN_INTERVAL` | Demais ajustes |
|-|-|-|-|-|
| **Mini PC ou NAS fraco** | 1 | 64 | 21600 | Sem miniaturas automáticas; versões otimizadas de madrugada; **Altura máxima na conversão** em 720 |
| **Servidor doméstico (padrão)** | 3 | 64 | 3600 | Nada a mudar |
| **CPU forte, vários usuários** | 4 a 6, conforme a medição | 96 a 128 | 3600 | `data/` em SSD; `MIN_FREE_GB=10` |
| **Disco de dados pequeno** | 2 | 64 | 3600 | `MIN_FREE_GB=10`, `TRANSCODE_TTL=300`, **Limite das otimizadas** baixo |

Esses números são ponto de partida. A medição da seção 2 vale mais do que qualquer tabela.

## Medir e acompanhar

```bash
# Sessões de transcode em andamento
pgrep -c ffmpeg

# Espaço usado por transcode e otimizadas
du -sh /data/starflix/data/transcode /data/starflix/data/optimized

# Espaço livre onde o StarFlix grava
df -h /data/starflix/data

# O que o servidor está dizendo agora
sudo journalctl -u starflix -f
```

Cada sessão tem um `ffmpeg.log` na própria pasta dentro de `data/transcode/`, com o motivo de qualquer falha. Mais em [Monitoramento e Logs](Monitoramento-e-Logs).

## Verificação

- [ ] `top` mostra o `ffmpeg` abaixo do total de núcleos com o número de sessões que você espera
- [ ] `df -h` mostra bem mais de `STARFLIX_MIN_FREE_GB` livres no disco de `data/`
- [ ] Uma reprodução em **1080p** começa em poucos segundos
- [ ] Com o limite de sessões atingido, a mensagem **Servidor ocupado** aparece só para a sessão excedente
- [ ] Depois de editar o `.env`, o serviço sobe sem erro (`systemctl status starflix`)

## Problemas comuns

| Sintoma | Causa | O que fazer |
|-|-|-|
| Todas as reproduções engasgam ao mesmo tempo | Mais transcodes do que a CPU aguenta | Reduza `STARFLIX_MAX_TRANSCODES`; use versões otimizadas e **Original** onde der |
| Reprodução demora a começar em filmes 4K HDR | Tone-map em CPU | **Altura máxima na conversão** em 1080 ou 720; confira o `ffmpeg` com `tonemapx` ou `zscale` ([Reprodução](Reprodução#hdr-e-dolby-vision)) |
| **Servidor ocupado: limite de transcodes simultâneos atingido** | `STARFLIX_MAX_TRANSCODES` cheio | Espere uma sessão terminar ou aumente o limite com base na medição |
| Transcode recusado por falta de espaço | Menos que `STARFLIX_MIN_FREE_GB` livres em `data/transcode` | Libere espaço, baixe `STARFLIX_TRANSCODE_TTL` ou mova `data/` para um disco maior |
| `data/transcode` cresce sem parar | Sessões vivas, ou limpeza desligada (`STARFLIX_TRANSCODE_CLEAN_INTERVAL=0`) | Reative o intervalo padrão (**60**) e reinicie |
| O Início e as capas carregam devagar com muita gente | Threads esgotadas, ou `data/` em disco lento | Suba `STARFLIX_THREADS`; mova `data/` para SSD |
| O servidor fica lento durante o exame | Exame de uma biblioteca grande em NAS | Aumente `STARFLIX_SCAN_INTERVAL` ou use `0` e exame manual em horário calmo |
| As versões otimizadas não avançam | Há transcode em andamento, a janela de horário não chegou ou o limite foi atingido | Veja [Versões Otimizadas](Versões-Otimizadas#acompanhar-no-painel) |

## Próximos passos

[Configuração](Configuração) · [Reprodução](Reprodução) · [Versões Otimizadas](Versões-Otimizadas) · [Miniaturas na Barra](Miniaturas-na-Barra) · [Bibliotecas](Bibliotecas) · [Monitoramento e Logs](Monitoramento-e-Logs) · [Segurança](Segurança)
