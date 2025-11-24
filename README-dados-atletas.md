# Dados de Atletas - Sistema de Análise

## Descrição

Este projeto é uma aplicação JavaScript que utiliza classes para gerenciar informações de atletas em competições de ginástica artística. A aplicação calcula categoria, IMC, média válida das notas e exibe todas as informações do atleta.

## Funcionalidades

- **Classe Atleta**: Concentra todos os atributos e métodos relacionados aos atletas
- **Cálculo de Categoria**: Classifica o atleta por idade
- **Cálculo de IMC**: Calcula o Índice de Massa Corporal
- **Cálculo de Média Válida**: Calcula a média das notas desconsiderando a maior e menor nota

## Como Executar

1. Certifique-se de ter o Node.js instalado em sua máquina
2. Clone ou baixe este repositório
3. Abra o terminal na pasta do projeto
4. Execute o seguinte comando:

```bash
node dados-atletas.js
```

## Exemplo de Saída

```
Nome: Cesar Abascal
Idade: 30
Peso: 80
Altura: 1.7
Notas: 10,9.34,8.42,10,7.88
Categoria: Adulto
IMC: 27.68166089965398
Média válida: 9.253333333333332
```

## Estrutura da Classe

### Atributos
- `nome`: Nome do atleta
- `idade`: Idade do atleta
- `peso`: Peso do atleta (em kg)
- `altura`: Altura do atleta (em metros)
- `notas`: Array com as 5 notas do atleta

### Métodos de Cálculo
- `calculaCategoria()`: Calcula a categoria baseada na idade
- `calculaIMC()`: Calcula o IMC usando a fórmula peso / (altura × altura)
- `calculaMediaValida()`: Calcula a média das 3 notas do meio (desconsiderando maior e menor)

### Métodos de Obtenção
- `obtemNomeAtleta()`: Retorna o nome
- `obtemIdadeAtleta()`: Retorna a idade
- `obtemPesoAtleta()`: Retorna o peso
- `obtemAlturaAtleta()`: Retorna a altura
- `obtemNotasAtleta()`: Retorna as notas
- `obtemCategoria()`: Retorna a categoria
- `obtemIMC()`: Retorna o IMC
- `obtemMediaValida()`: Retorna a média válida

## Regras de Cálculo

### Categorias por Idade
- **Infantil**: 9 a 11 anos
- **Juvenil**: 12 e 13 anos
- **Intermediário**: 14 e 15 anos
- **Adulto**: 16 a 30 anos
- **Sem categoria**: Demais idades

### Cálculo de IMC
```
IMC = peso / (altura × altura)
```

### Cálculo de Média Válida
1. Ordena as 5 notas em ordem crescente
2. Remove a menor e a maior nota
3. Calcula a média das 3 notas restantes

## Tecnologias Utilizadas

- JavaScript (ES6+)
- Node.js (para execução)

##  Autor

Projeto desenvolvido como parte do desafio do DEVstart.

