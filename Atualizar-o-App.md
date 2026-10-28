English version: [Updating the App](EN-Updating-the-App)

O instalador do servidor **não** atualiza o app Android: você compila o APK da versão nova e o instala por cima do antigo, no celular e na TV. Esta página mostra como fazer isso sem perder a conexão do aparelho.

## Antes de começar

- O servidor já atualizado ([Atualização](Atualização)): ele traz o código novo do app na pasta `android/`
- Os arquivos `android/starflix.jks` e `android/keystore.properties`, **os mesmos** usados no APK instalado ([Gerar o APK](Gerar-o-APK))
- JDK 17 e Android SDK na máquina que compila
- Acesso ao celular e à TV (ver [App do Celular](App-Celular) e [App da TV](App-TV))

> [!NOTE]
> O app **não avisa** que há versão nova, e o servidor também não. Acompanhe os lançamentos no [repositório](https://github.com/LeonardoCruzRJ/starflix) e no [Changelog](Changelog).

## Como as versões se relacionam

O servidor e o app têm a mesma numeração:

| Onde | Campo | Valor na V697 |
|-|-|-|
| Servidor | `VERSION` em `config.py` (também em `/api/server-info`) | `1.0.697` |
| App | `versionName` em `android/app/build.gradle.kts` | `1.0.697` |
| App | `versionCode` na mesma linha | `697` |

O `versionCode` sobe a cada versão. O Android só instala por cima um APK com `versionCode` **igual ou maior** que o instalado; para voltar a uma versão mais antiga é preciso desinstalar (ou usar `adb install -r -d`).

## Atualizar

### 1. Atualizar o servidor

Rode o instalador como em [Atualização](Atualização). A pasta `android/` é atualizada junto. Os arquivos `starflix.jks` e `keystore.properties` **não** são versionados e continuam onde estavam.

### 2. Compilar o APK novo

Na raiz do projeto:

```bash
./scripts/build_apk.sh
```

Como `keystore.properties` já existe, o script **reaproveita** a chave e só compila. O resultado é `starflix.apk` na raiz.

> [!IMPORTANT]
> Se `android/keystore.properties` não existir, o script cria uma **chave nova**. Um APK com chave diferente **não** instala por cima do antigo. Antes de compilar, restaure os dois arquivos do seu backup.

Para conferir qual versão foi gerada:

```bash
grep -E 'versionCode|versionName' android/app/build.gradle.kts
```

### 3. Instalar no celular

1. Leve o `starflix.apk` ao celular, como na primeira instalação ([App do Celular](App-Celular)).
2. Abra o arquivo e confirme a atualização.
3. Abra o StarFlix. Ele continua conectado ao servidor.

### 4. Instalar na TV

Pelo adb, com o `-r` que **mantém os dados** do app:

```bash
adb connect IP-DA-TV:5555
```

```bash
adb install -r starflix.apk
```

Saída esperada:

```text
Success
```

Por sideload, abra o `starflix.apk` na TV como na primeira vez ([App da TV](App-TV)).

## O que fica e o que se perde

| Situação | Servidor, token e perfil do aparelho |
|-|-|
| Instalar **por cima** (mesma chave, `versionCode` igual ou maior) | **Mantidos**: o aparelho segue conectado |
| **Desinstalar** e instalar de novo | **Apagados**: reconecte o aparelho ([Pareamento e Aparelhos](Pareamento-e-Aparelhos)) |

O app não faz backup na nuvem do Android (`allowBackup` desligado): ao desinstalar, o servidor, o token e o perfil guardados no aparelho se perdem. O aparelho antigo continua listado em **TVs conectadas** ou **Celulares conectados** até você revogá-lo.

Na TV, a linha **Reproduzir a seguir** é atualizada ao abrir o app depois da atualização. O launcher só troca o ícone em cache quando o `versionCode` ou os recursos mudam.

## Trocar a chave de assinatura

Se perdeu `starflix.jks` ou `keystore.properties`, só dá para instalar a versão nova **desinstalando** a anterior:

1. Gere um APK novo com chave nova ([Gerar o APK](Gerar-o-APK)).
2. Desinstale o StarFlix do aparelho.
3. Instale o APK novo e conecte o aparelho de novo.
4. Revogue o aparelho antigo na lista de conectados.

Para desinstalar pela TV com o adb:

```bash
adb uninstall com.starflix.app
```

## Verificação

- [ ] O `build.gradle.kts` mostra o `versionName` da versão nova
- [ ] O `adb install -r` termina com `Success`, ou o celular confirma a atualização
- [ ] O app abre **sem** pedir conexão de novo
- [ ] O Início carrega e um vídeo toca

Para ver a versão instalada na TV:

```bash
adb shell dumpsys package com.starflix.app | grep versionName
```

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | O APK novo foi assinado com **outra chave** | Use a `starflix.jks` original, ou desinstale antes ([Trocar a chave de assinatura](#trocar-a-chave-de-assinatura)) |
| `INSTALL_FAILED_VERSION_DOWNGRADE` | O APK novo tem `versionCode` **menor** que o instalado | Gere o APK da versão correta, ou use `adb install -r -d starflix.apk` |
| O Android recusa a atualização no celular | Chave diferente ou instalação bloqueada | Confira a chave; permita apps desconhecidos para o app que abriu o APK |
| O app pede conexão de novo | O app foi desinstalado, ou os dados foram limpos | Reconecte ([Pareamento e Aparelhos](Pareamento-e-Aparelhos)) |
| O script criou uma chave nova sem avisar | `keystore.properties` não estava em `android/` | Restaure os dois arquivos do backup e compile de novo |
| O ícone da TV não mudou | O launcher guarda o ícone em cache | Confira se o `versionCode` subiu antes de compilar |

## Próximos passos

[Gerar o APK](Gerar-o-APK) · [Pareamento e Aparelhos](Pareamento-e-Aparelhos) · [App do Celular](App-Celular) · [App da TV](App-TV)
