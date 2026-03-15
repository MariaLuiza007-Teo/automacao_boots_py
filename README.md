# Automação de Cadastro de Produtos com Python
Projeto de automação desenvolvido em **Python** para realizar o cadastro automático de produtos em um sistema web. O script utiliza **PyAutoGUI** para controlar o teclado e o mouse, simulando ações no navegador e **Pandas** para ler os dados de um arquivo CSV contendo as informações dos produtos.

## Funcionalidades
- Acessa automaticamente o navegador
- Realiza login em um sistema web
- Lê uma tabela de produtos a partir de um arquivo CSV
- Preenche automaticamente os campos de cadastro
- Registra múltiplos produtos no sistema

## Tecnologias utilizadas
- Python
- PyAutoGUI
- Pandas
- Automação de interface (RPA)

## Como funciona
1. O script abre o navegador Google Chrome
2. Acessa a página de login do sistema
3. Realiza o login automaticamente
4. Lê os dados do arquivo `produtos.csv`
5. Para cada produto da tabela:
   - Preenche os campos do formulário
   - Envia o cadastro
6. Repete o processo até cadastrar todos os produtos

## Objetivo do projeto
Praticar conceitos de:
- Automação de tarefas com Python
- Manipulação de dados com Pandas
- Controle de mouse e teclado com PyAutoGUI
- Integração entre dados e interface web

## Contexto do projeto
Este projeto foi desenvolvido durante uma **jornada de aprendizado em Python** da Hashtag Treinamentos, acompanhando aulas práticas de automação. Assim, o objetivo foi aplicar, na prática, conceitos de automação de tarefas e manipulação de dados utilizando bibliotecas do ecossistema Python.

## Observação
As coordenadas de clique utilizadas no script podem variar dependendo da resolução da tela ou da posição da janela do navegador. Ou seja, pode ser necessário ajustá-las para diferentes ambientes.