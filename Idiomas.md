English version: [Languages](EN-Languages)

O StarFlix fala 10 idiomas. Cada perfil escolhe o idioma da **interface**; o idioma dos **metadados** (títulos, sinopses, capas, elenco) e das legendas baixadas segue o idioma escolhido por último e vale para o **servidor inteiro**.

## Antes de começar

- Qualquer usuário pode trocar o idioma; não é preciso ser administrador
- Para os metadados mudarem, as chaves dos [Agentes de Metadados](Agentes-de-Metadados) precisam estar cadastradas
- Troque o idioma **com login**: sem login só a interface muda, e os metadados ficam como estão

## Idiomas disponíveis

| Idioma | Código |
|-|-|
| Português (Brasil) | `pt-BR` (idioma-fonte, o padrão final) |
| English | `en-US` |
| Español | `es-ES` |
| Русский | `ru-RU` |
| Français | `fr-FR` |
| Deutsch | `de-DE` |
| Italiano | `it-IT` |
| 日本語 | `ja-JP` |
| 简体中文 | `zh-CN` |
| Türkçe | `tr-TR` |

> [!NOTE]
> As traduções foram feitas por IA e podem conter erros. Quem quiser corrigir um texto ou revisar um idioma encontra o caminho em [Traduzir o StarFlix](Traduzir-o-StarFlix).

## Como o StarFlix escolhe o idioma

O primeiro item da lista que existir vale:

1. Idioma salvo no **perfil** em uso
2. Idioma salvo na **conta**
3. Cookie `sf_lang` do navegador (válido por 1 ano)
4. Idioma do navegador (`Accept-Language`), por exemplo `pt`, `en-GB` ou `ja`; qualquer variante vira o idioma suportado da mesma língua
5. `pt-BR`

Não existe idioma padrão do servidor. As telas de `/setup` e `/login` não têm perfil nem conta, então seguem o cookie ou o idioma do navegador.

Se um texto faltar na tradução, o StarFlix usa o inglês e, na falta dele, o português.

## Trocar o idioma

1. Abra **Conf. Pessoais → Configurações**.
2. Em **Idioma preferido**, escolha o idioma.

A interface muda na hora, sem sair da página. A escolha fica no **perfil** em uso e no cookie do navegador; cada perfil da conta pode ter o seu.

## O que muda além da interface

Quando você troca o idioma **com login**, o servidor também:

| Item | O que acontece |
|-|-|
| Agentes | TMDB, TVDB e SubDL passam para o novo idioma ([tabela de códigos](Agentes-de-Metadados#idioma-dos-agentes)) |
| Metadados | Nova varredura das bibliotecas de **Filmes** e **Séries**: título, sinopse, gênero, capa, elenco, temporadas e episódios |
| Início | As listas do TMDB passam para o idioma e a região do novo idioma (`pt-BR` usa `BR`) |
| Legendas | Novas buscas no SubDL usam o idioma novo |
| Biografias | As biografias de artistas já gravadas são refeitas na próxima visita à página |

O que **não** muda:

- Bibliotecas de **Outros Vídeos** (não têm metadados)
- **Campos travados** e edições manuais de episódios
- Seus idiomas preferidos de **áudio e legenda** do player, que são configurações à parte ([Legendas](Legendas))

> [!IMPORTANT]
> O idioma dos metadados é **um só para o servidor**. Se uma pessoa troca para inglês e outra volta para português, a última troca vence e os títulos de todos mudam de novo. Em casa com idiomas diferentes, combinem um idioma para os metadados; a interface continua individual.

### Quanto demora

- A varredura roda em segundo plano; durante ela alguns itens ainda aparecem no idioma antigo
- Se já houver um exame em andamento, a varredura começa quando ele terminar
- O StarFlix **guarda** os metadados de cada idioma usado (tabela `meta_cache`, capas em `data/posters/_lang/<idioma>/`). Voltar a um idioma já usado reaproveita o que está guardado e só busca o que nunca foi buscado nele
- Quando a sinopse não existe no idioma, vale a versão em inglês

> [!TIP]
> As capas guardadas por idioma ocupam disco em `data/posters/_lang/`. O [backup](Backup-e-Restauração) não leva essa pasta.

## Formatos

Datas, horas, números e plurais seguem o idioma ativo:

| Formato | `pt-BR` | `en-US` |
|-|-|-|
| Data longa | 4 de junho de 2026 | June 4, 2026 |
| Data e hora | 26/10/2026 14:30 | 10/26/2026 14:30 |

Os avisos de erro do servidor também chegam no idioma da pessoa.

## Apps Android

- **Dentro do app**, as telas do StarFlix são as do site e seguem o idioma do **perfil** em uso
- **Textos nativos** (conexão, pareamento, player) existem nos mesmos 10 idiomas e seguem o idioma do Android; a partir do Android 13, o idioma do app também pode ser escolhido em **Configurações do Android → Apps → StarFlix → Idioma**

Veja [App Android](App-Android).

## Verificação

- [ ] Ao trocar o idioma, os textos do menu mudam sem recarregar a página
- [ ] Em outro navegador, `/login` abre no idioma do navegador
- [ ] Depois de alguns minutos, títulos e sinopses das bibliotecas de filmes e séries estão no idioma novo
- [ ] Voltar ao idioma anterior é mais rápido que a primeira troca

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| Interface em idioma diferente do esperado | O perfil em uso tem outro idioma salvo | Troque em **Conf. Pessoais → Configurações** com esse perfil |
| `/login` no idioma errado | Sem perfil nem conta, vale cookie ou idioma do navegador | Entre e troque o idioma, ou ajuste o idioma do navegador |
| Títulos e sinopses não mudaram | Troca feita sem login, ou varredura ainda em andamento | Troque logado e aguarde a varredura terminar |
| Itens continuam no idioma antigo | Campos travados ou edição manual | Destrave o campo no item ([Bibliotecas](Bibliotecas)) |
| Sinopse em inglês | O TMDB não tem tradução no seu idioma | Esperado; o StarFlix usa o inglês |
| Metadados mudaram de idioma sozinhos | Outra pessoa trocou o idioma | O idioma dos metadados é do servidor; combinem um idioma |
| Sinopse e título em idioma misto | Varredura incompleta | Rode **Examinar arquivos** na biblioteca |

## Próximos passos

[Agentes de Metadados](Agentes-de-Metadados) · [Legendas](Legendas) · [Personalização](Personalização) · [Traduzir o StarFlix](Traduzir-o-StarFlix)
