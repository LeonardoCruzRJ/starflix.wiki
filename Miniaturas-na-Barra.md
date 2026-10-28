English version: [Seek Bar Thumbnails](EN-Seek-Bar-Thumbnails)

As **miniaturas na barra de progresso** mostram uma prévia da cena ao passar o mouse (ou o dedo) pela barra do player do site, para você achar o ponto certo sem adivinhar. Elas vêm **desligadas** e precisam ser geradas pelo servidor. Esta página explica como ligar, gerar, onde ficam e o que fazer quando não aparecem.

## Antes de começar

- `ffmpeg` instalado no servidor ([Requisitos](Requisitos))
- Espaço em disco em `data/trickplay` ([Configuração](Configuração)) e tempo de CPU: a geração lê o vídeo inteiro e **pode demorar muito** em bibliotecas grandes
- Conta de **administrador** para ligar e gerar

> [!NOTE]
> Não confunda com a opção **Ativar miniaturas de visualização**, que cria a **capa** de cada vídeo a partir de um quadro do arquivo ([Bibliotecas](Bibliotecas)). Esta página trata só das miniaturas da **barra de progresso**.

## Como funciona

Para cada filme, episódio ou vídeo, o `ffmpeg` extrai **um quadro a cada 10 segundos**, reduz para **320 px de largura** e junta os quadros em imagens JPEG de **10 × 10** (100 quadros por imagem). Junto vai um arquivo `manifest.json` com o intervalo, o tamanho dos quadros e o total. O player baixa só o manifesto e a imagem do trecho em que você está passando o mouse.

| Item | Valor |
|-|-|
| Intervalo entre quadros | 10 segundos |
| Largura de cada quadro | 320 px |
| Quadros por imagem | 100 (10 colunas × 10 linhas) |
| Pasta | `data/trickplay/<tipo>/<id>/` (`movie` ou `episode`, e o número do item) |
| Vídeos curtos | Vídeos com **menos de 20 segundos** não recebem miniaturas |
| Prioridade | CPU em `nice 19` (mínima), para não atrapalhar o servidor |

Um filme de 2 horas tem cerca de 720 quadros, ou 8 imagens.

## Ligar a geração automática

1. Abra a biblioteca e vá em **Editar → Avançado**.
2. Marque **Gerar miniaturas da barra de progresso**.
3. Salve.

A partir daí, a etapa **Gerando miniaturas** roda no fim de cada exame da biblioteca e também ao adicionar um item. Valem as regras:

- É a **última** etapa do exame, de prioridade baixa
- Roda **um item por vez** e **retoma de onde parou**: quem já tem miniaturas é pulado
- Cada exame trabalha por no máximo **30 minutos** nessa etapa; se sobrar item, o **próximo exame continua**
- Cada arquivo tem um limite de 1 hora para ser processado; se falhar, fica sem miniaturas e é tentado no exame seguinte
- Funciona em bibliotecas de Filmes, Séries e Outros Vídeos

## Gerar agora, sem esperar o exame

Com a opção desligada, ou para adiantar, o administrador gera na hora:

- **Uma biblioteca inteira:** no menu da biblioteca, **Gerar miniaturas** e confirme
- **Um filme ou uma série:** no menu do item, **Gerenciar → Gerar miniaturas**

A geração manual **ignora** a opção da biblioteca, segue em segundo plano (a capa do item gira enquanto trabalha) e pode usar até **6 horas** de uma vez. Ela divide a trava dos exames: se já houver um exame em andamento, o StarFlix responde que há exame em andamento e você tenta de novo depois.

## Ver as miniaturas no player

1. Abra um filme ou episódio que já tenha miniaturas.
2. Passe o mouse pela **barra de progresso** (ou toque e arraste, no celular pelo navegador).

Aparece a miniatura da cena com o **tempo** embaixo. Sem miniaturas, aparece só o tempo.

> [!NOTE]
> As miniaturas existem **só no site** (navegador). Os apps Android não as usam.

## Atualizar ou apagar

- O StarFlix **não refaz** miniaturas de um item que já tem manifesto, nem quando o arquivo é trocado por outro com o mesmo caminho. Para refazer, apague a pasta do item e gere de novo:

```bash
sudo rm -rf /data/starflix/data/trickplay/movie/12
```

Troque `movie` por `episode` e o número pelo id do item. Ajuste o caminho se instalou com outro `STARFLIX_DIR`, ou se mudou `STARFLIX_DATA` ([Configuração](Configuração)).

- Miniaturas de itens **removidos** da biblioteca são apagadas no exame seguinte
- Para liberar espaço de uma vez, apague `data/trickplay`; ela é recriada se você gerar de novo
- As miniaturas **não entram** no backup `.zip` (ele guarda só `starflix.db` e `avatars/`); depois de restaurar, gere de novo ([Backup e Restauração](Backup-e-Restauração))

## Verificação

- [ ] **Gerar miniaturas da barra de progresso** está marcada em **Editar → Avançado** da biblioteca (ou você usou **Gerar miniaturas**)
- [ ] Existe `data/trickplay/movie/<id>/manifest.json` com os arquivos `1.jpg`, `2.jpg`…
- [ ] No player, passar o mouse pela barra mostra a cena e o tempo

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| A barra mostra só o tempo | O item ainda não tem miniaturas | Gere pelo menu da biblioteca ou do item e confira a pasta `data/trickplay` |
| Nada é gerado no exame | A opção **Gerar miniaturas da barra de progresso** está desligada | Ligue em **Editar → Avançado**, ou use **Gerar miniaturas** |
| Só parte da biblioteca tem miniaturas | O limite de 30 minutos por exame cortou a etapa | Examine de novo: a geração continua de onde parou. Para tudo de uma vez, use **Gerar miniaturas** (até 6 h) |
| **Já há exame em andamento** | Outro exame ou geração está rodando | Espere terminar e tente de novo |
| Um arquivo específico nunca recebe miniaturas | O `ffmpeg` falhou nele, ou ele tem menos de 20 s | Teste o arquivo no player; veja o motivo em `journalctl -u starflix` |
| Miniaturas de um vídeo antigo, depois de trocar o arquivo | O StarFlix não refaz o que já existe | Apague a pasta do item e gere de novo |
| O servidor ficou lento durante a geração | Leitura intensa de disco e CPU | Gere fora do horário de uso; a prioridade já é mínima |
| Disco enchendo | Uma biblioteca grande gera muitas imagens | Apague `data/trickplay` ou desligue a opção e remova o que não precisa |
| Não aparecem no app Android | Os apps não usam miniaturas na barra | Use o site |

## Próximos passos

[Bibliotecas](Bibliotecas) · [Reprodução](Reprodução) · [Pular Abertura e Créditos](Pular-Abertura-e-Créditos) · [Desempenho e Ajustes](Desempenho-e-Ajustes) · [Backup e Restauração](Backup-e-Restauração)
