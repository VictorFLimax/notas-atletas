# Notas de Atletas - Calculadora de Média

##  Descrição

Este projeto é uma aplicação JavaScript que calcula a média das notas de atletas em uma competição de ginástica artística. A aplicação recebe o nome e as cinco notas de cada atleta, calcula a média desconsiderando a maior e menor nota, e apresenta os resultados formatados.

##  Regras da Competição

- Cada jurado fornece uma nota de 1 a 10
- A média é calculada com base nas três notas do meio, desconsiderando a maior e menor nota
- Cinco jurados avaliam cada atleta

##  Como Executar

1. Certifique-se de ter o Node.js instalado em sua máquina
2. Clone ou baixe este repositório
3. Abra o terminal na pasta do projeto
4. Execute o seguinte comando:

```bash
node notas-atletas.js
```

## Exemplo de Saída

```
Atleta: Cesar Abascal
Notas Obtidas: 10,9.34,8.42,10,7.88
Média Válida: 9.253333333333332

Atleta: Fernando Puntel
Notas Obtidas: 8,10,10,7,9.33
Média Válida: 9.11

Atleta: Daiane Jelinsky
Notas Obtidas: 7,10,9.5,9.5,8
Média Válida: 9

Atleta: Bruno Castro
Notas Obtidas: 10,10,10,9,9.5
Média Válida: 9.833333333333334
```

##  Funcionalidades

- Recebe uma matriz de objetos contendo nome e notas dos atletas
- Ordena as notas para identificar a maior e menor
- Calcula a média das três notas do meio
- Exibe os resultados formatados no console

##  Estrutura do Código

O arquivo `notas-atletas.js` contém:
- Array de objetos com os dados dos atletas
- Função `calcularMediaAtletas()` que processa os dados e calcula as médias
- Laço `for` para percorrer todos os atletas
- Métodos JavaScript como `.sort()`, `.slice()`, `.forEach()` e `.join()`

## Tecnologias Utilizadas

- JavaScript (ES5+)
- Node.js (para execução)

## Autor

Projeto desenvolvido como parte do desafio do DEVstart.

