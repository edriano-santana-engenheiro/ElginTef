## Olá parceiro de software e revenda TEF Elgin!

**O lojista iniciou uma venda PIX e em seguida ela foi estornada? Veja os itens a seguir:**

> [!CAUTION]  
> Recomendamos que a venda seja liberada ao consumidor apenas caso o comprovante TEF seja impresso!

Via transações efetuadas por meio do TEF (PIX ou cartão), é recomendado que o lojista libere o(s) produto(s) ao consumidor somente após a impressão do comprovante TEF. Este item demonstra que a autorizadora (PSP PIX) aprovou a transação e retornou ao TEF "OK".

📌**As situações mais comuns para tal estorno são:**

## Quando utilizado TEF Hub

As transações PIX iniciadas via TEFHub, por meio do Gerenciador Padrão TEF, possuem a opção "Cancelar", a qual cancela a operação TEF. <br/> 

💬 Caso consumidor realize a leitura do QRCode PIX, efetue o pagamento e antes do comprovante TEF ser impresso, o lojista selecione o botão "Cancelar", a venda será cancelada e assim, o valor estornado ao consumidor.

### 👇 1° ambiente:

A transação PIX pode ser estornada logo após o consumidor realizar o pagamento devido instabilidade de comunicação com a autorizadora (PSP PIX) e ação por parte do lojista/operador de caixa.<br/><br/> O consumidor realiza o pagamento PIX, mostra/envia o comprovante gerado no aplicativo do banco ao lojista, então o lojista seleciona "Cancelar" devido o QRCode PIX ainda apresentar-se na tela do sistema de vendas e PINPad.

**Isto ocasiona o desfazimento/cancelamento, assim o estorno do valor do consumidor.**

### 🛠 2° ambiente:

A transação PIX possui o timeout de 240 segundos. Caso o consumidor realize o pagamento da venda após o prazo (tempo) expirar, automaticamente será enviado o comando de cancelamento/desfazimento, e assim estorno, do valor.

Por exemplo, abaixo é demonstrado o tempo nos 209 segundos para o QRCode PIX ser cancelado por timeout:

![image](https://github.com/user-attachments/assets/1271d021-b5a4-42cd-888a-8ed8948a0531)

## Quando utilizado SITEF Cloud

### 👇 1° ambiente:

A transação PIX pode ser estornada logo após ser paga pelo consumidor devido instabilidade de comunicação com a autorizadora (PSP PIX), assim o consumidor realiza o pagamento PIX, mostra/envia o comprovante gerado no aplicativo do banco ao lojista, então o lojista seleciona "Cancelar" devido o QRCode PIX ainda apresentar-se na tela do sistema de vendas e PINPad.

**Isto ocasiona o desfazimento/cancelamento, assim o estorno do valor do consumidor.**

