# 📊 Análise de Aprovação de Empréstimos

Este projeto realiza uma **Análise Exploratória de Dados (EDA)** em um conjunto de dados de solicitações de empréstimos bancários. O objetivo é identificar padrões, entender o perfil dos clientes e visualizar os fatores que mais impactam na decisão de aprovação de crédito.

## 🗂️ Sobre os Dados

O dataset `loanapproval.csv` contém 1.000 registros com as seguintes variáveis:

* **Informações Pessoais:** Idade, gênero, estado civil e número de dependentes.
* **Informações Financeiras:** Renda anual (`annual_income`), valor do empréstimo (`loan_amount`) e score de crédito (`credit_score`).
* **Histórico e Emprego:** Quantidade de empréstimos existentes e status de emprego (Empregado, Autônomo, Desempregado).
* **Variável Alvo:** `loan_approved` (0 para negado, 1 para aprovado).

## 🚀 Tecnologias Utilizadas

O projeto foi desenvolvido em **Python 3** utilizando as seguintes bibliotecas:

* **Pandas:** Limpeza e manipulação de dados.
* **Seaborn:** Criação de gráficos estatísticos atraentes.
* **Matplotlib:** Personalização de visualizações.
* **Jupyter Notebook:** Documentação e execução do código passo a passo.

## 📈 Insights do Projeto

A análise foca em responder perguntas como:
1. Qual a relação entre o **Score de Crédito** e a aprovação?
2. Como a **Renda Anual** influencia o valor do empréstimo solicitado?
3. Existe diferença significativa de aprovação entre diferentes **status de emprego**?

## 🛠️ Como Executar o Projeto

1.  **Clone o repositório:**
    ```bash
    git clone [https://github.com/alissondev-btu/analise_emprestimos.git](https://github.com/alissondev-btu/analise_emprestimos.git)
    ```

2.  **Instale as dependências:**
    ```bash
    pip install pandas seaborn matplotlib notebook
    ```

3.  **Inicie o Jupyter:**
    ```bash
    jupyter notebook
    ```
    Abra o arquivo `main.ipynb` para visualizar a análise completa.

---
## 👤 Autor

**Alisson**
* GitHub: [@alissondev-btu](https://github.com/alissondev-btu)
* Repositório: [analise_emprestimos](https://github.com/alissondev-btu/analise_emprestimos)

---
> *Este projeto faz parte do meu portfólio de Análise de Dados.*
