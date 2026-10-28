English version: [Database](EN-Database)

Referência das tabelas do banco SQLite do StarFlix V697 (1.0.697): o que cada uma guarda, como se ligam e o que acontece quando algo é apagado. Fonte: `server/schema.sql` e as migrações de `server/db.py`.

## Antes de começar

- Ter lido [Arquitetura](Arquitetura) e [Estrutura do Projeto](Estrutura-do-Projeto)
- O banco é o arquivo `data/starflix.db` (ou `STARFLIX_DATA`)

> [!WARNING]
> Mexer no banco à mão pode corrompê-lo. Pare o serviço e faça um backup antes ([Backup e Restauração](Backup-e-Restauração)). O banco guarda as **chaves de API** em texto, então trate o arquivo e os backups como sigilosos ([Segurança](Segurança)).

## Visão geral

| Característica | Valor |
|-|-|
| Motor | SQLite, em modo **WAL** (leitores não bloqueiam o escritor) |
| Chaves estrangeiras | Ligadas (`PRAGMA foreign_keys = ON`); a maioria apaga em cascata |
| Criação e atualização | `init_db()` roda o `schema.sql` (`CREATE TABLE IF NOT EXISTS`) a cada partida e, depois, as migrações, que só **acrescentam colunas** faltantes |
| Tabelas | **39**, além da `sqlite_sequence` do próprio SQLite |
| Datas | Mistura de texto (`CURRENT_TIMESTAMP`) e segundos desde 1970 (`INTEGER`), conforme a tabela |
| Campos JSON | Guardados como texto: `prefs`, `locks`, `rules`, `info`, `labels`, `caps` e outros |

## Contas e acesso

| Tabela | O que guarda |
|-|-|
| `users` | Conta: `username` único, `password_hash` (hash com sal), `is_admin`, dados do perfil público, `prefs` (JSON) e `session_ver`, que sobe para encerrar as outras sessões |
| `profiles` | Perfis de cada conta (`user_id`, nome, avatar) |
| `user_libraries` | Bibliotecas que cada conta pode ver ([Usuários, Perfis e Acesso](Usuários-Perfis-e-Acesso)) |

## Bibliotecas e configurações

| Tabela | O que guarda |
|-|-|
| `libraries` | Nome, `type` (`movie`, `show` ou `video`), pasta principal, idioma, `prefs` (JSON) e `scanned_at` do último exame |
| `library_folders` | Todas as pastas de cada biblioteca; `ord` 0 é a pasta principal |
| `library_unpinned` | Bibliotecas desafixadas da barra lateral por conta (sem linha = fixada) |
| `library_order` | Ordem da barra lateral por conta |
| `library_view_prefs` | Ordenação e filtros da biblioteca por perfil |
| `settings` | Pares `key`/`value` do servidor |

A tabela `settings` guarda, entre outras, `server_port`, `server_name`, `server_url`, `server_id`, `mdns_enabled`, `hdr_mode`, `hdr_max_height`, `direct_policy`, `backup_days`, `backup_keep`, `backup_last`, `optimize_window`, `optimize_max_gb`, `brand_intro_on`, `brand_intro_sec`, `merge_recent`, `data_lang` e as chaves de API no formato `api_key_<agente>` (`tmdb`, `tvdb`, `omdb`, `subdl`).

## Acervo

| Tabela | O que guarda |
|-|-|
| `media` | Filmes, séries e vídeos avulsos. Série não tem arquivo: os episódios ficam em `episodes`. Traz título, ano, sinopse, ids (`tmdb_id`, `tvdb_id`, `imdb_id`), capa, notas, `path` e `info` (resultado da análise, em JSON) |
| `episodes` | Episódios (`media_id`, `season`, `episode`, `path`, `info`) |
| `seasons` | Dados próprios de cada temporada (título, sinopse, capa); único por `media_id` + `season` |
| `media_dups` | Arquivos repetidos de um item já existente, que o exame não adiciona de novo; somem junto com o item |
| `credits` | Elenco e equipe: liga `media` (e opcionalmente um episódio) a `people`, com `role` (`cast`, `director`, `writer` ou `producer`) |
| `people` | Pessoas: nome, foto, id do TMDB, biografia e filmografia |
| `tags` | Gêneros, países e rótulos de cada item (`kind`: `genre`, `country` ou `label`) |
| `related` | Recomendações do TMDB; só entram na tela as que existem no acervo |
| `reviews` | Críticas importadas, com autor, nota e texto |
| `meta_cache` | Metadados já buscados em cada idioma, para reaproveitar ao voltar a ele |

> [!NOTE]
> Os campos `locks` (JSON) de `media`, `episodes`, `seasons` e `collections` marcam o que o usuário travou: campo travado nunca é sobrescrito pelo exame nem pelo TMDB ([Bibliotecas](Bibliotecas)).

## Progresso e uso por perfil

| Tabela | O que guarda |
|-|-|
| `progress` | Posição e estado de assistido por perfil (`item_type`: `movie` ou `episode`); chave composta por perfil, tipo e item |
| `my_list` | Minha Lista de cada perfil |
| `stars` | Avaliação em estrelas por perfil, de 0 a 10 (meia estrela = 1) |
| `home_prefs` | Fileiras ocultas e ordem do Início por perfil ([Personalização](Personalização)) |
| `tmdb_lists` | Listas do TMDB por lista, região e idioma, renovadas a cada 24 h |

## Coleções e listas

| Tabela | O que guarda |
|-|-|
| `collections` | Coleções de **uma** biblioteca; `smart`, `rules` (JSON) e `limit_n` para as inteligentes |
| `collection_items` | Itens de cada coleção manual |
| `playlists` | Listas de reprodução por conta e biblioteca, também com `smart` e `rules` |
| `playlist_items` | Itens e ordem de cada lista manual |

Veja [Coleções e Listas](Coleções-e-Listas).

## Aparelhos e pareamento

| Tabela | O que guarda |
|-|-|
| `tv_codes` | Códigos de pareamento da TV, com validade e uso |
| `tv_devices` | TVs autorizadas: um token por aparelho, guardado **só como hash** |
| `tv_tickets` | Ticket de 5 minutos que o celular entrega à TV, só o hash |
| `phone_tokens` | QR (60 s) e link (24 h) de uso único, só o hash |
| `phone_devices` | Celulares autorizados, só o hash do token |
| `client_caps` | Aparelhos que já tocaram e o que cada um decodifica |

Veja [Pareamento e Aparelhos](Pareamento-e-Aparelhos).

## Reprodução, legendas e marcadores

| Tabela | O que guarda |
|-|-|
| `subtitle_fetch` | Tentativas de baixar legenda do SubDL por arquivo e tipo, com o resultado (`ok` ou `none`) |
| `sub_offset` | Atraso da legenda por vídeo e legenda, igual para todos os perfis |
| `episode_markers` | Marcadores de abertura e créditos (`intro` ou `credits`), com origem (`manual`, `chapter` ou `auto`) e confiança |
| `marker_scan` | Temporadas já varridas pela detecção automática |
| `optimized` | Versões otimizadas: origem, saída, `status` (`ok`, `fail` ou `skip`), tentativas |

Veja [Legendas](Legendas), [Pular Abertura e Créditos](Pular-Abertura-e-Créditos) e [Versões Otimizadas](Versões-Otimizadas).

## O que acontece ao apagar

| Ao apagar… | Some junto |
|-|-|
| Uma **conta** | Perfis, progresso, listas, aparelhos autorizados, tokens e acessos |
| Um **perfil** | Progresso, Minha Lista, estrelas e preferências do Início |
| Uma **biblioteca** | Pastas, itens, episódios, temporadas, coleções, listas e o progresso desses itens |
| Um **item** | Episódios, temporadas, créditos, marcadores, tags, duplicatas e referências em coleções e listas |

> [!NOTE]
> `progress`, `stars`, `optimized`, `sub_offset` e `subtitle_fetch` apontam para itens sem chave estrangeira. O progresso de itens removidos é apagado pelo código, na remoção da biblioteca e no exame; as demais linhas podem ficar órfãs até a próxima limpeza.

> [!IMPORTANT]
> Trocar a pasta de uma biblioteca equivale a removê-la: o progresso zera ([Migração para Outro Servidor](Migração-para-Outro-Servidor)).

## Ler o banco sem risco

Com o serviço parado ou em outra cópia do arquivo, abra o banco só para leitura. O instalador não instala o cliente `sqlite3`; instale com `sudo apt install -y sqlite3`.

```bash
sqlite3 -readonly /data/starflix/data/starflix.db ".tables"
```

Saída esperada: a lista das tabelas acima.

## Verificação

Confira a integridade do banco, com o serviço parado:

```bash
sqlite3 /data/starflix/data/starflix.db "PRAGMA integrity_check;"
```

Saída esperada:

```text
ok
```

## Próximos passos

- [API](API)
- [Backup e Restauração](Backup-e-Restauração)
- [Desenvolvimento](Desenvolvimento)
