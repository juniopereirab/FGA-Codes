[English](README.md) · **Português**

# FGA-Codes

**Uma coleção dos meus exercícios e trabalhos dos primeiros semestres de Engenharia de Software na UnB.**

![Status: concluído](https://img.shields.io/badge/status-conclu%C3%ADdo-16a34a)
![UnB · FGA · 2018–2019](https://img.shields.io/badge/UnB%20%C2%B7%20FGA%20%C2%B7%202018%E2%80%932019-003366)

## Objetivo

Mantive este repositório de outubro de 2018 a dezembro de 2019 para guardar tudo o que resolvi nas primeiras disciplinas na Universidade de Brasília (UnB), campus Gama (FGA), Engenharia de Software: Estruturas de Dados 1 e 2, Fundamentos de Arquitetura de Computadores, Python e problemas de treino do URI Online Judge. Ele está arquivado e não recebe mais atualizações.

## O que tem aqui

| Pasta | Assuntos |
|---|---|
| `ED1/algoritmos` | *Estruturas de Dados 1*: busca sequencial e binária, bubble, selection e insertion sort, pilhas, listas simplesmente e duplamente encadeadas (C e C++). |
| `ED1/prova-teorica`, `ED1/prova3` | Provas de treino: contagem de palavras em arquivos de texto, intercalação de vetores ordenados e quatro questões de prova (A–D). |
| `ED2/Implementações` | *Estruturas de Dados 2*: árvore binária, lista encadeada e tabela hash com funções de divisão, multiplicação e dobra, e endereçamento aberto. |
| `ED2/Exercicios - Lista`, `ED2/Prova` | Listas de exercícios, um trabalho prático com anotações (`Dicas.md`), enunciados em PDF e uma questão de prova (intercalar 8 vetores). |
| `FAC` | *Fundamentos de Arquitetura de Computadores*: exercícios em assembly MIPS para o SPIM, fatorial recursivo, raiz quadrada por bissecção escrita em C++ e depois em MIPS, e um resumo das instruções MIPS (`instrucoes.md`). |
| `Python` | Exercícios básicos de Python e aulas de gráficos com matplotlib: dispersão, boxplot, crescimento da população brasileira de 1980 a 2016 (CSV do DataSUS) e um mapa de calor da frequência de dinucleotídeos de DNA gerado em HTML a partir de arquivos FASTA. |
| `Uri` | 55 problemas iniciantes do URI Online Judge (hoje beecrowd), de 1047 a 1159, em C++. |

## Créditos

Os exercícios e algoritmos de ED1 são baseados nestes repositórios:

- [Matheus Faria / TEP](https://github.com/MatheusFaria/TEP)
- [Edsom Jr / TEP](https://github.com/edsomjr/TEP)

Os exercícios e algoritmos de ED2 são baseados no material de:

- [Prof. Bruno Ribas](http://www.brunoribas.com.br)

## O que aprendi

- O básico de C e C++: ponteiros, structs, memória dinâmica e a STL.
- Como as estruturas de dados clássicas funcionam por dentro, porque precisei escrevê-las do zero.
- Como o código vira instruções de máquina, escrevendo o mesmo algoritmo em C++ e em assembly MIPS.
- Minhas primeiras visualizações de dados em Python, lendo arquivos CSV e FASTA na mão.

## Olhando para trás

- Em `Python/exercises.py`, a fórmula de Bhaskara divide por `2*a` sem parênteses (`/2*a`), então calcula `(-b ± √Δ) / 2 · a` em vez de dividir por `2a`.
- Não há configuração de build nem testes: cada arquivo é compilado e conferido na mão. Hoje eu criaria um script simples que roda cada solução com entradas de exemplo.

## Stack

C · C++ · Assembly MIPS (SPIM) · Python · matplotlib

## Rodando localmente

Cada arquivo é independente. Alguns exemplos:

```bash
# C / C++
g++ -o prog Uri/uri1047.cpp && ./prog

# Prova de treino 2 de ED1 (compila o main.cpp com a implementação passada)
cd ED1/prova-teorica/P2_13 && ./build_and_run.sh p2.cpp

# MIPS, com o simulador SPIM
spim -file FAC/fat.spim

# Python (rode de dentro da pasta, os scripts usam caminhos relativos)
cd Python/GraphClasses && python3 PopulateGrowth.py
```
