English version: [Android Apps](EN-Android-Apps)

O StarFlix tem **um único app Android** (`com.starflix.app`) que funciona no **celular** e na **TV** (Android TV e Google TV). Esta página mostra como ele funciona; cada passo está em uma página própria.

## Visão geral

| | Celular | TV |
|-|-|-|
| **Interface** | O site do StarFlix dentro do app (WebView) | Interface nativa feita para a TV, sem toque |
| **Reprodução** | Player nativo do app (ExoPlayer, com HLS) | Player nativo do app |
| **Controle** | Toque | D-pad do controle remoto |
| **Conexão** | Rede local (mDNS), QR code, link ou endereço digitado | Rede local (mDNS), QR code pelo celular ou endereço digitado |
| **Extras** | Câmera para ler o QR de conexão e fotos de perfil | Linha **Reproduzir a seguir** na tela inicial |

O app decide sozinho: se o aparelho está em modo TV, abre a interface da TV; senão, abre a do celular.

## Requisitos

- Servidor StarFlix funcionando e acessível pelo aparelho ([Instalação](Instalação))
- Celular com **Android 7.0** ou mais novo; TV com Android TV ou Google TV
- O app fala **HTTP** com o servidor (aceita `http://IP:porta`). Para acesso pela internet, use o endereço externo ([Servidor e Rede](Servidor-e-Rede))
- Para gerar o APK: JDK 17 e Android SDK ([Gerar o APK](Gerar-o-APK))

## Obter o app

O StarFlix **não distribui um APK pronto**: você gera o seu com `scripts/build_apk.sh`, que assina o app com a **sua** chave. Depois, instale o `starflix.apk` no celular ou na TV.

> [!IMPORTANT]
> Guarde `android/starflix.jks` e `android/keystore.properties`. Sem a mesma chave, uma versão nova do app não atualiza a instalada: seria preciso desinstalar antes ([Atualizar o App](Atualizar-o-App)).

A versão do app acompanha a do servidor: o servidor `1.0.697` e o app `versionName 1.0.697` (`versionCode 697`).

## Como o app encontra o servidor

O app **não traz endereço fixo**. A primeira conexão pode ser feita de quatro formas:

| Forma | Como funciona | Quando usar |
|-|-|-|
| **Rede local (mDNS)** | O app procura o anúncio `_starflix._tcp` na rede e mostra **Servidor encontrado** | Aparelho na mesma rede do servidor |
| **QR code** | No site, **Conectar Celular** mostra um QR que o app lê. Na TV, o QR pode ser lido pelo celular já conectado, em **Conectar uma TV** | Sem mDNS, ou para conectar sem digitar |
| **Link** | `starflix://connect?...`, colado ou aberto no celular | Conexão enviada por mensagem |
| **Endereço** | `http://IP:32000` digitado | Último recurso |

O app sempre pede uma **confirmação** antes de conectar. Depois disso:

- O servidor, o nome e o token do aparelho ficam guardados **criptografados** no aparelho
- O app guarda o endereço externo e os endereços locais, testa todos ao mesmo tempo e usa o primeiro que responder **com o mesmo identificador de servidor**
- Se ninguém responder (a porta ou o IP mudou), o app procura por mDNS o servidor de mesmo identificador e grava o endereço novo
- O app aprende endereços novos do servidor a cada conexão (por exemplo, mudança de domínio)

Detalhes em [Pareamento e Aparelhos](Pareamento-e-Aparelhos).

## Permissões

| Permissão | Para quê |
|-|-|
| Internet | Falar com o servidor |
| Câmera | **Só** no leitor de QR da tela de conexão (e fotos de perfil pelo celular); opcional |
| `WRITE_EPG_DATA` | Publicar a linha **Reproduzir a seguir** no launcher da TV |

O app não faz backup na nuvem do Android (`allowBackup` desligado).

## Celular

Abre o site do StarFlix com a mesma conta e os mesmos perfis do navegador. A reprodução usa o player do app, e o destaque do topo do Início mostra os itens da primeira fileira ([Personalização](Personalização)). Veja [App do Celular](App-Celular).

## TV

Interface própria para controle remoto, com os mesmos perfis e bibliotecas liberados para a conta. Na tela inicial do Android TV, a linha **Reproduzir a seguir** mostra o que você estava assistindo e o próximo episódio das séries. Veja [App da TV](App-TV).

## Idioma

Os textos do app existem nos 10 idiomas do StarFlix e seguem o idioma do Android; a partir do Android 13 dá para escolher o idioma só do app ([Idiomas](Idiomas)).

> [!NOTE]
> O logo e a animação inicial do site ([Personalização](Personalização)) **não** aparecem no app Android.

## Verificação

- [ ] O app abre e mostra **Servidor encontrado** ou a tela de conexão
- [ ] Depois de conectar, o celular abre o site; a TV mostra a escolha de perfil
- [ ] A reprodução de um filme abre o player do app

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| O app não acha o servidor | Aparelho em outra rede, ou mDNS bloqueado no roteador | Use QR, link ou endereço ([Servidor e Rede](Servidor-e-Rede)) |
| "Este QR ou link já foi usado ou venceu" | QR e link valem uma vez e vencem | Gere outro em **Conectar Celular**, no site |
| Tela de erro ao abrir o app | Nenhum endereço conhecido respondeu | Toque em **Tentar de novo**; confira se o servidor está ligado |
| A atualização do app não instala | APK assinado com outra chave | Use a mesma `starflix.jks` ou desinstale antes |
| Não aparece **Reproduzir a seguir** | Android abaixo de 8.0, a TV não libera `WRITE_EPG_DATA` ou usa outro launcher | Veja [App da TV](App-TV) |

## Próximos passos

[Gerar o APK](Gerar-o-APK) · [App do Celular](App-Celular) · [App da TV](App-TV) · [Pareamento e Aparelhos](Pareamento-e-Aparelhos) · [Atualizar o App](Atualizar-o-App)
