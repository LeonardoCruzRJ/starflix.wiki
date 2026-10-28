English version: [Libraries](EN-Libraries)

Uma biblioteca é um conjunto de pastas do servidor que o StarFlix examina e organiza como filmes, séries ou vídeos soltos. Crie, edite, examine e apague bibliotecas em **Configurações → Bibliotecas**.

## Antes de começar

- Entrar como **administrador**
- Ter as pastas de mídia **no próprio servidor** (disco local ou compartilhamento já montado, como `/mnt/filmes`). O StarFlix lê o disco do servidor; não lê o computador de onde você abre o navegador
- Nomear arquivos e pastas conforme [Nomes de Arquivos](Nomes-de-Arquivos)
- Cadastrar as chaves dos [Agentes de Metadados](Agentes-de-Metadados) para buscar capas e informações de filmes e séries

## Tipos de biblioteca

| Tipo | Para quê | Como identifica |
|-|-|-|
| **Filmes** | Um arquivo por filme | Título e ano no nome do arquivo (`Título (Ano)`), com consulta ao agente de metadados |
| **Séries** | Séries com temporadas e episódios | `Série/Temporada 01/Série S01E01`, com consulta ao agente |
| **Outros Vídeos** | Vídeos caseiros, cursos, clipes | Sem identificação nem metadados: cada arquivo, **inclusive em subpastas**, vira um item com o nome do arquivo como título; a miniatura é um quadro do vídeo |

> [!IMPORTANT]
> O **tipo** não pode ser alterado depois de criada a biblioteca. Para mudar de Filmes para Séries, crie outra biblioteca.

## Criar uma biblioteca

1. Abra **Configurações → Bibliotecas** e clique em **Adicionar biblioteca**.
2. Em **Selecione o tipo**, escolha Filmes, Séries ou Outros Vídeos.
3. Em **Adicionar pastas**, clique em **Procurar Pasta De Mídia**, navegue até a pasta e confirme. Repita para cada pasta.
4. Em **Geral**, dê um **Nome** à biblioteca (até 100 caracteres).
5. Em **Avançado**, ajuste as [opções](#opções-avançadas) ou deixe os padrões.
6. Clique em **Adicionar Biblioteca**.

O StarFlix começa a examinar a biblioteca na hora.

### Regras para as pastas

- A pasta precisa **existir no servidor**
- Uma pasta **não pode estar em duas bibliotecas**, nem dentro (ou por cima) da pasta de outra biblioteca. A comparação segue links simbólicos, então atalhos para o mesmo lugar contam como repetição
- Dentro da mesma biblioteca, uma pasta também não pode repetir nem conter outra já adicionada
- A biblioteca precisa de **pelo menos uma pasta**
- A primeira pasta da lista é a principal; as demais complementam a biblioteca

O navegador de pastas lista só pastas visíveis (sem ponto no início) e oferece atalhos para `/`, para a pasta pessoal do usuário do serviço e para as subpastas de `/mnt` e `/media`.

## O que o exame encontra

| Regra | Comportamento |
|-|-|
| Extensões aceitas | `.mp4`, `.mkv`, `.avi`, `.mov`, `.webm`, `.m4v`, `.wmv`, `.ts`, `.flv`, `.mpg`, `.mpeg` |
| Ocultos | Arquivos e pastas começando com `.` são ignorados |
| Subpastas | Percorridas por inteiro; links simbólicos são seguidos |
| Extras | Em Filmes e Séries, ignora as pastas `extras`, `featurettes`, `sample`, `samples`, `trailers`, `behind the scenes`, `deleted scenes`, `interviews`, `scenes`, `shorts` e `other`, e arquivos terminados em `sample` ou `trailer` |
| Outros Vídeos | Não ignora pastas de extras nem arquivos `sample`/`trailer` |

Um exame percorre estas etapas, nesta ordem (Outros Vídeos pula a identificação):

1. Verificar arquivos ausentes
2. Procurar arquivos novos
3. Processar os itens e analisar os arquivos com o ffprobe
4. Identificar filmes ou séries no agente de metadados

Só **um exame roda por vez**. Se você pedir outro durante um exame, o StarFlix recusa com o aviso "A biblioteca está sendo examinada. Aguarde o fim."

## Exames automáticos e manuais

- **Automático:** ao iniciar o serviço e depois a cada `STARFLIX_SCAN_INTERVAL` (padrão: 1 hora; veja [Configuração](Configuração))
- **Manual:** pelo botão **Examinar arquivos** da tela de Bibliotecas (todas as bibliotecas) ou pelo menu ⋮ de cada biblioteca

Um exame manual também tenta de novo, uma vez, as legendas que o SubDL não achou antes.

### Menu ⋮ da biblioteca

| Ação | O que faz |
|-|-|
| **Analisar** | Examina a biblioteca (arquivos novos e análise dos arquivos com o ffprobe) |
| **Examinar arquivos da biblioteca** | Procura arquivos novos e completa o que falta. Item que já tem capa e dados completos não é tocado |
| **Atualizar todas as Informações** | Refaz a correspondência de todos os itens no agente. Campos que você travou na edição de um item ficam como estão |
| **Esvaziar Lixeira** | Remove do StarFlix os itens cujo arquivo sumiu do disco |
| **Gerar miniaturas** | Gera as miniaturas da barra de progresso, mesmo com a opção desligada ([Miniaturas na Barra](Miniaturas-na-Barra)) |
| **Otimizar biblioteca** | Coloca na fila os itens sem versão otimizada válida ([Versões Otimizadas](Versões-Otimizadas)) |
| **Fixar / Desafixar** | Mostra ou esconde a biblioteca na **sua** barra lateral. É uma escolha de cada usuário; a biblioteca desafixada continua no Início, na busca e pelo endereço |

### Arquivos que sumiram

Todo exame começa removendo do StarFlix os itens cujos arquivos não existem mais. Os arquivos em si nunca são apagados. Há uma trava para discos desmontados: se nenhuma pasta da biblioteca está disponível (não existe ou está sem nenhum vídeo), **nada é removido**. Com várias pastas, os itens de uma pasta indisponível ficam, e só os de pastas disponíveis são limpos.

> [!TIP]
> Para mídia em compartilhamento de rede ou disco externo, monte o disco antes de o serviço iniciar. Assim o exame vê as pastas disponíveis desde a primeira passada.

## Opções avançadas

Valem para cada biblioteca e ficam em **Editar → Avançado**.

| Opção | Padrão | Efeito |
|-|-|-|
| **Visibilidade** | Incluir no Início e na busca global | Também há **Excluir do Início** e **Excluir do Início e da busca global** |
| **Agente** | TMDB | Fonte dos metadados. **Nenhum** usa só o nome do arquivo |
| **País de Certificação** | Brasil | País da classificação indicativa. Opções: Brasil, Estados Unidos, Reino Unido, Portugal, Espanha, França, Alemanha, Itália, Japão, Canadá, Austrália e México |
| **Usar títulos originais** | Desligado | Mostra o título original em vez do traduzido |
| **Preferir arte baseada no idioma da biblioteca** | Ligado | Usa pôster e logo no idioma configurado quando existirem |
| **Usar recursos locais** | Ligado | `poster.jpg`, `folder.jpg` e `cover.jpg` (e, em filmes e séries, `fanart.jpg` e `backdrop.jpg`) na pasta do item têm prioridade sobre a arte baixada |
| **Permitir correspondência com conteúdo explícito** | Desligado | Inclui conteúdo adulto nas buscas de metadados |
| **Detectar aberturas e créditos** | Ligado | Compara o áudio dos episódios para achar a abertura e procura a tela preta dos créditos ([Pular Abertura e Créditos](Pular-Abertura-e-Créditos)) |
| **Fonte de Avaliações** | TMDB | Nota exibida na página do item. IMDb e Rotten Tomatoes exigem a chave do **OMDb** |
| **Coleções** | Padrão | **Ocultar itens da coleção na aba Biblioteca** ou **Mostrar a coleção e os itens** ([Coleções e Listas](Coleções-e-Listas)) |
| **Ativar miniaturas de visualização** | Ligado | Gera a miniatura de cada vídeo a partir de um quadro do arquivo |
| **Gerar miniaturas da barra de progresso** | Desligado | Gera, durante o exame, os quadros que aparecem ao passar o mouse na barra do player. Usa CPU e disco |

> [!NOTE]
> Mudar o **País de Certificação** faz o próximo exame refazer os metadados da biblioteca. Mudar a preferência de **arte por idioma** refaz só a arte. Campos travados e edições de episódios são mantidos.

O idioma dos metadados não é escolhido por biblioteca: segue o idioma que um usuário escolheu por último e vale para o servidor inteiro ([Idiomas](Idiomas)).

### Mesclar itens recentemente adicionados

Na tela de Bibliotecas, a opção **Mesclar Itens Recentemente Adicionados** junta, no Início, os itens recentes do mesmo tipo de mídia em uma única fileira, em vez de uma por biblioteca. É uma configuração do servidor (desligada por padrão).

## Editar pastas e apagar

> [!WARNING]
> **Remover uma pasta** de uma biblioteca apaga do StarFlix os itens dela, junto com capas e progresso de exibição desses itens. Os arquivos no disco ficam. Os itens das demais pastas mantêm o progresso.

> [!WARNING]
> **Apagar a biblioteca** remove seus itens, capas e o progresso associado do StarFlix, e **não pode ser desfeito**. A mídia no disco não é afetada. A tela exige que você confirme marcando a caixa com o nome da biblioteca.

## Quem vê cada biblioteca

O administrador vê todas as bibliotecas. Os demais usuários só veem as que o administrador liberou ([Usuários, Perfis e Acesso](Usuários-Perfis-e-Acesso)).

## Verificação

Acompanhe o exame no log:

```bash
journalctl -u starflix -f
```

Ao terminar, abra a biblioteca no menu lateral: os itens aparecem com capa e título. Em **Editar**, a linha **Última atualização** mostra quando foi o último exame.

## Problemas comuns

| Sintoma | Causa | O que fazer |
|-|-|-|
| "Pasta não encontrada no servidor." | O caminho não existe no servidor ou está errado | Confira o caminho no servidor (`ls`) e use o navegador de pastas |
| "Essa pasta já é usada por outro acervo." ou "Essa pasta está dentro de outro acervo (ou contém um)." | A pasta repete ou aninha com outra biblioteca | Use pastas separadas, sem sobreposição |
| Biblioteca vazia depois do exame | Extensão não aceita, arquivos em pasta de extras ou pasta sem permissão de leitura | Confira as extensões e os nomes das pastas; veja o log |
| Filme com título ou capa errados | Nome do arquivo fora do padrão | Renomeie conforme [Nomes de Arquivos](Nomes-de-Arquivos) e rode **Examinar arquivos** |
| Itens sumiram depois de um exame | Arquivos apagados ou movidos do disco | Restaure os arquivos e examine de novo; os itens reaparecem no exame |
| Itens **não** sumiram, mesmo com os arquivos apagados | Disco desmontado: a trava de segurança impede a limpeza | Monte o disco ou use **Esvaziar Lixeira** depois |
| "A biblioteca está sendo examinada. Aguarde o fim." | Já existe um exame em andamento | Espere terminar |
| IMDb ou Rotten Tomatoes não aparecem como opção de avaliação | Falta a chave do OMDb | Cadastre-a em **Configurações → Agentes** |
| Não consigo trocar o tipo da biblioteca | O tipo é fixo | Crie uma nova biblioteca |
| Mídia em compartilhamento de rede não aparece | Compartilhamento não montado quando o exame rodou | Monte antes e examine de novo |

## Próximos passos

[Nomes de Arquivos](Nomes-de-Arquivos) · [Agentes de Metadados](Agentes-de-Metadados) · [Usuários, Perfis e Acesso](Usuários-Perfis-e-Acesso)
