English version: [Playback](EN-Playback)

O StarFlix escolhe sozinho, a cada reprodução, a forma mais leve de entregar o vídeo ao aparelho: tocar o arquivo como está, só reempacotá-lo ou convertê-lo. Esta página explica essa decisão, as configurações que a afetam e o que fazer quando algo não toca.

## Antes de começar

- `ffmpeg` e `ffprobe` instalados no servidor, com a **versão 5 ou superior** ([Requisitos](Requisitos)). Com o FFmpeg 4.4, todo HLS falha
- Os arquivos já analisados pelo scanner: a análise (codecs, resolução, HDR, faixas) é guardada no banco ([Bibliotecas](Bibliotecas)). Arquivo **sem análise** vai sempre para transcode
- Espaço livre em `data/transcode` ([Configuração](Configuração))

## Os três modos

| Modo | O que o servidor faz | Custo no servidor |
|-|-|-|
| **Direct play** | Envia o arquivo original, com suporte a Range (o aparelho pula para qualquer ponto) | Quase nenhum |
| **Remux** | Copia o vídeo sem recodificar e o entrega por HLS; o áudio é copiado ou convertido para AAC estéreo (160 kbps) | Baixo |
| **Transcode** | Recodifica o vídeo em H.264 (`veryfast`, perfil `high`, 8 bits) e o áudio em AAC estéreo, por HLS | Alto (CPU) |

O HLS é gerado pelo `ffmpeg` em trechos de 6 segundos, na pasta `data/transcode`.

## Como o servidor decide

Em cada reprodução, o servidor aplica estas regras, **na ordem**. A primeira que valer define o modo:

1. Arquivo sem análise, ou análise com erro: **transcode**
2. Uma **qualidade** menor que a original foi escolhida: **transcode**
3. Fonte **HDR** em tela que não é HDR (ou HDR forçado a converter): **transcode** com conversão para SDR
4. O arquivo toca no aparelho **e** a faixa de áudio é a padrão: **direct play**
5. O vídeo pode ser copiado no aparelho: **remux**
6. Senão: **transcode**

Uma **faixa de áudio** que não é a primeira sempre tira o direct play: o aparelho toca só a primeira faixa do arquivo.

### O que o aparelho precisa informar

O site e os apps enviam o **perfil do aparelho** com o que ele decodifica: codecs de vídeo e áudio, contêineres, 10 bits, HDR e número de canais. Com o perfil, o servidor evita recodificar à toa. Uma TV com decodificador de HEVC, por exemplo, toca HEVC direto.

O servidor registra cada aparelho que toca algo; você os vê no cartão **Aparelhos** ([Pareamento e Aparelhos](Pareamento-e-Aparelhos)).

Quando o aparelho **não** informa o perfil (ou o Direct play está em **Conservador**), vale a lista fixa de navegador:

| Contêiner | Vídeo aceito |
|-|-|
| `mp4`, `m4v`, `mov` | H.264, AV1, VP9 |
| `mkv` | H.264, AV1, VP9, VP8 |
| `webm` | VP8, VP9, AV1 |

O áudio da primeira faixa precisa ser AAC, MP3, Opus, Vorbis ou FLAC. Vídeo com mais de 8 bits (como Hi10P) ou croma 4:2:2 e 4:4:4 nunca toca direto nessa lista.

### TV sem perfil

No app da TV, sem perfil informado, o áudio só toca direto se for **AAC ou MP3 em até 2 canais**. Com o perfil informado, quem manda é ele.

## O que pode ser copiado no remux

O remux copia o vídeo em H.264, HEVC, AV1 ou VP9, desde que o aparelho o decodifique, o pixel seja 4:2:0, o 10 bits seja aceito e o HDR (se houver) também. Sem perfil do aparelho, só H.264 de 8 bits.

O áudio é copiado (sem recodificar) quando é AAC, AC3 ou EAC3, o aparelho o aceita e o número de canais cabe nele. Fora disso, vira AAC estéreo.

> [!NOTE]
> Ao retomar uma reprodução do meio do arquivo, o servidor usa **transcode** no lugar do remux, porque copiar o vídeo só começa em um quadro-chave e dessincronizaria o ponto de retomada.

## Qualidade

No player, a **Qualidade** oferece **Original** e as que ficam **abaixo** da altura do vídeo (o StarFlix nunca amplia):

| Qualidade | Altura | Taxa de vídeo |
|-|-|-|
| 1080p | 1080 | 8 000 kbps |
| 720p | 720 | 4 000 kbps |
| 480p | 480 | 1 500 kbps |

Escolher uma qualidade sempre usa **transcode**.

## HDR e Dolby Vision

Uma fonte HDR (HDR10, HLG, Dolby Vision) em uma tela SDR precisa de **tone-map**, a conversão para SDR. Ela usa a CPU e o ffmpeg precisa de `tonemapx` (ffmpeg 7.0 ou mais novo) ou de `zscale` com `tonemap` (libzimg). Sem nenhum dos dois, o painel avisa que a conversão está indisponível.

Quando a conversão acontece, o player mostra **HDR → SDR**. Em **Dolby Vision perfil 5**, mostra também que as cores podem ficar incorretas.

## Configurações → Reprodução

O administrador ajusta o comportamento em **Configurações → Reprodução**:

| Opção | Valores | Efeito |
|-|-|-|
| **Fonte HDR / Dolby Vision** | **Automático (o aparelho informa)**, **Sempre converter para SDR**, **Nunca converter** | Automático converte quando o aparelho não informa que a tela é HDR. **Nunca converter** só deixa de forçar a conversão: se o arquivo for recodificado por outro motivo, o tone-map continua |
| **Altura máxima na conversão** | 720, 1080 (padrão) ou 2160 | Fonte maior que isso é reduzida **antes** do tone-map, para economizar CPU |
| **Direct play** | **Automático** (padrão) ou **Conservador** | Automático usa o perfil do aparelho. **Conservador** volta à lista fixa de navegador; use se algum aparelho der problema |

As opções **Otimizar de**, **até** e **Limite das otimizadas** dessa página são das [Versões Otimizadas](Versões-Otimizadas).

## Versões otimizadas

Se o original não tocaria direto e já existe uma **versão otimizada** do item (H.264 de 8 bits e AAC, em `mp4`), o servidor a entrega em direct play. Isso só vale quando:

- nenhuma qualidade foi escolhida e a faixa de áudio é a padrão
- o aparelho aceita `mp4`, H.264 e AAC

Se a versão otimizada sumir ou ficar inválida, o player volta ao original.

## Sessões de transcode

Cada remux ou transcode é uma **sessão** do `ffmpeg`, apagada quando fica parada por mais de `STARFLIX_TRANSCODE_TTL` (600 s por padrão). O servidor limita:

| Limite | Padrão | Variável |
|-|-|-|
| Sessões simultâneas | 3 (`0` = sem limite) | `STARFLIX_MAX_TRANSCODES` |
| Espaço livre mínimo para iniciar | 5 GB (`0` = sem limite) | `STARFLIX_MIN_FREE_GB` |

Com o limite de sessões atingido, o servidor primeiro encerra as sessões **do próprio usuário** (por exemplo, ao trocar de áudio ou qualidade); se ainda não houver vaga, responde **Servidor ocupado: limite de transcodes simultâneos atingido**.

O servidor espera até 90 segundos pelo primeiro trecho: vídeo pesado recodificado em CPU pode demorar a começar. Quem começa um transcode também **pausa a geração de versões otimizadas** até terminar.

### Próximo episódio já pronto

Faltando 90 segundos (ou 95% do episódio) de uma série em HLS, o servidor prepara a sessão do **próximo episódio**, com o mesmo modo e qualidade, para a troca ser imediata. Isso nunca expulsa a sessão de outra pessoa e não acontece com áudio escolhido ou em direct play. A sessão preparada que ninguém reclama expira em 5 minutos.

## Quando algo falha

O player tenta se recuperar sozinho:

1. O direct play falhou no aparelho: tenta de novo por **HLS**
2. A reprodução pelo perfil do aparelho falhou: repete **uma vez** em **modo seguro**, com transcode completo e sem usar o perfil

## Ver o que o servidor decidiu

Cada reprodução gera uma linha no log com o modo e o motivo:

```bash
journalctl -u starflix -f
```

Exemplos de linhas:

```text
[play] movie 12: direct: hevc ok, ac3 ok
[play] episode 345: remux: áudio dts
[play] movie 7: transcode: HDR para SDR
```

O motivo mostra o que impediu o direct play: `contêiner`, `vídeo`, `10 bits`, `HDR`, `áudio`, `qualidade` ou `faixa de áudio escolhida`.

No painel, **Transcodificando para N reproduções** mostra quantas sessões estão ativas.

## Salvar o arquivo

No menu de um filme, **Salvar arquivo** baixa o **arquivo original**. O download exige acesso à biblioteca e só vale para arquivos de vídeo dentro das pastas dela.

## Verificação

- [ ] Um arquivo compatível toca e o log mostra `direct`
- [ ] Um arquivo incompatível toca por HLS e o log mostra `remux` ou `transcode`
- [ ] Trocar a **Qualidade** no player funciona e o log mostra `transcode: qualidade ...`
- [ ] Uma fonte HDR em tela SDR mostra **HDR → SDR**

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| **Arquivo sem vídeo** | O arquivo só tem áudio, ou a análise não achou faixa de vídeo | Confira o arquivo; rescaneie a biblioteca |
| **ffmpeg não instalado** | O `ffmpeg` não está no `PATH` do serviço | `sudo apt install -y ffmpeg` e reinicie o serviço |
| **Falha ao iniciar o transcode** | O ffmpeg recusou o comando (por exemplo, versão 4.4) | Veja o motivo em `journalctl -u starflix`; instale o ffmpeg 5 ou mais novo ([Requisitos](Requisitos)) |
| **Servidor ocupado: limite de transcodes simultâneos atingido** | `STARFLIX_MAX_TRANSCODES` atingido | Aumente o limite, ou prefira direct play e versões otimizadas |
| **Espaço em disco insuficiente para transcodificar** | Menos de `STARFLIX_MIN_FREE_GB` livres em `data/transcode` | Libere espaço ou reduza o limite |
| O vídeo demora a começar | Transcode pesado em CPU (4K, HDR) | Reduza a **Altura máxima na conversão**, escolha uma qualidade menor ou gere uma [versão otimizada](Versões-Otimizadas) |
| Cores estranhas em HDR convertido | Dolby Vision perfil 5 | A conversão não garante cores corretas; toque em uma tela HDR |
| Sempre transcodifica, mesmo em aparelho moderno | O Direct play está em **Conservador**, ou o aparelho não informa o perfil | Volte para **Automático** em **Configurações → Reprodução** |
| Um aparelho trava no direct play | O perfil informado não condiz com o que ele toca de fato | Use **Conservador** em **Configurações → Reprodução** |

## Próximos passos

[Legendas](Legendas) · [Pular Abertura e Créditos](Pular-Abertura-e-Créditos) · [Versões Otimizadas](Versões-Otimizadas) · [Configuração](Configuração) · [Atalhos e Controle Remoto](Atalhos-e-Controle-Remoto)
