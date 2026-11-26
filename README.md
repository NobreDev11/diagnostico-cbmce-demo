# Levantamento Diagnóstico dos Quartéis — CBMCE (demonstração)

Versão de demonstração do sistema do Levantamento Diagnóstico dos Quartéis do Corpo de Bombeiros Militar do Ceará, publicada pelo GitHub Pages para avaliação antes da implantação definitiva (Google Sheets + Apps Script).

**Acesse:** https://nobredev11.github.io/diagnostico-cbmce-demo/

| Página | Para quem | Arquivo |
|---|---|---|
| Página inicial | Todos | `index.html` |
| Painel Admin | Departamento responsável | `admin.html` |
| Formulário 1 | Comandante da unidade | `f1.html` |
| Formulário 2 | Comissão avaliadora (visita) | `f2.html` |

## Como funciona nesta demonstração

- As páginas são arquivos HTML independentes, sem servidor.
- O que cada pessoa preenche fica guardado **somente no navegador do próprio aparelho**. Nada é gravado neste repositório.
- Os quartéis exibidos (EX-001 a EX-003 e EX-101) são **fictícios**.
- As respostas passam do Formulário 1 e do Formulário 2 para o Painel Admin por arquivo (`.json`) ou texto, pelo botão *Compartilhar* / *Copiar resposta* e por *Receber respostas* / *Colar resposta* no Admin.
- A pasta `exemplos/` traz duas respostas prontas (F1 e F2 do quartel EX-101) para testar o recebimento no Admin.

## Publicação (GitHub Pages)

Settings → Pages → *Deploy from a branch* → `main` / `(root)` → Save.
O arquivo `.nojekyll` faz o GitHub servir as páginas como estão.

## Observação

Esta é uma versão de avaliação. A versão definitiva terá controle de acesso por usuário e gravação direta na planilha institucional.
