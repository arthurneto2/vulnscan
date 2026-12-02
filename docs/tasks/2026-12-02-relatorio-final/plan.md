# Plano — relatório final em LaTeX

Não há código de produção, então não há ciclo red/green. O "teste" de cada passo é a
compilação limpa e a conferência dos números contra a fonte.

Compilação (em `docs/relatorio/`):

```bash
pdflatex -interaction=nonstopmode relatorio && pdflatex -interaction=nonstopmode relatorio
grep -E "undefined|Undefined|^!" relatorio.log   # deve sair vazio
```

## Passos

- [x] 1. **Esqueleto.** Copiar `abntex2-UFV.sty` e `LogoUFV.png` do modelo; `relatorio.tex`
  com o preâmbulo do modelo (título, preâmbulo da disciplina, marcadores de autor e
  professor), `\include` dos capítulos vazios, `.gitignore` dos auxiliares. Verificar:
  compila.
- [x] 2. **Levantamento dos números.** Extrair do repositório, por comando: commits, PRs
  mergeados, testes (`mvn test` ou contagem dos relatórios do surefire), datas, tabela do
  gabarito, `summary.csv` de referência por tipo de falha. Guardar a saída para conferir o
  texto.
- [x] 3. **Cap. 1 Introdução** e **cap. 2 Visão geral**.
- [x] 4. **Cap. 3 Construção**, com a figura da arquitetura e a linha do tempo.
- [x] 5. **Cap. 4 Funcionamento**, com a figura do fluxo de um caso.
- [x] 6. **Cap. 5 Experimento** e **cap. 6 Resultados**.
- [x] 7. **Cap. 7 Problemas e soluções**, **cap. 8 Limitações** e **cap. 9 Conclusão**.
- [x] 8. **Apêndices**: gabarito e reprodução.
- [x] 9. **Verificação final.**
  - Compilação limpa (critério 1).
  - Revisar números contra a saída do passo 2 (critério 2).
  - Conferir os greps dos critérios 3 e 5.
  - Ler o PDF página a página: capa, sumário, tabelas que estouram a margem.
  - `README.md` com compilação e upload no Overleaf.
- [x] 10. **PR.** `mvn clean verify` (o repositório não pode quebrar), commit, PR para o usuário
  aprovar.
