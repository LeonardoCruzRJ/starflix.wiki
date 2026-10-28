English version: [Users, Profiles and Access](EN-Users-Profiles-and-Access)

Quem entra no StarFlix, como cada pessoa organiza o que assiste e quais bibliotecas cada conta enxerga. O StarFlix separa três coisas: a **conta** (login e senha), os **perfis** (quem está assistindo) e o **acesso** (quais bibliotecas a conta vê).

## Antes de começar

- Entrar como **administrador** para criar contas, remover contas e liberar bibliotecas
- Ter ao menos uma [biblioteca](Bibliotecas) criada, para ter o que liberar
- Cada pessoa da casa deve ter a **sua própria conta**; perfis servem para separar quem usa a mesma conta (a família, por exemplo)

## Conta, perfil e acesso

| Conceito | O que é | Quem gerencia |
|-|-|-|
| **Conta** | Usuário e senha de login; é ou não administradora | Administrador (**Configurações → Usuários**) |
| **Perfil** | Uma "pessoa" dentro da conta, escolhida em **Quem está assistindo?** | Dono da conta |
| **Acesso** | Conjunto de bibliotecas que a conta enxerga | Administrador (**Configurações → Acesso à biblioteca**) |

O acesso vale para a **conta inteira**: todos os perfis da conta veem as mesmas bibliotecas.

## Contas

### Primeira conta

A primeira conta nasce na tela `/setup` e é sempre **administradora** ([Primeiros Passos](Primeiros-Passos)). A tela só funciona enquanto não existe nenhum usuário.

### Adicionar um usuário

1. Abra **Configurações → Usuários** e clique em **Adicionar usuário**.
2. Informe o **usuário** e a **senha** (mínimo de 4 caracteres).
3. Marque **Administrador** só se a pessoa for administrar o servidor.
4. Salve.

O nome de usuário não diferencia maiúsculas de minúsculas, tanto no login quanto na checagem de repetição: `Ana` e `ana` são a mesma conta, e o StarFlix recusa o segundo cadastro com "Usuário já existe.".

> [!IMPORTANT]
> Um usuário novo **não vê nenhuma biblioteca** até você liberar o acesso (veja [Acesso às bibliotecas](#acesso-às-bibliotecas)). Administradores veem todas.

### Editar e remover

Na lista, cada linha mostra o usuário, se é **Administrador** ou a quantidade de bibliotecas a que tem acesso, e os botões de ação.

| Ação | O que acontece |
|-|-|
| **Editar → Nova senha** | Troca a senha da conta. Em branco, mantém a atual (mínimo de 4 caracteres) |
| **Editar → Administrador** | Promove ou rebaixa a conta. Vale na hora, no próximo pedido da pessoa. Você **não pode alterar a sua própria** marca de administrador |
| **Acesso às bibliotecas** (cadeado) | Abre a tela de acesso já nessa conta. Fica desativado para administradores |
| **Remover** | Apaga a conta, **todos os perfis** dela (progresso, Minha Lista, avaliações e preferências) e as fotos. Não há como desfazer. Você não pode remover a **própria** conta |

> [!NOTE]
> Trocar a senha de outra pessoa pela tela **Usuários** **não encerra** as sessões que ela já tem abertas. Para derrubá-las, a própria pessoa troca a senha marcando a opção de sair dos outros dispositivos (veja [Senha](#senha-e-sessões)).

### TVs conectadas

A mesma tela lista as **TVs conectadas** de todos os usuários, com o botão **Revogar**. A TV revogada volta à tela de pareamento ([Pareamento e Aparelhos](Pareamento-e-Aparelhos)).

## Acesso às bibliotecas

Em **Configurações → Acesso à biblioteca**:

1. Escolha a conta na lista (administradores não aparecem: já acessam tudo).
2. Marque as bibliotecas que ela pode ver. A opção com o nome do servidor (**Todas as Bibliotecas**) marca todas de uma vez.
3. Salve.

Cada salvamento **substitui** o conjunto anterior daquela conta. Atalhos que levam à mesma lista:

- O botão de cadeado da linha do usuário, em **Usuários**
- **Conceder Acesso…** no menu da biblioteca, para escolher quem vê uma biblioteca específica
- **Conceder Acesso** na página de um filme, série ou vídeo, que libera **a biblioteca do item** a outro usuário (digite o nome de usuário)

### O que o acesso controla

- Bibliotecas, itens, busca e Início só mostram o que a conta pode ver; endereços diretos de bibliotecas não liberadas também são recusados
- Apagar uma biblioteca remove o acesso a ela de todas as contas
- A opção **Visibilidade** de cada biblioteca ([Bibliotecas](Bibliotecas)) é outro filtro, aplicado por cima do acesso

## Perfis

Depois do login, o StarFlix mostra **Quem está assistindo?**. Escolher um perfil abre o Início com os dados dele. Enquanto nenhum perfil for escolhido, o site leva de volta a essa tela.

### Criar, editar e excluir

1. Em **Quem está assistindo?**, clique em **Adicionar Perfil**.
2. Digite o **nome** (até 30 caracteres; espaços repetidos viram um só) e, se quiser, adicione uma **imagem** (JPG, PNG ou WebP, até 10 MB).
3. Para editar ou excluir, clique em **Gerenciar Perfis**: o lápis edita e a lixeira exclui; **Concluído** sai do modo de gerenciar.

Regras da exclusão:

- Só dá para excluir perfis **na versão web**; o app do celular e da TV não excluem perfis
- O **perfil-chave** (o primeiro perfil criado da conta) **nunca** é excluído
- O perfil em uso só exclui **a si mesmo**; o perfil-chave pode excluir qualquer perfil da conta
- Excluir um perfil apaga os dados dele (progresso, Minha Lista, avaliações, preferências) e a foto

### O que é de cada perfil

| Por perfil | Compartilhado pela conta |
|-|-|
| Progresso e "assistido" | Usuário (login) e senha |
| Minha Lista e avaliações (estrelas) | Nome completo, local, biografia e link |
| Fileiras do Início e visualização das bibliotecas | Distintivo de data de ingresso |
| Preferências de **Conf. Pessoais** (idioma, áudio e legenda, estilo da legenda, pular abertura, indicadores de assistidos, avaliações) | Bibliotecas liberadas |

Um perfil que ainda não salvou preferências próprias parte das da conta.

### Informações da conta

Em **Conf. Pessoais** (menu do usuário), o dono da conta altera:

| Campo | Regra |
|-|-|
| **Usuário** | 1 a 40 caracteres, sem espaços, único (sem diferenciar maiúsculas) |
| **Nome completo**, **Local** | Até 60 caracteres cada |
| **Bio** | Até 500 caracteres |
| **Link** | Até 200 caracteres; deve começar com `http://` ou `https://` (sem o prefixo, o StarFlix adiciona `https://`) |
| **Distintivo** | Mostra ou esconde "Entrou <ano>" |

## Senha e sessões

### Trocar a própria senha

1. Abra **Conf. Pessoais → Segurança → Senha**.
2. Informe a **senha atual**, a **nova senha** (mínimo de 4 caracteres) e a confirmação.
3. Marque **Saia dos dispositivos conectados após alterar a senha** para encerrar as outras sessões abertas dessa conta.

### Como funciona o login

| Item | Valor |
|-|-|
| Sessão | Cookie `starflix_session`, válido por **30 dias**, `HttpOnly` e `SameSite=Lax` |
| Bloqueio | **5 erros seguidos** de senha bloqueiam o endereço IP por **5 minutos**. Vale também para a senha atual errada na troca de senha |
| Memória do bloqueio | Fica só na memória: reiniciar o serviço zera a contagem |
| Chave das sessões | `STARFLIX_SECRET` ou o arquivo `data/secret.key`; trocar a chave encerra **todas** as sessões ([Configuração](Configuração)) |
| TVs e celulares | Usam token próprio do aparelho; continuam conectados após a troca de senha até serem revogados ([Pareamento e Aparelhos](Pareamento-e-Aparelhos)) |

> [!WARNING]
> Atrás de proxy reverso, todos os acessos chegam com o IP do proxy e o bloqueio passa a valer para **todos juntos** ([Servidor e Rede](Servidor-e-Rede)).

### Esqueci a senha

Outro administrador redefine a senha em **Configurações → Usuários → Editar**. Se for o **único** administrador, não existe comando oficial; é preciso gravar uma senha nova direto no banco, com o serviço parado (ajuste o caminho do banco, o usuário e a senha):

```bash
sudo systemctl stop starflix
```

```bash
sudo python3 -c "import sqlite3; from werkzeug.security import generate_password_hash as g; c=sqlite3.connect('/data/starflix/data/starflix.db'); c.execute('UPDATE users SET password_hash=?, session_ver=session_ver+1 WHERE username=?', (g('NOVA_SENHA'), 'admin')); c.commit()"
```

Troque `NOVA_SENHA` pela senha desejada e `admin` pelo usuário. Depois, suba o serviço:

```bash
sudo systemctl start starflix
```

> [!CAUTION]
> O comando deixa a senha no histórico do terminal. Entre no StarFlix e troque a senha em **Conf. Pessoais** logo em seguida, e limpe o histórico (`history -c`).

## Verificação

- [ ] A conta nova entra em `/login` e cai em **Quem está assistindo?**
- [ ] Depois de escolher um perfil, o Início mostra **só** as bibliotecas liberadas
- [ ] Em **Usuários**, a linha da conta mostra "Acesso a N bibliotecas"
- [ ] Um perfil criado pela conta aparece também na TV e no celular dessa conta

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| Usuário novo vê o Início vazio | Nenhuma biblioteca liberada | Libere em **Acesso à biblioteca** |
| "Usuário já existe." | Nome repetido, ignorando maiúsculas | Escolha outro nome |
| "Muitas tentativas. Aguarde alguns minutos." | 5 erros seguidos no mesmo IP | Espere 5 minutos ou reinicie o serviço |
| "Você não pode remover a própria conta." | Tentou remover a conta com que está logado | Entre com outra conta administradora |
| Lixeira não aparece no perfil | Perfil-chave, perfil que o perfil em uso não pode excluir, ou acesso pelo app | Entre pelo navegador, com o perfil-chave |
| Sessão caiu sozinha em um navegador | A senha foi trocada com "Saia dos dispositivos" marcado, ou a conta foi removida | Entre de novo com a senha atual |
| Todos saíram depois de mexer no `.env` | `STARFLIX_SECRET` mudou | Entre de novo; evite trocar a chave |
| Administrador não consegue mudar a própria marca de admin | Proteção contra ficar sem administradores | Peça a outro administrador |

## Próximos passos

[Bibliotecas](Bibliotecas) · [Idiomas](Idiomas) · [Pareamento e Aparelhos](Pareamento-e-Aparelhos) · [Segurança](Segurança)
