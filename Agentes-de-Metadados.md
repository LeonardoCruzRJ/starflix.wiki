English version: [Metadata Agents](EN-Metadata-Agents)

Agentes são serviços externos que o StarFlix consulta para identificar títulos e trazer pôsteres, sinopses, elenco, notas e legendas. Cada um precisa de uma **chave de API**, cadastrada em **Configurações → Agentes**, e passa a valer assim que você salva, sem reiniciar o servidor.

## Os quatro agentes

| Agente | Para quê | Necessário? | Onde obter a chave |
|-|-|-|-|
| **TMDB** | Identifica filmes e séries e traz pôsteres, elenco e as fileiras do Início | **Sim**, para identificar filmes e séries | https://www.themoviedb.org/settings/api |
| **TVDB** | Títulos e sinopses dos episódios das séries | Recomendado para séries | https://thetvdb.com/api-information |
| **OMDB** | Notas do IMDb e do Rotten Tomatoes | Opcional | https://www.omdbapi.com/apikey.aspx |
| **SubDL** | Baixa legendas dos filmes e séries | Opcional | https://subdl.com/panel/api |

> [!IMPORTANT]
> Sem a chave do **TMDB**, nenhum filme nem série é identificado: os itens aparecem só com o título tirado do nome do arquivo, sem capa nem sinopse.

## Antes de começar

- Entrar como **administrador**
- Criar uma conta em cada serviço que você quer usar e gerar a chave de API na página indicada acima
- Ter acesso à internet no servidor

## Cadastrar uma chave

1. Abra **Configurações → Agentes**. O topo mostra quantos agentes estão configurados (por exemplo, "2 de 4 configurados").
2. No agente desejado, clique em **Adicionar chave**. O diálogo traz o link **Obter a chave do** serviço.
3. Cole a chave no campo **Chave de API**.
4. Teste a chave pelo próprio diálogo antes de salvar (opcional).
5. Clique em **Salvar**.

Depois de salvo, o agente mostra **Configurado** com a chave mascarada: oito asteriscos e os quatro últimos caracteres. A chave completa nunca volta para a tela.

| Detalhe | Regra |
|-|-|
| Formato | De 1 a 200 caracteres, **sem espaços** |
| TMDB | Aceita a chave de API (v3) ou o token de leitura (v4, que começa com `eyJ`) |
| Salvar o TMDB | Também dispara, em segundo plano, o download das listas das fileiras do Início |

### Testar a chave

O teste (no diálogo ou pelo ícone **Testar chave** da lista) consulta o serviço com a chave digitada (sem salvar) ou, se o campo estiver vazio, com a chave já salva. O resultado aparece ao lado do agente:

| Resultado | Significado |
|-|-|
| ✓ Válida | O serviço aceitou a chave |
| ✗ Inválida | O serviço recusou a chave ("O TMDB recusou a chave.", e o equivalente para os outros) |
| ? Sem confirmação | Não deu para confirmar: sem rede, serviço fora do ar ou limite de consultas atingido (no OMDB, o limite diário) |

### Alterar e remover

- **Alterar chave:** cole a nova e salve. Para o TVDB, o acesso anterior é descartado na hora.
- **Remover chave:** o StarFlix pede confirmação e deixa de usar aquele serviço imediatamente.

> [!NOTE]
> Uma chave removida na tela **continua removida**, mesmo que a mesma chave ainda esteja no `scripts/.env` de uma instalação antiga. Veja [Configuração](Configuração).

## Idioma dos agentes

O idioma dos metadados **não é escolhido por agente nem por biblioteca**: segue o idioma que o usuário escolheu nas configurações pessoais. Ao trocar de idioma, o StarFlix ajusta os três agentes e refaz os metadados (capa, sinopse, título, gênero, elenco, temporadas e episódios) de todos os itens de todas as bibliotecas de filmes e séries. Campos que você travou na edição do item ficam como estão ([Idiomas](Idiomas)).

| Idioma da interface | TMDB | TVDB | SubDL |
|-|-|-|-|
| Português (Brasil) | `pt-BR` | `por` | `BR_PT` |
| Inglês (EUA) | `en-US` | `eng` | `EN` |
| Espanhol | `es-ES` | `spa` | `ES` |
| Russo | `ru-RU` | `rus` | `RU` |
| Francês | `fr-FR` | `fra` | `FR` |
| Alemão | `de-DE` | `deu` | `DE` |
| Italiano | `it-IT` | `ita` | `IT` |
| Japonês | `ja-JP` | `jpn` | `JA` |
| Chinês | `zh-CN` | `zho` | `ZH` |
| Turco | `tr-TR` | `tur` | `TR` |

A região das listas do TMDB acompanha o idioma (`pt-BR` usa `BR`).

## O que cada agente faz

### TMDB

- Busca cada filme ou série pelo título e ano do nome do arquivo ([Nomes de Arquivos](Nomes-de-Arquivos)) e baixa os detalhes: sinopse, gêneros, elenco e equipe, classificação indicativa, pôsteres, fundos e logos
- Quando a sinopse não existe no seu idioma, usa a versão em inglês
- Alimenta as **fileiras do Início**: em cartaz, populares e mais bem avaliados (filmes); no ar hoje, no ar, populares e mais bem avaliadas (séries); e em alta da semana. As listas se renovam a cada 24 horas e são cruzadas com o seu acervo; uma fileira sem nenhum item do servidor não aparece

> [!NOTE]
> Se a rede cair ou a chave for recusada no meio de um exame, a identificação para e os itens pendentes são tentados de novo no **próximo exame**. Um item que o TMDB não encontrou fica marcado como **sem correspondência** e não é buscado de novo sozinho: use **Corrigir Correspondência…** no item.

### TVDB

Preenche **título e sinopse dos episódios**. O StarFlix descobre a série no TVDB pelo vínculo do TMDB e, sem ele, pelo nome. Se não houver tradução do episódio no seu idioma, usa os títulos originais. Sem a chave do TVDB, essa etapa não roda.

### OMDB

Traz a nota do IMDb e a porcentagem do Rotten Tomatoes e, nas séries, a nota IMDb de cada episódio. Falhas do serviço são ignoradas, só deixando as notas em branco. Para exibir essas notas, a biblioteca precisa estar com **Fonte de Avaliações** igual a IMDb ou Rotten Tomatoes, opção que **só aparece com a chave do OMDB cadastrada** ([Bibliotecas](Bibliotecas)).

### SubDL

Baixa as legendas dos filmes e séries já identificados, ao adicioná-los e a cada exame da biblioteca. O servidor faz no máximo **1700 buscas por dia** (contadas em UTC, somando todos os exames) para respeitar a cota do serviço. Um exame manual tenta de novo, uma vez, as legendas que o SubDL não achou antes. Mais detalhes em [Legendas](Legendas).

## Escolha por biblioteca

Em cada biblioteca, **Editar → Avançado** controla o uso dos agentes ([Bibliotecas](Bibliotecas)):

| Opção | Efeito |
|-|-|
| **Agente** | TMDB (padrão) ou **Nenhum (só o nome do arquivo)** |
| **Permitir correspondência com conteúdo explícito** | Inclui conteúdo adulto nas buscas do TMDB (desligado por padrão) |
| **Fonte de Avaliações** | TMDB, IMDb ou Rotten Tomatoes |

## Verificação

1. Em **Configurações → Agentes**, confirme que o agente mostra **Configurado** e clique em **Testar chave**: o resultado deve ser **✓ Válida**.
2. Em **Bibliotecas**, rode **Examinar arquivos**.
3. Abra um filme ou série: deve haver capa, sinopse e elenco.

## Problemas comuns

| Sintoma | Causa | O que fazer |
|-|-|-|
| Itens só com o título do arquivo, sem capa | Chave do TMDB ausente, inválida ou biblioteca com agente **Nenhum** | Cadastre ou corrija a chave e rode **Examinar arquivos** |
| "O TMDB recusou a chave." (ou TVDB, OMDB, SubDL) | Chave errada, copiada com espaço ou cancelada | Gere ou copie a chave de novo na página do serviço |
| "Sem confirmação" ao testar | Sem internet no servidor, serviço fora do ar ou limite diário | Teste a rede do servidor e tente mais tarde |
| Ao salvar: a chave não pode ter espaços | Espaço no meio da chave | Cole a chave sem espaços |
| Item sem correspondência, mesmo com a chave válida | O TMDB não achou o título | Ajuste o nome ([Nomes de Arquivos](Nomes-de-Arquivos)) ou use **Corrigir Correspondência…** |
| Episódios sem título ou sinopse | Chave do TVDB ausente, ou série não achada no TVDB | Cadastre a chave e examine de novo |
| Fileiras do TMDB não aparecem no Início | Sem chave do TMDB, ou nenhum item do seu acervo está nas listas | Cadastre a chave; a primeira carga leva alguns instantes |
| IMDb e Rotten Tomatoes não aparecem em **Fonte de Avaliações** | Falta a chave do OMDB | Cadastre-a nesta tela |
| Sem legendas novas | Sem chave do SubDL, limite diário atingido, ou itens ainda não identificados | Cadastre a chave, identifique os itens e examine de novo no dia seguinte |
| Metadados no idioma errado | O idioma dos metadados é único e segue a última troca feita por qualquer usuário | Troque o idioma nas configurações pessoais ([Idiomas](Idiomas)) |

## Próximos passos

[Usuários, Perfis e Acesso](Usuários-Perfis-e-Acesso) · [Idiomas](Idiomas) · [Legendas](Legendas)
