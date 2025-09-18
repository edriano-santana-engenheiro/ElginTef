## Olá parceiro de software e revenda TEF Elgin!

**O lojista iniciou uma venda PIX e em seguida ela foi estornada? Veja os itens a seguir:**

> [!CAUTION]  
> Recomendamos que a venda seja liberada ao consumidor apenas caso o comprovante TEF seja impresso!

Via transações efetuadas por meio do TEF (PIX ou cartão), é recomendado que o lojista libere o(s) produto(s) ao consumidor somente após a impressão do comprovante TEF. Este item demonstra que a autorizadora (PSP PIX) aprovou a transação e retornou ao TEF "OK".

📌**As situações mais comuns para tais estornos são:**

## 🔹Quando utilizado TEF Hub

As transações PIX iniciadas via TEFHub, por meio do Gerenciador Padrão TEF, possuem a opção "Cancelar", a qual cancela a operação TEF. <br/> 

💬 Caso consumidor realize a leitura do QRCode PIX, efetue o pagamento e antes do comprovante TEF ser impresso, o lojista selecione o botão "Cancelar", a venda será cancelada e assim, o valor estornado ao consumidor.

### 👇 1° ambiente:

A transação PIX pode ser estornada logo após o consumidor realizar o pagamento devido instabilidade de comunicação com a autorizadora (PSP PIX) e ação por parte do lojista/operador de caixa.<br/><br/> O consumidor realiza o pagamento PIX, mostra/envia o comprovante gerado no aplicativo do banco ao lojista, então o lojista seleciona "Cancelar" devido o QRCode PIX ainda apresentar-se na tela do sistema de vendas e PINPad.

**Isto ocasiona o desfazimento/cancelamento, assim o estorno do valor do consumidor.**

### 🛠 2° ambiente:

A transação PIX possui o timeout de 240 segundos. Caso o consumidor realize o pagamento da venda após o prazo (tempo) expirar, automaticamente será enviado o comando de cancelamento/desfazimento, e assim estorno, do valor.

Por exemplo, abaixo é demonstrado o tempo nos 209 segundos para o QRCode PIX ser cancelado por timeout:

![image](https://github.com/user-attachments/assets/7ecd65e6-1c33-478f-9bee-aa0a98fb66ec)

### 🖥 3° ambiente:

Instabilidade de comunicação do terminal (computador/totem e afins) com o TEF.

Caso o QRCode PIX seja gerado e o consumidor efetue o pagamento, porém o comprovante TEF não seja gerado/impresso, não é recomendada a liberação do(s) produto(s) ao consumidor devido a adquirente não ter confirmado a efetivação da transação. <br/>

Nestes casos, a adquirente pode debitar o valor do consumidor, assim o valor sendo apresentado debitado do extrato dele, porém, considerando que a adquirente não gerou o comprovante TEF, não é recomendada a liberação do(s) produto(s) devido o estorno/desfazimento ocorrer posteriormente. <br/>

⚠️ O estorno ocorrerá devido a autorizadora (PSP PIX) não ter confirmado a transação.<br/>

## 🔸Quando utilizado SITEF Cloud

### 👇 1° ambiente:

A transação PIX pode ser estornada logo após o consumidor realizar o pagamento devido instabilidade de comunicação com a autorizadora (PSP PIX) e solicitação enviada, corretamente, do sistema de vendas/automação comercial à autorizadora (PSP).

Via SITEF, caso a autorizadora (PSP PIX) não retorne o resultado da transação ao servidor no tempo hábil (padrão 90 segundos), é aplicado o status "Negada (90)" na venda e assim, o sistema de vendas/automação comercial tendo este retorno, envia o comando de cancelamento da operação. 

Ocorre que caso o cliente efetue efetuado o pagamento da venda PIX, mostre/envie o comprovante gerado via o aplicativo do banco ao lojista e o lojista libere os produtos, mesmo sem o comprovante TEF ter sido impresso, há a possibilidade de estorno da transação.

Segue exemplo do status da venda no portal de transações SITEF:

![image](https://github.com/user-attachments/assets/a0342265-8055-4140-953c-c29b708deb70)

<br/><br/>
Caso tenha qualquer dúvida, procure a equipe de suporte TEF no WhatsApp: https://linktr.ee/elgin_meios_de_pagamento

Até a próxima!<br/>
Elgin TEF HUB

