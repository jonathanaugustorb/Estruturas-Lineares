# Tensor.js - Previsão de Preço por Quantidade

Este projeto é uma demonstração prática de Machine Learning utilizando TensorFlow.js. Inicialmente focado em prever notas com base em horas de estudo, foi adaptado para prever o preço total com base na quantidade de itens, mantendo uma relação linear simples (preço = 10 * quantidade).

## Descrição

A aplicação web permite ao usuário inserir uma quantidade de itens e, utilizando um modelo de regressão linear treinado, prevê o preço total estimado. O modelo é treinado com dados simples: quantidades [1,2,3,4] correspondendo a preços [10,20,30,40].

## Funcionalidades

- Interface simples e intuitiva para entrada de dados
- Previsão em tempo real usando TensorFlow.js
- Estilização responsiva com CSS
- Validação básica de entrada (valores não negativos)

## Tecnologias Utilizadas

- **HTML5**: Estrutura da página
- **CSS3**: Estilização e layout
- **JavaScript**: Lógica da aplicação
- **TensorFlow.js**: Biblioteca para Machine Learning no navegador

## Como Usar

1. Abra o arquivo `index.html` em um navegador web moderno
2. Digite a quantidade de itens desejada no campo de entrada
3. Clique no botão "Prever Preço" para obter a estimativa

## Estrutura do Projeto

- `index.html`: Página principal da aplicação
- `style.css`: Arquivo de estilos CSS
- `script.js`: Lógica JavaScript com TensorFlow.js
- `changes.txt`: Registro das alterações realizadas no projeto
- `README.md`: Este arquivo

## Alterações Recentes

O projeto foi originalmente desenvolvido para previsão de notas escolares. As principais mudanças incluem:

- Adaptação do tema para previsão de preços
- Criação de arquivo CSS para melhor aparência
- Ajustes nos dados de treinamento e textos da interface
- Manutenção das boas práticas de código e estrutura assíncrona

## Próximos Passos

- Implementar validação mais robusta de entrada
- Adicionar mais dados de treinamento para melhorar a precisão
- Explorar outros algoritmos de ML além da regressão linear
- Adicionar gráficos para visualização dos dados

---

Desenvolvido como parte de estudos práticos de Machine Learning com TensorFlow.js.