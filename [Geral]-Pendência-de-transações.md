## Olá parceiro de software e revenda TEF Elgin!

Vamos falar sobre transações pendentes!<br/><br/>
As transações realizadas por meio de TEF (Transferência Eletrônica de Fundos) demandam que, em resumo, o PDV (automação comercial/sistema de vendas), servidor TEF e autorizadora/adquirente realizem os processos esperados, como envio e recepção das informações das transações, aprovação das transações, retorno e impressão dos comprovantes TEF, assim como a confirmação das transações.

Para que estes processos sejam efetuados de forma fluida, há 3 processos essenciais a serem realizados, chamados de Pernas do TEF.

## 🛠️ Porque transações pendentes devem ser tratadas?

> [!CAUTION]  
> Leia este tópico com atenção!

Caso uma transação seja realizada e esta fique pendente de tratamento, o cliente possui, **em média**, pois varia de adquirente à adquirente, 72h para tratá-la.<br/>
Caso não o faça, a adquirente irá realizar.<br/>

> [!IMPORTANT]  
> Recomendamos que os clientes (lojistas) verifiquem se possuem transações pendentes ao menos uma vez ao dia (mais abaixo é informado como verificar). Muitos verificam no fechamento do caixa ou do dia via o portal de transações do produto TEF utilizado.


O ponto é que existem adquirentes que desfazem transações pendentes e existem adquirentes que confirmam transações pendentes.<br/><br/>
**📝 Por exemplo:**
<br/>
Uma transação de R$100,00 foi realizada dia 01/01/2025 por um cliente (lojista) que possui uma adquirente que desfaz transações pendentes não tratadas.<br/>
Caso a transação não seja tratada pelo lojista até a data 04/01/2025, a transação será desfeita/cancelada/estornada ao consumidor.

## 📌 Pernas do TEF
1️⃣ A primeira perna é a **Requisição**: Ocorre quando o PDV solicita a transação TEF, a qual será enviada ao servidor TEF e posteriormente, à autorizadora/adquirente. 

2️⃣ A segunda perna é a **Resposta**: Neste ponto a autorizadora/adquirente retorna o resultado da transação, sendo sucesso ou insucesso.
* Caso seja retornado sucesso, a autorizadora envia o comprovante TEF ao servidor TEF, o qual posteriormente será enviado ao PDV e este, enviará para a impressora.
* Caso seja retornado insucesso, a autorizadora retorna uma negação, a qual possuirá um código, por exemplo, "Negada (00)".

3️⃣ A terceira perna é a **Confirmação**: Nesta etapa, a transação mesmo realizada com sucesso, está pendente de tratamento. Assim ocorre o seguinte processo:
* Caso o comprovante TEF tenha sido impresso e a compra retirada do estabelecimento, a automação comercial deverá enviar o comando de confirmação da transação (CNF).
* Caso a automação comercial por motivos como, não impressão do comprovante TEF, desistência de compra por parte do cliente e afins, desejar estornar a transação, deverá enviar o comando de desfazimento (NCN).

### 💬 O comprovante TEF foi impresso. Porque a venda está pendente?

Veja, na segunda perna TEF, a autorizadora/adquirente retorna o comprovante TEF ao PDV, o qual enviará para a impressora; contudo, é da responsabilidade do PDV que também envie o comando de confirmação da transação (terceira perna) ao TEF, o qual enviará para a autorizadora.

Caso o comando de confirmação da transação não seja enviado do PDV (automação comercial/sistema de vendas) ao TEF, ou caso seja enviado, porém a autorizadora não tenha o recebido, a transação ficará pendente de tratamento.

### 💬 Como descubro o que causou as pendências?

As possíveis causas são:<br/>
① **A automação comercial não enviou a requisição ao TEF.<br/>**
Neste caso, via TEF Hub por exemplo, quando utilizada DLL E1_TEF a função responsável por isto é a ConfirmarOperacaoTEF(). <br/>
Documentação: https://elgindevelopercommunity.github.io/group__tf.html#ga9d3fcd251005e36af7f0572698df4c18 

Já, ainda via TEF Hub, quando utilizado troca de arquivos o parâmetro responsável por confirmação a transação efetivada é o CNF no Header (000−000). <br/>
Documentação: https://elgindevelopercommunity.github.io/group__t03.html

② **O PDV enviou a requisição de confirmação, porém a solicitação não chegou ao servidor TEF**
O PDV enviou o comando de confirmação da transação corretamente, porém devido oscilação de internet, travamento do PDV ou casos que interceptem a comunicação com o servidor TEF, ocorreu.
Vejam que com "servidor TEF" me refiro ao motor TEF, não à autorizadora/adquirente.

③ **Via servidor TEF não foi possível estabelecer comunicação com o autorizador/adquirente**
O PDV enviou o comando de confirmação da transação ao TEF, o servidor TEF reconheceu o comando e enviou esta requisição à autorizadora/adquirente, porém ela não recebeu.
Neste cenário, normalmente a autorizadora está com instabilidade, seja geral ou ocorridas por problemas cadastrais do cliente (da autorizadora em si).

> [!NOTE]
> Caso possua problemas do gênero, entre em contato com o time do suporte TEF da Elgin e assim, a validação da causa será realizada!

## ✅ Resolvendo as transações pendentes


O tratamento das transações pendentes, é realizado via o portal de transações de cada produto TEF.

### ✏️ Via TEF Elgin:
* Acesse o portal de transações TEF ELGIN (https://cliente.destaxa.com/signin) e efetue o login.
  * Selecione a opção "Transações Pendentes"
  * Em seguida, selecione a transação pendente e então confirme-a ou desfaça-a (estorne-a):
![image](https://github.com/user-attachments/assets/e10fe0f9-969b-4e0c-8077-093f0b35d1ad)

### ✏️ Via TEF HUB
* Acesse o portal de transações Elgin TEF HUB (https://elgin.aditum.com.br) e efetue o login.
  * Selecione a opção "Transacional" > "Transações".
  * Sob a transação pendente, selecione a opção "->", presente em 'Ações':
![image](https://github.com/user-attachments/assets/017a9b26-b170-4446-a76d-733ee765305a)
  * Selecione "Confirmar", para confirmar a transação, ou "Desfazer" para desfazer/estornar a transação.
![image](https://github.com/user-attachments/assets/b8edbbaf-4067-4794-9ef1-eef6c0d9ff66)

### ✏️Via SITEF Cloud
* Siga o procedimento descrito via PDF [clicando aqui](https://github.com/user-attachments/files/19967857/CONFIRMAR.TRANSACAO.PENDENTE.OU.CANCELAR.1.pdf) ou então, siga o procedimento abaixo:

* Acesse o portal de transações SITEF Cloud (https://sitefexpress2.softwareexpress.com.br/sitefweb/pages/inicial.zeus) e efetue o login.
  * Selecione "Relatórios" > "Transações":
  * Efetue a pesquisa sobre as transações TEF;
  * Selecione o botão "+" da transação pendente:
![image](https://github.com/user-attachments/assets/05d9681e-1a2e-40c1-bb31-5641eb9e29b1)
  * Selecione "Confirmar transação", para confirmar a transação, ou "Cancelar transação" para desfazer/estornar a transação.

![image](https://github.com/user-attachments/assets/da4f2168-0c75-4424-818b-2753aa524f06)

<br/><br/>
Caso tenha qualquer dúvida, procure a equipe de suporte TEF no WhatsApp: https://linktr.ee/elgin_meios_de_pagamento

Até a próxima!<br/>
Patrick Santos<br/>
Elgin TEF HUB


