# Trabalho Final — COE241 / COS868 (2026/2)

**Disciplina:** COE241 – Estatística e Modelos Probabilísticos / COS868 – Probabilidade e Estatística para Aprendizado de Máquina  
**Professora:** Rosa Maria Meri Leão  
**Autoras:** Alice Duarte Faria Ribeiro e Rafaella Lenzi Romano  

## Estrutura do Repositório

O projeto separa integralmente o **código reprodutível**, os **dados** e o **relatório acadêmico em LaTeX**:

```text
trabalho-final-coe241/
├── dados/
│   └── ndt_tests_tratado.csv              # Base M-Lab NDT (agosto de 2025)
├── codigo/
│   └── analise_coe241_cos868.ipynb        # Notebook de código que executa todas as análises e exporta figuras e tabelas LaTeX
└── relatorio/
    ├── main.tex                           # Relatório completo em LaTeX (Partes 1 e 2 + Apêndice A)
    ├── main.pdf                           # Versão compilada em PDF do relatório (21 páginas)
    ├── figuras/                           # 9 figuras em alta resolução geradas pelo notebook
    └── tabelas/                           # 15 tabelas booktabs (.tex) geradas automaticamente pelo notebook
```

## Como Reproduzir as Análises (Código)

```bash
pip install numpy pandas scipy matplotlib seaborn jupyter
cd codigo
jupyter notebook analise_coe241_cos868.ipynb
```

Ao executar todas as células de `codigo/analise_coe241_cos868.ipynb`, todas as figuras (`relatorio/figuras/*.png`) e tabelas (`relatorio/tabelas/*.tex`) são regeneradas automaticamente sem necessidade de edição manual.

## Como Compilar o Relatório em LaTeX

- **Overleaf (recomendado):** importe este repositório diretamente do GitHub (ou faça upload da pasta `relatorio/` compactada em `.zip`), defina `relatorio/main.tex` como documento principal com compilador **pdfLaTeX** e clique em **Recompile**.
- **Localmente (TeX Live / MiKTeX):**
  ```bash
  cd relatorio
  pdflatex main.tex
  pdflatex main.tex
  ```
