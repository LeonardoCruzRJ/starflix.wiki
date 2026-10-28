English version: [Subtitles](EN-Subtitles)

O StarFlix mostra legendas **externas** (arquivos `.srt` ao lado do vídeo) e legendas de **texto embutidas** no arquivo, escolhe a legenda certa sozinho conforme suas preferências, baixa legendas do SubDL e permite ajustar o atraso e o estilo no player. Esta página explica cada parte e o que fazer quando uma legenda não aparece.

## Antes de começar

- Para **baixar** legendas: chave do SubDL cadastrada em **Configurações → Agentes** ([Agentes de Metadados](Agentes-de-Metadados))
- Para o download automático, os itens precisam estar **identificados** (com correspondência no TMDB); item sem correspondência não recebe legenda ([Bibliotecas](Bibliotecas))
- Para legendas embutidas, `ffmpeg` instalado no servidor ([Requisitos](Requisitos))
- Para baixar legendas, a pasta do vídeo precisa aceitar escrita pelo serviço

## Que legendas o StarFlix reconhece

| Tipo | O que é | Observação |
|-|-|-|
| **Externa** | Arquivo `.srt` na mesma pasta do vídeo | Só `.srt`; outros formatos externos (`.ass`, `.sub`) não aparecem |
| **Embutida (texto)** | Faixa de legenda dentro do `mkv`/`mp4` em `subrip`, `srt`, `ass`, `ssa`, `mov_text`, `webvtt` ou `text` | Extraída pelo `ffmpeg` na primeira vez que você a escolhe |
| **Embutida (imagem)** | Faixas como PGS e VobSub | **Não aparecem**: não dá para converter imagem em texto |

O StarFlix converte tudo para WebVTT. A conversão fica em `data/subs` (arquivos `ext_*.vtt` e `emb_*.vtt`); os que passam de **30 dias** são apagados pela limpeza periódica e refeitos quando preciso. Arquivos `.srt` em UTF-8, Windows-1252 (`cp1252`) ou Latin-1 são lidos sem configuração.

### Como nomear uma legenda externa

O nome precisa começar **exatamente** com o nome do vídeo (sem a extensão). Depois dele podem vir marcas de idioma e de tipo, separadas por ponto, sublinhado, espaço ou hífen:

```text
Filmes/
├── Matrix (1999).mkv
├── Matrix (1999).srt
├── Matrix (1999).pt-BR.srt
├── Matrix (1999).en.srt
└── Matrix (1999).en.forced.srt
```

As marcas aceitas são códigos de idioma (`pt`, `por`, `en`, `pt-BR`), nomes de idioma (`english`, `portugues`, `brazilian`) e as palavras `forced`, `sdh`, `cc`, `hi` e `default`.

> [!NOTE]
> Se sobrar no nome algo que não seja marca de idioma ou de tipo, o arquivo é ignorado. Por isso `Toy Story 2.srt` não é legenda de `Toy Story`, e a legenda de `S01E1` não é usada no `S01E10`.

O texto que o menu mostra depois de **Ext ·** é essa marca (por exemplo, `Ext · pt-BR`); sem marca, mostra o nome do arquivo.

## Escolher a legenda no player (site)

1. Abra um filme ou episódio e toque na tela para mostrar os controles.
2. Abra os **ajustes** do player.
3. Em **Legendas**, escolha **Desativadas**, uma legenda **Ext ·** ou uma faixa embutida (o nome da faixa aparece em maiúsculas).

A legenda é desenhada pelo próprio player, por isso o atraso e o estilo valem para qualquer legenda, externa ou embutida.

## Ajustar o atraso

Quando a legenda aparece cedo ou tarde demais, use **Atraso da legenda** nos ajustes do player:

| Ação | Efeito |
|-|-|
| Botão **+** ou tecla **H** | **Atrasa** a legenda em 0,1 s (valor positivo = a legenda aparece mais tarde) |
| Botão **−** ou tecla **G** | **Adianta** a legenda em 0,1 s |
| Segurar o botão ou a tecla | Muda 0,5 s por vez |
| **Zerar** | Volta a 0 |

- O limite é de **±300 segundos**, em passos de 0,1 s
- Precisa haver uma legenda ativa; sem ela o player avisa **Ative uma legenda para ajustar o atraso**
- O atraso é salvo **por vídeo e por legenda** e vale para **todos os perfis**; ao zerar, o registro é apagado
- O ajuste não altera o arquivo `.srt`

## Estilo da legenda

Em **Estilo da legenda…**, nos ajustes do player, cada perfil escolhe:

| Opção | Valores (padrão em negrito) |
|-|-|
| **Tamanho** | Pequeno, **Médio**, Grande, Muito grande |
| **Cor** | **Branco**, Amarelo, Ciano, Verde |
| **Fundo** | Nenhum, **Sombra**, Caixa translúcida |
| **Altura** | Baixa, **Média**, Alta |

A escolha é salva no perfil na hora. Os mesmos campos estão em **Conta → Configurações** e valem também nos [apps Android](App-Android), que carregam o estilo do perfil ao abrir o player.

## Escolha automática da legenda

Em **Conta → Configurações → Opções de áudio e legenda** você diz como o StarFlix escolhe faixas ao começar a reproduzir:

| Opção | O que faz |
|-|-|
| **Seleciona automaticamente faixas de áudio e legenda** | Liga ou desliga tudo abaixo. Desligada, o player não escolhe nada e a legenda começa desativada |
| **Idioma de áudio preferido** | Escolhe a faixa de áudio nesse idioma, se existir |
| **Idioma de legenda preferido** | Idioma da legenda a escolher |
| **Selecionar modo de legenda automaticamente** | **Selecionado manualmente**, **Desligadas**, **Somente forçadas** ou **Com áudio estrangeiro** |
| **Pesquisa de legendas para deficientes auditivos (SDH)** | Preferir legendas **padrão** (padrão) ou **SDH** |
| **Pesquisar por legenda forçada** | Preferir legendas **não forçadas** (padrão) ou **forçadas** |

Como cada modo funciona:

- **Selecionado manualmente:** liga a melhor legenda no idioma preferido, se houver; sem idioma preferido, não liga nenhuma
- **Desligadas:** nenhuma legenda é ligada
- **Somente forçadas:** liga uma legenda forçada, de preferência no idioma escolhido
- **Com áudio estrangeiro:** liga uma legenda **completa** no idioma preferido (português, se nenhum foi escolhido) apenas quando o áudio tocado está em **outro** idioma

Entre várias legendas do mesmo idioma, ganham as que combinam com suas preferências de forçada e SDH. O StarFlix reconhece forçada e SDH pelo **nome** da legenda (`forced`, `forçada`, `sdh`, `hi`, `deficientes`). Idiomas reconhecidos: português, inglês, espanhol, francês, alemão, italiano, japonês, coreano, chinês e russo.

> [!NOTE]
> A configuração da conta só vale com a seleção automática ligada **e** quando o item não tem preferência própria. Uma preferência de áudio/legenda definida na edição do filme, da série ou da temporada (**Editar → Avançado**) vence a da conta, e a da temporada vence a da série. Idioma e legenda escolhidos na página de detalhe do item também são usados ao tocar.

## Baixar legendas do SubDL automaticamente

Com a chave do SubDL cadastrada, o StarFlix baixa legendas sem você pedir:

- logo que um item termina de ser identificado
- na etapa **Baixando legendas** de cada exame da biblioteca, inclusive o periódico e o de uma biblioteca nova

Regras do download:

| Regra | Detalhe |
|-|-|
| **Idioma** | O da interface do servidor ([Idiomas](Idiomas)); a tabela de códigos está em [Agentes de Metadados](Agentes-de-Metadados#idioma-dos-agentes) |
| **Onde grava** | Ao lado do vídeo, como `<nome do vídeo>.<idioma>.srt` (por exemplo, `Matrix (1999).pt-BR.srt`) |
| **Quantas** | **Uma** legenda por filme ou episódio |
| **Legenda forçada** | Baixa também `<nome>.<idioma>.forced.srt`, só quando o arquivo tem **áudio no idioma configurado** (filme dublado) e o SubDL tem uma forçada |
| **Já tem legenda?** | Nada é baixado se o vídeo já tem legenda no idioma: arquivo ao lado (inclusive sem marca de idioma) ou faixa de texto embutida |
| **Episódios** | Só legendas do episódio ou pacotes de temporada que o contenham; o arquivo certo é extraído do pacote |
| **Escolha** | As candidatas são ordenadas pela semelhança com o título, o ano ou `SxxExx`; o StarFlix testa até 3 |

### Tentativas e limites

- Cada arquivo é tentado **uma vez** no exame automático. **Examinar arquivos** (manual) tenta de novo o que ainda falta, desde que a tentativa anterior tenha mais de **7 dias**, uma vez por exame ([Bibliotecas](Bibliotecas))
- Por exame: até **500 buscas** e **150 downloads**
- Por dia (contado em UTC): até **1700 buscas**, somando todos os exames e as buscas manuais
- Se o SubDL avisa que a cota acabou, as buscas ficam bloqueadas até o dia (UTC) virar
- Erro de rede, de cota ou de chave **encerra a etapa** sem marcar o item como tentado; o que faltou fica para o próximo exame
- Arquivos de legenda maiores que 3 MB (ou pacotes maiores que 8 MB) são recusados

## Buscar uma legenda manualmente

Quando a automática não achou, ou achou uma ruim, você escolhe a legenda em uma lista.

**No site** (somente administradores):

1. No player, abra os **ajustes**.
2. Clique em **Buscar legenda…**.
3. Escolha o **Idioma** (qualquer um dos 11 do SubDL, não só o da interface).
4. Clique na legenda desejada.

A janela mostra até 40 resultados com o nome da versão, o autor, o número de downloads e as marcas **SDH**, **Forçada** e **pacote de temporada**. Ao clicar, o StarFlix baixa, grava ao lado do vídeo (substituindo a de mesmo nome) e **ativa** a legenda.

Também na janela:

- **Buscas hoje: N/1700** mostra o orçamento do dia
- O resultado fica em cache por **24 horas**; **Buscar de novo** refaz a consulta
- **Remover \<arquivo\>** apaga uma legenda baixada pelo StarFlix (`<nome>.<idioma>[.forced].srt`) e o atraso salvo dela. Legendas que você colocou à mão não podem ser removidas por aqui. Só administradores removem

> [!NOTE]
> A legenda removida não é baixada de novo pela busca automática. Um **Examinar arquivos** manual pode baixá-la outra vez depois de 7 dias.

**No app Android:** abra **Legendas** no player e escolha **Encontrar Legendas**. No celular há seleção de idioma; a lista traz a versão, o autor e as marcas de forçada e pacote, e a opção **Buscar de novo**.

## Legendas nos apps Android

- O player lista **Desativadas**, as legendas externas e as embutidas de texto
- O **estilo** (tamanho, cor, fundo e altura) vem do perfil
- O app **não** tem ajuste de atraso nem escolha automática pelas preferências da conta: você escolhe a legenda no player
- Na TV, a escolha fica nos ícones da barra superior do player ([App da TV](App-TV)); no celular, no botão de legendas ([App do Celular](App-Celular))

## Verificação

- [ ] Um `.srt` com o nome certo ao lado do vídeo aparece como **Ext ·** em **Legendas**
- [ ] A legenda ativada aparece na tela e acompanha a fala
- [ ] **H** e **G** deslocam a legenda e o valor aparece em **Atraso da legenda**
- [ ] Mudar o **Estilo da legenda** altera a legenda na hora
- [ ] Com a chave do SubDL, **Examinar arquivos** grava um `<nome>.<idioma>.srt` ao lado de um filme sem legenda
- [ ] **Buscar legenda…** lista resultados e ativa a escolhida

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| O `.srt` não aparece no player | O nome não começa com o nome exato do vídeo, ou sobrou texto que não é idioma nem marca de tipo | Renomeie: `<nome do vídeo>.<idioma>.srt` |
| A legenda embutida não aparece | Faixa de **imagem** (PGS, VobSub) | Use uma legenda externa ou do SubDL |
| Acentos errados | Arquivo em outra codificação que não UTF-8, Windows-1252 ou Latin-1 | Salve o `.srt` em UTF-8 |
| Legenda adiantada ou atrasada | Versão de legenda de outro lançamento | Ajuste o **Atraso da legenda** ou busque outra versão |
| Texto estranho como `{\an8}` | Tag de posição de uma legenda antiga | O StarFlix já remove essas tags; recarregue o player. Se persistir, troque a legenda |
| Nenhuma legenda baixada | Sem chave do SubDL, item sem correspondência, limite diário atingido, ou já havia legenda no idioma | Cadastre a chave, corrija a correspondência, espere o dia (UTC) virar |
| **Configure a chave do SubDL em Configurações → Agentes.** | Busca manual sem chave | Cadastre a chave ([Agentes de Metadados](Agentes-de-Metadados)) |
| **Item sem correspondência: corrija a correspondência antes de buscar legendas.** | O item não foi identificado | Corrija a correspondência do item ([Bibliotecas](Bibliotecas)) |
| **Sem permissão para gravar na pasta do vídeo.** | A pasta não aceita escrita pelo serviço | Dê permissão de escrita à pasta; o log mostra `legenda: sem permissão para gravar` |
| **Resultado expirado** ao escolher uma legenda | A lista de resultados tem mais de 24 horas ou foi perdida | Clique em **Buscar de novo** |
| O botão **Buscar legenda…** não aparece | Você não é administrador | Peça a um administrador, ou use o app |
| A legenda não liga sozinha | Seleção automática desligada, modo **Desligadas**, ou nenhuma legenda no idioma preferido | Ajuste em **Conta → Configurações** |
| Uma legenda baixada errada | O SubDL escolheu a versão errada | **Buscar legenda…**, escolha outra (substitui a atual), ou **Remover** |

## Próximos passos

[Reprodução](Reprodução) · [Agentes de Metadados](Agentes-de-Metadados) · [Idiomas](Idiomas) · [Bibliotecas](Bibliotecas) · [Pular Abertura e Créditos](Pular-Abertura-e-Créditos) · [Atalhos e Controle Remoto](Atalhos-e-Controle-Remoto)
