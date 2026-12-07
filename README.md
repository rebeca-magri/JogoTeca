# 🕹️ Coleção de Jogos CLI em Python (Arcade de Terminal)

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![CLI](https://img.shields.io/badge/Interface-CLI%20%2F%20Terminal-2E7D32?style=for-the-badge)
![Zero Dependências](https://img.shields.io/badge/Dependências-Biblioteca%20Padrão-6A1B9A?style=for-the-badge)

## 1. Sobre o Projeto

Este projeto foi desenvolvido como parte da minha jornada prática de aprendizado em **Desenvolvimento de Sistemas**, com foco em lógica de programação, estruturas de repetição, manipulação de estruturas de dados e modularização de código em Python.

Construí uma central de minijogos clássicos executados diretamente no terminal (CLI), com arte em ASCII, gerenciamento de estados e feedback interativo. O objetivo deste repositório no meu portfólio é demonstrar minha evolução na resolução de problemas lógicos, organização de pacotes/módulos e escrita de código limpo e legível sem depender de bibliotecas externas.

---

## 2. O que o Projeto Faz

A aplicação funciona como um **Hub de Jogos de Terminal** controlado por um menu principal (`main_2.py`), permitindo ao usuário escolher entre diversos desafios e retornar ao menu ao final de cada partida:

* **Menu Principal (`main_2.py`):** Central interativa em loop contínuo com arte ASCII e seleção numérica (`0` a `8`) que importa e executa cada jogo de forma independente.
* **Mad Libs — História Maluca (`historia_maluca.py`):** Gerador de narrativas dinâmicas a partir de palavras inseridas pelo usuário usando *f-strings*.
* **Adivinhe o Número (`adivinha_numero.py` & `adivinha.py`):** Duas versões do clássico jogo de adivinhação — uma com 4 níveis de dificuldade (*Noob*, *Médio*, *Profissional* e *SENAI*) e a versão *2.0* com sistema de 3 vidas e dicas de "maior" ou "menor".
* **Tabuada Relâmpago (`tabuada.py`):** Desafio matemático dinâmico com multiplicação de números aleatórios de 1 a 20.
* **Cara ou Coroa (`cara_or_coroa.py`):** Simulador de lançamento de moeda com arte ASCII e validação case-insensitive.
* **Ímpar ou Par (`game_impar_or_par.py`):** Partida contra o computador utilizando operador de módulo (`%`) e validação de entrada (limite de 0 a 10 dedos).
* **Jogo das Três Coisas (`jogo_das_tres_coisas.py`):** Variação temática de *Pedra, Papel e Tesoura* inspirada em *Alvin e os Esquilos* (*Alvin*, *Simon* e *Theodore*).
* **Genius (`genius.py`):** Jogo de memória sequencial que altera dinamicamente as cores do terminal a cada rodada e valida as combinações digitadas pelo jogador.
* **Jogo da Forca (`forca.py`):** Implementação completa do clássico jogo de adivinhação de palavras com desenho progressivo da forca em ASCII em 8 estágios, controle de letras tentadas e *type hints*.

---

## 3. Tecnologias e Tomada de Decisão

* **Python 3**
* **Módulos Nativos da Biblioteca Padrão (`random`, `os`, `time`)**

**Por que escolhi construir apenas com Python puro (Biblioteca Padrão)?**
Para consolidar os fundamentos de algoritmos e estruturas de dados sem abstrações externas, optei por desenvolver todo o ecossistema utilizando exclusivamente a biblioteca padrão do Python. Essa decisão garantiu **zero necessidade de instalação de pacotes (`pip`)**, execução leve em qualquer ambiente e domínio prático de conceitos essenciais como laços `while`, condicionais encadeadas, manipulação de listas e dicionários, além de tratamento de strings.

---

## 4. Boas Práticas Aplicadas

Mesmo sendo um projeto de linha de comando, estruturei o código seguindo práticas de organização e legibilidade:

* **Modularização e Separação de Responsabilidades:** Cada jogo foi isolado em seu próprio módulo/pacote e encapsulado em uma função principal (ex.: `jogar_genius()`, `jogar_forca()`, `jogar_tabuada()`), mantendo o arquivo `main_2.py` enxuto e atuando apenas como orquestrador de rotas.
* **Uso de `if __name__ == "__main__":`:** Aplicado em todos os módulos para permitir que cada jogo seja executado e testado tanto de forma isolada quanto importado pelo menu principal sem disparar execuções indesejadas.
* **Tipagem Estática Opcional (*Type Hints*) e Docstrings:** Implementadas no módulo `forca.py` (ex.: `def escolher_palavra() -> str:` e `def desenhar_forca(erro: int):`) para documentar o contrato das funções e facilitar a manutenção do código.

---

## 5. Como Executar Localmente

Como o projeto utiliza apenas recursos nativos do Python, basta ter o **Python 3** instalado na sua máquina:

1. **Clone este repositório** no seu terminal:
   ```bash
   git clone [https://github.com/rebeca-magri/JogoTeca.git](https://github.com/rebeca-magri/JogoTeca.git)
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd JogoTeca
   ```

3. **Execute o menu principal:**
   ```bash
   python main_2.py
   ```
   *(Caso utilize o VS Code, abra a pasta do projeto e clique no botão **Run Python File** no canto superior direito do arquivo `main_2.py`).*

> **Nota sobre compatibilidade:** Os jogos `genius.py` e `forca.py` utilizam comandos nativos do terminal Windows (`cls` e `color`) para limpeza de tela e efeitos visuais de cores.

---

## 6. Contato

Ficou com alguma dúvida ou quer conversar sobre oportunidades na área de desenvolvimento? Vamos nos conectar!

* **GitHub:** [github.com/rebeca-magri](https://github.com/rebeca-magri)
