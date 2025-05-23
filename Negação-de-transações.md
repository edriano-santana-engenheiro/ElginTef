## Olá parceiro de software e revenda TEF Elgin!

Vamos falar sobre transações negadas!<br/><br/>
No ato de uma transação TEF (Transferência Eletrônica de Fundos), após o cartão ser aproximado, inserido ou utilizado via tarja magnética, a requisição é enviada da automação comercial (PDV) ao servidor, do servidor é enviada à autorizadora/adquirente e assim, a adquirente aprova (ou não) a transação. Em caso de aprovação, a automação comercial enviará a confirmação (CNF) ou desfazimento (NCN) da transação. <br/><br/>
Estes processos são divididos em etapas conhecidas como 'Pernas do TEF'.<br/>

## 📌 Pernas do TEF
1️⃣ A primeira perna é a **Requisição**: Ocorre quando o PDV solicita a transação TEF, a qual será enviada ao servidor TEF e posteriormente, à autorizadora/adquirente. 

2️⃣ A segunda perna é a **Resposta**: Neste ponto a autorizadora/adquirente retorna o resultado da transação, sendo sucesso ou insucesso.
* Caso seja retornado sucesso, a autorizadora envia o comprovante TEF ao servidor TEF, o qual posteriormente será enviado ao PDV e este, enviará para a impressora.
* Caso seja retornado insucesso, a autorizadora retorna uma negação, a qual possuirá um código, por exemplo, "Negada (00)".

3️⃣ A terceira perna é a **Confirmação**: Nesta etapa, a transação mesmo realizada com sucesso, está pendente de tratamento. Assim ocorre o seguinte processo:
* Caso o comprovante TEF tenha sido impresso e a compra retirada do estabelecimento, a automação comercial deverá enviar o comando de confirmação da transação (CNF).
* Caso a automação comercial por motivos como, não impressão do comprovante TEF, desistência de compra por parte do cliente e afins, desejar estornar a transação, deverá enviar o comando de desfazimento (NCN).

## 👇 Exemplos de transações negadas
### Via TEF Hub:
![image](https://github.com/user-attachments/assets/b2c8a3d2-ff53-4f3a-b908-40491f5aa1e5)

### Via SITEF:
![image](https://github.com/user-attachments/assets/d2f44c9a-d537-4d5b-a8d9-7ff328dff366)

## 💬 Entendi, mas porque uma transação é negada?
Na segunda perna TEF, quando a adquirente recebe a solicitação, ela a nega. <br/> Isto ocorre por diversos motivos como:
* O código do estabelecimento ou lógico TEF foi alterado na adquirente e não foi atualizado no pedido TEF;
  * Para revendas que possuem acesso ao Configurador SITEF, o código do estabelecimento ou lógico TEF não foram atualizados no mesmo.
* Problema cadastral ou questões relacionadas ao TEF do cliente na adquirente;
* Instabilidade de comunicação ou processamento de transações TEF na adquirente;
* Carga de tabelas aplicada no servidor TEF está desatualizada, assim o lojista deve entrar em contato com a adquirente e solicitar a liberação de uma nova carga de tabelas;
* Instabilidade de comunicação ou processamento de transações diretamente no motor TEF/integração (TEFHub, SITEF e afins)

Entre outros...

## 💬 Em caso de negação de venda em um cliente (isolado), o que faço?
Inicialmente, solicite que o lojista entre em contato com a adquirente e verifique diretamente com eles o motivo da negação.
Caso a adquirente informe que não possui negação por parte deles, solicite evidências ou formalização, via e-mail, deles e assim, entre em contato com o time de suporte TEF da Elgin via 11 99851-9559 (Whatsapp) ou [clique aqui](https://api.whatsapp.com/send/?phone=%2B5511998519559&text&type=phone_number&app_absent=0) para analisarmos.
<br/>
> [!IMPORTANT]
> Caso entre em contato com o time do suporte TEF, **é importante que possua os logs TEF** e para isto, pode estar nos enviando via o procedimento da Wiki 'Envio de logs'. [Clicando aqui](https://github.com/ElginDeveloperCommunity/TEF-Elgin/wiki/Envio-de-logs), você será redirecionado.

## 💬 Em caso de negações de vendas em vários clientes ao mesmo tempo, o que faço?
Entre em contato com o time de suporte TEF da Elgin via 11 99851-9559 (Whatsapp) ou [clique aqui](https://api.whatsapp.com/send/?phone=%2B5511998519559&text&type=phone_number&app_absent=0) e assim, o time verificará se há instabilidade validada pelo motor/integração TEF.
<br/>

> [!IMPORTANT]
> Neste caso, **é importante que possua os logs TEF** e para isto, pode estar nos enviando via o procedimento da Wiki 'Envio de logs'. [Clicando aqui](https://github.com/ElginDeveloperCommunity/TEF-Elgin/wiki/Envio-de-logs), você será redirecionado.

## 💬 O retorno "Modo inválido" é uma negação da adquirente?
Não necessariamente. <br/>
Neste caso, a modalidade do cartão utilizado é diferente da modalidade em que a transação foi solicitada via PDV, por exemplo: <br/>
O cartão utilizado no pagamento é `débito`, porém foi solicitada, via PDV, uma venda `crédito`.

O ponto focal neste caso é que, por vezes, o cartão utilizado é, de fato, da mesma modalidade da venda solicitada via PDV e assim, precisamos validar via qual modalidade a adquirente liberou o bin (6 primeiros dígitos do cartão) a transacionar. <br/>
Por exemplo: <br/>
* Via PDV, a venda foi solicitada como `débito`.
* O cliente possui um cartão `Maestro`, ou seja, `débito` com bin `505051`.
* A adquirente liberou, via carga de tabelas, o bin `505051` com modalidade `crédito`.

Na tentativa de transação, será retornado "Modo inválido" devido a adquirente ter ter liberado, via carga de tabelas, o bin `505051` como modalidade `crédito`. Neste caso, o lojista deve entrar em contato com a adquirente e solicitar o ajuste.

<br/>

Caso tenha qualquer dúvida, procure a equipe de suporte TEF no WhatsApp: https://linktr.ee/elgin_meios_de_pagamento

Até a próxima! <br/>
Patrick Santos <br/>
Elgin TEF HUB