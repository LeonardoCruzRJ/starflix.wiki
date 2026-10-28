English version: [Optimized Versions](EN-Optimized-Versions)

Uma **versão otimizada** é uma cópia do filme ou episódio em um formato que praticamente todo aparelho toca direto (H.264, até 1080p, áudio AAC estéreo). O StarFlix a gera sozinho em horário de pouco uso, para que aparelhos fracos não precisem de *transcode* na hora de assistir. O arquivo original nunca é alterado. Esta página explica quando ela é criada, como controlar e como resolver problemas.

## Antes de começar

- `ffmpeg` e `ffprobe` instalados ([Requisitos](Requisitos))
- Arquivos já analisados pelo scanner ([Bibliotecas](Bibliotecas)); item sem análise não entra na fila
- Espaço livre em `data/optimized` ([Configuração](Configuração)): a geração só começa se houver pelo menos `STARFLIX_MIN_FREE_GB` livres (5 GB por padrão)
- Conta de **administrador** para configurar, pedir e remover

## O que é gerado

| Item | Valor |
|-|-|
| Arquivo | `data/optimized/<tipo>/<id>.mp4` (`movie` ou `episode`, e o número do item) |
| Vídeo | H.264 perfil `high`, nível 4.1, 8 bits, 4:2:0, **até 1080p** (`crf 20`, `preset medium`) |
| Áudio | Só a **primeira faixa**, em AAC estéreo a 160 kbps |
| Legendas | Nenhuma: continuam vindo dos arquivos e das faixas do original ([Legendas](Legendas)) |
| Início | `faststart`: o arquivo começa a tocar sem baixar tudo |

Três casos mudam o trabalho:

- **Vídeo já em H.264 de 8 bits, SDR e até 1080p:** o vídeo é **copiado** (rápido, em minutos); só o áudio é refeito
- **Outros vídeos** (HEVC, 10 bits, mais de 1080p): são **recodificados**, o que pode levar horas por arquivo
- **HDR e Dolby Vision:** são convertidos para SDR (tone-map), reduzidos a no máximo 1080p. Sem filtro de tone-map no `ffmpeg`, o item é **ignorado**, porque as cores sairiam erradas ([Reprodução](Reprodução#hdr-e-dolby-vision))

Depois de gerar, o StarFlix confere a saída: duração com diferença de no máximo 1 segundo do original, vídeo H.264 e `yuv420p`. Se algo falhar, o arquivo é descartado.

## Quando o StarFlix as usa

Ao reproduzir, se o original **não tocaria direto** no aparelho e existe uma versão otimizada **válida**, o servidor a entrega em direct play. As condições estão em [Reprodução](Reprodução#versões-otimizadas) (sem qualidade escolhida, faixa de áudio padrão e aparelho que aceita `mp4`, H.264 e AAC).

A versão deixa de valer quando o original muda de **tamanho ou data** ou quando o arquivo otimizado some. Nesse caso ela é apagada na próxima tentativa de tocar e o item volta à fila.

## Geração automática

A geração automática só acontece se você **marcar aparelhos** e respeita um **horário**.

### 1. Marque os aparelhos

No Painel, no cartão **Aparelhos**, marque **Precisa tocar sem transcode** nos aparelhos que não podem receber conversão ([Pareamento e Aparelhos](Pareamento-e-Aparelhos)). São candidatos os itens que algum desses aparelhos só tocaria com remux ou transcode. **Sem nenhum aparelho marcado, a fila automática fica vazia.**

### 2. Defina o horário e o limite

Em **Configurações → Reprodução**:

| Opção | Padrão | Efeito |
|-|-|-|
| **Otimizar de** / **até** | 02:00 às 07:00 | Janela em que o servidor converte, na **hora local do servidor**. Pode atravessar a meia-noite (por exemplo, 23:00 às 06:00). **Início igual ao fim** = o dia todo |
| **Limite das otimizadas (GB, 0 = sem limite)** | 0 | Ao atingir o total de gigabytes ocupado pelas versões prontas, o servidor para de gerar |

### 3. Como o servidor trabalha

- Uma conversão por vez, com prioridade mínima de CPU e disco (`nice` e `ionice`)
- O servidor verifica o que fazer **uma vez por minuto**, no mesmo laço da limpeza de sessões (`STARFLIX_TRANSCODE_CLEAN_INTERVAL`, 60 s por padrão; com `0`, esse laço, e com ele a geração, para ([Configuração](Configuração)))
- Ordem da fila: **1)** itens do **Continuar assistindo** e da **Minha Lista**; **2)** próximos episódios de séries em andamento e séries da Minha Lista; **3)** o resto, do mais novo ao mais antigo
- O arquivo repetido (outro item apontando para o mesmo arquivo) reaproveita a versão já pronta

A conversão é **interrompida na hora** quando:

- alguém começa uma reprodução com **transcode** (o item volta à fila sem gastar tentativa)
- a janela de horário termina
- o limite de GB ou o espaço livre mínimo é atingido
- você clica em **Pausar** no Painel

### Falhas e itens ignorados

Cada item tem até **3 tentativas**. Depois da terceira falha, ele fica **ignorado** e o motivo aparece no Painel. Itens HDR sem tone-map também ficam ignorados. O Painel lista os últimos 100 ignorados ou com falha.

## Pedir a conversão manualmente

| Onde | Ação |
|-|-|
| Menu da **biblioteca** | **Otimizar biblioteca**: enfileira todos os itens sem versão válida |
| Menu de um **filme** ou **série** | **Gerenciar → Otimizar este item** |

Um pedido manual:

- entra **na frente** da fila automática
- **ignora** a janela de horário e a marcação de aparelhos
- zera ignorados e falhas anteriores do item
- ainda respeita **Pausar**, o limite de GB, o espaço livre mínimo e o transcode de outra pessoa

Depois do pedido, aparece **N arquivos entraram na fila. Acompanhe no Painel.** Se todos já tinham versão válida, a mensagem é **Nada a converter: já há versão otimizada.**

## Acompanhar no Painel

O cartão **Versões otimizadas**, no Painel, mostra:

- **versões prontas**, espaço usado (e o limite), a janela e se agora está dentro ou fora dela
- **Convertendo:** o item atual, a porcentagem, o tempo restante estimado e se foi **pedido manual**
- **Na fila:** o total e os 10 primeiros itens
- **Ignorado** e **Falhou:** itens com o motivo
- **Pausar** e **Retomar**
- **Apagar todas**

> [!NOTE]
> **Pausar** vale só até reiniciar o serviço; depois de um reinício a geração volta ao normal.

## Remover versões

| Ação | O que apaga |
|-|-|
| Menu do filme ou série: **Remover versão otimizada** | A versão do item (arquivo e registro) e mostra quantas foram removidas |
| Cartão do Painel: **Apagar todas** | **Todas as versões prontas** e esvazia os pedidos manuais; itens ignorados e com falha ficam, com o motivo |

As versões de itens que saem da biblioteca são apagadas no exame seguinte. Os originais nunca são tocados.

> [!NOTE]
> As versões otimizadas **não entram** no backup `.zip` (ele guarda só `starflix.db` e `avatars/`). Depois de restaurar ou migrar, elas são geradas de novo ([Backup e Restauração](Backup-e-Restauração)).

## Verificação

- [ ] Em **Aparelhos**, pelo menos um aparelho está marcado como **Precisa tocar sem transcode**
- [ ] No cartão **Versões otimizadas**, a fila mostra itens ou **Convertendo: …**
- [ ] Existe `data/optimized/movie/<id>.mp4` (ou `episode`) depois da conversão
- [ ] Tocar o item no aparelho marcado usa direct play e o log mostra `direct` ([Reprodução](Reprodução#ver-o-que-o-servidor-decidiu))

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| A fila está sempre vazia | Nenhum aparelho marcado, ou todos tocam tudo em direct play | Marque o aparelho em **Aparelhos**, ou peça **Otimizar este item** |
| Nada converte durante o dia | Fora da janela de horário | Ajuste **Otimizar de** e **até**, ou faça um pedido manual |
| A conversão para sempre | Alguém está com transcode, o limite de GB foi atingido ou o disco tem menos que o mínimo livre | Espere, aumente o limite ou libere espaço; confira `STARFLIX_MIN_FREE_GB` |
| Item **Ignorado** com motivo de HDR | O `ffmpeg` não tem filtro de tone-map (`tonemapx` ou `zscale`) | Instale um `ffmpeg` com o filtro ([Reprodução](Reprodução#hdr-e-dolby-vision)) e peça **Otimizar este item** de novo |
| Item **Falhou** ou **Ignorado** depois de 3 tentativas | Erro do `ffmpeg` ou saída inválida (veja o motivo no cartão) | Corrija a causa (arquivo corrompido, disco cheio) e peça **Otimizar este item**, que zera as tentativas |
| A versão sumiu depois de trocar o arquivo | O original mudou de tamanho ou data, então a versão deixou de valer | Aguarde a fila ou peça de novo |
| O aparelho continua pedindo transcode | O aparelho não aceita `mp4` com H.264 e AAC, ou você escolheu uma qualidade, ou uma faixa de áudio que não é a primeira | Veja [Reprodução](Reprodução) |
| Muito espaço ocupado | Cada versão é uma cópia do filme | Defina um **Limite das otimizadas** ou use **Apagar todas** |

## Próximos passos

[Reprodução](Reprodução) · [Pareamento e Aparelhos](Pareamento-e-Aparelhos) · [Bibliotecas](Bibliotecas) · [Desempenho e Ajustes](Desempenho-e-Ajustes) · [Configuração](Configuração)
