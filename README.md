# IICC — Aula 3 (3 Nov 2026): Breve Introdução ao LaTeX

Atividades avaliadas da Aula 3 da unidade curricular **Introdução à Ciência da Computação (IICC)**,
Mestrado em Engenharia de Segurança Informática.

## Estrutura

Quatro pastas, uma por atividade avaliada. Cada uma compila de forma independente:

```
mecc-iicc-03/
├── atividade_3/  main.tex  main.pdf  bibliografia.bib
├── atividade_5/  main.tex  main.pdf  bibliografia.bib
├── atividade_6/  main.tex  main.pdf  ipbeja_logo.png
└── atividade_7/  main.tex  main.pdf  bibliografia.bib  ipbeja_logo.png  zotero_export.bib.bak
```

As atividades 6 e 7 começam por uma folha de rosto (capa) com o logótipo da IPBeja, o instituto, a escola, o mestrado, a unidade curricular, o título, a atividade, o autor e Beja/2026 — pelo mesmo modelo da atividade 02. As atividades 3 e 5 são demonstrações de conteúdo neutro (sem tema científico), como o enunciado pede: o ficheiro `.bib` serve apenas como dados para o BibTeX imprimir.

## Atividades

| Atividade | Classe | Características |
|---|---|---|
| **3** | `article` | A4, 11 pt, 1 coluna; título inline (`\maketitle`); `abstract`; secções; referências em `bibliografia.bib` (BibTeX) |
| **5** | `article` | Igual à 3, com `twocolumn` (duas colunas); referências em `bibliografia.bib` (BibTeX) |
| **6** | `report` | Com capítulos, 2 secções por capítulo; referências em `bibliografia.bib` (BibTeX), sem numeração; `\bibname` = Referências |
| **7** | `article` | biblatex (`style=ieee`) + Biber a partir de `bibliografia.bib` (4 entradas citadas) |

## Compilação

XeLaTeX (XeTeX) + Biber. UTF-8 seguro: não se usam `inputenc`/`fontenc`.

```sh
# atividades 3, 5, 6 (BibTeX)
xelatex main.tex && bibtex main && xelatex main.tex && xelatex main.tex

# atividade 7 (biblatex + Biber)
xelatex main.tex && biber main && xelatex main.tex && xelatex main.tex
```

Todas as atividades usam uma `bibliografia.bib` externa, referenciada no `main.tex`
(`\bibliography{...}` no BibTeX, `\addbibresource{...}` no biblatex).

O `.tex` e o `.bib` que depende dele ficam na mesma pasta.

As atividades 3 a 7 são demonstrações de conteúdo neutro (sem tema científico): o `bibliografia.bib` é a exportação do Zotero pedida na atividade — registos que não correspondem ao tema — e serve apenas como dado para o BibTeX/Biber imprimir.

## Notas

- A aula excluiu matemática (`$...$`).
- A entrega é um ZIP com as 4 pastas (3, 5, 6, 7); o prazo indicado no enunciado é 5 de janeiro (confirmar no Moodle).
