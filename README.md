# 🎓 Sistema de Cadastro de Alunos

Trabalho prático da **AV2 de PCA**, do **Centro Universitário Serra dos Órgãos (UNIFESO)**, em 2025.
Sistema em **Python** para cadastrar, consultar, editar e remover alunos por um menu no terminal. Os dados ficam salvos em um arquivo **CSV** com a biblioteca **pandas**.

![Python](https://img.shields.io/badge/Python_3.10+-3776AB?style=flat&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)

## ✨ Funcionalidades

- **Cadastrar** alunos, com matrícula gerada automaticamente
- **Buscar** por matrícula ou por nome (sem diferenciar maiúsculas e minúsculas)
- **Editar** qualquer campo do cadastro
- **Remover** alunos, com confirmação
- **Persistência automática** em `alunos.csv`: nada se perde ao fechar o programa

Dados guardados de cada aluno: matrícula, nome, rua, número, bairro, cidade, UF, telefone e e-mail.

## 📁 Estrutura

```
├── alunos.py    # Funções do sistema (carregar, inserir, pesquisar, editar, remover) e menu
├── main.py      # Ponto de entrada alternativo com o menu principal
└── alunos.csv   # Base de dados
```

## 🚀 Como executar

**Pré-requisito:** Python 3.10 ou superior

```bash
git clone https://github.com/Jeorgia-Canto/trabalho-av2-pca.git
cd trabalho-av2-pca
pip install pandas
python alunos.py
```

**Menu:**

```
1 - INSERIR
2 - PESQUISAR   → depois: (E)ditar, (R)emover ou (V)oltar
3 - SAIR
```

Testado no Windows 10, com VS Code e Python 3.10+.

## 👩‍💻 Autora

**Jeorgia Luiza da Rosa Canto**: [GitHub](https://github.com/Jeorgia-Canto) · [LinkedIn](https://www.linkedin.com/in/jeorgiacanto)
