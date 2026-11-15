# Guia de Build e Testes Manuais

## 1. Compilação e Instalação via Terminal

Na raiz do repositório principal (`~/minha-farma`):

1. Execute `./gradlew installDebug` para compilar o APK de debug e instalar via ADB.
2. Execute `adb shell monkey -p com.farmacia.app -c android.intent.category.LAUNCHER 1` para iniciar o aplicativo no dispositivo.

---

## 2. Roteiro de Validação Funcional

1. **Cadastro e Regras de Negócio (`UC01`, `RN01`, `RN03`, `RF11`):**
   * Na aba **Remédios**, tente cadastrar um medicamento com validade passada e confirme o bloqueio da `RN01`.
   * Cadastre um medicamento válido com lote e validade futura; tente cadastrar outro com o mesmo nome e confirme o bloqueio de duplicidade (`RN03`).
   * Ative a chave **Medicamento líquido** (ex: `100 mg`, concentração `20 mg/ml`) e verifique o cálculo automático de `5 ml`.
2. **Alteração e Exclusão (`UC02`, `UC06`):**
   * Edite um medicamento pelo ícone de lápis e confirme a persistência.
   * Toque na lixeira e verifique o diálogo de confirmação alertando sobre os lembretes vinculados.
3. **Lembretes (`UC07` – `UC10`):**
   * Na aba **Lembretes**, crie um lembrete para um medicamento cadastrado, teste o filtro por remédio (`SD09`), a edição (`SD08`) e a exclusão múltipla (`SD10`).
4. **Doses e Histórico (`UC03`, `UC04`, `RF08`, `RN04`, `RN06`):**
   * Na aba **Doses**, adie uma dose 3 vezes pela janela de opções (`5` a `60` min) e confirme o bloqueio do 4º adiamento (`RN06`).
   * Confirme a tomada (`Tomar`) e verifique a redução automática do estoque e o registro na aba **Histórico**.
   * Teste a edição e exclusão de registros diretamente nos cards de doses.
5. **Notificações (`UC11`):**
   * Aceite a permissão de notificações ao abrir o app.
   * Toque no ícone de sino na barra superior da aba **Doses** para disparar uma notificação de teste e valide os botões **Tomar** e **Adiar 15m** na barra do Android.

## Configuração Obrigatória Pós-Clone

O arquivo `local.properties` não é versionado no repositório. Sempre que clonar o projeto em um novo diretório ou máquina:

1. Crie o arquivo `local.properties` na raiz do projeto apontando para o Android SDK:
   ```bash
   echo "sdk.dir=$HOME/Android/Sdk" > local.properties
   ```
2. Opcionalmente, adicione `ANDROID_HOME` e `platform-tools` ao `~/.bashrc` para evitar repetir esse passo em novos clones:
   ```bash
   echo 'export ANDROID_HOME="$HOME/Android/Sdk"' >> ~/.bashrc
   echo 'export PATH="$PATH:$ANDROID_HOME/platform-tools"' >> ~/.bashrc
   source ~/.bashrc
   ```
3. Caso o ambiente possua Java 25 instalado como padrão, fixe o **JDK 17** no `~/.gradle/gradle.properties`:
   ```bash
   mkdir -p ~/.gradle
   echo "org.gradle.java.home=$(ls -d /usr/lib/jvm/*17* | head -n 1)" >> ~/.gradle/gradle.properties
   ```
4. Se o aparelho já possuir uma instalação antiga assinada por outro computador (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`), desinstale antes de reinstalar:
   ```bash
   adb uninstall com.farmacia.app
   ./gradlew installDebug
   ```
