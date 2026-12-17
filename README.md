# Trabalho Final — COE241 / COS868 (2026/2)

**Disciplina:** COE241 – Estatística e Modelos Probabilísticos / COS868 – Probabilidade e Estatística para Aprendizado de Máquina  
**Professora:** Rosa Maria Meri Leão  
**Autora:** Alice Duarte  

## Descrição

Este repositório contém a análise estatística completa, modelagem paramétrica (MLE e Inferência Bayesiana com *priors* conjugadas) e testes de hipótese via Razão de Verossimilhanças (LRT) sobre o conjunto de medições de desempenho de rede **M-Lab NDT** (`ndt_tests_tratado.csv`), comparando em profundidade os clientes `client01` e `client05`.

## Arquivos

- [`projeto_coe241_cos868.ipynb`](projeto_coe241_cos868.ipynb): *Jupyter Notebook* completo (Partes 1 e 2) em português, com derivações matemáticas em LaTeX, tabelas descritivas (13 clientes e 7 servidores), gráficos diagnósticos e resultados executados.
- [`ndt_tests_tratado.csv`](ndt_tests_tratado.csv): Base de dados original utilizada na análise (7.087 registros de agosto de 2025; 7.080 válidos após remoção de sentinelas negativas).

## Como Executar

```bash
pip install numpy pandas scipy matplotlib seaborn jupyter
jupyter notebook projeto_coe241_cos868.ipynb
```
