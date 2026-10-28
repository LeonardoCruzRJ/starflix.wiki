English version: [Architecture](EN-Architecture)

Visão de como o StarFlix é montado por dentro: um único processo Python que serve o site, a API e os apps, guarda tudo em SQLite e chama o `ffmpeg` quando precisa converter vídeo. Vale para a V697 (1.0.697). Esta página não é necessária para usar o StarFlix.

## Antes de começar

- Conhecer os termos básicos ([Glossário](Glossário))
- Ter lido [Reprodução](Reprodução), se quiser entender como o vídeo chega ao aparelho

## Visão geral

```text
  Navegador ──┐                                   ┌─ SQLite  (data/starflix.db)
  App celular ┼─ HTTP ─► waitress ─► Flask (run.py)┼─ arquivos (data/: capas, legendas, backups…)
  App TV ─────┘          (threads)   blueprints   ├─ ffmpeg / ffprobe (subprocessos)
                                                  └─ serviços externos (TMDB, TheTVDB, OMDb, SubDL)
```

| Peça | Papel |
|-|-|
| **`run.py`** | Cria o app Flask, registra os módulos, aplica a regra de acesso e inicia o servidor |
| **`waitress`** | Servidor de produção (WSGI), ouvindo em `0.0.0.0`, com `STARFLIX_THREADS` threads (padrão **64**) |
| **`server/`** | Os módulos do backend, cada um um *blueprint* do Flask (login, bibliotecas, scanner, stream, etc.) |
| **`web/`** | Páginas (templates Jinja) e arquivos estáticos: CSS e JavaScript puro, mais `hls.js` para o player |
| **SQLite** | Um único banco, `data/starflix.db`, em modo WAL com chaves estrangeiras ligadas |
| **FFmpeg** | Chamado como processo externo para analisar (`ffprobe`) e converter vídeo |
| **`android/`** | App do celular (WebView e player) e app da TV (Compose for TV) |

A lista completa de pastas e arquivos está em [Estrutura do Projeto](Estrutura-do-Projeto) e as tabelas do banco em [Banco de Dados](Banco-de-Dados).

## O que acontece na partida

1. `init_db()` cria as tabelas e aplica as migrações do banco
2. As chaves de API (TMDB, TVDB, OMDb, SubDL) e a porta salva são lidas do banco
3. A chave de sessão vem de `STARFLIX_SECRET` ou de `data/secret.key`, criada com permissão `600` na primeira vez
4. Os blueprints são registrados
5. Só quando o `run.py` roda como servidor: começam o exame periódico, a limpeza, o anúncio mDNS e o `waitress`

> [!NOTE]
> A porta não vem de variável de ambiente: ela é a salva em **Configurações → Servidor** (padrão 32000). Trocá-la reinicia o processo ([Servidor e Rede](Servidor-e-Rede)).

## O caminho de um pedido

Todo pedido passa primeiro por uma função de porteiro (`gate`), antes de chegar ao módulo que o atende:

1. **Rotas públicas** passam direto: `/health`, `/login`, `/setup`, arquivos estáticos, as rotas de pareamento da TV e do celular, `/api/server-info`, a marca e o catálogo de idiomas
2. Sem nenhum usuário no banco, qualquer outra rota leva a `/setup`
3. Se o pedido traz `Authorization: Bearer`, o token de um **aparelho** (TV) vale no lugar do cookie, e nenhum cookie é gravado
4. Sem sessão, o pedido recebe resposta de não autenticado
5. A sessão é conferida no banco: usuário ainda existe e a versão da sessão (`session_ver`) é a atual; por isso trocar a senha encerra as sessões antigas ([Segurança](Segurança))
6. Sessão aberta por um celular conectado vale só enquanto o aparelho não for revogado ([Pareamento e Aparelhos](Pareamento-e-Aparelhos))
7. Sem perfil escolhido, o site leva a `/profiles` (a API da TV responde erro)

Depois do módulo, as páginas HTML saem com `Cache-Control: no-cache`. Erros em páginas viram uma tela do StarFlix; em chamadas de API, saem como HTTP padrão ou JSON `{error}`. Falhas inesperadas são registradas como `Erro não tratado em` ([Monitoramento e Logs](Monitoramento-e-Logs)).

## Dados em disco

Tudo o que o StarFlix grava fica em `data/` (ou em `STARFLIX_DATA`):

| Caminho | Conteúdo |
|-|-|
| `starflix.db` | Banco: contas, perfis, bibliotecas, itens, progresso, configurações |
| `posters/` | Capas baixadas |
| `subs/` | Legendas |
| `avatars/` | Avatares |
| `transcode/` | Sessões de HLS em andamento |
| `optimized/` | Versões otimizadas |
| `backups/` | Backups `.zip` |
| `secret.key` | Chave de assinatura da sessão |

O que entra no backup está em [Backup e Restauração](Backup-e-Restauração).

## Tarefas em segundo plano

O StarFlix não usa fila externa: são **threads** dentro do mesmo processo.

| Tarefa | Frequência | O que faz |
|-|-|-|
| Exame periódico | A cada `STARFLIX_SCAN_INTERVAL` (padrão **3600** s; `0` desliga) | Examina as bibliotecas ([Bibliotecas](Bibliotecas)) |
| Laço de limpeza | A cada `STARFLIX_TRANSCODE_CLEAN_INTERVAL` (padrão **60** s; `0` desliga) | Encerra sessões de transcode paradas e chama a fila de versões otimizadas |
| Dentro do laço, de hora em hora | 1 h | Limpa legendas em cache e códigos de TV vencidos, renova as listas do TMDB e confere se há backup vencido |
| Anúncio mDNS | Contínuo | Torna o servidor visível aos apps ([Servidor e Rede](Servidor-e-Rede)) |
| Exame, análise, backup, versão otimizada manuais | Sob pedido | Cada um roda na própria thread, disparado pelo site |

> [!IMPORTANT]
> `STARFLIX_TRANSCODE_CLEAN_INTERVAL=0` desliga o laço inteiro, inclusive a limpeza de sessões, a fila de versões otimizadas e o backup automático ([Configuração](Configuração)).

## Vídeo

O servidor decide, a cada reprodução, entre **direct play**, **remux** e **transcode**, sempre por CPU, e limita as conversões simultâneas com `STARFLIX_MAX_TRANSCODES` (padrão **3**). Os trechos de HLS ficam em `data/transcode` e somem pela limpeza de sessões ([Reprodução](Reprodução), [Desempenho e Ajustes](Desempenho-e-Ajustes)).

## Os apps

| App | Como funciona |
|-|-|
| **Navegador** | Páginas Jinja com JavaScript puro; o player usa `hls.js` |
| **Celular** | Abre o próprio site em uma WebView e usa um player nativo para o vídeo ([App do Celular](App-Celular)) |
| **TV** | Interface nativa em Compose for TV, que fala com a API JSON em `/api/tv/` ([App da TV](App-TV)) |

O servidor e o app compartilham a numeração de versão: `VERSION` em `config.py` é o `versionName` do app ([Atualizar o App](Atualizar-o-App)).

## Limites do desenho

- **Um processo, um servidor:** não há cluster nem balanceamento; para mais capacidade, aumente CPU e threads
- **Estado em memória:** o bloqueio de login, as sessões de transcode e o estado dos exames ficam na memória e zeram ao reiniciar ([Segurança](Segurança))
- **Sem HTTPS próprio:** use um proxy reverso ([Servidor e Rede](Servidor-e-Rede))

## Próximos passos

- [Estrutura do Projeto](Estrutura-do-Projeto)
- [Banco de Dados](Banco-de-Dados)
- [API](API)
