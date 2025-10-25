# 🏅 Projeto Atleta JS

![JavaScript](https://img.shields.io/badge/Language-JavaScript-yellow?logo=javascript)
![Node.js](https://img.shields.io/badge/Runtime-Node.js-green?logo=node.js)
![License](https://img.shields.io/badge/License-MIT-blue)

## 🔹 Resumo do Projeto
Este projeto é uma aplicação em **JavaScript** que recebe informações de um atleta, realiza cálculos importantes e exibe os resultados para o usuário. O foco principal é trabalhar com **classes**, métodos e encapsulamento de dados.  

A aplicação calcula:
- Categoria do atleta
- IMC (Índice de Massa Corporal)
- Média válida das notas
- Exibe todas as informações de forma organizada

---

## 🔹 Introdução
Inspirado em competições anteriores, o objetivo deste projeto é criar um software que permita:

1. Inserir informações do atleta
2. Calcular a categoria por faixa etária
3. Calcular o IMC com base em peso e altura
4. Calcular a média válida das notas
5. Exibir todos os dados do atleta no console

---

## 🛠️ Especificações

### Classe `Atleta`
A classe deve conter os seguintes **atributos**:

- `nome` – Nome do atleta
- `idade` – Idade do atleta
- `peso` – Peso em kg
- `altura` – Altura em metros
- `notas` – Array de notas

### Métodos da Classe

| Método | Função |
|--------|--------|
| `calculaCategoria()` | Calcula a categoria do atleta pela idade |
| `calculaIMC()` | Calcula o IMC do atleta |
| `calculaMediaValida()` | Calcula a média válida das notas |
| `obtemNomeAtleta()` | Retorna o nome do atleta |
| `obtemIdadeAtleta()` | Retorna a idade do atleta |
| `obtemPesoAtleta()` | Retorna o peso do atleta |
| `obtemNotasAtleta()` | Retorna as notas do atleta |
| `obtemCategoria()` | Retorna a categoria do atleta |
| `obtemIMC()` | Retorna o IMC do atleta |
| `obtemMediaValida()` | Retorna a média válida do atleta |

---

## 📏 Regras de Cálculo

### Categoria
- Infantil: 9 a 11 anos  
- Juvenil: 12 a 13 anos  
- Intermediário: 14 a 15 anos  
- Adulto: 16 a 30 anos  
- Sem categoria: demais idades  

### IMC
Fórmula:  
- IMC = peso / (altura * altura)


### Média Válida
- Descartar a maior e a menor nota
- Calcular a média das demais notas

---

## 💻 Exemplo de Uso

```javascript
// Declara o atleta
const atleta = new Atleta(
    "Cesar Abascal",
    30,
    80,
    1.70,
    [10, 9.34, 8.42, 10, 7.88]
);

// Exibe informações do atleta
console.log(`Nome: ${atleta.obtemNomeAtleta()}`);
console.log(`Idade: ${atleta.obtemIdadeAtleta()}`);
console.log(`Peso: ${atleta.obtemPesoAtleta()}`);
console.log(`Altura: ${atleta.altura}`);
console.log(`Notas: ${atleta.obtemNotasAtleta()}`);
console.log(`Categoria: ${atleta.obtemCategoria()}`);
console.log(`IMC: ${atleta.obtemIMC()}`);
console.log(`Média válida: ${atleta.obtemMediaValida()}`);
```

### Saída esperada
Nome: Cesar Abascal</br>
Idade: 30</br>
Peso: 80</br>
Altura: 1.7</br>
Notas: 10,9.34,8.42,10,7.88</br>
Categoria: Adulto</br>
IMC: 27.68166089965398</br>
Média válida: 9.25333333</br>

### ⚙️ Tecnologias Utilizadas

JavaScript (ES6)
Node.js (opcional)

### 🚀 Como Executar
bash<br/>
1- Clone o repositório: <br/>
&nbsp; &nbsp;&nbsp;https://github.com/kelver-web/dados-atletas.git<br/>
2- Entre na pasta do projeto:<br/>
&nbsp; &nbsp;&nbsp;cd dados-atletas<br/>
3- Execute o script no Node.js:</br>
&nbsp;&nbsp;&nbsp;node dados-atletas.js</br>
4 - Veja o resultado no console.
