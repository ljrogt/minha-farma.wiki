# Bem-vindo à Wiki do Minha Farma

O **Minha Farma** é um aplicativo móvel Android projetado para auxiliar pacientes e cuidadores no acompanhamento de tratamentos medicamentosos e no controle do estoque doméstico de medicamentos.

---

## Propósito e Problema Resolvido

No cotidiano familiar, o controle manual de horários e caixas de remédios gera riscos recorrentes:
* Esquecimento de doses ou dúvida se uma dose já foi administrada;
* Descoberta tardia de que um medicamento de uso contínuo acabou;
* Administração acidental de medicamentos com prazo de validade vencido;
* Dificuldade no cálculo de doses fracionadas ou medicamentos líquidos (gotas e xaropes).

O **Minha Farma** centraliza essas rotinas em uma interface simples, operando **100% offline** sem necessidade de criação de contas ou conexão com servidores externos.

---

## Navegação Rápida

1. **[Arquitetura BCE e Banco de Dados](Arquitetura-BCE-e-Banco-de-Dados):** Estrutura de pacotes (*Boundary – Control – Entity*), entidades SQLite/Room e políticas de integridade referencial.
2. **[Requisitos e Regras de Negócio](Requisitos-e-Regras-de-Negocio):** Especificação completa de `RF01`–`RF11`, `RNF01`–`RNF06` e `RN01`–`RN07`.
3. **[Casos de Uso e ADRs](Casos-de-Uso-e-ADRs):** Mapeamento dos 11 Casos de Uso (`UC01`–`UC11`), Diagramas de Sequência (`SD`) e Registros de Decisões Arquiteturais.
4. **[Matriz de Rastreabilidade](Matriz-de-Rastreabilidade):** Relação direta entre requisitos, casos de uso e classes Kotlin implementadas.
5. **[Guia de Build e Testes](Guia-de-Build-e-Testes):** Instruções de compilação via Gradle e roteiro de validação funcional no Android.

## Padrões de Contribuição e Fluxo de Trabalho

Antes de submeter alterações ao código-fonte, consulte o **[Guia de Contribuição (CONTRIBUTING.md)](https://github.com/ljrogt/minha-farma/blob/master/CONTRIBUTING.md)** na raiz do repositório principal. Ele define as regras de criação de branches, padrões de commits, organização das camadas **BCE** e o modelo obrigatório para abertura de Pull Requests.

## Padrões de Contribuição e Fluxo de Trabalho

Antes de submeter alterações ao código-fonte, consulte o **[Guia de Contribuição (CONTRIBUTING.md)](https://github.com/ljrogt/minha-farma/blob/master/CONTRIBUTING.md)** na raiz do repositório principal. Ele define as regras de criação de branches, padrões de commits, organização das camadas **BCE** e o modelo obrigatório para abertura de Pull Requests.
