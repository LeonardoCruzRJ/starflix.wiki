English version: [Customization](EN-Customization)

Deixe o StarFlix com a sua identidade visual: troque o logo e a animação de abertura, escolha quais fileiras aparecem no Início e em que ordem, e fixe as bibliotecas que cada pessoa quer ver na barra lateral.

## Antes de começar

- Logo, animação e **Destaques do Início** são do **servidor** e só o administrador altera
- Fixar bibliotecas na barra lateral é escolha de cada usuário
- O Android **não** usa o logo nem a animação do site ([App Android](App-Android))

## Logo e animação inicial

Em **Configurações → Servidor**, nos cartões **Logo do site** e **Animação inicial**. Cada arquivo é enviado e aplicado na hora, sem botão Salvar.

| Item | Formatos | Limite | Onde aparece |
|-|-|-|-|
| **Logo do site** | PNG, JPG, WebP, GIF ou SVG | 2 MB | Barra superior e telas de entrada (login e seleção de perfil) |
| **Animação inicial** | GIF, SVG, imagem, MP4 ou WebM | 25 MB | Ao abrir o site |

### Trocar o logo

1. Clique em **Trocar logo** e escolha o arquivo.
2. Confira a prévia na tela.

Para voltar ao original, clique em **Restaurar padrão** e confirme.

### Trocar a animação

1. Clique em **Trocar animação** e escolha o arquivo.
2. Para imagem, GIF ou SVG, ajuste a **Duração** (2 a 15 segundos; padrão 5). Vídeo toca até o fim, **sem som**, e não usa a duração.
3. Para desligar, desmarque **Mostrar a animação inicial ao abrir o site**.

**Restaurar padrão** volta à animação do StarFlix.

### Quando a animação aparece

A animação toca quando o navegador abre o site e **faz mais de 24 horas** que ela tocou ali. A conta é guardada no próprio navegador (`localStorage`), por isso cada navegador ou aparelho tem a sua.

### Regras dos arquivos

- O formato é reconhecido pelo **conteúdo**, não pela extensão. Um arquivo com a extensão trocada é recusado
- **SVG** com `<script>`, `foreignObject`, `iframe`, `embed`, `object`, atributos `on...`, `javascript:` ou links externos é recusado
- Cada envio cria um arquivo novo em `data/branding/` e apaga o anterior

> [!WARNING]
> A pasta `data/branding/` **não entra no backup** do StarFlix (que guarda só `starflix.db` e `avatars/`). Depois de restaurar ou migrar, envie o logo e a animação de novo, ou copie a pasta junto ([Backup e Restauração](Backup-e-Restauração)).

## Destaques do Início

O Início é feito de **fileiras** (Continue assistindo, Filmes Populares etc.). O administrador define quais aparecem, em que ordem e quantas, em **Configurações → Destaques do Início**. O layout vale para **todos os perfis**.

### Ajustar

1. Arraste as seções para mudar a ordem.
2. Desmarque as seções que não devem aparecer.
3. Em **Fileiras do TMDB**, escolha quantas fileiras de listas do TMDB entram (0 a 8).
4. Em **Máximo de fileiras no Início**, informe de 1 a 40.
5. Clique em **Salvar**.

**Restaurar** volta à ordem e às seções padrão e apaga o layout salvo.

### Seções

| Seção | O que mostra |
|-|-|
| **Continue assistindo** | O que o perfil começou e não terminou |
| **Em Cartaz (próximo episódio)** | O próximo episódio de cada série em andamento |
| **Minha Lista** | A lista do perfil |
| **Novos episódios** | Séries que o perfil já assistiu e ganharam episódio novo nos últimos 14 dias |
| **Porque você assistiu…** | Títulos relacionados ao último item concluído, só se existirem no servidor |
| **Filmes Adicionados Recentemente** / **Séries Adicionadas Recentemente** | Novidades por biblioteca (uma fileira por biblioteca; veja **Mesclar Itens Recentemente Adicionados** em [Bibliotecas](Bibliotecas)) |
| **Vídeos Adicionados Recentemente** | Novidades das bibliotecas de Outros Vídeos |
| **Gênero mais assistido** / **2º gênero mais assistido** | Os 2 gêneros que o perfil mais assistiu; sem histórico, os 2 maiores do acervo. Só entram gêneros com **6 itens ou mais** |
| **Mais Assistidos no Servidor** | Reproduções de todos os perfis nos últimos 30 dias |
| **Coleções** | Coleções do servidor |
| **Listas de reprodução recentes** | Listas de reprodução do usuário |

### Fileiras do TMDB

As listas do TMDB aparecem como **TMDB1, TMDB2…**. Cada uma mostra a próxima lista, na ordem abaixo, que tenha títulos **que existem no seu servidor**:

1. Em Cartaz nos Cinemas
2. Em Exibição Hoje
3. No Ar
4. Filmes Populares
5. Séries Populares
6. Filmes Mais Bem Avaliados
7. Séries Mais Bem Avaliadas
8. Em Alta na Semana

Sem a chave do TMDB ([Agentes de Metadados](Agentes-de-Metadados)), essas fileiras não aparecem. O idioma e a região das listas seguem o idioma escolhido ([Idiomas](Idiomas)).

### Regras do Início

| Regra | Valor |
|-|-|
| Máximo de fileiras | 12 sem layout salvo; de 1 a 40 com layout salvo |
| Itens por fileira | Até 20 |
| Fileira vazia | Some (a maioria precisa de pelo menos 1 item; as de gênero, de 6) |
| Repetição | O mesmo título aparece em **no máximo 2 fileiras** |
| Bibliotecas | Só as que o usuário pode ver e que não estão com **Visibilidade** escondida do Início ([Usuários, Perfis e Acesso](Usuários-Perfis-e-Acesso)) |
| Outros Vídeos | Só na fileira **Vídeos Adicionados Recentemente**; ficam fora das fileiras de TMDB, gênero e uso |

No app do celular, o destaque do topo mostra os itens da **primeira** fileira do Início, então a ordem escolhida aqui também define esse destaque.

## Barra lateral

Cada usuário escolhe as bibliotecas que aparecem na **sua** barra lateral com **Fixar / Desafixar**, no menu da biblioteca. Desafixar só tira o atalho: a biblioteca continua no Início, na busca e pelo endereço ([Bibliotecas](Bibliotecas)).

## Verificação

- [ ] O novo logo aparece na barra superior e em `/login`
- [ ] Em uma janela anônima, a animação toca ao abrir o site
- [ ] Depois de salvar os Destaques, o Início mostra as fileiras na nova ordem (recarregue o Início)
- [ ] Seções desmarcadas não aparecem

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| "Formato não aceito. Use …" ao enviar | Tipo fora da lista ou extensão trocada | Use um dos formatos da tabela |
| "O SVG contém scripts ou links externos…" | SVG com elementos bloqueados | Exporte o SVG sem scripts e sem links externos |
| "Arquivo grande demais" | Passou de 2 MB (logo) ou 25 MB (animação) | Reduza ou comprima |
| Animação não toca de novo | Já tocou no navegador nas últimas 24 horas | Limpe os dados do site ou use janela anônima |
| Logo e animação sumiram após restaurar backup | `data/branding/` não faz parte do backup | Envie os arquivos de novo |
| Fileira do TMDB não aparece | Sem chave do TMDB, ou nenhuma lista tem títulos no servidor | Cadastre a chave e examine as bibliotecas |
| Fileira de gênero não aparece | O gênero tem menos de 6 itens | Esperado |
| Fileira sumiu do Início | Vazia para aquele perfil, desmarcada nos Destaques ou acima do máximo de fileiras | Revise **Destaques do Início** |

## Próximos passos

[Bibliotecas](Bibliotecas) · [Coleções e Listas](Coleções-e-Listas) · [Idiomas](Idiomas) · [App Android](App-Android)
