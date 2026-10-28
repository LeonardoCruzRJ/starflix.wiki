Portuguese version: [Home](PT-Home)

<div align="center">

<img src="https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/web/static/img/starflix-logo.svg" alt="StarFlix" width="320">

### Seu servidor de vídeo. Sua casa. Suas regras.

</div>

Bem-vindo à wiki do **StarFlix**, um servidor de mídia próprio, local e sem nuvem, com site, app para **celular** e app para **Android TV**, tudo em uma única porta (padrão **32000**).

Esta wiki é o manual completo: instalação, configuração, uso, operação e referência técnica. Para uma visão geral e as capturas de tela, veja o [README do repositório](https://github.com/LeonardoCruzRJ/starflix#readme).

> [!NOTE]
> Documentação referente à versão **1.0.697** (V697). Páginas que dependem de versão dizem isso no início.

## Comece por aqui

| Quero... | Vá para |
|-|-|
| Saber se meu servidor serve | [Requisitos](Requisitos) |
| Instalar com um comando | [Instalação](Instalação) |
| Instalar manualmente ou em outra distribuição | [Instalação Manual](Instalação-Manual) |
| Criar o administrador e a primeira biblioteca | [Primeiros Passos](Primeiros-Passos) |
| Atualizar para uma versão nova | [Atualização](Atualização) |
| Remover o StarFlix | [Desinstalação](Desinstalação) |

## Mapa da wiki

| Seção | O que você encontra |
|-|-|
| **Começando** | Requisitos, instalação, primeiros passos, atualização e remoção |
| **Administração** | Configuração, rede, bibliotecas, nomes de arquivos, agentes de metadados, usuários, idiomas |
| **Apps Android** | Gerar o APK, instalar no celular e na TV, pareamento, atualização do app |
| **Usando** | Reprodução, legendas, pular abertura, miniaturas, versões otimizadas, coleções |
| **Operação** | Backup e restauração, desempenho, segurança, logs, migração |
| **Referência** | Solução de problemas, FAQ, arquitetura, banco de dados, API, tradução, contribuição |

O índice completo está na barra lateral de cada página.

> [!TIP]
> Algumas páginas ainda estão sendo escritas. Links para páginas ainda não publicadas aparecem na barra lateral como *página nova* até serem criados.

## O StarFlix em 30 segundos

- **100% local:** sem relay, sem Tailscale, sem conta em serviço de terceiros. A internet só é usada para buscar metadados e legendas nos serviços que você configurar.
- **Leve:** Flask, SQLite e FFmpeg. Sem Docker, sem banco externo.
- **Reprodução flexível:** *direct play*, *remux* ou *transcode* escolhidos automaticamente, com HLS e DASH, legendas, pular abertura e miniaturas na barra de progresso.
- **Apps nativos:** um único APK para celular e Android TV; os apps encontram o servidor sozinhos na rede (mDNS) ou por QR code.
- **10 idiomas**, com troca instantânea.

## Obter ajuda

1. Procure o sintoma em [Solução de Problemas](Solução-de-Problemas) e no [FAQ](FAQ).
2. Veja os logs: `journalctl -u starflix -f`.
3. Abra uma *issue* no [repositório](https://github.com/LeonardoCruzRJ/starflix/issues) com a versão (visível em `/api/server-info`), o que você fez e o trecho relevante do log. **Nunca cole chaves de API ou senhas.**
