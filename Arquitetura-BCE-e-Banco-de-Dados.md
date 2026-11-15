# Arquitetura BCE e Banco de Dados

## 1. Padrão Arquitetural BCE (*Boundary – Control – Entity*)

Para garantir baixo acoplamento entre a interface gráfica, as regras de negócio e a persistência local, o sistema foi estruturado conforme o diagrama de classes BCE:

| Camada | Estereótipo UML | Pacote Kotlin | Responsabilidade |
| :--- | :--- | :--- | :--- |
| **Fronteira** | `<<boundary>>` | `ui/` e `service/AvisoNotificacao.kt` | Renderização de telas em Jetpack Compose, captura de eventos do usuário e exibição de notificações/diálogos. |
| **Controle** | `<<control>>` | `control/` | Orquestração dos fluxos dos casos de uso, aplicação das regras de negócio (`RN01`–`RN07`) e comunicação entre entidades e serviços. |
| **Entidade** | `<<entity>>` | `model/` | Representação dos dados do domínio (`Remedio`, `Dose`, `Lembrete`), validações intrínsecas e operações de persistência. |
| **Persistência** | DAO / Database | `data/` | Mapeamento objeto-relacional via **Room** sobre **SQLite** (`farmacia_local.db`, versão 4). |
| **Infraestrutura** | Serviços Android | `service/` | Agendamento de alarmes offline (`AlarmManager`) e recepção de eventos em segundo plano (`BroadcastReceiver`). |

---

## 2. Modelo Relacional (SQLite / Room v4)

### Tabela `remedios` (`Remedio.kt`)
* `id` (`Int`, PK auto-incremento)
* `nome` (`String`) — unicidade validada pela `RN03`
* `lote` (`String`) — rastreamento de lote (`RF09`)
* `dosagem` (`Double`) — suporta valores inteiros e fracionários (`RN07`)
* `frequenciaHoras` (`Int`) — intervalo padrão entre doses
* `qtdEstoque` (`Double`) e `estoqueMin` (`Double`)
* `validade` (`Int`) — armazenada no formato `AAAAMMDD` (`RN01`)
* `diasAlertaValidade` (`Int`) — antecedência personalizável (`RF10`)
* `usoContinuo` (`Boolean`) — habilita alertas de recompra (`RN05`)
* `ehLiquido` (`Boolean`) e `concentracaoMgMl` (`Double`) — cálculo de volume em ml (`RF11`)

### Tabela `doses` (`Dose.kt`)
* `id` (`Int`, PK auto-incremento)
* `remedioId` (`Int?`, FK -> `remedios.id` com **`onDelete = ForeignKey.SET_NULL`**)
* `remedioNomeSnapshot` (`String`) e `descricaoDoseSnapshot` (`String`)
* `dataHoraPrevista` (`String`, ISO-8601)
* `dataHoraTomada` (`String?`, ISO-8601)
* `status` (`String`) — `PENDENTE`, `ADIADA` ou `TOMADA`
* `qtdAdiamentos` (`Int`) — contador controlado pela `RN06` (máximo 3)

> **Integridade do Histórico (`UC06` / `RF08`):** A chave estrangeira utiliza `SET_NULL` combinada com campos *snapshot* do nome e da dose. Se o usuário excluir um medicamento, o histórico de doses já tomadas permanece íntegro para consultas médicas.

### Tabela `lembretes` (`Lembrete.kt`)
* `id` (`Int`, PK auto-incremento)
* `remedioId` (`Int`, FK -> `remedios.id` com **`onDelete = ForeignKey.CASCADE`**)
* `horario` (`String`, `HH:mm`)
* `mensagem` (`String`)
* `status` (`Boolean`) — ativo ou pausado
* `dataInicio` (`String`) e `dataFim` (`String`)
* `qtdDias` (`Int`) — duração do tratamento (`RF06`)
* `tipo` (`String`) — `Horário Fixo`, `Intervalo em Horas` ou `Dias da Semana` (`RF05`)

> **Limpeza em Cascata (`UC06`):** Ao excluir um medicamento, todos os lembretes associados a ele são removidos automaticamente pelo SQLite (`CASCADE`).
