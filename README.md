# Caminhada x Calorias 

Aplicação web responsiva desenvolvida para registrar e acompanhar caminhadas, calculando automaticamente o gasto calórico de cada atividade.

## 📌 Sobre o projeto

O projeto **Caminhada x Calorias** foi desenvolvido como parte de um desafio de programação, com o objetivo de criar uma aplicação capaz de armazenar um histórico de caminhadas e calcular o gasto calórico estimado.

O sistema utiliza a seguinte fórmula:

**Calorias = 0,7 × peso corporal × distância percorrida**

Exemplo:

* Peso: 60 kg
* Distância: 5 km
* Gasto: `0,7 × 60 × 5 = 210 kcal`

Os registros são armazenados localmente no navegador utilizando **localStorage**.

## 🚀 Funcionalidades

*  Cadastro de caminhadas
*  Registro da data
*  Registro do local de partida e chegada
*  Registro da distância percorrida
*  Registro do peso atual
*  Cálculo automático das calorias gastas
*  Exclusão de caminhadas
*  Edição dos registros através de um modal
*  Persistência dos dados com `localStorage`
*  Gráfico comparativo das caminhadas
*  Tema escuro
*  Interface responsiva para diferentes tamanhos de tela

## 🛠️ Tecnologias utilizadas

* HTML5
* CSS3
* JavaScript
* LocalStorage
* Chart.js

## 🧮 Cálculo das calorias

O gasto calórico é estimado utilizando:

calorias = 0,7 × peso × distância

Onde:

* **0,7** = média de calorias por kg corporal e km percorrido
* **peso** = peso atual em kg
* **distância** = distância da caminhada em km

## 💾 Persistência de dados

Os registros são armazenados no navegador através do **LocalStorage**.

Isso permite que as caminhadas continuem disponíveis mesmo depois de fechar e abrir novamente o navegador.

## 📊 Gráfico

A aplicação utiliza a biblioteca **Chart.js** para apresentar um gráfico comparativo do gasto calórico das caminhadas registradas.

## ▶️ Como executar

1. Clone ou baixe este repositório.
2. Abra a pasta do projeto.
3. Abra o arquivo `index.html` no navegador.

Não é necessário instalar servidor ou banco de dados.

## 📱 Responsividade

A interface foi desenvolvida para funcionar em:

*  Computadores
*  Notebooks
*  Celulares
*  Tablets

## 🎯 Objetivo acadêmico

Este projeto foi desenvolvido para praticar conceitos de:

* Desenvolvimento Web
* HTML e CSS
* JavaScript
* Manipulação do DOM
* Eventos
* Armazenamento local
* Cálculos com JavaScript
* Criação de gráficos
* Design responsivo

---

