English version: [Pairing and Devices](EN-Pairing-and-Devices)

Pareamento é o processo que autoriza um celular ou uma TV a entrar no StarFlix com a sua conta, sem digitar senha no aparelho. Esta página explica como cada forma funciona, como ver e revogar os aparelhos conectados e para que serve o cartão **Aparelhos** do Painel.

## Antes de começar

- O servidor ligado e acessível pelo aparelho ([Servidor e Rede](Servidor-e-Rede))
- O app instalado no celular ou na TV ([App do Celular](App-Celular), [App da TV](App-TV))
- Para o QR code do celular: o pacote Python `segno` no servidor (vem no `requirements.txt`)

## Visão geral

| Aparelho | Forma | Quem gera | Validade | Uso |
|-|-|-|-|-|
| Celular | **QR code** | O site, em **Conectar Celular** | 60 s | Uma vez |
| Celular | **Link** | O site, em **Conectar Celular** | 24 h | Uma vez |
| TV | **Código de 6 caracteres** (ou QR da TV) | A TV | 10 min | Uma vez |
| TV | **Conectar pelo celular** (ticket) | O celular já conectado | 5 min | Uma vez |

Em todas as formas, o servidor entrega ao aparelho um **token próprio**, uma única vez. O banco guarda **só o hash** do token, nunca o token em texto puro. Cada celular e cada TV tem o seu token, e é ele que você revoga.

> [!NOTE]
> Sem descoberta pela rede (mDNS), qualquer forma funciona digitando o endereço do servidor. O app acha o servidor sozinho pelo anúncio `_starflix._tcp.local.`, descrito em [Servidor e Rede](Servidor-e-Rede).

## Conectar um celular

No site, abra o menu do perfil e clique em **Conectar Celular**. A página tem:

1. **Ler QR code:** o app lê o QR em **Ler QR code do site**. O código muda a cada poucos segundos e só vale uma vez: uma foto da tela não serve.
2. **Sem câmera? Use um link:** **Gerar link de uso único** cria um link válido por 24 horas.
3. **Celulares conectados:** a lista dos aparelhos já conectados.

> [!WARNING]
> Quem abrir o link primeiro entra no StarFlix **como você**. Envie-o só para você mesmo.

Se o QR aparecer com a nota de que o endereço só funciona na mesma rede, defina o **Endereço externo** em **Configurações → Servidor**. O passo a passo no aparelho está em [App do Celular](App-Celular).

Cada usuário pode gerar até 60 QR codes ou links a cada 10 minutos.

## Conectar uma TV

### Pelo código

No site, abra o menu do perfil e clique em **Conectar uma TV**.

1. Na TV, abra o StarFlix. Ela mostra um **código de 6 caracteres** e um QR code.
2. Na página **Autorizar uma TV**, digite o código e clique em **Autorizar**.
3. A TV entra em alguns segundos e passa para a escolha de perfil.

Detalhes do código:

- Tem 6 caracteres, sem `0`, `O`, `1`, `I` e `L`, para não confundir
- Vale **10 minutos**; a TV pede outro sozinha ao vencer
- Serve uma única vez

**Pelo QR da TV:** ao ler o QR da tela da TV com o celular, o navegador abre `/tv?code=…` e autoriza **sozinho**, se você já estiver logado. Um link vindo de **outro site** só preenche o código: você ainda precisa clicar em **Autorizar**.

No app do celular, esta mesma página tem o botão **Ler QR code da TV**, usado em [Pelo celular](#pelo-celular-sem-digitar-nada).

### Pelo celular (sem digitar nada)

Para a TV que não achou o servidor. O celular precisa estar conectado ao servidor **por QR code ou link**.

1. Na TV, abra **Conectar pelo celular**. Ela mostra um QR com o endereço dela na rede.
2. No app do celular: **Configurações → Conectar uma TV → Ler QR code da TV**.
3. O celular pede ao servidor um **ticket** de uso único (válido por 5 minutos) e o entrega à TV, na rede local.
4. A TV troca o ticket por um token e vai direto à escolha de perfil.

Como isso é protegido:

- A TV abre um mini servidor em porta aleatória **só enquanto a tela está aberta**; ele fecha ao concluir, ao sair ou em 10 minutos
- O pedido do celular só vale com a chave certa de 128 bits; **3 chaves erradas** geram uma chave nova
- O app do celular só aceita endereços de **rede local** (IP privado) para a TV
- O ticket é de uso único e o servidor o guarda só como hash

## Gerenciar os aparelhos conectados

| Onde | Quem vê | O que mostra |
|-|-|-|
| **Conectar uma TV** (`/tv`), seção **TVs conectadas** | Cada usuário vê as **suas** TVs | Nome, **Conectada em** e **visto** |
| **Conectar Celular** (`/phone`), seção **Celulares conectados** | O usuário vê os **seus** celulares; o administrador vê os de **todos** | Nome, **Conectado em** e **visto** |
| **Usuários** do painel de administração (`/admin/users`), **TVs conectadas** | Só o administrador, as TVs de **todos** | Nome, usuário, datas |

O nome do aparelho vem dele mesmo (até 40 caracteres): a TV envia o modelo; o celular envia o nome informado pelo app, ou **Celular** se vier vazio. A data **visto** é atualizada no máximo uma vez por minuto.

### Revogar

Clique em **Revogar** ao lado do aparelho e confirme.

- **TV:** o token deixa de valer **na hora**; a TV volta à tela de código
- **Celular:** a sessão cai na próxima chamada; o app volta à tela de conexão
- Para reconectar, repita o pareamento

A própria TV também se desconecta em **Desconectar TV**, no menu do avatar ([App da TV](App-TV)), e some da lista.

> [!IMPORTANT]
> O token do aparelho só deixa de valer quando é **revogado** ou quando o **usuário é apagado**. Trocar a senha ou usar **sair dos outros aparelhos** na conta não desconecta TVs e celulares: revogue-os na lista.

## O cartão Aparelhos (Painel)

O cartão **Aparelhos**, no Painel do administrador, **não** é a lista de pareados. Ele lista navegadores, celulares e TVs que **já tocaram algo**, com o que cada um decodifica, por exemplo: `H.264, HEVC · AAC, AC3 · 10 bits · HDR · 6 canais`.

- O aparelho entra na lista ao tocar um vídeo; o app Android aparece como **App Android** e os navegadores como navegador e sistema
- Uma TV é identificada pelo seu cadastro; os demais, pelo usuário e pelo navegador
- O registro só é regravado, no máximo, uma vez por hora quando nada mudou
- **Precisa tocar sem transcode:** marque os aparelhos que não podem receber conversão. Os itens que esses aparelhos só tocariam com remux ou transcode viram candidatos às [Versões Otimizadas](Versões-Otimizadas). Sem nenhum aparelho marcado, a lista de candidatos fica vazia
- **Apagar aparelho** remove a linha; ela volta se o aparelho tocar de novo

## Verificação

- [ ] Depois de conectar, a TV aparece em **TVs conectadas** (`/tv`)
- [ ] Depois de conectar, o celular aparece em **Celulares conectados** (`/phone`)
- [ ] Ao revogar uma TV, ela volta à tela de código
- [ ] Ao revogar um celular, o app volta à tela de conexão
- [ ] Um aparelho que tocou um vídeo aparece no cartão **Aparelhos**

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| **Código inválido ou vencido. Confira o código na tela da TV.** | O código venceu (10 min), já foi usado ou foi digitado errado | Digite o código atual da TV |
| **Muitas tentativas erradas. Aguarde alguns minutos.** | 10 códigos errados em 10 minutos no mesmo IP | Aguarde; atrás de proxy, o limite vale para todos juntos ([Servidor e Rede](Servidor-e-Rede)) |
| A TV mostra **Muitos pedidos** | Mais de 10 códigos pedidos em 10 minutos no mesmo IP | Aguarde alguns minutos |
| **Ticket já usado ou vencido. Tente conectar de novo pelo celular.** | O ticket vale 5 minutos e uma vez | Leia o QR da TV de novo |
| **Muitos pedidos** ao conectar uma TV pelo celular | Mais de 20 tickets em 10 minutos pelo mesmo celular | Aguarde alguns minutos |
| O celular não consegue conectar a TV | O celular entrou com usuário e senha, ou está em outra rede | Reconecte o celular por QR ou link; ligue os dois à mesma rede |
| **Este QR ou link já foi usado ou venceu** | O QR vale 60 s e o link 24 h, ambos uma vez | Gere outro em **Conectar Celular** |
| O QR do celular não aparece, só o link | O pacote `segno` não está instalado | `sudo python3 -m pip install --break-system-packages segno` e reinicie o serviço |
| **TV não encontrada** ou **Celular não encontrado** ao revogar | O aparelho já foi removido | Atualize a página |
| O cartão **Aparelhos** está vazio | Nenhum aparelho tocou nada ainda | Toque um vídeo no aparelho |

## Próximos passos

[Atualizar o App](Atualizar-o-App) · [App da TV](App-TV) · [App do Celular](App-Celular) · [Versões Otimizadas](Versões-Otimizadas) · [Usuários, Perfis e Acesso](Usuários-Perfis-e-Acesso)
