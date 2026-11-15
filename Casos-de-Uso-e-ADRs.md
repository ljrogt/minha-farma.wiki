# Casos de Uso e Decisões Arquiteturais (ADRs)

## 1. Cobertura dos Casos de Uso (`UC01` – `UC11`)

### Módulo de Medicamentos (Aba *Remédios*)
* **UC05 — Gerenciar Remédio:** Listagem dos medicamentos cadastrados com destaque visual para alertas de estoque baixo/zerado e validade próxima.
* **UC01 — Cadastrar Remédio:** Formulário único com validações das regras `RN01`, `RN02`, `RN03`, `RN07` e cálculo de líquidos (`RF11`).
* **UC02 — Alterar Remédio:** Reutiliza o formulário em modo de edição preservando a chave primária no Room, permitindo reposição manual de estoque (`RF03`).
* **UC06 — Deletar Remédio:** Exibe diálogo de confirmação alertando sobre a exclusão dos lembretes vinculados (`CASCADE`), preservando o histórico de doses (`SET_NULL`).

### Módulo de Doses (Aba *Doses*)
* **UC03 — Tomar Dose (`SD03`):** Executa `processarTomadaDose(idDose)`, dá baixa automática no estoque (`reduzirEstoque`), registra `TOMADA` no histórico e agenda a próxima dose conforme a frequência.
* **UC04 — Adiar Dose (`SD04`):** Abre `FronteiraOpcoesAdiar` (`5`, `10`, `15`, `30`, `60` min), valida o limite de 3 adiamentos (`RN06`), cancela o alarme anterior e agenda o novo horário via `ServicoNotificacao`.
* **Extensão de Manutenção:** Permite modificar data/hora, quantidade ou status e excluir registros individuais tanto na fila de pendentes quanto no histórico.

### Módulo de Lembretes (Aba *Lembretes*)
* **UC09 — Gerenciar Lembrete (`SD09`):** Lista os lembretes com filtro por medicamento (`listarLembretesPorRemedio`) e interruptor de ativação/pausa (`atualizarStatusNotificacao`).
* **UC07 — Cadastrar Lembretes (`SD07`):** Permite definir tipo de agendamento (`RF05`), horário, duração em dias (`RF06`) e exibe alerta preventivo se o remédio estiver vencido ou sem estoque.
* **UC08 — Alterar Lembretes (`SD08`):** Carrega os dados do lembrete selecionado, valida e reagenda o alarme correspondente.
* **UC10 — Apagar Lembretes (`SD10`):** Suporta exclusão individual ou seleção múltipla em lote, exibindo alerta extra caso existam doses pendentes associadas.

### Módulo de Notificações
* **UC11 — Receber Mensagem/Notificação (`SD11`):** Verifica alertas diários (`verificarAlertasDiarios`), exibe notificações do sistema com ações rápidas (**Tomar** / **Adiar 15m**), encaminha cliques para a tela correspondente e mantém banners internos caso as notificações do Android estejam desativadas.

---

## 2. Registros de Decisões Arquiteturais (ADRs)

### ADR-01 (B1): Estilo Arquitetural Macro — Padrão BCE
* **Status:** Aceito
* **Contexto:** Necessidade de manter fidelidade direta entre os diagramas UML (classes e sequência) e o código-fonte Android.
* **Decisão:** Adotar a separação em *Boundary* (`ui/`), *Control* (`control/`) e *Entity* (`model/`).
* **Consequências:** Facilita a rastreabilidade de requisitos e isola regras de negócio da camada visual Compose.

### ADR-02 (B2): Persistência Local com SQLite via Android Room
* **Status:** Aceito
* **Contexto:** Premissa de funcionamento 100% offline (`RNF04`), sem login ou servidor remoto, suportando até 100 remédios e 12 meses de histórico (`RNF06`).
* **Decisão:** Utilizar **Room Persistence Library** com banco local `farmacia_local.db`.
* **Consequências:** Garante integridade referencial nativa (`CASCADE` e `SET_NULL`), consultas tipadas em tempo de compilação e latência inferior a 50ms.

### ADR-03 (B4): Ausência de Autenticação Remota
* **Status:** Aceito
* **Contexto:** O aplicativo destina-se ao controle doméstico individual ou de um cuidador no próprio aparelho, priorizando agilidade (`RNF02`) e privacidade local (`RNF03`).
* **Decisão:** Não implementar tela de login ou backend em nuvem.
* **Consequências:** Elimina barreiras de entrada e dependência de internet; exige backup manual caso o usuário troque de dispositivo.

### ADR-04 (B6): Interface Declarativa com Jetpack Compose (Material 3)
* **Status:** Aceito
* **Contexto:** Necessidade de interface legível, adaptável a diferentes tamanhos de tela (`RNF05`) e com navegação clara entre os três domínios principais.
* **Decisão:** Utilizar Jetpack Compose com `NavigationBar` inferior (Doses, Remédios, Lembretes) e ocultação automática durante formulários.
* **Consequências:** Código de UI conciso, reativo ao estado dos controladores BCE e livre de arquivos XML de layout.

### ADR-05 (C1/C2): Agendamento Offline e Desacoplamento de Notificações
* **Status:** Aceito
* **Contexto:** Os lembretes devem disparar mesmo com o aplicativo fechado ou sem internet (`RNF04`), permitindo confirmar ou adiar a dose sem abrir o app (`RNF02`).
* **Decisão:** Utilizar `AlarmManager.setAndAllowWhileIdle()` combinado com `NotificacaoReceiver` (`BroadcastReceiver`) e `PendingIntent` para ações rápidas.
* **Consequências:** Resiliência total a falhas de rede e baixo consumo de bateria.
