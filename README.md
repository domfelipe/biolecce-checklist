# Biolecce — Checklist de Acessos por Departamento

Versão web interativa do formulário `Biolecce_Checklist_Permissoes_Preenchivel.pdf` (v1.0, 16 páginas).

## O que faz

- **Wizard em 17 etapas** no lugar das 16 páginas: identificação → funções → entrada nos 10 módulos → 13 matrizes de permissão → aprovação → resumo
- **Barra de progresso geral** no topo + percentual por etapa na navegação lateral
- **Funções preenchidas uma vez** (F01–F08) e reutilizadas em todas as matrizes
- **Permissões explicativas**: clique no código (ex.: COM01) para ver descrição completa e a base documental — tags `C` (controle no portal), `R` (regra confirmada), `V` (a validar tecnicamente)
- **Toggle "revisado" por etapa** — marcação consciente de que a seção foi conferida, mesmo sem nenhuma caixa marcada
- **Autosave no navegador** (localStorage), **exportar/importar .json** para continuar em outra máquina, **imprimir/PDF**
- **Resumo consolidado por função** com módulos, permissões, restrições e decisão (Aprovar/Revisar)

## Como usar

Abra `index.html` no navegador — não precisa de build nem servidor.

## Deploy no GitHub Pages

Opção 1 — este repositório (pasta servida):

1. Faça commit desta pasta e dê push para `main`
2. Em **Settings → Pages**, selecione `Deploy from a branch`, branch `main`, pasta `/biolecce-checklist` *(se a opção de subpasta não aparecer, use a opção 2)*
3. URL: `https://domfelipe.github.io/domco-devsquad/biolecce-checklist/`

Opção 2 — repositório dedicado (recomendado para a Biolecce):

```bash
mkdir biolecce-checklist && cd biolecce-checklist
cp /caminho/para/biolecce-checklist/index.html .
git init && git add . && git commit -m "Checklist de acessos Biolecce"
gh repo create biolecce-checklist --public --source=. --push
gh api repos/{owner}/biolecce-checklist/pages -X POST -f "build_type=workflow" # ou Settings → Pages
```

Em **Settings → Pages → Deploy from a branch → main / (root)**. URL: `https://<owner>.github.io/biolecce-checklist/`

## Notas

- O preenchimento é salvo **somente no navegador** (localStorage). Use **Exportar** para gerar o `.json` de registro e **Importar** para restaurar.
- Os dados das 95 permissões foram extraídos do PDF v1.0; cada matriz cita a página da documentação funcional de origem.
