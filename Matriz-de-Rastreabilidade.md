# Matriz de Rastreabilidade

| Requisito / Regra | Caso de Uso / Diagrama | Classes / Arquivos Implementados | Status |
| :--- | :--- | :--- | :--- |
| **RF01** (Cadastrar remédio) | `UC01` | `TelaRemedios.kt`, `ControleRemedio.kt`, `Remedio.kt`, `RemedioDao.kt` | Concluído |
| **RF02** (Baixa automática) | `UC03` / `SD03` | `ControleDose.kt` (`processarTomadaDose`), `Remedio.kt` (`reduzirEstoque`) | Concluído |
| **RF03** (Atualizar estoque manual) | `UC02` | `TelaRemedios.kt` (`ExibirFormularioRemedio`), `ControleRemedio.kt` | Concluído |
| **RF04** (Alerta estoque baixo) | `UC05`, `UC11` / `SD11` | `Remedio.kt` (`estoqueBaixo`), `ControleNotificacao.kt` | Concluído |
| **RF05** (Agendamento flexível) | `UC07`, `UC08`, `UC09` | `TelaLembretes.kt`, `ControleLembrete.kt`, `Lembrete.kt` | Concluído |
| **RF06** (Duração do tratamento) | `UC07`, `UC08` | `Lembrete.kt` (`qtdDias`, `dataInicio`, `dataFim`), `TelaLembretes.kt` | Concluído |
| **RF07** (Confirmar ou adiar dose) | `UC03`, `UC04` / `SD03`, `SD04` | `TelaDoses.kt`, `ControleDose.kt`, `NotificacaoReceiver.kt` | Concluído |
| **RF08** (Histórico de doses) | `UC03`, `UC04`, `UC06` | `Dose.kt`, `DoseDao.kt`, `TelaDoses.kt` (`ListaHistoricoDoses`) | Concluído |
| **RF09** (Lote e validade) | `UC01`, `UC02`, `UC05` | `Remedio.kt` (`lote`, `validade`), `TelaRemedios.kt` | Concluído |
| **RF10** (Alerta personalizável validade) | `UC01`, `UC05`, `UC11` | `Remedio.kt` (`diasAlertaValidade`, `validadeProxima`), `ControleNotificacao.kt` | Concluído |
| **RF11** (Cálculo de líquidos) | `UC01`, `UC03`, `UC07` | `Remedio.kt` (`ehLiquido`, `concentracaoMgMl`, `calcularVolumeLiquidoMl`) | Concluído |
| **RN01** (Bloqueio validade vencida) | `UC01`, `UC02` | `ControleRemedio.kt` (`obterErroValidacao`), `Remedio.kt` | Concluído |
| **RN02** (Campos obrigatórios) | `UC01`, `UC02` | `ControleRemedio.kt` (`obterErroValidacao`) | Concluído |
| **RN03** (Bloqueio duplicidade) | `UC01`, `UC02` | `RemedioDao.kt` (`contarPorNome`), `ControleRemedio.kt` | Concluído |
| **RN04** (Bloqueio estoque nulo) | `UC03` | `ControleDose.kt` (`processarTomadaDose`), `TelaDoses.kt` | Concluído |
| **RN05** (Recompra só uso contínuo) | `UC05`, `UC11` | `Remedio.kt` (`usoContinuo`, `estoqueBaixo`) | Concluído |
| **RN06** (Máximo 3 adiamentos) | `UC04` / `SD04` | `Dose.kt` (`qtdAdiamentos`), `ControleDose.kt` (`adiarDose`) | Concluído |
| **RN07** (Inteiros/fracionários positivos) | `UC01`, `UC02` | `Remedio.kt` (`Double`), `ControleRemedio.kt`, `TelaRemedios.kt` | Concluído |
