# Levantamento Diagnóstico dos Quartéis — CBMCE (demonstração)

Versão de demonstração do sistema do Levantamento Diagnóstico dos Quartéis do Corpo de Bombeiros Militar do Ceará, publicada pelo GitHub Pages para avaliação antes da implantação definitiva (Google Sheets + Apps Script).

**Acesse:** https://nobredev11.github.io/diagnostico-cbmce-demo/

| Página | Para quem | Arquivo |
|---|---|---|
| Página inicial | Todos | `index.html` |
| 1. Formulário 1 | Comandante da unidade | `f1.html` |
| 2. Validação do Batalhão | Comandante do batalhão (ou oficial designado) | `vb.html` |
| 3. Formulário 2 | Comissão avaliadora — validação in loco do F1 | `f2.html` |
| 4. Painel Admin | Departamento responsável — acompanhamento | `admin.html` |

Versão v8: somente os formulários (as estatísticas serão acrescentadas depois).

## Como funciona nesta demonstração

- As páginas são arquivos HTML independentes, sem servidor.
- O que cada pessoa preenche fica guardado **somente no navegador do próprio aparelho**. Nada é gravado neste repositório.
- Os quartéis exibidos (EX-001 a EX-003 e EX-101) são **fictícios**.
- Os arquivos (`F1_*.json`, `VB_*.json`, `F2_*.json`) passam de uma etapa para outra pelos botões *Compartilhar* / *Copiar*, e chegam ao Admin por *Receber arquivos* / *Colar resposta*.
- A pasta `exemplos/` traz os três arquivos do quartel EX-101 (F1, VB e F2) para testar o fluxo.

## Publicação (GitHub Pages)

Settings → Pages → *Deploy from a branch* → `main` / `(root)` → Save.
O arquivo `.nojekyll` faz o GitHub servir as páginas como estão.

## Observação

Esta é uma versão de avaliação. A versão definitiva terá controle de acesso por usuário e gravação direta na planilha institucional.
