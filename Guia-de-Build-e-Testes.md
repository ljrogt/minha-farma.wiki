# Guia de Build e Testes Manuais

## 1. Compilação e Instalação via Terminal

Na raiz do repositório principal (`~/farmacia-app`):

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
