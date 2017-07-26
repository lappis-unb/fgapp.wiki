Este tutorial foi retirado da documentação oficial do React Native, podendo ser acessada por este [link](https://facebook.github.io/react-native/releases/0.40/docs/signed-apk-android.html).

# Gerar uma chave assinada para o aplicativo

Para gerar a chave assinada do aplicativo, é necessário executar o seguinte comando `keytool`. As opções importantes para gerar a chave são:
* __-genkey__: opção utilizada para gerar a chave assinada
* __-keystore__: indica qual o nome do arquivo no qual será escrita a chave
* __-alias__: o nome associado ao arquivo .keystore

```
keytool -genkey -v -keystore my-release-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000
```

A senha pedida se encontra no Google Drive da conta `webmaster.fga@gmail.com`

Após gerar a chave, remova o arquivo `my-release-key.keystore` e adicione o arquivo `fgapp.keystore`, localizado no Google Drive da conta `webmaster.fga@gmail.com`

# Configurando variáveis do Gradle

* Copie o arquivo `fgapp.keystore` gerado pelo comando acima para a pasta `android/app`
* Insira as seguintes informações no arquivo `~/.gradle/gradle.properties`, lembrando de trocar `arquivogerado.keystore` pelo nome do arquivo gerado pelo comando acima, `my_key_alias` pelo alias fornecido e `*****` pela senha fornecida no comando acima:

```
MYAPP_RELEASE_STORE_FILE=fgapp.keystore
MYAPP_RELEASE_KEY_ALIAS=my-key-alias
MYAPP_RELEASE_STORE_PASSWORD=*****
MYAPP_RELEASE_KEY_PASSWORD=*****
```

# Adicionando configurações de login para a configuração do Gradle

Edite o arquivo `android/app/build.gradle` com as seguintes informações

```
...
android {
    ...
    defaultConfig { ... }
    signingConfigs {
        release {
            storeFile file(MYAPP_RELEASE_STORE_FILE)
            storePassword MYAPP_RELEASE_STORE_PASSWORD
            keyAlias MYAPP_RELEASE_KEY_ALIAS
            keyPassword MYAPP_RELEASE_KEY_PASSWORD
        }
    }
    buildTypes {
        release {
            ...
            signingConfig signingConfigs.release
        }
    }
}
...
```

# Gerando o APK

Para gerar o APK, entre na pasta `android` e execute o seguinte comando:
```
$ cd android && ./gradlew assembleRelease
```

Após isso, o apk será gerado na pasta `android/app/build/outputs/apk/app-release.apk`