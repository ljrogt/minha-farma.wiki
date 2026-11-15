# Requisitos e Regras de Negócio

## 1. Requisitos Funcionais (`RF`)

| ID | Descrição | Prioridade | Status |
| :--- | :--- | :--- | :--- |
| **RF01** | Permitir que o usuário cadastre medicamentos. | Alta | Concluído |
| **RF02** | Realizar baixa automática no estoque ao confirmar uma dose. | Alta | Concluído |
| **RF03** | Permitir atualizar manualmente a quantidade em estoque. | Alta | Concluído |
| **RF04** | Emitir alerta visual e notificação de estoque baixo. | Média | Concluído |
| **RF05** | Permitir agendamento flexível de lembretes (horário fixo, intervalo, dias). | Média | Concluído |
| **RF06** | Permitir definir a duração do tratamento em dias. | Média | Concluído |
| **RF07** | Permitir confirmar (tomar) ou adiar doses de medicamentos. | Alta | Concluído |
| **RF08** | Manter registro e histórico de doses tomadas, adiadas e pendentes. | Baixa | Concluído |
| **RF09** | Permitir o cadastro de lote e data de validade dos medicamentos. | Média | Concluído |
| **RF10** | Permitir alertas personalizáveis de vencimento (dias de antecedência). | Alta | Concluído |
| **RF11** | Calcular automaticamente o volume (ml) de medicamentos líquidos. | Média | Concluído |

---

## 2. Requisitos Não Funcionais (`RNF`)

| ID | Categoria | Critério Implementado |
| :--- | :--- | :--- |
| **RNF01** | Desempenho | Operações locais assíncronas via Kotlin Coroutines + SQLite com resposta instantânea (< 2s). |
| **RNF02** | Usabilidade | Cadastro concluído em tela única e botões de ação rápida (**Tomar** / **Adiar 15m**) direto na notificação. |
| **RNF03** | Segurança | Dados armazenados exclusivamente no armazenamento privado local do aplicativo (`farmacia_local.db`), sem compartilhamento externo. |
| **RNF04** | Disponibilidade | Agendamento local via `AlarmManager` e persistência em Room, garantindo operação 100% offline. |
| **RNF05** | Compatibilidade | Interface responsiva em Jetpack Compose Material 3, compatível com Android moderno (incluindo permissão `POST_NOTIFICATIONS` do Android 13+). |

---

## 3. Regras de Negócio (`RN`)

* **RN01 — Bloqueio de Validade Ultrapassada:** O sistema valida a data informada contra `LocalDate.now()` e impede o cadastro ou alteração de medicamentos já vencidos.
* **RN02 — Preenchimento Obrigatório:** Nome, lote, dosagem, frequência, estoque, estoque mínimo e validade são obrigatórios no cadastro/edição.
* **RN03 — Unicidade de Medicamento:** Consulta `RemedioDao.contarPorNome()` antes de salvar para impedir duplicidade de nomes no estoque.
* **RN04 — Bloqueio de Baixa com Estoque Nulo:** Impede confirmar a tomada de uma dose quando `qtdEstoque <= 0` ou menor que a dose necessária, sugerindo a atualização do estoque (`UC02`).
* **RN05 — Alerta de Recompra Restrito a Uso Contínuo:** O aviso de estoque baixo (`qtdEstoque <= estoqueMin`) é disparado apenas quando `usoContinuo == true`.
* **RN06 — Limite de Adiamentos:** Cada dose pode ser adiada no máximo **3 vezes** (`qtdAdiamentos < 3`); após a terceira vez, o botão de adiamento é bloqueado.
* **RN07 — Valores Numéricos Positivos e Fracionários:** Dosagem e estoque aceitam números inteiros e decimais positivos (`Double`), recusando valores negativos ou nulos.
