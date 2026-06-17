# 🚀 1. Executando um Programa COBOL

Atualmente, existem dois ambientes principais onde podemos executar programas escritos em COBOL: 
* **Alta Plataforma** (Mainframe)
* **Plataforma Open** (Sistemas operacionais comuns como Windows e Linux)

---

## 🖥️ O Mundo do Mainframe

No Mainframe, as coisas funcionam de um jeito um pouco diferente. Existem dois modos de trabalho principais:
* **Online:** Execução imediata, interativa e em tempo real (como usar um caixa eletrônico).
* **Batch (Em Lote):** Execução programada ou em "pacotes". O usuário envia os pedidos e o sistema gerencia quando rodar, sem precisar de alguém supervisionando a tela o tempo todo. Cada execução tem seu controle de acesso e tempo.

**🤔 Pergunta importante:** No Mainframe, além do código-fonte do programa, o que mais precisamos para compilar ou executar rotinas em COBOL no modo Batch?
**✅ Resposta:** Precisamos das **Rotinas JCL** *(Job Control Language)*.

---

## 👨‍🍳 A Analogia da Cozinha Industrial (Entendendo o JCL no Batch)

Imagine que o Mainframe é como uma gigante **Cozinha Industrial**, e os seus programas COBOL (ou outras linguagens) são as **Receitas** que você quer preparar.

No **Modo Batch**, é como se você quisesse assar um bolo enorme para uma festa mais tarde, sem que você precise (ou possa) ficar vigiando o forno o tempo todo. 

Para que tudo dê certo na cozinha industrial, você não entrega apenas a receita (o programa COBOL) para o chef. Você precisa entregar a receita **junto com uma lista de instruções detalhadas**: 
* Como o bolo deve ser preparado?
* Onde estão guardados os ingredientes?
* Em qual forno ele deve entrar?
* Quanto tempo deve assar?

Essa "lista de instruções" é o **JCL**! 📜

Ele é absolutamente essencial no Mainframe para o modo Batch porque ele tem superpoderes de controle:

1. 🚦 **Ele "solicita" a execução:** É o JCL que avisa ao Mainframe: *"Ei, por favor, execute este programa COBOL agora!"*
2. 🔐 **Ele controla o acesso:** O JCL define quem pode "mexer" na sua receita e no seu bolo. Ele garante que apenas as pessoas autorizadas possam iniciar a preparação ou ver os resultados.
3. ⏱️ **Ele gerencia o tempo:** O JCL especifica quanto tempo a cozinha (o Mainframe) deve dedicar para "assar" o bolo (executar o programa). Se passar do tempo limite, ele interrompe a execução para não queimar o bolo e nem gastar a energia da cozinha à toa!

### 🎼 O Maestro da Execução

Em resumo, no modo Batch do Mainframe, você **não interage** com o programa enquanto ele está rodando. Você simplesmente entrega as duas coisas: 
1. O **Programa** (A Receita)
2. O **JCL** (As Instruções para a cozinha)

A partir daí, o Mainframe cuida de todo o resto, seguindo rigorosamente as diretrizes do JCL. Por isso, dizemos que o JCL é o **"Maestro"** que orquestra a execução dos programas em lote!

---

## ⚡ O Mundo Online (A Interação Imediata)

Se o Batch é como preparar um bolo para assar mais tarde, o **Online** é como cozinhar em tempo real, interagindo diretamente com o que está acontecendo!

No modo Online do Mainframe, a interação é imediata e direta. Em vez de entregar uma lista de instruções (JCL) e esperar, você está usando um sistema de forma bem parecida com um aplicativo no seu celular ou no computador.

### 🌟 Principais Características do Modo Online:

1. ⏱️ **Interação em tempo real:** Você digita algo e o sistema responde na hora. Por exemplo, ao consultar o saldo do banco, você digita o número da conta e o saldo pula na tela na mesma hora!
2. 🔄 **Transações:** É o modo usado para processar "transações". Uma transação é uma pequena unidade de trabalho super rápida (ex: consultar saldo, fazer saque, registrar venda).
3. 🖥️ **Telas interativas:** Os programas online usam interfaces (telas) onde você pode digitar os dados, selecionar opções e ver o resultado ali mesmo.
4. 🚫 **Sem JCL para execução direta:** Diferente do Batch, no Online você **não usa JCL** para chamar cada transação. Você "conversa" direto com o programa pela tela!

### 🍱 A Analogia do Micro-ondas

Se o Batch era o bolo que você programa para o forno da cozinha industrial, o **Online é o seu Micro-ondas!**

* Você **coloca a comida** (digita os dados da transação).
* Você **aperta o botão** (executa a ação).
* O micro-ondas liga na hora e te **dá o resultado em segundos** (a resposta do sistema).

Você pode fazer isso várias vezes seguidas, trocando a comida e os botões, e a resposta sempre será instantânea.

**Resumindo:** Enquanto no Batch você "agenda" um trabalho pesado para rodar depois, no Online você está "batendo papo" com o sistema em tempo real, recebendo respostas imediatas para as suas ações!

**Em um exemplo mais resumido:**
O comportamento do boleto bancario é um exemplo de modo Batch:

- Você paga o boleto (entrada de dados): Quando você paga um boleto, seja online, no banco ou em uma lotérica, essa informação é registrada. No entanto, o dinheiro não é transferido imediatamente para a conta do beneficiário.
- Processamento em lote (Batch): O que acontece é que os bancos e as instituições financeiras coletam todos os pagamentos de boletos feitos durante o dia (ou um determinado período). Ao final do dia útil, ou em horários específicos durante a madrugada, eles reúnem todas essas informações e as processam em um lote.
- Execução em horários específicos: Esse processamento em lote é como o JCL que mencionamos. Ele é "rodado" em um horário pré-determinado (geralmente à noite, quando há menos movimento no sistema, ou no próximo dia útil para compensação).
- Resultado final (dinheiro na conta): Somente após esse processamento em lote é que o dinheiro é efetivamente compensado e aparece na conta do beneficiário. Por isso, se você paga um boleto na sexta-feira à noite, o dinheiro só costuma cair na conta na segunda-feira, pois o processamento em lote só ocorre em dias úteis.

Por que o Batch é usado para boletos?
- Eficiência: É muito mais eficiente para o sistema processar milhares de pagamentos de uma vez só, em vez de processar cada um individualmente no exato momento em que é pago. Isso economiza recursos do sistema.
- Consistência: Garante que todas as transações de um período sejam processadas juntas, mantendo a integridade dos dados.
- Menor impacto no sistema online: Ao processar essas grandes cargas de trabalho fora do horário de pico, o sistema online (que lida com consultas de saldo, transferências imediatas, etc.) fica livre para responder rapidamente aos usuários.

# 🚀 2. Regras de um programa Cobol
Na construção de um programa Cobol, quais das regras abaixo precisamos respeitar para executar sem erros?

**Resposta:**
- Remarks são utilizados para documentar alterações no código fonte. Pois o Cobol não utiliza as colunas 1 a 6, portanto as aproveitamos para fazer marcações de alteração. É uma prática comum de mercado.
- Divisões, Seções e Parágrafos devem iniciar na Área A (colunas 8 a 11). O Cobol tem duas áreas: A (8 a 11) para identificar divisões, seções, parágrafos e B (12 a 72) para comandos.

- **Complementar:**
- As colunas 1 a 7 (numeração), 7 (sinalizador), 8 a 11 (Área A) e 12 a 72 (Área B) são obrigatórias e devem ser respeitadas.
- Deve-se iniciar a criação da Procedure Division após a Data Division.
- As seções e parágrafos da Procedure Division devem ser iniciados na Área A.