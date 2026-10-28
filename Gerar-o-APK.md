English version: [Building the APK](EN-Building-the-APK)

O StarFlix não traz um APK pronto: você compila o seu com um único script, `scripts/build_apk.sh`, que também cria a chave de assinatura na primeira vez.

## Antes de começar

- Uma máquina **Linux** com acesso à internet. Pode ser o próprio servidor ou outro computador: o servidor do StarFlix **não** precisa de JDK nem de Android SDK
- O projeto baixado (a pasta `android/` e `scripts/build_apk.sh`), por exemplo na instalação do servidor ([Instalação](Instalação))
- **JDK 17**
- **Android SDK** com a plataforma 34 (`compileSdk 34`)
- Cerca de **2 GB de memória livre** para o Gradle (o projeto reserva 2 GB)

> [!NOTE]
> Na primeira compilação o Gradle baixa a si mesmo (versão 8.7) e as dependências do app (Google e Maven Central). Depois disso o cache é reaproveitado e as próximas compilações são bem mais rápidas.

## 1. Instalar o JDK 17

```bash
sudo apt install -y openjdk-17-jdk unzip
```

Confira a versão:

```bash
java -version
```

A saída deve mostrar a versão `17`.

## 2. Instalar o Android SDK

1. Baixe o pacote **Command line tools** (só linha de comando, sem Android Studio) em https://developer.android.com/studio#command-line-tools-only.
2. Descompacte de modo que o `sdkmanager` fique em `~/android-sdk/cmdline-tools/latest/bin/`:

```bash
mkdir -p ~/android-sdk/cmdline-tools
```

```bash
unzip commandlinetools-linux-*_latest.zip -d ~/android-sdk/cmdline-tools
```

```bash
mv ~/android-sdk/cmdline-tools/cmdline-tools ~/android-sdk/cmdline-tools/latest
```

3. Aponte o `ANDROID_HOME` para o SDK:

```bash
export ANDROID_HOME=~/android-sdk
```

4. Aceite as licenças e instale os componentes:

```bash
yes | ~/android-sdk/cmdline-tools/latest/bin/sdkmanager --licenses
```

```bash
~/android-sdk/cmdline-tools/latest/bin/sdkmanager "platforms;android-34" "build-tools;34.0.0" "platform-tools"
```

O `platform-tools` traz o `adb`, usado para instalar na TV ([App da TV](App-TV)).

> [!TIP]
> Em vez da variável `ANDROID_HOME`, você pode criar o arquivo `android/local.properties` com a linha `sdk.dir=/caminho/do/android-sdk`. O script aceita as duas formas. O arquivo não vai para o Git.

## 3. Compilar

Na raiz do projeto (a pasta que contém `android/` e `scripts/`):

```bash
./scripts/build_apk.sh
```

O script:

| Etapa | O que faz |
|-|-|
| 1 | Entra na pasta `android/` |
| 2 | Se **não existir** `keystore.properties`, cria a chave `starflix.jks` com uma senha aleatória e grava os dados em `keystore.properties` |
| 3 | Roda `./gradlew assembleRelease` |
| 4 | Copia o resultado para a raiz do projeto como **`starflix.apk`** |

Ao terminar, ele mostra o caminho:

```
APK: /caminho/do/projeto/starflix.apk
```

## A chave de assinatura

Todo APK Android precisa de assinatura. O script gera uma chave RSA de 2048 bits, alias `starflix`, válida por 10 000 dias.

| Arquivo | Para quê |
|-|-|
| `android/starflix.jks` | A chave (keystore) |
| `android/keystore.properties` | Caminho da chave, alias e senhas |

> [!IMPORTANT]
> **Guarde os dois arquivos** em um lugar seguro, fora do servidor. Para o Android instalar uma versão nova **por cima** da antiga, ela precisa ser assinada com a **mesma chave**. Sem a chave, só dá para instalar a versão nova desinstalando a anterior ([Atualizar o App](Atualizar-o-App)).

> [!WARNING]
> Nunca publique `starflix.jks`, `keystore.properties` nem o `starflix.apk` num repositório ou fórum. O `.gitignore` do projeto já os exclui; não force a inclusão.

Para gerar **uma chave nova** (por exemplo, depois de perder a antiga), apague os dois arquivos e rode o script de novo. O app novo vai exigir desinstalar o antigo.

## Verificação

Confira que o arquivo existe:

```bash
ls -lh starflix.apk
```

Veja o certificado que assinou o APK:

```bash
keytool -printcert -jarfile starflix.apk
```

A saída deve mostrar `CN=StarFlix` como dono do certificado.

## Problemas comuns

| Sintoma | Causa | Correção |
|-|-|-|
| `SDK location not found` | Nem `ANDROID_HOME` nem `android/local.properties` apontam para o SDK | Exporte `ANDROID_HOME` ou crie `local.properties` com `sdk.dir` |
| `Failed to install the following Android SDK packages as some licences have not been accepted` | Licenças não aceitas | Rode o `sdkmanager --licenses` do passo 2 |
| `Permission denied` em `./gradlew` | O arquivo perdeu a permissão de execução | `chmod +x android/gradlew` |
| Erro de versão do Java | O Gradle está usando outro JDK | Instale o JDK 17 e confira `java -version` e `JAVA_HOME` |
| Falha ao baixar o Gradle ou dependências | Sem internet, proxy ou firewall | Libere o acesso a `services.gradle.org`, `dl.google.com` e `repo.maven.apache.org` |
| `Java heap space` ou compilação que morre | Pouca memória | Feche outros programas ou use uma máquina com mais memória |
| `Keystore file ... not found` | `keystore.properties` existe, mas `starflix.jks` sumiu | Restaure o `.jks` do backup ou apague os dois arquivos para gerar chave nova |
| `build_apk.sh: Permission denied` | O script perdeu a permissão de execução | `chmod +x scripts/build_apk.sh` |

Se a compilação falhar por outro motivo, abra uma *issue* no [repositório](https://github.com/LeonardoCruzRJ/starflix/issues) com o trecho final do erro. **Nunca cole as senhas do `keystore.properties`.**

## Próximos passos

[App do Celular](App-Celular) · [App da TV](App-TV) · [Atualizar o App](Atualizar-o-App) · [App Android](App-Android)
