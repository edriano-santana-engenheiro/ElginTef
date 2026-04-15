
<img width="1200" height="170" alt="imgDetProduto_e9771b18-d8c5-4a46-872a-18c14bae9f4d_01desktop" src="https://github.com/user-attachments/assets/a15ce598-c01e-4d09-9328-883b43c9d758" />



O POS Comandas é uma solução de pagamento ELGIN que utiliza Smart Pos, projetada para integração sistêmica por meio de API REST.
Esta documentação descreve os endpoints, fluxos operacionais e padrões de integração necessários para o gerenciamento completo das transações de pagamento realizadas no POS Comandas. A API disponibiliza operações para:

      * Criação de transações de pagamento
      * Consulta de transações (por identificador ou filtros específicos)
      * Cancelamento de transações (Abortar)
      * Estorno
      * Consulta de pagamento
      * Configuração e gerenciamento de Webhooks


   A comunicação é realizada via HTTP/HTTPS, com payloads em formato JSON, utilizando autenticação e autorização baseadas em token. O token será enviado pela equipe de suporte para configuração. A API foi estruturada para garantir segurança, rastreabilidade e integridade das operações financeiras.
Adicionalmente, o sistema permite a configuração de Webhooks para notificação assíncrona de eventos transacionais, possibilitando que sistemas integrados recebam atualizações em tempo real sobre mudanças de status das transações (ex.: aprovação, cancelamento, estorno, falha), reduzindo a necessidade de consultas recorrentes.
Destina-se a desenvolvedores e integradores que necessitam incorporar funcionalidades de pagamento ao seu ecossistema de software de forma padronizada e segura.

### Modelos de POS/Adquirências Homologadas

<img width="262" height="416" alt="adquirencias" src="https://github.com/user-attachments/assets/5e6ef6f7-0129-448b-b6da-62bb7e85b840" />

Agora que você já entendeu um pouco como funciona a nossa solução POS COMANDAS vamos começar!!

## 1. Configurando a ambiente

   Para iniciar você precisa ter uma SMARTPOS de produção dos modelos/adquirência mencionadas acima. 
Com a SmartPOS em mãos, acione o time de integração pelo whatsapp _11 998519559_ para liberação do token para desenvolvimento.

**Observação importante:** A SMARTPOS da PagSeguro e Stone, é necessário solicitar a liberação da aplicação junto a adquirência. Para isso, passe ao time de integração a informação abaixo:

    * Pagseguro – Informar ao suporte o NS (número de série)
    * Stone – Informar  ao suporte o stonecode.

As outras adquirências a aplicação já está disponível na loja de aplicativos. Se você já recebeu do suporte o seu token para ativação da aplicação, basta seguir os passos abaixo para instalação.

<img width="900" height="700" alt="POS comanda" src="https://github.com/user-attachments/assets/e02b0799-e463-415a-848f-30690810fa23" />

   Após ambiente montado e liberado você já está pronto para começar. 
Nos passos a seguir você tem toda documentação das requisições de pagamento. 


## 2. Configurando URL BASE

Toda requisição em homologação você usará a URL base descrita abaixo:

**Base URL:**
`https://hml-elginpay-cap-core-gsfsbndphncyamdz.brazilsouth-01.azurewebsites.net/api/v1`
`Formato: JSON | Protocolo: HTTPS | Autenticação: Bearer JWT`

**OBS:** Após sistema pronto e homologado você usará uma nova URL BASE, agora para ambiente produção.
**Base URL Produção:** 
`https://api-captter.tefelgin2.com.br/`

## 3.  Configuração de Webhook

Permite registrar uma URL para recebimento automático de eventos transacionais.

`POST https://hml-elginpay-cap-core-gsfsbndphncyamdz.brazilsouth-01.azurewebsites.net/api/v1/Estabelecimento/`
`Authorization: Bearer {token}`
`Content-Type: application/json`

`{`
  `"url": "https://webhook.site/a6200222-b69d-4979-b36f-bc856bbce6e8",`
  `"token": "fcae403c-f2c7-4d35-a78a-7edf2d640b6f"`
`}`

**Exemplo de payload enviado ao webhook configurado:**

`{`
  `"evento": "TransacaoConfirmada",`
  `"id": "550e8400-e29b-41d4-a716-446655440000",`
  `"status": 3,`
  `"valor": 1000,`
  `"dataAutorizacaoPagamento": "2026-08-29T19:05:00Z"`
`}`


## 4.  Criar Pagamento

**Método:** POST
**Endpoint:** /Pagamento

Inicia uma nova transação financeira no SmartPOS.

**Exemplo de Requisição:**

`POST https://hml-elginpay-cap-core-gsfsbndphncyamdz.brazilsouth-01.azurewebsites.net/api/v1/Pagamento`
`Authorization: Bearer {token}`
`Content-Type: application/json`

`{`
	`"identificadorOrigem": "{% faker 'randomInt' %}",`
	`"valor": 500,`
	`"dataTransacao": "{% faker 'randomDateRecent' %}",`
	`"moeda": 0,`
	`"descricao": "Mesa #05",`
	`"modalidadeTransacao": 2,`
	`"parcelas": 0,`
	`"tipoFinanciamento": 0,`
	`"codigoDoPedido": "Pedido #123",`
	`"prioridade": 0,`
	`"destino": "846a6b5f68dcc478", `
	`"tipoDestino": 0,`
	`"complemento": {`
		`"nome": "Entrega João",`
		`"documento": "12345678901234"`
	`}`
`}`

**Exemplo de Resposta após criação do card:**

`{`
	`"id": "c400c07b-0ee3-4386-a2fc-2ad7f7b54f53",`
	`"elginRef": 162633,`
	`"intervaloEntreBuscas": 3,`
	`"maximoIteracoes": 240,`
	`"requerConfirmacao": false,`
	`"mensagemOperador": "PAGAMENTO CRIADO",`
	`"status": 0,`
	`"documento": "22604690000120",`
	`"codigoAutorizacao": null,`
	`"bandeira": null,`
	`"nsu": null,`
	`"adquirente": null,`
	`"documentoAdquirente": null,`
	`"numeroCartao": null,`
	`"dataAutorizacaoPagamento": null,`
	`"viaCliente": null,`
	`"viaEstabelecimento": null,`
	`"mensagem": null,`
	`"resposta": null,`
	`"identificadorOrigem": "3205702451170446",`
	`"valor": 500,`
	`"dataTransacao": "2026-03-09T18:55:44.462Z",`
	`"moeda": 0,`
	`"descricao": "Mesa #05",`
	`"modalidadeTransacao": 2,`
	`"parcelas": 0,`
	`"tipoFinanciamento": 0,`
	`"codigoDoPedido": "Pedido #123",`
	`"prioridade": 0,`
	`"destino": "846a6b5f68dcc478",`
	`"tipoDestino": 0,`
	`"complemento": {`
		`"nome": "Entrega João",`
		`"documento": "12345678901234"`
	`}`
`}`

**Representação do CARD na POS:**

<img width="300" height="540" alt="cardpng" src="https://github.com/user-attachments/assets/56ef313b-f7ac-4fca-a335-6d9dd3bb84a8" />


No POS comanda permite o seu sistema enviar múltiplos Cards e deixar que o usuário selecione qual irá receber. 
Muito usado para gerenciamento de mesas em restaurantes ou entregas.

<img width="350" height="540" alt="imgDetProduto_337e7cb8-1aa8-4de4-9c4e-68244d05b39a_03desktop" src="https://github.com/user-attachments/assets/8d666494-478b-4fb5-bcef-c3ed5930a0e9" />


## 5.  Consultar Pagamento

No POS comanda você também consegue consultar requisições enviadas. Para isso use a rota abaixo:

**Método:** GET
**Endpoint:** /Pagamento?id={uuid} Consulta status atualizado da transação.

**Exemplo de Requisição:**

`GET https://hml-elginpay-cap-core-gsfsbndphncyamdz.brazilsouth-01.azurewebsites.net/api/v1/Pagamento?id=c400c07b-0ee3-4386-a2fc-2ad7f7b54f53`
`Authorization: Bearer {token}`

**Exemplo de Resposta:**

`{`
	`"id": "d5317e5d-b0c3-4de3-81ec-ba0f09543dc0",`
	`"elginRef": 163200,`
	`"intervaloEntreBuscas": 3,`
	`"maximoIteracoes": 240,`
	`"requerConfirmacao": false,`
	`"mensagemOperador": "TRANSACAO CANCELADA",`
	`"status": 8,`
	`"documento": "22604690000120",`
	`"codigoAutorizacao": "",`
	`"bandeira": "MASTERCARD",`
	`"nsu": "031014020612",`
	`"adquirente": "PAGSEGURO",`
	`"documentoAdquirente": null,`
	`"numeroCartao": "",`
	`"dataAutorizacaoPagamento": null,`
	`"viaCliente": [`
		`"-== CANCELAMENTO ==-",`
		`"Via Cliente",`
		`"",`
		`"ELGIN TEFHUB - POSCOMANDA",`
		`"R. Olimpíadas, 205 - 7° andar",`
		`"CPF/CNPJ: 22604690000120",`
		`"",`
		`"Valor: R$ 5.00",`
		`"Data: 10/03/2026  Hora: 14:27:31",`
		`"ElginREF: 163200",`
		`"",`
		`"cAut: ",`
		`"",`
		`"Comprovante informativo",`
		`"Não tem validade para outros fins.",`
		`"Cupom válido impresso no POS."`
	`],`
	`"viaEstabelecimento": [`
		`"-== CANCELAMENTO ==-",`
		`"Via Estabelecimento",`
		`"",`
		`"ELGIN TEFHUB - POSCOMANDA",`
		`"R. Olimpíadas, 205 - 7° andar",`
		`"CPF/CNPJ: 22604690000120",`
		`"",`
		`"Valor: R$ 5.00",`
		`"Data: 10/03/2026  Hora: 14:27:31",`
		`"ElginREF: 163200",`
		`"",`
		`"cAut: ",`
		`"",`
		`"Comprovante informativo",`
		`"Não tem validade para outros fins.",`
		`"Cupom válido impresso no POS."`
	`],`
	`"mensagem": "TRANSACAO CANCELADA",`
	`"resposta": "00",`
	`"identificadorOrigem": "45123657024177533",`
	`"valor": 500,`
	`"dataTransacao": "2026-03-10T11:42:50.281Z",`
	`"moeda": null,`
	`"descricao": null,`
	`"modalidadeTransacao": 2,`
	`"parcelas": 1,`
	`"tipoFinanciamento": 1,`
	`"codigoDoPedido": null,`
	`"prioridade": null,`
	`"destino": "846a6b5f68dcc478",`
	`"tipoDestino": 0,`
	`"complemento": null`
`}`


## 6.  Estornar Pagamento

Permite estornar um pagamento já pago

`POST https://hml-elginpay-cap-core-gsfsbndphncyamdz.brazilsouth-01.azurewebsites.net/api/v1/Pagamento/estornar`
`Authorization: Bearer {token}`
`Content-Type: application/json]`

**Body:**

`{`
  `"identificadorOrigem": "45123657024177533",`
  `"dataTransacao": "{% faker 'randomDateRecent' %}",`
  `"idOriginal": "c400c07b-0ee3-4386-a2fc-2ad7f7b54f53"`
`}`

**Exemplo de Resposta:**

`{`
	`"id": "d5317e5d-b0c3-4de3-81ec-ba0f09543dc0",`
	`"elginRef": 163200,`
	`"intervaloEntreBuscas": 3,`
	`"maximoIteracoes": 240,`
	`"requerConfirmacao": false,`
	`"mensagemOperador": "ESTORNO CRIADO",`
	`"status": 1,`
	`"documento": "22604690000120",`
	`"codigoAutorizacao": null,`
	`"bandeira": null,`
	`"nsu": null,`
	`"adquirente": null,`
	`"documentoAdquirente": null,`
	`"numeroCartao": null,`
	`"dataAutorizacaoPagamento": null,`
	`"viaCliente": null,`
	`"viaEstabelecimento": null,`
	`"mensagem": null,`
	`"resposta": null,`
	`"identificadorOrigem": "45123657024177533",`
	`"valor": 500,`
	`"dataTransacao": "2026-03-10T11:42:50.281Z",`
	`"moeda": null,`
	`"descricao": null,`
	`"modalidadeTransacao": 0,`
	`"parcelas": 1,`
	`"tipoFinanciamento": 0,`
	`"codigoDoPedido": null,`
	`"prioridade": null,`
	`"destino": "846a6b5f68dcc478",`
	`"tipoDestino": 0,`
	`"complemento": null`
`}`


## 7.  Cancelamento de transação

Essa rota é utilizada quando o card ainda não foi pago e você quer descartar ele

**Método:** PUT
**Endpoint: **/Pagamento/cancelar?id={uuid} 

**Exemplo de Requisição:**

`GET https://hml-elginpay-cap-core-gsfsbndphncyamdz.brazilsouth-01.azurewebsites.net/api/v1/Pagamento/cancelar?id= e34a4eef-1cb7-494c-b9cd-f5fac587a1a4`
`Authorization: Bearer {token}`

**Exemplo de Resposta:**

`{`
	`"id": "e34a4eef-1cb7-494c-b9cd-f5fac587a1a4",`
	`"elginRef": 163670,`
	`"intervaloEntreBuscas": 3,`
	`"maximoIteracoes": 240,`
	`"requerConfirmacao": false,`
	`"mensagemOperador": "TRANSACAO ABORTADA",`
	`"status": 7,`
	`"documento": "22604690000120",`
	`"codigoAutorizacao": null,`
	`"bandeira": null,`
	`"nsu": null,`
	`"adquirente": null,`
	`"documentoAdquirente": null,`
	`"numeroCartao": null,`
	`"dataAutorizacaoPagamento": null,`
	`"viaCliente": null,`
	`"viaEstabelecimento": null,`
	`"mensagem": null,`
	`"resposta": null,`
	`"identificadorOrigem": "2456103458854953",`
	`"valor": 500,`
	`"dataTransacao": "2026-03-10T02:38:09.254Z",`
	`"moeda": 0,`
	`"descricao": "Mesa #05",`
	`"modalidadeTransacao": 2,`
	`"parcelas": 0,`
	`"tipoFinanciamento": 0,`
	`"codigoDoPedido": "Pedido #124",`
	`"prioridade": 0,`
	`"destino": "846a6b5f68dcc478",`
	`"tipoDestino": 0,`
	`"complemento": {`
		`"nome": "Entrega João",`
		`"documento": "12345678901234"`
	`}`
`}`



## 8.  Tratamento de Erros

`{`
  `"statusCode": 400,`
  `"message": "Descrição do erro ocorrido"`
`}`

**HTTP Status:**

200 - OK
400 - Bad Request
404 - Not Found
500 - Internal Server Error

**Responses:**

- **200 OK**: Pagamento criado com sucesso
- **400 Bad Request**: Dados inválidos
- **404 Not Found**: Recurso não encontrado
- **500 Internal Server Error**: Erro interno

## 9.  Descrição dos Campos

##  **Pagamento:**

<img width="542" height="616" alt="pagamento" src="https://github.com/user-attachments/assets/76a6788f-eece-4d80-b1a2-0bdf6425d219" />

##  **Resposta Pagamento:**

<img width="505" height="562" alt="Resposta Pagamento" src="https://github.com/user-attachments/assets/ab364da8-6e07-4205-8fd9-c9effffd3a4e" />

##  **Estorno Pagamento:**

<img width="503" height="117" alt="Estorno Pagamento" src="https://github.com/user-attachments/assets/bd347181-5337-4853-b27f-87944e411119" />


## 10.  Enumerações

**ModalidadeTransacao**

`0 - Não especificado`
`1 - Débito`
`2 - Crédito`
`3 - PIX`
`4 - Voucher`

**StatusTransacao**

`0 - Criada`
`1 – Em Processamento`
`2 - Pendente`
`3 - Confirmada`
`4 - Desfeita`
`5 - Concluída`
`6 - Falhou`
`7 - Abortada`
`8 - Cancelada`
`10 - Expirada`
`11 - Negada`

**TipoFinanciamento**

`0 - À vista`
`1 - Parcelado emissor`
`2 - Parcelado estabelecimento`
`3 - Pré-datado`


## 11.  Fluxo de Integrações

**Fluxo básico:**

<img width="327" height="162" alt="fluxo" src="https://github.com/user-attachments/assets/a85b86e1-0301-4589-a191-d9039d879777" />

**Passos:**

1. Criar pagamento
2. Consultar status periodicamente
3. Confirmar pagamento quando necessário
4. Processar comprovantes

## 12.  Validações importantes

   * Data em formato ISO 8601.
   * IDs devem ser UUID válidos.
   *  Valor mínimo de pagamento: 1,00


