# Relatório técnico (LaTeX)

Relatório final do vulnscan, na formatação do modelo de TCC de Sistemas de Informação da
UFV-CRP (`abntex2-UFV.sty` sem alterações: capa, folha de rosto, margens, fonte). O
conteúdo segue a estrutura de relatório técnico, não a de TCC.

- `relatorio.tex`: documento principal (capa, folha de rosto, sumário, capítulos).
- `capitulos/`: um arquivo por capítulo e por apêndice.
- `abntex2-UFV.sty`, `LogoUFV.png`: do modelo da UFV.

## Compilar

Requer TeX Live com abnTeX2 (`texlive-publishers`), `texlive-pictures` (TikZ) e
`texlive-lang-portuguese`.

```bash
cd docs/relatorio
pdflatex relatorio && pdflatex relatorio   # duas vezes, para o sumário
```

O PDF e os auxiliares não são versionados (`.gitignore`).

## Overleaf

Envie a pasta inteira (sem os auxiliares) como projeto novo, em **New Project → Upload
Project**, com um zip desta pasta. Ou, no projeto do modelo, use **Upload** para os
arquivos e, em **Menu → Main document**, escolha `relatorio.tex`. O compilador padrão
(pdfLaTeX) serve.

## Antes de entregar

- Preencher `\autor{[Autores]}` e `\orientador{[Professor(a)]}` em `relatorio.tex`.
- Conferir o texto do `\preambulo` (nome exato da disciplina).
- Os números vêm de `docs/experiment.md`, dos CSVs locais das rodadas de referência
  (`experiments/results/`, não versionado) e do `git log`; se uma
  rodada nova for feita, atualizar as tabelas dos capítulos 6 e 7.
