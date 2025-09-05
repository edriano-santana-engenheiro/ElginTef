## Olá parceiro de software e revenda TEF Elgin!

Com a Nota Técnica 2025.001 v.1.02 entrando em produção em estados como Mato Grosso do Sul (MS) e Rio Grande do Sul (RS) na data 01/09/2025, campos anteriormente facultativos tornam-se obrigatórios nos XMLs NF-e enviados à SEFAZ, um deles sendo o `<tBand>`, assim gerando dúvida em desenvolvedores TEF <br/> <br/> 
`💬 Em transações realizadas via TEFHub, devo utilizar o valor retornado na chave '010-003' no campo 'tBand' do XML❔`<br/> 

Aqui lhe responderemos esta e outras dúvidas.

> [!NOTE]  
> A Nota Técnica 2025.001 v.1.0.2 e outras encontram-se publicadas no [Portal Nacional da Nota Fiscal Eletrônica](https://www.nfe.fazenda.gov.br/portal/listaConteudo.aspx?tipoConteudo=04BIflQt1aY=).

## 📝 Retornos TEF Hub

Após a transação TEF ser efetuada com sucesso, diversas informações da transação são retornadas ao sistema de vendas, como: 
* 010-002 (nome da bandeira do cartão)
* 010-003 (código da bandeira do cartão)
* 013−000 (código de autorização)
* 022−000 (data da transação)
* 029-xxx (via única do comprovante) <br/>

Entre outros campos apresentados na documentação E1 TEF ([Clique aqui para verificar](https://elgindevelopercommunity.github.io/group__t03.html)).

⚠️ O valor retornado no campo 010-003 (código da bandeira do cartão) representa um código único interno, ou seja, não deve informar o mesmo valor no campo `<tBand>` no XML NF-e.

## ℹ️ Comparando os códigos de bandeiras retornados pelo TEF e publicados pela SEFAZ

A tabela de bandeiras de cartões crédito e débito publicada no Portal Nacional da Nota Fiscal Eletrônica ([para download clique aqui](https://www.nfe.fazenda.gov.br/portal/exibirArquivo.aspx?conteudo=HoyGo5PttVk=)), apresenta inicialmente os três códigos e bandeiras:

🔹 Tabela 1:

|     Código    |    Bandeira      |
| ------------- | ---------------- |
| 01            |       Visa       |
| 02            |    Mastercard    |
| 03            | American Express |

Via TEFHub, as mesmas bandeiras retornam os códigos abaixo. [Para download clique aqui.](https://github.com/user-attachments/files/22146634/Oficial_Bandeiras.e.codigos.de.bandeiras.TEFHub.pdf)

🔹 Tabela 2:

|     Código    |      Tipo        |    Bandeira      |
| ------------- |      :---:       | ---------------- |
| 00001         |      Crédito     |       Visa       |
| 20002         |      Débito      |       Visa       |
| 10002         |      Voucher     |       Visa       |
| 00002         |      Crédito     |       Master     |
| 20001         |      Débito      |       Master     |
| 10266         |      Voucher     |       Master     |
| 00004         |      Crédito     | American Express |
| 10267         |      Voucher     | American Express |

## ✅ Aplicando o campo <tBand> no XML NF-e com base no retorno do TEF

###  Método 1️⃣ - Troca de arquivos (com base no campo 010-003):

Tendo como base a tabela 2 (tabela Elgin) informada no item acima, após a transação TEF ser realizada, o sistema de vendas deve capturar o valor da chave `010-003` e realizar o DE->PARA a tabela 1 (tabela publicada no Portal Nacional da Nota Fiscal Eletrônica).<br/><br/>

➡️🎯Exemplificando:

Uma transação via TEF foi efetuada utilizando o cartão VISA débito e o valor "20002" foi retornado, por meio da chave `010-003`, ao sistema de vendas. <br/><br/>
No processo de criação do XML NF-e, o sistema de vendas deve capturar esta informação (20002), verificar que a mesma trata-se de uma transação VISA débito (baseado na documentação Elgin - [clique aqui para realizar o download](https://github.com/user-attachments/files/22146634/Oficial_Bandeiras.e.codigos.de.bandeiras.TEFHub.pdf)) e informar o valor "01", visto que este corresponde à bandeira VISA na tabela SEFAZ.

### Método 2️⃣ - Troca de arquivos (com base no campo 010-002): 

O sistema de vendas captura o valor retornado na chave `010-002`, a qual refere-se ao nome da bandeira do cartão e assim, informa o valor da bandeira, seguindo a planilha de códigos de bandeiras de cartões débito e crédito publicada no Portal Nacional da Nota Fiscal Eletrônica, no campo `<tBand>`.
<br/><br/>

➡️🎯Exemplificando:

Uma transação via TEF foi efetuada utilizando o cartão VISA débito e o TEF retornou o valor "VISA" por meio da chave `010-002`.
<br/><br/>
No processo de criação do XML NF-e, o sistema de vendas captura esta informação (VISA) e no campo `<tBand>`, do XML, informa o valor "01", visto que este valor corresponde à bandeira VISA de acordo com a planilha de códigos de bandeiras de cartões débito e crédito publicada no Portal Nacional da Nota Fiscal Eletrônica.

### Método 3️⃣ - Biblioteca (com base no campo nomeBandeira): 

O sistema de vendas captura o valor retornado na chave `nomeBandeira`, a qual refere-se ao nome da bandeira do cartão e assim, informa o valor da bandeira, seguindo a planilha de códigos de bandeiras de cartões débito e crédito publicada no Portal Nacional da Nota Fiscal Eletrônica, no campo `<tBand>`.
<br/><br/>

➡️🎯Exemplificando:

Uma transação via TEF foi efetuada utilizando o cartão VISA débito e o TEF retornou o valor "VISA" por meio do campo `nomeBandeira`.
<br/><br/>
No processo de criação do XML NF-e, o sistema de vendas captura esta informação (VISA) e no campo `<tBand>`, do XML, informa o valor "01", visto que este valor corresponde à bandeira VISA de acordo com a planilha de códigos de bandeiras de cartões débito e crédito publicada no Portal Nacional da Nota Fiscal Eletrônica.
<br/><br/>
Caso tenha qualquer dúvida, procure a equipe de suporte TEF no WhatsApp: https://linktr.ee/elgin_meios_de_pagamento <br/><br/>
Até a próxima!<br/><br/>
Patrick Santos,<br/>
Elgin TEF HUB

