# Spec — relatório final em LaTeX (modelo UFV)

## Objetivo

Escrever o relatório técnico do vulnscan sobre o modelo de TCC do curso de Sistemas de
Informação da UFV-CRP (abnTeX2 + `abntex2-UFV.sty`, baixado do Overleaf pelo usuário em
2026-12-02). O relatório explica a proposta, como o sistema foi construído, como funciona, o
experimento heurística × LLM, os resultados, os problemas encontrados com suas soluções e as
limitações. É o documento formal que acompanha a apresentação de 10 minutos.

## Escopo

Revisado a pedido do usuário (2026-12-02): do modelo fica só a forma; o conteúdo é de
relatório técnico, sem a estrutura de TCC.

- Fonte em `docs/relatorio/`: `relatorio.tex` (principal), um `.tex` por capítulo em
  `capitulos/`, `abntex2-UFV.sty` e `LogoUFV.png` do modelo, e um `README.md` curto com o
  comando de compilação e como subir no Overleaf.
- Mantido do modelo: classe `abntex2` com as mesmas opções (12pt, A4, fonte Latin Modern),
  o `abntex2-UFV.sty` **sem alteração** (margens, recuo, capa, folha de rosto) e o sumário.
- Removido: resumo/abstract, listas de figuras e tabelas, folha de aprovação, referencial
  teórico, trabalhos relacionados, bibliografia (links vão em nota de rodapé).
- Capítulos de relatório:
  1. Introdução: proposta, objetivo, pergunta do experimento.
  2. Visão geral: o que o vulnscan faz e como se usa (`scan`, `benchmark`, relatórios).
  3. Construção: processo (spec/plano, TDD, PRs, CI), arquitetura hexagonal (figura TikZ),
     tecnologias, linha do tempo real do desenvolvimento.
  4. Funcionamento: laboratório de alvos, módulos de ataque, os dois detectores (heurística e
     LLM: prompt, janela do corpo, grounding, backends), fluxo de um caso (figura TikZ).
  5. Experimento: gabarito, protocolo, métricas, reprodutibilidade.
  6. Resultados: tabela de referência, por tipo de falha, evolução entre rodadas, tempo,
     demonstração DVWA low/impossible.
  7. Problemas encontrados e soluções, com a justificativa de cada uma.
  8. Limitações.
  9. Conclusão.
  - Apêndices: gabarito completo e comandos de reprodução.

### Revisão 2 (2026-12-02, a pedido do usuário)

Relatório mais direto: sai a folha de rosto, o sumário, os apêndices, a linha do tempo, o
processo de desenvolvimento, a organização do relatório e a evolução entre rodadas; saem as
citações a issues, arquivos e fontes que não ajudam a entender o sistema. Ficam a capa e sete
capítulos: introdução, o sistema (uso, arquitetura, tecnologias), funcionamento, experimento,
resultados (com a demonstração), problemas e soluções, conclusão (com limitações).

## Fora do escopo

- Código Java, `docs/` existentes e o deck de slides não mudam.
- O PDF compilado e os arquivos auxiliares do LaTeX não vão para o repositório
  (`.gitignore` em `docs/relatorio/`).
- Nomes dos autores, professor e data: ficam como marcadores `[Autores]`, `[Professor(a)]`
  até o usuário informar. Folha de aprovação e banca continuam comentadas, como no modelo.

## Contratos tocados

Nenhum (`docs/contracts.md` não muda).

## Critérios de aceite

1. `pdflatex` ×2 em `docs/relatorio/` termina sem erro e sem referência indefinida (`grep -E "undefined|Undefined" relatorio.log` vazio).
2. Todo número do relatório bate com a fonte no repositório: `docs/experiment.md`,
   `experiments/results/*/summary.csv`, `experiments/ground_truth.yaml`, `docs/evidencias.md`
   e `git log` (contagens de commits, PRs e testes conferidas por comando, não de memória).
3. O resultado do Ultra aparece sempre com a ressalva "41 de 48 julgamentos, 7 ERRO por 429".
4. As limitações de `docs/experiment.md` aparecem no capítulo de limitações: gabarito
   pequeno e da própria equipe, ajustes informados pelo gabarito, sem conjunto de teste
   separado.
5. Nenhuma credencial, chave ou cookie real no texto (`grep -riE "PHPSESSID=[a-z0-9]|nvapi-"`
   vazio).
6. Os arquivos sobem no Overleaf sem ajuste: mesmos nomes de arquivo de estilo e logo do
   modelo, caminhos relativos.

## Referência

Pós-release v0.2.0. Plano de entregáveis: apresentação (feita) e relatório formal
(`apresentacao-e-relatorio`).
