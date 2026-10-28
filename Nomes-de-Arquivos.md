English version: [File Naming](EN-File-Naming)

O StarFlix identifica filmes e episódios **pelo nome dos arquivos e das pastas**. Seguir o padrão desta página é o que faz a busca nos agentes de metadados achar o título certo, com capa e sinopse.

## Resumo

| Tipo de biblioteca | Padrão recomendado |
|-|-|
| **Filmes** | `Título (Ano).mkv` |
| **Séries** | `Série (Ano)/Temporada 01/Série S01E01.mkv` |
| **Outros Vídeos** | Qualquer nome: o título é o nome do arquivo sem a extensão |

> [!NOTE]
> Os nomes de release comuns (`Filme.2014.1080p.BluRay.x264.mkv`) também funcionam. A forma `Título (Ano)` é a mais segura porque não depende de o StarFlix adivinhar onde o título termina.

## Filmes

### Estrutura de pastas

Pode ter uma pasta por filme ou todos os arquivos juntos. Subpastas são percorridas por inteiro.

```text
Filmes/
├── Matrix (1999).mkv
├── O Poderoso Chefão (1972)/
│   └── O Poderoso Chefão (1972).mkv
└── Interestelar.2014.1080p.WEB-DL.mkv
```

### Como o StarFlix lê o nome

1. **O título vem do nome do arquivo** (sem a extensão). Pontos e sublinhados viram espaços.
2. **O ano** é o último ano entre parênteses ou colchetes (`(1999)`, `[2001]`). Sem eles, vale o último ano solto, separado por espaço, ponto, hífen ou sublinhado, com texto antes dele.
3. **Anos futuros não contam como ano.** Só entram anos de 1900 até o ano seguinte ao atual, então `Blade Runner 2049` mantém o `2049` no título.
4. **Etiquetas de release cortam o título**, desde que haja texto antes delas: `2160p`, `1080p`, `1080i`, `720p`, `576p`, `480p`, `BluRay`, `BDRip`, `BRRip`, `BDRemux`, `WEB-DL`, `WEBRip`, `HDTV`, `DVDRip`, `HDRip`, `x264`, `x265`, `h264`, `h265`, `HEVC`, `XviD`, `DivX`, `UHD`, `Remux`, `4K`, `HDR10`, `HDR`, `DV`, `IMAX`, `Proper`, `Repack`, `AMZN` e `NF`.
5. **Sem ano no arquivo**, o StarFlix olha o nome da **pasta** do arquivo: se ela tiver um ano, ele é usado. O título continua vindo do arquivo.

| Arquivo | Título | Ano |
|-|-|-|
| `Matrix (1999).mkv` | Matrix | 1999 |
| `Amelie [2001].mp4` | Amelie | 2001 |
| `Interestelar.2014.WEB-DL.mkv` | Interestelar | 2014 |
| `Spider-Man 2002 1080p.mkv` | Spider-Man | 2002 |
| `Blade.Runner.2049.2017.1080p.BluRay.x264.mkv` | Blade Runner 2049 | 2017 |
| `Blade Runner 2049.mkv` | Blade Runner 2049 | sem ano |
| `Matrix (1999)/Matrix.mkv` | Matrix | 1999 (da pasta) |
| `Filme.Sem.Ano.mkv` | Filme Sem Ano | sem ano |

> [!TIP]
> O ano evita que o TMDB escolha um filme homônimo. Quando o filme tem refilmagens, sempre inclua o ano.

### Identificação no TMDB

O StarFlix busca pelo título e ano e usa o **primeiro resultado**. Se não houver resultado com o ano, ele tenta de novo **sem o ano**. Sem nenhum resultado, o item fica **sem correspondência** e mostra apenas o título do arquivo.

Para trocar um item errado ou sem correspondência, use **Corrigir Correspondência…** no menu do item. Renomear ou mover o arquivo faz o StarFlix tratá-lo como um item novo, identificado de novo no próximo exame.

### Arquivos repetidos

Arquivos do **mesmo filme** (mesmo código do TMDB; sem correspondência, mesmo título e ano) viram **um só item**. Os arquivos extras ficam registrados como repetidos, não voltam a aparecer a cada exame, e o progresso de exibição, minha lista, coleções e listas de reprodução se juntam no item que ficou.

## Séries

### Estrutura de pastas

```text
Séries/
├── Breaking Bad (2008)/
│   ├── Temporada 01/
│   │   ├── Breaking Bad S01E01.mkv
│   │   └── Breaking Bad S01E02.mkv
│   └── Temporada 02/
│       └── Breaking Bad S02E01.mkv
└── Friends/
    └── Season 1/
        └── Friends S01E01-E02.mkv
```

### Número do episódio

O arquivo **precisa** ter o número da temporada e do episódio. Arquivos sem ele são ignorados.

| Formato | Exemplo | Resultado |
|-|-|-|
| `SxxEyy` (S de 1 a 2 dígitos, E de 1 a 3) | `Show S01E05.mkv` | Temporada 1, episódio 5 |
| `SxxEyy` com separador | `Show S01 E02.mkv`, `Show.S01.E02.mkv` | Temporada 1, episódio 2 |
| `NxNN` (1 a 2 dígitos, `x`, 2 a 3 dígitos) | `Dark - 2x03.mkv` | Temporada 2, episódio 3 |
| Vários episódios | `Friends S01E03E04.mkv` | Episódios 3 e 4 |
| Intervalo | `Friends S01E01-E02.mkv`, `Show S01E05-07.mkv` | Episódios 1 e 2; 5, 6 e 7 |

- Maiúsculas e minúsculas tanto faz (`s01e05` vale).
- A **temporada vem sempre do nome do arquivo**, nunca do nome da pasta. Para especiais, use `S00E01`.
- Um intervalo com hífen preenche até 20 episódios a partir do primeiro.
- Se o **mesmo episódio** aparece em dois arquivos (por exemplo 1080p e 720p), o StarFlix **mantém o primeiro** que encontrou, na ordem alfabética, e ignora o outro.

### Nome da série

1. Se o arquivo está **dentro de uma pasta de série**, o nome dessa pasta (a primeira abaixo da pasta da biblioteca) é o nome da série.
2. Se o arquivo está direto na pasta da biblioteca ou numa pasta de temporada, vale o **texto antes do número do episódio** no nome do arquivo (`Show.S02E10.720p.mkv` → Show).
3. Se a própria pasta da biblioteca aponta para uma série (`Season 1/S01E01.mkv`), vale o **nome da pasta da biblioteca**.

Pastas reconhecidas como temporada, que **não** são tomadas como nome de série: `Season 1`, `Temporada 1`, `Saison 1`, `Staffel 1`, `S1` (com 1 ou 2 dígitos, com ou sem separador) e `Specials` ou `Especiais`.

O ano entre parênteses na pasta (`Breaking Bad (2008)`) ajuda a separar séries de mesmo nome. Sem ano na pasta, o StarFlix usa a única série já existente com aquele título.

> [!IMPORTANT]
> O nome da **pasta da série** é o que liga os episódios novos à série. Não renomeie a pasta depois de identificada: o próximo exame vai tratá-la como uma série nova.

### Identificação no TMDB

A série é buscada pelo nome (e ano, se houver), com a mesma regra dos filmes: primeiro resultado, e nova tentativa sem o ano. Para corrigir, use **Corrigir Correspondência…** no item.

## Outros Vídeos

Não há regra de nome. Cada vídeo, inclusive em subpastas, vira um item e o **título é o nome do arquivo sem a extensão**. Nada é buscado em agentes de metadados, e pastas como `extras` e `sample` **não** são ignoradas.

## Arquivos e pastas ignorados

| Regra | Vale para |
|-|-|
| Nomes começando com `.` | Todos os tipos |
| Pastas `extras`, `featurettes`, `sample`, `samples`, `trailers`, `behind the scenes`, `deleted scenes`, `interviews`, `scenes`, `shorts`, `other` | Filmes e Séries |
| Arquivos terminando em `sample` ou `trailer` (`Filme-trailer.mkv`, `x.sample.mkv`) | Filmes e Séries |
| Extensões fora de `.mp4 .mkv .avi .mov .webm .m4v .wmv .ts .flv .mpg .mpeg` | Todos os tipos |

Um filme chamado `Trailer Park Boys.mkv` passa: a palavra só é ignorada no **fim** do nome.

## Capas e imagens locais

Com a opção **Usar recursos locais** ligada na biblioteca, imagens na **pasta do próprio filme ou série** têm prioridade sobre as baixadas do TMDB:

| Imagem | Nomes aceitos |
|-|-|
| Pôster | `poster`, `folder`, `cover` |
| Fundo | `fanart`, `backdrop` |

- Extensões aceitas: `.jpg`, `.jpeg`, `.png`, `.webp`; tamanho máximo de 10 MB por imagem
- A pasta precisa ser **exclusiva** do item. Um `poster.jpg` na raiz da biblioteca, ou numa pasta de temporada, **não** vale
- Campos que você travou na edição do item não são trocados

```text
Filmes/
└── Matrix (1999)/
    ├── Matrix (1999).mkv
    └── poster.jpg
```

## Verificação

1. Rode **Examinar arquivos** na biblioteca ([Bibliotecas](Bibliotecas)).
2. Confira se o título, o ano e a capa de cada item batem com o esperado.
3. Itens sem capa ou com título cru indicam nome fora do padrão.

## Problemas comuns

| Sintoma | Causa | O que fazer |
|-|-|-|
| Filme com capa ou sinopse de outro filme | Sem ano no nome, ou homônimo | Inclua o ano no nome e use **Corrigir Correspondência…** |
| Título com lixo (`1080p`, nome do grupo) | Etiqueta fora da lista, ou nada antes dela | Use `Título (Ano)` |
| Filme sem ano no título quando tem ano no nome | O ano está colado em outras palavras | Coloque entre parênteses |
| Episódio não aparece | Nome sem `SxxEyy` ou `NxNN` | Renomeie com o número da temporada e do episódio |
| Episódios numa série "nova" duplicada | Pasta da série renomeada, ou nome diferente em cada arquivo | Padronize o nome da pasta da série |
| Série com o nome da pasta da biblioteca | A biblioteca aponta para dentro da série, e os arquivos não trazem o nome dela | Aponte a biblioteca para a pasta **acima** das séries |
| Só um dos dois arquivos de um episódio aparece | Repetido: o StarFlix mantém o primeiro | Mantenha um só arquivo por episódio (veja [Versões Otimizadas](Versões-Otimizadas)) |
| Especiais não aparecem | Sem `S00E01` no nome | Nomeie com temporada 0 |
| `poster.jpg` não é usado | Opção desligada, ou arquivo em pasta compartilhada | Ligue **Usar recursos locais** e coloque o arquivo na pasta do item |
| Item sem correspondência | Título não achado no TMDB | **Corrigir Correspondência…** no item |

## Próximos passos

[Agentes de Metadados](Agentes-de-Metadados) · [Bibliotecas](Bibliotecas) · [Coleções e Listas](Coleções-e-Listas)
