# 🔧 Reparo de Peças

Demo de um sistema de **controle de peças avariadas na produção automotiva**, do registro da não conformidade até a peça voltar para a linha (ou ir para refugo). Cada etapa tem um responsável e tudo fica registrado no histórico.

> Recriação de portfólio, feita do zero com dados fictícios. A versão que desenvolvi em produção rodava em **ColdFusion + Oracle**, com perfis de acesso por crachá, leitura de código de barras e módulo de refugo com aproveitamento de componentes.

## Fluxo

AGUARDANDO LIBERAÇÃO → (líder) → EM REPARO → (reparador) → INSPEÇÃO QA → OK → AGUARDANDO RETIRADA → AGUARDANDO BARCODE → FINALIZADO

Se a qualidade reprova (NOK), a peça vai para **REFUGO**.

## Funcionalidades

- **Registro da avaria**: modelo, peça, região, área de reparo, responsável e descrição da não conformidade
- **Perfis com permissão por etapa**: Líder, Reparador, Inspetor QA e Gestor (troque o perfil no topo para testar)
- **Abas por status** com contadores
- **Histórico completo** de cada peça (quem fez, o quê e quando)
- **Busca** e **exportação para CSV/Excel**
- **Registro de barcode** para finalizar a peça

## Como rodar

Abra o index.html no navegador. Não precisa de servidor nem banco; os dados ficam no localStorage.

## Tecnologias

HTML · CSS · JavaScript · localStorage
*(original: ColdFusion 2023 · Oracle · leitor de código de barras)*

---
Feito por [Matheus Lima](https://github.com/MatheusMlc06)
