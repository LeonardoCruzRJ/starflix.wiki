English version: [API](EN-API)

Referência das rotas HTTP do StarFlix V697 (1.0.697): como autenticar, o formato dos erros e as rotas por assunto. Fonte: os módulos de `server/` e o `run.py`.

> [!IMPORTANT]
> O StarFlix **não tem uma API pública estável**. As rotas existem para o site e para os apps, e podem mudar entre versões. Use esta página para entender o funcionamento ou para integrações pessoais, sem esperar compatibilidade.

## Antes de começar

- Ter lido [Arquitetura](Arquitetura), em especial o caminho de um pedido
- O endereço do servidor, como `http://IP:32000` ([Servidor e Rede](Servidor-e-Rede))
- Para testar, `curl` no computador

## Autenticação

| Quem | Como se identifica |
|-|-|
| **Navegador** | Cookie `starflix_session`, criado em `/login` |
| **App do celular** | Troca o token do aparelho por um cookie de sessão em `/api/phone/session`, enviando `Authorization: Bearer <token>`; a WebView passa a usar o cookie |
| **App da TV** | Envia `Authorization: Bearer <token>` em toda chamada; para escolher o perfil, envia também `X-Profile: <id>` |

As rotas protegidas têm dois níveis: **conta** (qualquer usuário logado) e **administrador** (`/admin/...`, e algumas ações em outras rotas). Quem não é administrador recebe **403**. Quase todas as rotas de conta também exigem um **perfil escolhido** (`POST /profiles/<id>/select`).

Exemplo de login e de uma chamada autenticada:

```bash
curl -c cookies.txt -d "username=admin&password=SENHA" http://IP:32000/login
```

```bash
curl -b cookies.txt http://IP:32000/health
```

> [!NOTE]
> O formato exato do corpo do `/login` é o do formulário da tela. Em caso de dúvida, copie o pedido pelas ferramentas do navegador (aba *Rede*).

## Formato das respostas e dos erros

| Situação | Resposta |
|-|-|
| Sucesso | JSON específico de cada rota, ou HTML nas páginas |
| Erro de API | JSON `{"message": "...", "error": "...", "code": "chave", "vars": {...}}` com o status HTTP (`code` e `vars` só quando existirem; `error` repete `message`) |
| Sessão ausente ou expirada | **401** em JSON nas rotas de API; nas páginas, redirecionamento para `/login` |
| Página inexistente ou erro numa página | Tela de erro do StarFlix, com status 400, 403, 404, 405, 429 ou 500 |

A mensagem vem no idioma do usuário ([Idiomas](Idiomas)). Para tratar erros em código, use o campo `code`, que é estável dentro de uma versão, e não o texto.

## Rotas públicas (sem login)

| Rota | O que faz |
|-|-|
| `GET /health` | `{"status": "ok", "boot": "<id da partida>"}` |
| `GET /api/server-info` | `app`, `id`, `name`, `version`, `port`, `urls` (`external` e `local`) e `mdns`. CORS aberto; **60 pedidos por minuto por IP** |
| `GET /setup` e `POST /setup` | Criação do primeiro administrador; só funciona sem nenhum usuário |
| `GET /login`, `POST /login`, `GET /logout` | Entrada e saída |
| `GET /api/i18n/<idioma>` e `POST /api/i18n/set` | Catálogo de idiomas e troca do idioma |
| `GET /brand/<kind>` | Logo e animação de abertura |
| `/api/tv/code`, `/api/tv/code/<poll>`, `/api/tv/claim` | Pareamento da TV |
| `/c/<token>`, `/api/phone/claim`, `/api/phone/session`, `/api/phone/tv-ticket`, `/api/phone/me` | Pareamento do celular |

## Pareamento da TV

A TV fala com o servidor sem sessão, nesta ordem:

1. `POST /api/tv/code` (corpo opcional `{"name": "..."}`) devolve `code`, `poll`, `url` e `expires_in`. Limite de **10 pedidos por 10 minutos por IP**
2. A pessoa digita o código em `/tv` ou lê o QR, já logada
3. A TV repete `GET /api/tv/code/<poll>`: `pending`, depois `authorized` com `token` (**entregue uma única vez**) ou **410** (`expired` ou `used`)
4. Daí em diante, a TV usa `Authorization: Bearer <token>`

O banco guarda só o hash do token ([Banco de Dados](Banco-de-Dados), [Pareamento e Aparelhos](Pareamento-e-Aparelhos)).

## Reprodução

`<kind>` é `movie` ou `episode`.

| Rota | O que faz |
|-|-|
| `POST /stream/<kind>/<id>/play` | Decide o modo e devolve `mode` e `url` (direct play ou HLS). Aceita parâmetros como `mode=safe`, `mode=hls`, `tv=1` e as capacidades do aparelho |
| `GET /stream/<kind>/<id>/direct` | Arquivo original, com suporte a Range (resposta 206) |
| `POST /stream/<kind>/<id>/hls` e `/dash` | Inicia ou reaproveita a sessão e devolve a URL do playlist |
| `GET /stream/hls/<sid>/<name>` e `/stream/dash/<sid>/<name>` | Trechos e playlists da sessão |
| `POST /stream/session/<sid>/stop` | Encerra a sessão de transcode |
| `GET /download/movie/<id>` | Baixa o arquivo original do filme |
| `POST /progress/<kind>/<id>` | Salva a posição (`position`, em segundos); o player envia a cada **10 s**. Acima de 90 % marca como assistido |
| `POST /progress/<kind>/<id>/watched` | Marca ou desmarca como assistido |
| `GET /continue` e `GET /next/episode/<id>` | Continuar assistindo e próximo episódio |

Respostas de erro relevantes: **415** com `err.arquivo_sem_video`, **503** para limite de transcodes ou falta de espaço ([Reprodução](Reprodução)).

## Legendas, marcadores e miniaturas

| Rota | O que faz |
|-|-|
| `GET /stream/<kind>/<id>/subs` | Lista as legendas do vídeo |
| `GET /stream/<kind>/<id>/subs/<sid>.vtt` e `.../subs/emb/<índice>.vtt` | Legenda externa ou embutida, em WebVTT |
| `POST /stream/<kind>/<id>/subs/offset` | Grava o atraso da legenda |
| `POST /stream/<kind>/<id>/subs/search` e `/subs/pick` | Busca e escolha no SubDL |
| `POST /stream/<kind>/<id>/subs/remove` | Remove a legenda baixada (**administrador**) |
| `GET /markers/episode/<id>` | Marcadores de abertura e créditos |
| `POST /admin/markers/episode/<id>` e `.../season` | Grava os marcadores (**administrador**) |
| `GET /trickplay/<kind>/<id>/manifest.json` e `/<n>.jpg` | Miniaturas da barra |

Veja [Legendas](Legendas), [Pular Abertura e Créditos](Pular-Abertura-e-Créditos) e [Miniaturas na Barra](Miniaturas-na-Barra).

## Navegação e acervo (conta)

| Grupo | Rotas |
|-|-|
| **Páginas** | `/`, `/library/<id>`, `/movie/<id>`, `/show/<id>`, `/episode/<id>`, `/show/<id>/season/<n>`, `/collection/<id>`, `/playlist/<id>`, `/people/<id>`, `/search` |
| **Imagens** | `/poster/<id>`, `/backdrop/<id>`, `/logo/<id>`, `/square/<id>`, `/thumb/<id>`, `/still/<id>`, `/season-poster/<id>/<n>`, `/person/<id>` |
| **Início** | `GET /home/rows` e `GET /home/row/<key>` |
| **Minha Lista e estrelas** | `/mylist`, `POST` e `DELETE /list/<id>`, `POST /stars/<kind>/<id>` |
| **Listas de reprodução** | `/playlists` (`GET` e `POST`), `/playlists/<id>/items`, `DELETE /playlists/<id>` |
| **Ações em lote** | `POST /bulk/<ação>` com `{"ids": [...]}` |
| **Perfis e conta** | `/profiles/...` (criar, escolher, editar, excluir), `/account/...` (foto, perfil, senha, configurações) |

## API da TV (`/api/tv/...`)

Rotas JSON só de leitura e ações simples, para a interface nativa da TV. Todas exigem o `Bearer` do aparelho e, depois de escolhido o perfil, o cabeçalho `X-Profile`.

| Rota | O que devolve |
|-|-|
| `GET /api/tv/profiles` e `POST /api/tv/profile/<id>` | Perfis da conta e escolha do perfil |
| `GET /api/tv/home`, `/continue`, `/watchnext` | Início, continuar assistindo e a linha *Reproduzir a seguir* |
| `GET /api/tv/libraries` e `/library/<id>` | Bibliotecas e seus itens |
| `GET /api/tv/movie/<id>`, `/show/<id>`, `/show/<id>/season/<n>`, `/episode/<id>` | Detalhes |
| `GET /api/tv/collection/<id>`, `/playlists`, `/playlist/<id>`, `/mylist` | Coleções, listas e Minha Lista |
| `GET /api/tv/search` | Busca |
| `POST /api/tv/watched/<kind>/<id>` | Marca como assistido |
| `POST /api/tv/logout` | A TV se desconecta: o aparelho é apagado e o token deixa de valer na hora |

## Administração

Todas exigem conta de **administrador**. Estas são as principais:

| Assunto | Rotas |
|-|-|
| **Usuários e acesso** | `/admin/users...`, `/admin/access...` |
| **Bibliotecas** | `/admin/libraries...` (criar, editar, examinar, analisar, miniaturas, otimizar, esvaziar lixeira), `/admin/browse` (seletor de pastas) |
| **Itens** | `/admin/item/<kind>/<ref>/...` (editar, imagens, atualizar, desvincular, excluir, acesso) e `/admin/media/<id>/match` |
| **Agentes** | `/admin/agents...` (cadastrar, testar e apagar chaves) |
| **Servidor** | `/admin/server...`, `/admin/server/brand...`, `/admin/playback...`, `/admin/home...` |
| **Operação** | `/admin/backup...`, `/admin/optimize...`, `/admin/devices...`, `/admin/activity`, `/admin/scan-state` |
| **Coleções** | `/admin/collections...` |

## Verificação

Confira que o servidor responde e anuncia a versão esperada:

```bash
curl -s http://IP:32000/api/server-info
```

Saída esperada (exemplo, com os seus valores):

```text
{"app":"starflix","id":"...","mdns":true,"name":"StarFlix","port":32000,"urls":{"external":"","local":["http://192.168.0.10:32000"]},"version":"1.0.697"}
```

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| **401** em uma rota de API | Sem cookie, sessão vencida ou token revogado | Entre de novo ou refaça o pareamento ([Solução de Problemas](Solução-de-Problemas)) |
| Resposta redirecionando para `/profiles` | Falta escolher o perfil | `POST /profiles/<id>/select` (ou `X-Profile` na TV) |
| **403** em `/admin/...` | A conta não é de administrador | Use uma conta de administrador |
| **429** | Limite de pedidos por IP excedido | Aguarde; atrás de proxy, o limite vale para todos juntos ([Servidor e Rede](Servidor-e-Rede)) |
| `curl` mostra HTML em vez de JSON | Rota de página, ou sessão ausente | Use uma rota de API e envie o cookie |

## Próximos passos

- [Desenvolvimento](Desenvolvimento)
- [Banco de Dados](Banco-de-Dados)
- [Arquitetura](Arquitetura)
