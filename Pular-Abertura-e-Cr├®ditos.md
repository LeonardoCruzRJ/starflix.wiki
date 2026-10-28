English version: [Skip Intro and Credits](EN-Skip-Intro-and-Credits)

O StarFlix mostra o botão **Pular abertura** durante a abertura de um episódio e o cartão **Próximo episódio** quando os créditos começam. Os marcadores vêm dos capítulos do arquivo, da detecção automática ou da marcação manual. Esta página explica de onde eles vêm, como ajustar o comportamento e como corrigi-los.

## Antes de começar

- Vale só para **episódios** de bibliotecas de **Séries**; filmes não têm marcadores
- Para a **detecção automática**: `fpcalc` (pacote `libchromaprint-tools`) ou um `ffmpeg` com o muxer `chromaprint` ([Requisitos](Requisitos)). Para os créditos, `ffmpeg`
- Para marcar à mão ou corrigir: conta de **administrador**

## Como o StarFlix descobre os marcadores

Cada episódio pode ter um marcador de **abertura** (início e fim) e um de **créditos** (início). Quando há mais de uma fonte, a de cima vence:

| Ordem | Fonte | Como funciona |
|-|-|-|
| 1 | **Manual** | Você marca no player ou na edição do episódio. Nenhuma detecção sobrescreve |
| 2 | **Capítulos** | O arquivo tem capítulos com nome de abertura ou créditos |
| 3 | **Automática** | O servidor compara o áudio dos episódios (abertura) e procura tela preta (créditos) |

### Capítulos do arquivo

O StarFlix lê os capítulos que o `ffprobe` encontra e reconhece pelo nome:

| Marcador | Nomes reconhecidos (maiúsculas e minúsculas não importam) | Regra extra |
|-|-|-|
| **Abertura** | `intro`, `introduction`, `introdução`, `opening`, `abertura`, `op` | O capítulo dura de 5 a 240 segundos |
| **Créditos** | `credits`, `créditos`, `ending`, `encerramento`, `end credits`, `ed` | O capítulo começa depois da metade do episódio |

Se os capítulos mudarem, o marcador de capítulo é atualizado; um marcador manual nunca é alterado.

### Detecção automática

Em bibliotecas de **Séries**, a etapa **Detectando aberturas** do exame faz o seguinte, **por temporada**:

- **Abertura:** gera uma impressão de áudio dos **primeiros 10 minutos** de cada episódio e procura um trecho **igual** entre episódios vizinhos. O trecho precisa durar de **15 a 120 segundos**. Se um episódio não tem par entre os vizinhos (por exemplo, a temporada tem um arquivo só), ele é comparado com até 2 episódios de outras temporadas da série
- **Créditos:** procura o **último trecho de tela preta** (a partir de 0,8 s) na parte final do episódio, em vídeos de pelo menos 5 minutos. Tem confiança baixa, por isso o resultado pode errar

A detecção roda com prioridade mínima de CPU e disco (`nice` e `ionice`) para não atrapalhar o servidor. Cada temporada só é refeita quando **muda o número de arquivos** dela.

Para ligar ou desligar, abra a biblioteca em **Editar → Avançado** e use **Detectar aberturas e créditos** (ligada por padrão) ([Bibliotecas](Bibliotecas)).

> [!NOTE]
> Sem `fpcalc` nem `ffmpeg` com `chromaprint`, o painel avisa que a detecção automática de **aberturas** está desligada e só valem os capítulos e a marcação manual.

## Pular abertura no player

Ao entrar na janela da abertura, o botão **Pular abertura** aparece e leva ao fim dela. O comportamento depende da sua preferência em **Conta → Configurações → Pular abertura** ([Usuários, Perfis e Acesso](Usuários-Perfis-e-Acesso)):

| **Ao chegar na abertura de um episódio** | Efeito |
|-|-|
| **Perguntar** (padrão) | Mostra o botão por 8 segundos; no site, a tecla **S** também pula |
| **Pular sempre** | Salta sozinho para o fim da abertura e mostra **Abertura pulada** |
| **Nunca** | Não mostra botão nem pula |

Se você voltar para dentro da janela da abertura, o botão aparece de novo. A preferência é do **perfil**.

## Próximo episódio

Quando os créditos começam, aparece o cartão **Próximo episódio**. A opção **Reproduzir o próximo episódio automaticamente** (**Sim, com contagem regressiva** ou **Não, só mostrar o botão**) define o que acontece:

- **Sim** (padrão): contagem de **10 segundos** e a troca é automática. A contagem **espera** se o vídeo estiver pausado e dá para **cancelar**
- **Não:** o cartão só mostra o botão; o episódio seguinte só começa se você clicar nele

O cartão não aparece se não houver próximo episódio, nem quando há uma **fila de reprodução** ativa (a fila tem prioridade). Ao terminar o episódio com a opção em **Não** e um marcador de créditos, o player volta para a página da série em vez de tocar o seguinte.

### Episódio sem marcador de créditos

Sem marcador de créditos, o StarFlix assume que eles começam **45 segundos antes do fim** (ou aos **90%** da duração, o que ficar mais tarde) em episódios de **5 minutos ou mais**. Em vídeos mais curtos não há cartão.

## Marcar ou corrigir à mão (administrador)

**No player:**

1. Abra o episódio e, nos **ajustes**, vá a **Marcar abertura/créditos**.
2. Escolha **Abertura** ou **Créditos** na lista.
3. Chegue ao início e clique em **Início aqui**.
4. Chegue ao fim e clique em **Fim aqui**.

O marcador é salvo ao marcar o fim; o fim precisa ser **depois** do início e não pode passar da duração do episódio. **Remover** apaga o marcador.

**Na edição do episódio:** em **Editar → Informações**, a seção **Marcadores** tem os campos **Início (m:ss)** e **Fim (m:ss)** (ou segundos) para a abertura e para os créditos, com **Salvar** e **Remover**.

### Aplicar a toda a temporada

Se a abertura tem sempre o mesmo ponto, marque um episódio e use **Aplicar à temporada**:

1. Na seção **Marcadores**, preencha o marcador e salve.
2. Se os episódios começam em tempos diferentes, digite um deslocamento em **Desloc. (s)** (por exemplo, `-5`; máximo de ±600 segundos).
3. Clique em **Aplicar** e confirme.

O marcador é copiado para os **outros episódios da temporada** e **substitui** os que já existem, inclusive manuais. A mensagem mostra em quantos episódios foi aplicado.

## Nos apps Android

- O botão **Pular abertura** e o cartão **Próximo Episódio** aparecem no canto inferior direito e seguem a preferência do **perfil** (Perguntar, Pular sempre, Nunca)
- A contagem de 10 segundos também espera com o vídeo pausado. Para interrompê-la, use **Voltar** na TV ou **Cancelar** no celular
- Os apps usam os mesmos marcadores e a mesma regra dos 45 segundos finais
- O app **não** permite marcar abertura ou créditos; faça isso pelo site

## Verificação

- [ ] Em **Editar → Informações** de um episódio, a seção **Marcadores** mostra a abertura (ou você a cria)
- [ ] No player, ao chegar na abertura, aparece **Pular abertura** e o clique leva ao fim dela
- [ ] Perto do fim do episódio aparece o cartão **Próximo episódio** com a contagem
- [ ] Em **Pular sempre**, a abertura é pulada sem clicar

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| Nenhum botão **Pular abertura** | Sem marcador (a detecção não achou), preferência em **Nunca**, ou o item é um filme | Marque a abertura à mão e confira **Conta → Configurações → Pular abertura** |
| A detecção automática não funciona | Sem `fpcalc` nem `ffmpeg` com `chromaprint`, ou a opção **Detectar aberturas e créditos** está desligada | `sudo apt install -y libchromaprint-tools` e examine a biblioteca; confira **Editar → Avançado** |
| A abertura não foi achada em um episódio | O episódio não tem trecho de áudio igual ao dos vizinhos (de 15 a 120 s), ou a temporada tem poucos arquivos | Marque à mão e use **Aplicar à temporada** |
| O marcador está um pouco fora do ponto | Detecção automática (créditos têm confiança baixa) | Corrija à mão: o marcador manual passa a valer |
| A temporada não foi analisada de novo | A detecção só refaz a temporada quando muda o número de arquivos | Marque à mão, ou adicione/remova um arquivo e examine |
| Cartão **Próximo episódio** não aparece | Último episódio, fila de reprodução ativa, ou vídeo com menos de 5 min sem marcador de créditos | Marque os créditos à mão ou limpe a fila |
| O episódio seguinte começa sozinho e eu não quero | **Reproduzir o próximo episódio automaticamente** em **Sim** | Troque para **Não, só mostrar o botão** |
| **Aplicar à temporada** apagou marcadores bons | A ação substitui os marcadores dos outros episódios | Remarque os episódios afetados |

## Próximos passos

[Reprodução](Reprodução) · [Legendas](Legendas) · [Miniaturas na Barra](Miniaturas-na-Barra) · [Bibliotecas](Bibliotecas) · [App da TV](App-TV) · [Atalhos e Controle Remoto](Atalhos-e-Controle-Remoto)
