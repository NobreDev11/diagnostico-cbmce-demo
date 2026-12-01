# Levantamento Diagnóstico dos Quartéis — CBMCE (protótipo integrado)

Protótipo do sistema do Levantamento Diagnóstico dos Quartéis do Corpo de Bombeiros Militar do Ceará, publicado pelo GitHub Pages para avaliação.

**Acesse:** https://nobredev11.github.io/diagnostico-cbmce-demo/

Uma única página com o seletor **Perfil** no topo, que simula quem está usando o sistema:

| Perfil | Etapa |
|---|---|
| Unidade | 1. Formulário 1 — diagnóstico preenchido pelo comandante do quartel |
| Batalhão | 2. Validação do Batalhão — homologação do F1, com alterações justificadas e histórico para auditoria |
| Comissão | 3. Formulário 2 — validação in loco, item a item, do F1 homologado |
| Departamento | 4. Painel Admin — acompanhamento automático de todos os quartéis |

Os dados passam de uma etapa para a outra automaticamente, sem troca de arquivos. Versão v8: somente os formulários (as estatísticas serão acrescentadas depois).

## Observações

- Neste protótipo, os dados ficam no navegador do aparelho onde a página está aberta. A integração definitiva (base de dados, acesso por usuário) ainda será definida.
- Os quartéis EX-001 a EX-003 são fictícios. Em *Dados e backup*, “Restaurar os quartéis de exemplo” recomeça a demonstração.

## Publicação (GitHub Pages)

Settings → Pages → *Deploy from a branch* → `main` / `(root)` → Save.
