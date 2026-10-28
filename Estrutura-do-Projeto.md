English version: [Project Structure](EN-Project-Structure)

Mapa de pastas e arquivos do StarFlix V697 (1.0.697): onde fica cada parte do servidor, do site, do app Android, dos idiomas e dos scripts. Serve de guia para quem vai ler o código ou contribuir.

## Antes de começar

- Ter lido [Arquitetura](Arquitetura), para saber como as peças conversam
- Para ver a árvore real no seu servidor, abra a pasta do projeto (`/data/starflix` na instalação padrão, [Instalação](Instalação))

## Raiz do projeto

| Item | O que é |
|-|-|
| `README.md` | Vitrine do repositório: recursos, capturas e instalação em um comando |
| `create.md` | Regras de entrega e lista de etapas (TODO) do projeto |
| `install.sh` | Instalador e atualizador: baixa, instala dependências e cria o serviço ([Instalação](Instalação)) |
| `run.py` | Cria o app Flask, aplica a regra de acesso e inicia o servidor ([Arquitetura](Arquitetura)) |
| `config.py` | Versão, porta padrão, caminhos de `data/` e variáveis `STARFLIX_*` ([Configuração](Configuração)) |
| `requirements.txt` | Dependências Python: Flask, requests, waitress, zeroconf e segno |
| `server/` | Backend |
| `web/` | Páginas e arquivos estáticos do site |
| `android/` | App do celular e da TV |
| `i18n/` | Catálogos de idiomas |
| `scripts/` | Serviço systemd, `.env` e utilitários |
| `data/` | Dados do usuário: banco, capas, legendas e outros |
| `imagens/` | Capturas de tela do `README.md` (ficam fora da instalação) |
| `commit.txt` | Mensagem do próximo commit; não vai para o Git |

## `server/`: backend

Cada módulo é um *blueprint* do Flask, registrado em `run.py`. Agrupados por assunto:

| Assunto | Módulos |
|-|-|
| **Base** | `db.py` (conexão, migrações), `schema.sql` (tabelas), `i18n.py`, `i18n_api.py` |
| **Contas e acesso** | `auth.py`, `users.py`, `profiles.py`, `account.py`, `library_access.py` |
| **Bibliotecas e exame** | `libraries.py`, `scanner.py`, `scanstate.py`, `probe.py`, `dedupe.py`, `admin_media.py`, `admin_edit.py`, `bulk.py` |
| **Metadados** | `agents.py`, `metadata.py`, `meta_cache.py`, `meta_lang.py`, `tmdb_lists.py`, `images.py`, `people.py` |
| **Reprodução** | `stream.py`, `playback.py`, `caps.py`, `progress.py`, `pcts.py`, `devices.py`, `optimize.py` |
| **Legendas e marcadores** | `subtitles.py`, `subdl.py`, `markers.py`, `trickplay.py` |
| **Navegação** | `browse.py`, `search.py`, `mylist.py`, `collections.py`, `playlists.py`, `smart.py` |
| **Início** | `home_rows.py`, `home_library.py`, `home_tmdb.py`, `home_usage.py`, `admin_home.py` |
| **Apps** | `tv_auth.py`, `tv_api.py`, `phone_auth.py`, `discovery.py` |
| **Administração** | `admin_panel.py`, `admin_server.py`, `branding.py`, `backup.py`, `activity.py` |

> [!NOTE]
> A tabela mostra o assunto de cada módulo, não uma regra do código. Cada módulo pode atender a mais de uma tela.

## `web/`: site

| Pasta | Conteúdo |
|-|-|
| `web/templates/` | Páginas Jinja (`base.html`, `home.html`, `library.html`, `login.html`, telas `admin_*.html`) e parciais começados por `_` |
| `web/static/css/` | `starflix.css` (site) e `player.css` (player) |
| `web/static/js/` | JavaScript puro, um arquivo por tela ou função, mais `hls.min.js` |
| `web/static/fonts/` | Fontes Open Sans e Space Grotesk, com as licenças |
| `web/static/img/` | Logo, marca, ícone do site e imagens fixas |

## `android/`: app

Um só APK (`com.starflix.app`) para celular e TV.

| Caminho | Conteúdo |
|-|-|
| `android/app/src/main/java/com/starflix/app/` | Código Kotlin |
| `android/app/src/main/res/` | Recursos: ícones, layouts e textos por idioma (`values-*`) |
| `android/app/build.gradle.kts` | `versionName` e `versionCode`, iguais à versão do servidor |
| `android/starflix.jks` e `android/keystore.properties` | Chave de assinatura, criadas por `build_apk.sh` (nunca vão para o Git) |

Os arquivos Kotlin se dividem em três grupos:

| Grupo | Arquivos |
|-|-|
| **Celular** | `ConnectActivity`, `QrScanActivity`, `WebActivity`, `PlayerActivity`, `PlayerSheet` |
| **TV** | `TvActivity` e os arquivos `Tv*` (início, biblioteca, detalhe, busca, menu, *Reproduzir a seguir*) |
| **Comuns** | `ServerDiscovery`, `ServerRefind`, `ServerStore`, `SfApp`, `SystemUi`, `Fmt`, `Txt` |

Veja também [App Android](App-Android) e [Gerar o APK](Gerar-o-APK).

## `i18n/`: idiomas

| Arquivo | Conteúdo |
|-|-|
| `<idioma>.json` | Um catálogo por idioma: `de-DE`, `en-US`, `es-ES`, `fr-FR`, `it-IT`, `ja-JP`, `pt-BR`, `ru-RU`, `tr-TR` e `zh-CN` |
| `allow.txt` | Exceções do verificador `scripts/i18n_check.py` |

O `pt-BR.json` é a base dos textos; as chaves `android.*` geram os textos do app ([Idiomas](Idiomas), [Traduzir o StarFlix](Traduzir-o-StarFlix)).

## `scripts/`

| Arquivo | Para quê |
|-|-|
| `starflix.service` | Modelo da unidade systemd; o instalador troca `@DIR@` pela pasta do projeto |
| `.env` | Variáveis `STARFLIX_*`; criado vazio pelo instalador e preservado nas atualizações ([Configuração](Configuração)) |
| `build_apk.sh` | Compila e assina o APK ([Gerar o APK](Gerar-o-APK)) |
| `restore_backup.py` | Restaura um backup pela linha de comando ([Backup e Restauração](Backup-e-Restauração)) |
| `smoke_test.py` | Teste de regressão que usa dados temporários e não toca em `data/` ([Desenvolvimento](Desenvolvimento)) |
| `i18n_check.py` | Confere chaves, variáveis, plurais, chaves sem uso e texto fixo nos idiomas |
| `i18n_build.py` | Gera os textos do Android a partir de `i18n/*.json` |

> [!WARNING]
> `scripts/.env` pode conter segredos como `STARFLIX_SECRET`. Nunca o publique.

## `data/`: dados do usuário

| Pasta ou arquivo | Conteúdo |
|-|-|
| `starflix.db` | Banco de dados ([Banco de Dados](Banco-de-Dados)) |
| `secret.key` | Chave de assinatura da sessão |
| `posters/`, `subs/`, `avatars/` | Capas, legendas e avatares |
| `transcode/`, `optimized/` | Trechos de HLS em andamento e versões otimizadas |
| `backups/` | Backups `.zip` ([Backup e Restauração](Backup-e-Restauração)) |
| `trickplay/`, `branding/` | Miniaturas da barra e logo/animação próprios, criadas quando usadas |

O `.gitignore` deixa `data/` fora do Git: banco, chaves, backups e arquivos de usuário nunca vão para o repositório.

## Próximos passos

- [Banco de Dados](Banco-de-Dados)
- [API](API)
- [Desenvolvimento](Desenvolvimento)
