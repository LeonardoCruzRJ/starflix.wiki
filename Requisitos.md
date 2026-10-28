English version: [Requirements](EN-Requirements)

O que o servidor, a rede e os aparelhos precisam ter para rodar o StarFlix.

## Servidor

| Item | Requisito |
|-|-|
| Sistema | **Linux**. O [instalador](Instalação) exige **Debian ou Ubuntu** (`apt`) com **systemd**. Outras distribuições: [instalação manual](Instalação-Manual) |
| Python | **3.10 ou superior** (Debian 12+ e Ubuntu 22.04+ já trazem) |
| FFmpeg | `ffmpeg` e `ffprobe` no `PATH`. **Versão 5 ou superior recomendada** (veja abaixo) |
| Git | Necessário para instalar e atualizar pelo instalador |
| Permissões | `root` (ou `sudo`) para instalar. O serviço roda como `root` |
| Disco | Espaço para `data/` (banco, capas, legendas, backups) e **pelo menos 5 GB livres** para `data/transcode` (limite configurável) |
| Porta | **32000/TCP** por padrão (configurável em **Configurações → Servidor**, de 1024 a 65535) |

O instalador instala sozinho `git`, `python3`, `python3-pip`, `ffmpeg`, `curl` e `ca-certificates`. As dependências Python vêm de `requirements.txt`:

| Pacote | Versão | Para quê |
|-|-|-|
| `flask` | 3.x | Servidor web |
| `waitress` | 3.x | Servidor de produção (WSGI) |
| `requests` | 2.31+ | Consultas a TMDB, TheTVDB, OMDb e SubDL |
| `zeroconf` | 0.130+ | Anúncio mDNS para os apps encontrarem o servidor |
| `segno` | 1.6+ | QR codes de pareamento |

### Versão do FFmpeg

| Versão | Situação |
|-|-|
| **5.0+** | Recomendada: o StarFlix limita o ritmo de escrita do HLS (`-readrate`) |
| 4.x (ex.: Ubuntu 22.04) | Funciona, sem esse limite de ritmo |
| **7.0+** (`tonemapx`) ou qualquer versão com `zscale` + `tonemap` (libzimg) | Necessário para o **tone-mapping HDR → SDR** em CPU. Sem nenhum dos dois, o tone-mapping não é aplicado |

O StarFlix detecta sozinho o que o seu FFmpeg oferece. Para ver a versão instalada:

```bash
ffmpeg -version
```

### Opcional

| Item | Efeito |
|-|-|
| `fpcalc` (pacote `libchromaprint-tools`) | Gera a impressão de áudio da detecção automática de abertura/créditos. Sem ele, o StarFlix tenta o muxer `chromaprint` do FFmpeg; sem nenhum dos dois, a detecção automática fica indisponível |

## Capacidade

Não há requisito oficial de CPU ou memória: depende de quantos vídeos precisam de **transcode** ao mesmo tempo. Direct play e remux usam pouca CPU.

| Ajuste | Padrão | Onde |
|-|-|-|
| Transcodes simultâneos | 3 (`0` = sem limite) | `STARFLIX_MAX_TRANSCODES` |
| Espaço livre mínimo em `data/transcode` | 5 GB (`0` = sem limite) | `STARFLIX_MIN_FREE_GB` |
| Threads do servidor | 64 | `STARFLIX_THREADS` |

Veja [Configuração](Configuração) e [Desempenho e Ajustes](Desempenho-e-Ajustes).

## Rede

| Necessidade | Detalhe |
|-|-|
| Acesso ao servidor | Porta **32000/TCP** (ou a que você escolher) liberada para a sua rede local |
| Descoberta automática | mDNS (multicast) na rede local, serviço `_starflix._tcp`. Wi-Fi de visitantes com isolamento de clientes e VLANs diferentes bloqueiam o mDNS; nesse caso, use QR code, link ou endereço digitado ([Pareamento e Aparelhos](Pareamento-e-Aparelhos)) |
| Internet | **Só** para metadados e legendas (TMDB, TheTVDB, OMDb, SubDL), se você configurar esses serviços. Para assistir não é preciso |

## Contas de serviços externos (opcionais)

| Serviço | Uso | Necessário? |
|-|-|-|
| [TMDB](https://www.themoviedb.org/settings/api) | Filmes, séries, capas, listas do Início | Recomendado |
| [TheTVDB](https://thetvdb.com/api-information) | Títulos e sinopses de episódios | Opcional |
| [OMDb](https://www.omdbapi.com/apikey.aspx) | Notas IMDb / Rotten Tomatoes | Opcional |
| [SubDL](https://subdl.com) | Download automático de legendas | Opcional |

As chaves são cadastradas **depois** da instalação, no próprio site: veja [Agentes de Metadados](Agentes-de-Metadados).

## Navegador

Qualquer navegador moderno com suporte a vídeo HTML5. O StarFlix inclui o `hls.js` para HLS onde o navegador não toca HLS sozinho.

## Aparelhos Android

| Aparelho | Requisito |
|-|-|
| Celular | Android **7.0 (API 24)** ou superior |
| TV | Android TV / Google TV com Android 7.0 ou superior. A linha **Reproduzir a seguir** do launcher exige Android **8.0** ou superior |
| Para gerar o APK | **JDK 17** e **Android SDK** ([Gerar o APK](Gerar-o-APK)) |

## Próximos passos

[Instalação](Instalação)
