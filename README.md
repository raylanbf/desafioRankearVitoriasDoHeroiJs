# 🧮 Calculadora de Partidas Rankeadas

Este projeto foi desenvolvido como parte de um desafio prático da **DIO (Digital Innovation One)**, com o objetivo de aplicar conceitos fundamentais da lógica de programação utilizando **JavaScript**.

A aplicação simula o cálculo do **nível de um herói em partidas ranqueadas**, com base na quantidade de vitórias e derrotas informadas.

---

## 🎯 Objetivo do Desafio

Criar uma função que:
- Receba como parâmetros o número de **vitórias** e **derrotas** de um jogador
- Calcule o **saldo de vitórias**
- Determine o **nível do herói** de acordo com a quantidade de vitórias
- Exiba uma mensagem final no formato especificado

---

## 🧠 Regras de Classificação

O nível do herói é definido com base no número de vitórias:

| Vitórias | Nível |
|--------|--------|
| Menor que 10 | Ferro |
| 11 a 20 | Bronze |
| 21 a 50 | Prata |
| 51 a 80 | Ouro |
| 81 a 90 | Diamante |
| 91 a 100 | Lendário |
| 101 ou mais | Imortal |

---

## 🛠️ Conceitos Utilizados

### 🔹 Variáveis
Utilizadas para armazenar valores como vitórias, derrotas, saldo e nível do herói.

### 🔹 Operadores
- Operador aritmético (`-`) para calcular o saldo de vitórias  
- Operadores relacionais (`<`, `>=`, `<=`) para definir o nível

### 🔹 Estruturas de Decisão
Utilização de `if / else if / else` para determinar o nível do herói com base nas vitórias.

### 🔹 Funções
Toda a lógica principal foi encapsulada em uma função, tornando o código mais organizado e reutilizável.

---

## 💻 Código do Projeto

```javascript
function calcularRank(vitorias, derrotas) {
    const saldoVitorias = vitorias - derrotas;
    let nivel = "";

    if (vitorias < 10) {
        nivel = "Ferro";
    } else if (vitorias >= 11 && vitorias <= 20) {
        nivel = "Bronze";
    } else if (vitorias >= 21 && vitorias <= 50) {
        nivel = "Prata";
    } else if (vitorias >= 51 && vitorias <= 80) {
        nivel = "Ouro";
    } else if (vitorias >= 81 && vitorias <= 90) {
        nivel = "Diamante";
    } else if (vitorias >= 91 && vitorias <= 100) {
        nivel = "Lendário";
    } else {
        nivel = "Imortal";
    }

    return `O Herói tem de saldo de ${saldoVitorias} está no nível de ${nivel}`;
}

// Exemplo de uso
const vitorias = 75;
const derrotas = 20;

console.log(calcularRank(vitorias, derrotas));
