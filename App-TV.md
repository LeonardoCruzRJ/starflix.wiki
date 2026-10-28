English version: [TV App](EN-TV-App)

O app da TV abre o StarFlix com uma interface própria, feita para o controle remoto: menu lateral, Início com destaques, bibliotecas, busca e um player nativo. Esta página mostra como instalar, conectar e usar o app na TV.

## Antes de começar

- O APK gerado ([Gerar o APK](Gerar-o-APK)) e uma TV com **Android TV** ou **Google TV**, com **Android 7.0** ou mais novo
- O servidor ligado e na **mesma rede** da TV, para ela achá-lo sozinha ([Servidor e Rede](Servidor-e-Rede))
- Para a linha **Reproduzir a seguir** no launcher da TV: **Android 8.0** ou mais novo
- Para conectar pelo celular: o [app do celular](App-Celular) já conectado, por QR code ou link

> [!NOTE]
> O mesmo APK serve para celular e TV. Em uma TV, o app abre a interface da TV sozinho, sem WebView e sem tela de toque.

## Instalar na TV

Escolha **uma** das formas.

### Pelo adb

1. Na TV, ligue a **Depuração USB/rede**.
2. No computador, conecte ao adb, trocando `IP-DA-TV` pelo endereço da TV:

```bash
adb connect IP-DA-TV:5555
```

3. Instale o APK:

```bash
adb install -r starflix.apk
```

Saída esperada:

```text
Success
```

### Por sideload

1. Copie o `starflix.apk` para um pendrive, ou envie-o com um app de arquivos ou o "Send Files to TV".
2. Abra o arquivo na TV e permita a instalação de **fontes desconhecidas** quando o Android pedir.

Depois de instalado, o **StarFlix** aparece no menu de apps da TV, com banner próprio. Para instalar uma versão nova por cima, veja [Atualizar o App](Atualizar-o-App).

## Conectar a TV ao servidor

Na primeira abertura, o app mostra a animação de abertura e começa a procurar o servidor. A conexão segue este caminho:

1. **A TV procura o servidor na rede** (mDNS) por até 8 segundos, com a mensagem **Procurando seu servidor…**.
2. **Achou:** a TV segue para a conta ([Conectar a conta pelo código](#conectar-a-conta-pelo-código)).
   - Se achar **um** servidor, usa-o sozinha após cerca de 2 segundos.
   - Se achar **vários**, mostra **Escolha o servidor**, com nome e endereço de cada um. Escolha com **OK**.
3. **Não achou** (ou você apertou **Voltar** na busca): a TV mostra **Conectar pelo celular** ([Conectar pelo celular](#conectar-pelo-celular)).
4. Se nada disso servir, **Digitar endereço** é o último recurso ([Digitar o endereço](#digitar-o-endereço)).

### Conectar a conta pelo código

A tela **Conecte esta TV à sua conta** mostra um **QR code**, um **código de 6 caracteres** e o endereço `/tv` do servidor.

1. No celular ou no computador, leia o QR code ou abra o endereço mostrado.
2. Entre no StarFlix com a sua conta e autorize a TV (se abrir `/tv` sem o QR, digite o código).
3. A TV consulta o servidor a cada 2 segundos e, ao ser autorizada, vai para a escolha de perfil.

O código vale **10 minutos**; ao vencer, a TV pede outro sozinha. Se houver erro, o botão **Tentar de novo** recomeça na hora. Os detalhes da autorização e da revogação estão em [Pareamento e Aparelhos](Pareamento-e-Aparelhos).

### Conectar pelo celular

Sem precisar digitar nada, a TV vai direto aos perfis:

1. Na TV, aguarde a tela **Conectar pelo celular**, com um QR code.
2. No app do celular, já conectado, abra **Configurações → Conectar uma TV** e toque em **Ler QR code da TV**.
3. Aponte a câmera para o QR da TV e confirme.

O celular e a TV precisam estar na **mesma rede**. O QR vale **10 minutos**; depois aparece **Tempo esgotado. Gere um QR novo.**, com o botão **Gerar QR novo**.

> [!NOTE]
> Para conectar uma TV, o celular precisa ter entrado no StarFlix pelo **QR code ou pelo link** do site, não pelo usuário e senha.

### Digitar o endereço

1. Na tela **Conectar pelo celular**, selecione **Digitar endereço**.
2. Digite o endereço do servidor com o teclado da tela, como `http://192.168.0.10:32000`.
3. Confirme. A TV mostra a tela de código e segue como em [Conectar a conta pelo código](#conectar-a-conta-pelo-código).

## Escolher o perfil

A tela **Quem está assistindo?** mostra os perfis da conta, com a foto ou a inicial e a cor de cada um. Escolha com **OK**.

- **Voltar** fecha o app, sem desconectar a TV
- Sem perfis, aparece **Nenhum perfil. Crie um perfil no site e tente de novo.** ([Usuários, Perfis e Acesso](Usuários-Perfis-e-Acesso))
- A TV guarda o perfil escolhido; nas próximas aberturas ela vai direto ao Início

## Navegar

### Menu lateral

O menu fica na borda esquerda, recolhido em uma pílula de ícones. Aperte **←** no conteúdo para abrir; **Voltar** fecha.

| Item | O que faz |
|-|-|
| Avatar e nome do perfil | Abre **Trocar Usuário** e **Desconectar TV** |
| **Minhas Listas** | Abre a Minha Lista do perfil (aparece com o menu aberto) |
| **Pesquisar** | Abre a busca |
| **Início** | Volta ao Início |
| **Bibliotecas de mídia** | Uma entrada para cada biblioteca fixada que o perfil pode ver |

A lista de bibliotecas se atualiza sozinha quando uma biblioteca é criada, fixada ou desafixada ([Bibliotecas](Bibliotecas)).

### Início

O Início tem três abas no topo, com o relógio da TV no canto: aperte **↑** na primeira fileira para chegar a elas.

| Aba | Mostra |
|-|-|
| **Recomendado** | As fileiras do Início do perfil, como **Continuar assistindo** ([Personalização](Personalização)) |
| **Explorar** | Uma fileira por biblioteca, com os 40 primeiros itens |
| **Coleções** | Uma fileira **Coleções em *biblioteca*** para cada biblioteca que tem coleções |

Ao parar o foco em um item, o destaque do fundo mostra o cenário, o logo, a sinopse e a classificação. Ao voltar de outra tela, o foco retorna ao último item selecionado. Sem bibliotecas, aparece **Nada por aqui ainda. Adicione uma biblioteca no site.**

### Biblioteca

Cada biblioteca tem as abas **Recomendado** e **Explorar**. Na aba **Explorar**, a barra de cima tem:

| Controle | Função (cada **OK** passa para a opção seguinte) |
|-|-|
| Filtro | **Tudo**, **Não assistidos**, **Assistidos**, **Em andamento** |
| **Gêneros** | Um gênero por vez, ou todos |
| **por** | **Título**, **Ano**, **Adicionado em**, **Último assistido** |
| ⋮ | Inverte a direção da ordem |

O contador mostra quantos itens passam no filtro. Com a ordem por **Título**, um **índice alfabético** aparece na borda direita; focar uma letra leva ao primeiro título dela. A grade carrega mais itens ao chegar perto do fim.

O filtro, o gênero e a ordem são guardados **por perfil** e valem também no site.

### Pesquisar

1. Abra **Pesquisar** no menu lateral.
2. Digite com o teclado da tela, ou use **Espaço**, **Apagar** e **Limpar**.
3. Se a TV tiver reconhecimento de voz, o botão **Ditar** aparece.

Os resultados chegam enquanto você digita. Sem resultado, aparece **Nada encontrado para "texto"**.

### Minha Lista

**Minhas Listas** mostra os filmes e séries que o perfil adicionou. Para adicionar ou tirar um item, use o botão **Minha Lista** na página de detalhes. Lista vazia mostra **Sua lista está vazia. Adicione itens pela página de detalhes.**

### Página de detalhes

Abre ao escolher um filme, uma série, uma temporada, um episódio, uma coleção ou uma lista. Dependendo do item, tem:

- **Reproduzir** ou **Continuar** (quando há posição salva); em séries, **Próximo: T1 · E2** indica o episódio seguinte
- **Do início**, que ignora a posição salva
- **Minha Lista**, para adicionar ou remover (em série, a série inteira)
- **Marcar como assistido** ou **Marcar como não assistido**
- Temporadas e episódios, com a barra de progresso e o selo de assistido
- **Elenco & Equipe**, **Avaliações & Análises** (com **Ver todos**) e **Relacionados**

**Voltar** retorna à tela anterior. Em um filme ou série aberto de uma biblioteca, o menu lateral marca a biblioteca correspondente.

## Controle remoto

| Tecla | Telas de navegação | Player |
|-|-|-|
| **OK** | Seleciona | Pausa ou continua (fora dos controles); aplica ou abre o item em foco |
| **←** **→** | Move o foco; **←** abre o menu na borda | Volta ou avança **10 s** (segurando, **30 s**) |
| **↑** | Sobe; no topo do Início, vai às abas | Mostra os ícones **Legendas** e **Ajustes** |
| **↓** | Desce | Mostra a barra de tempo |
| **Voltar** | Tela anterior; no Início e na escolha de perfil, fecha o app | Sai do estado atual (ícones ou barra) antes de fechar |

O player também responde às teclas de mídia do controle: **Play/Pause**, **Play**, **Pause**, **Retroceder** e **Avançar** (30 s) e **Parar** (fecha o player). Veja [Atalhos e Controle Remoto](Atalhos-e-Controle-Remoto).

## Reproduzir

Ao escolher **Reproduzir**, o app abre o player nativo:

- **Retoma** da posição salva do perfil e segue para o próximo episódio ao terminar, conforme a preferência do perfil
- Na linha de ícones (**↑**), **OK** em **Legendas** abre a escolha de legendas
- Na barra de tempo (**↓**), a bolinha aparece, **←** e **→** a movem e **OK** aplica; **↓** de novo abre os próximos episódios
- Os botões **Pular abertura** e **Próximo episódio** aparecem na hora certa; **OK** aciona o que estiver visível ([Pular Abertura e Créditos](Pular-Abertura-e-Créditos))
- A posição é gravada no servidor e vale para o celular e o site

Detalhes em [Reprodução](Reprodução) e [Legendas](Legendas).

## Reproduzir a seguir

O **Continuar assistindo** e o próximo episódio das séries que você assiste aparecem na linha **Reproduzir a seguir** da tela inicial da TV. **OK** abre o app e continua a reprodução.

- A linha mostra até **10 itens**, do mais recente para o mais antigo, só do perfil escolhido
- **Atualiza** ao abrir o app, ao voltar do player (o item assistido sai e o próximo entra) e ao escolher o perfil
- **Limpa** ao trocar de perfil, ao desconectar a TV, quando o token é revogado e quando o perfil é apagado
- Se você remover um item da linha pelo launcher, o app não o publica de novo até ele sair da lista do servidor
- Funciona só em TV com **Android 8.0** ou mais novo. Se a linha não aparecer, a TV pode não liberar a permissão `WRITE_EPG_DATA` ou usar outro launcher; o app segue normal

## Depois de conectada

- O app guarda o servidor, o token da TV e o perfil de forma **criptografada**. Em algumas TVs o cofre de chaves do Android se corrompe; nesse caso o app recomeça do zero e a TV só precisa ser conectada de novo
- A cada 30 segundos o app confere se o endereço guardado responde. Se a porta ou o IP do servidor mudou, ele acha o mesmo servidor por mDNS e reinicia com o endereço novo
- Ao voltar do segundo plano depois de mais de 20 segundos, o Início e os detalhes recarregam (para refletir o que você assistiu em outro aparelho)
- Token revogado: a TV volta à tela de código. Perfil apagado: volta à escolha de perfil. O servidor segue guardado

## Trocar de perfil e desconectar

No menu lateral, abra o avatar:

- **Trocar Usuário** volta à escolha de perfil, sem desconectar a TV
- **Desconectar TV** avisa o servidor (a TV some da lista em `/tv`), apaga o token e a leva à tela de código

O usuário revoga as próprias TVs em `/tv` e o administrador revoga as de todos no painel ([Pareamento e Aparelhos](Pareamento-e-Aparelhos)).

## Verificação

- [ ] O **StarFlix** aparece no menu de apps da TV
- [ ] A TV acha o servidor, ou mostra **Conectar pelo celular**
- [ ] Depois de conectar, aparece **Quem está assistindo?**
- [ ] O Início mostra as fileiras e o destaque do fundo
- [ ] Um filme abre no player e **OK** pausa e continua
- [ ] A TV aparece na lista de aparelhos em `/tv`

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| Vai direto a **Conectar pelo celular** | TV e servidor em redes diferentes, ou o roteador bloqueia mDNS | Conecte pelo celular ou digite o endereço ([Servidor e Rede](Servidor-e-Rede)) |
| **A TV está sem Wi-Fi nem Ethernet. Conecte-a à rede e tente de novo.** | A TV não tem endereço de rede local | Conecte a TV à rede e use **Tentar de novo** |
| **Tempo esgotado. Gere um QR novo.** | O QR vale 10 minutos | Use **Gerar QR novo** |
| No celular: **Este não é o QR code de uma TV StarFlix.** | O QR lido não é o da tela **Conectar pelo celular** | Leia o QR dessa tela, não o da tela de código |
| No celular: **Para conectar uma TV, este celular precisa ter entrado pelo QR code ou link do site.** | O celular entrou com usuário e senha | Reconecte o celular por QR ou link ([App do Celular](App-Celular)) |
| No celular: **Não foi possível falar com a TV: celular e TV precisam estar no mesmo Wi-Fi.** | Redes diferentes | Ligue os dois à mesma rede |
| **Muitos pedidos. Aguarde alguns minutos.** | Limite de códigos por IP (10 a cada 10 minutos) | Aguarde; atrás de proxy, o limite vale para todos juntos ([Servidor e Rede](Servidor-e-Rede)) |
| **Servidor inacessível.** | A TV não alcança o servidor | Confira se o servidor está ligado e use **Tentar de novo** |
| O menu lateral não abre | Ele só reage a **←** apertado no conteúdo | Aperte **←** na borda esquerda |
| **"Título" não tem vídeo para reproduzir.** | O item não tem arquivo de vídeo | Confira a biblioteca ([Bibliotecas](Bibliotecas)) |
| **Item indisponível.** | O item foi removido ou o perfil não tem acesso | Volte e atualize o Início |
| A TV voltou à tela de código sozinha | A TV foi revogada em `/tv` ou no painel | Conecte de novo |
| Não aparece **Reproduzir a seguir** | Android abaixo de 8.0, a TV não libera `WRITE_EPG_DATA` ou usa outro launcher | Veja [Reproduzir a seguir](#reproduzir-a-seguir) |

## Próximos passos

[Pareamento e Aparelhos](Pareamento-e-Aparelhos) · [Atualizar o App](Atualizar-o-App) · [Atalhos e Controle Remoto](Atalhos-e-Controle-Remoto) · [Reprodução](Reprodução)
