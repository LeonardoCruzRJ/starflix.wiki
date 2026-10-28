English version: [Phone App](EN-Phone-App)

O app do celular abre o StarFlix em tela cheia, com o mesmo site, a mesma conta e os mesmos perfis do navegador, e toca os vídeos no player do próprio app. Esta página mostra como instalar, conectar e gerenciar o celular.

## Antes de começar

- O APK gerado ([Gerar o APK](Gerar-o-APK)) e um celular com **Android 7.0** ou mais novo
- O servidor ligado e acessível pelo celular ([Servidor e Rede](Servidor-e-Rede))
- Para conectar **de fora de casa**: o **Endereço externo** definido em **Configurações → Servidor**
- Para o QR code: o pacote Python `segno` no servidor (vem no `requirements.txt` e é instalado pelo instalador)

## Instalar

1. Leve o `starflix.apk` ao celular (cabo USB, mensagem, nuvem ou outro meio).
2. Abra o arquivo. Na primeira vez, o Android pede para permitir a instalação de apps desconhecidos **para o app que você usou para abrir o APK** (gerenciador de arquivos, navegador etc.): permita.
3. Confirme a instalação e abra o **StarFlix**.

Para instalar uma versão nova por cima, veja [Atualizar o App](Atualizar-o-App).

## Conectar ao servidor

Na primeira abertura, o app mostra **Bem-vindo ao StarFlix** e procura o servidor na rede por cerca de 5 segundos. Escolha **uma** das formas:

| Forma | Entra com | Indicada para |
|-|-|-|
| [Rede local](#pela-rede-local) | Usuário e senha | Celular na mesma rede do servidor |
| [QR code](#por-qr-code) | A conta que gerou o QR, sem digitar senha | Conectar rápido, em casa ou fora |
| [Link](#por-link) | A conta que gerou o link, sem digitar senha | Quem não consegue ler o QR (por exemplo, o QR está no próprio celular) |
| [Endereço](#pelo-endereço) | Usuário e senha | Último recurso |

Em todas, o app mostra **Conectar a *nome do servidor* (endereço)?** antes de conectar. Confira o nome e toque para confirmar.

### Pela rede local

1. Aguarde **Servidor encontrado: *nome***.
2. Toque nele e confirme.
3. Entre com **usuário e senha** na tela de login e escolha o perfil.

Se aparecer **Nenhum servidor encontrado na rede**, use uma das outras formas.

### Por QR code

1. No site, em um computador ou outro aparelho, abra o menu do perfil e clique em **Conectar Celular**.
2. No app, toque em **Escanear QR code** e permita o uso da câmera (ela só é pedida aqui).
3. Aponte a câmera para o QR da tela e confirme.

O QR vale **60 segundos** e **uma única vez**; a página o renova sozinha. Uma foto da tela não serve.

> [!NOTE]
> Se o endereço do servidor for de rede local (`192.168.x.x`, `.local`), o QR só funciona com o celular **na mesma rede**. Para conectar de fora, defina o **Endereço externo** ([Servidor e Rede](Servidor-e-Rede)).

### Por link

1. No site, em **Conectar Celular**, abra **Sem câmera? Use um link** e clique em **Gerar link de uso único**.
2. Abra o link no celular. A página mostra **Abrir no app StarFlix**; toque nele.
3. Ou, no app, toque em **Usar link ou endereço**, cole o link em **Usar link** e confirme.

O link vale **24 horas** e uma única vez.

> [!WARNING]
> Quem abrir o link primeiro entra no StarFlix **como você**. Envie-o só para você mesmo e não o publique.

### Pelo endereço

1. Toque em **Usar link ou endereço**.
2. Digite o endereço do servidor, como `192.168.0.10:32000` ou `https://seu-dominio`.
3. Confirme e entre com usuário e senha.

## Depois de conectado

- O app guarda o servidor e o **token do aparelho** de forma criptografada. Quem conectou por QR ou link não precisa digitar senha de novo, e a sessão é refeita sozinha se cair
- Ao abrir, o app testa todos os endereços conhecidos do servidor ao mesmo tempo e usa o primeiro que responder. Se o IP ou a porta mudou, ele procura o servidor pela rede e atualiza o endereço
- Se nenhum endereço responder, aparece uma tela de erro com **Tentar de novo**; ela também reavalia os endereços quando a rede muda
- Links de outros sites abrem no navegador do celular, não dentro do app

## Reproduzir

Ao tocar em **Reproduzir**, o app abre o player nativo, sempre na horizontal:

- **Retoma** de onde o perfil parou e grava a posição a cada 10 segundos
- Toca o arquivo **direto** quando o celular consegue decodificá-lo; se não, o servidor converte. Em caso de falha, o app tenta de novo pelo outro modo
- Escolha da **qualidade** (Original ou as qualidades do servidor), da **faixa de áudio** e da **legenda**, inclusive busca de legendas no SubDL
- **Pular abertura** e **Próximo episódio** (conforme as preferências do perfil) e troca de episódio anterior e seguinte
- **Picture-in-Picture** (janela flutuante)

Detalhes em [Reprodução](Reprodução) e [Legendas](Legendas).

## Fotos de perfil

Ao trocar a foto de um perfil, o site pede uma imagem: o app oferece a **galeria**, os arquivos ou a **câmera**.

## Conectar uma TV pelo celular

Com o app conectado, **Configurações → Conectar uma TV → Ler QR code da TV** autoriza uma TV sem digitar nada ([Pareamento e Aparelhos](Pareamento-e-Aparelhos)).

## Gerenciar celulares conectados

No site, em **Conectar Celular**, a lista **Celulares conectados** mostra o nome do aparelho e a data da conexão. **Revogar** desconecta o aparelho, que volta à tela de conexão. O administrador vê e revoga os celulares de **todos** os usuários na mesma lista.

## Verificação

- [ ] O app mostra **Servidor encontrado** ou aceita o QR, o link ou o endereço
- [ ] Depois de conectar, o Início do StarFlix aparece, com o perfil escolhido
- [ ] Um filme abre no player do app, na horizontal
- [ ] O celular aparece em **Conectar Celular → Celulares conectados**

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| **Nenhum servidor encontrado na rede** | Redes diferentes, ou o roteador bloqueia mDNS | Conecte por QR, link ou endereço; confira **Anunciar o servidor na rede local (mDNS)** em **Servidor** |
| **Servidor StarFlix não encontrado nesse endereço** | Endereço, porta ou protocolo errados | Confira `http://IP:porta` no navegador do celular |
| **Este QR ou link já foi usado ou venceu** | O QR vale 60 s e o link 24 h, ambos uma vez | Gere outro em **Conectar Celular** |
| **Link ou QR code inválido** | Link incompleto ou de outro tipo | Gere de novo e copie inteiro |
| **Este aparelho foi desconectado do servidor** | O celular foi revogado, ou o token foi apagado | Conecte de novo por QR ou link |
| QR não aparece no site; só o link | O pacote `segno` não está instalado | `sudo python3 -m pip install --break-system-packages segno` e reinicie o serviço |
| **Muitas tentativas. Aguarde alguns minutos.** | 10 tentativas inválidas de QR ou link no mesmo IP em 10 minutos | Aguarde; atrás de proxy, o limite vale para todos juntos ([Servidor e Rede](Servidor-e-Rede)) |
| O QR não é lido | Câmera negada ao app | Permita a câmera nas permissões do app no Android |
| O site não deixa ler o QR no próprio celular | O QR precisa de **outro** aparelho | Gere um link de uso único e abra no celular |

## Próximos passos

[App da TV](App-TV) · [Pareamento e Aparelhos](Pareamento-e-Aparelhos) · [Reprodução](Reprodução) · [Atualizar o App](Atualizar-o-App)
