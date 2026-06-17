# 📘 Guia Básico de COBOL para Iniciantes
Documentação : https://gnucobol.sourceforge.io/doc/gnucobol.html

Atualmente existem dois ambientes para executar programas escritos em Cobol: Alta plataforma (Mainframe) e Plataforma Open (Windows, Linux).

## 1. A Estrutura de um Programa (A Hierarquia)
A melhor forma de entender um programa em COBOL é pensar nele como se fosse um **Livro**. Ele é organizado do maior para o menor detalhe:

1. **Programa COBOL** 📖 *(O Livro Inteiro)*
   * **Division (Divisão)** 📑 *(Os Capítulos do livro)*
	 * **Section (Seção)** 🔖 *(Os subtópicos de um capítulo)*
	   * **Paragraph (Parágrafo)** 📝 *(Os parágrafos de texto)*
		 * **Statement (Instrução/Comando)** 🔤 *(As frases individuais que dizem o que fazer)*

**Resumindo a regra:** 
Um "Capítulo" (Division) tem "Subtópicos" (Sections), que têm "Parágrafos" (Paragraphs), que por sua vez contêm as "Frases" (Statements) de ação!

## 2. A Régua do COBOL (Regras de Colunas)
Antigamente, o COBOL era escrito em cartões de papel furados. Por causa disso, ele é muito rigoroso com **onde** você escreve cada coisa. 

Imagine que a tela do seu computador tem exatamente 80 espaços (colunas) por linha. Você não pode simplesmente começar a digitar em qualquer lugar, cada espaço tem um propósito:

* **Colunas 1 a 6 (Numeração):** 
  Originalmente usada para numerar as linhas. Hoje em dia, você pode deixar em branco.

* **Coluna 7 (A Coluna do Sinalizador):** 
  É uma coluna especial para avisos rápidos para o computador:
  * Se colocar um `*` (asterisco): O computador vai ignorar a linha. Usamos para escrever comentários e anotações.
  * Se colocar um `-` (hífen): Significa que o comando da linha de cima está continuando aqui (faltou espaço lá).

* **Colunas 8 a 11 (Área A - Os Títulos):** 
  É aqui que começam as coisas importantes de estrutura (os "Títulos"). Você começa a escrever nesta área:
  * Nomes de Divisions, Sections e Paragraphs.
  * Declarações de variáveis.

* **Colunas 12 a 72 (Área B - O Recheio):** 
  Esta é a área de trabalho real! É aqui que você escreve as instruções do programa (o que ele deve fazer de fato). Fica com um recuo visual que ajuda na organização de leitura.

* **Colunas 73 a 80 (Identificação):** 
  Na época dos cartões perfurados, servia para identificar o cartão. Hoje em dia, a gente simplesmente ignora.|

## 3. As Quatro Grandes Divisões (O Esqueleto do Programa)

Todo programa COBOL é estruturado em até 4 divisões principais. Pense nelas como as "salas" de uma empresa, onde cada uma tem uma função bem específica.

Para o seu programa funcionar, ele precisa ter **pelo menos** duas delas: a de Identificação e a de Procedimentos.

### 1. Identification Division (A Identidade)
É como se fosse a **Ficha Cadastral** do programa (o "RG"). Aqui você diz o nome do programa e quem o criou.
* O único item que é *obrigatório* ter aqui é o **PROGRAM-ID** (o nome do programa).
* O campo **AUTHOR** (Autor) é opcional, mas muito bom para manter organizado!

```cobol
       IDENTIFICATION DIVISION.
       
       PROGRAM-ID. nome-do-programa.
       AUTHOR. nome-do-autor.
```

### 2. Environment Division (O Ambiente)
É como se fosse a **Sala de Infraestrutura**. Ela descreve o ambiente onde o programa vai rodar. É aqui que você avisa ao programa coisas como:
* Qual o padrão de números (ex: se o ponto decimal é vírgula).
* Quais arquivos externos ele vai ler ou gravar.

```cobol
       ENVIRONMENT DIVISION.
       
       CONFIGURATION SECTION.
       SPECIAL-NAMES.
           DECIMAL-POINT IS COMMA.
       
       INPUT-OUTPUT SECTION.
       FILE-CONTROL.
           SELECT nome-do-arquivo
               ASSIGN TO 'nome-do-arquivo.txt'.
```

###  3. Data Division (Os Dados)
É a **Sala de Estoque** ou o **Almoxarifado**. É onde você declara e guarda todas as variáveis (os dados e informações) que o programa vai precisar usar. Tudo o que for guardado na memória precisa ser avisado aqui antes. Ela tem algumas seções famosas:
* **FILE SECTION:** Para guardar dados que vêm ou vão para arquivos.
* **WORKING-STORAGE SECTION:** A área de trabalho principal (suas variáveis temporárias do dia a dia).
* **LINKAGE SECTION:** Para receber dados de outros programas (funciona como uma ponte).

### 4. Procedure Division (A Ação)
É o **Chão de Fábrica** ou o **Cérebro**! É a camada de negócio do seu projeto. Aqui é onde a lógica acontece, onde a magia é escrita e onde o computador de fato recebe as ordens para trabalhar.

Ela é dividida em **Parágrafos** para organizar o que acontece primeiro. Veja um exemplo de estrutura:

```cobol
       PROCEDURE DIVISION.
       
       100-PARAGRAFO-A.
           comando
           comando
           comando
           PERFORM 200-PARAGRAFO-E
           
       300-PARAGRAFO-I.
           comando
           comando
           comando
           PERFORM 200-PARAGRAFO-E
           
       200-PARAGRAFO-E.
           comandos
```
*(Nota: No COBOL, os recuos na Procedure Division, ou seja, os comandos em si, devem ficar na Área B, entre as colunas 12 a 72!)*