Para a configuração do ambiente do FGApp, siga os passos abaixo:

# 1. Instalação do Android

__Baixe o Android Tools__

```bash
https://dl.google.com/android/repository/tools_r25.2.3-linux.zip?hl=pt-br
```

__Crie a pasta onde será instalado o Android__

```
$ sudo mkdir /opt/android
```

__Configure o dono da pasta para o seu usuário__
```
$ sudo chown seuusuario:seuusuario /opt/android
```

**Descompacte o arquivo baixado para a pasta `/opt/android`**
```
$ tar -xf ~/Downloads/tools_r25.2.3-linux.zip -C /opt/android
```

__Execute o Android SDK Manager__
```
$ cd /opt/android/tools
$ ./android
```

__Instale os seguintes pacotes__
* Tools/Android SDK Tools
* Tools/Android SDL Platform-tools
* Tools/Android SDK Build-tools (25.0.1)
* Tools/Android SDK Build-tools (23.0.1)
* Android 6.0(API 23)/SDK Platform
* Android 6.0(API 23)/Intel x86 Atom_64 System Image, Android API 23, revision 9
* Android 6.0(API 23)/Intel x86 Atom System Image, Android API 23, revision 9
* Extras/Android Support Repository

__Cole os seguintes comandos no `.bashrc`__
```
export ANDROID_HOME=/opt/android
export PATH=${PATH}:${ANDROID_HOME}/tools
export PATH=${PATH}:${ANDROID_HOME}/platform-tools
```

__Atualize o `.bashrc`__
```
$ source ~/.bashrc
```

# 2. Instalação do Nodejs
```
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y nodejs
```

# 3. Instalação do React Native
```
$ npm install -g react-native-cli
```

# 4. Executando o emulador

__Crie uma máquina virtual Android (emulador)__
```
$ android avd
# Dentro do programa, clique em "Create virtual android machine"
# Crie o emulador de sua escolha
```

__Execute o emulador e inicie o servidor do React Native__
```
$ emulator @nomedoemulador
$ react-native start

# Note que esses comandos não devem ser interrompidos durante a execução do emulador
```

__Instale o aplicativo no emulador__
```
$ react-native run-android
```

__Para verificar o log do servidor, execute o seguinte comando__
```
$ react-native log-android
```
