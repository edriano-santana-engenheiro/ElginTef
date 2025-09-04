## Olá parceiro de software e revenda TEF Elgin!

Com a Nota Técnica 2025.001 v.1.02 entrando em produção em estados como Mato Grosso do Sul (MS) e Rio Grande do Sul (RS) na data 01/09/2025, campos anteriormente facultativos tornam-se obrigatórios nos XMLs NF-e enviados à SEFAZ, um deles sendo o `<tBand>`, assim gerando dúvida em desenvolvedores TEF <br/> <br/> 
`💬 Em transações realizadas via TEFHub, devo utilizar o valor retornado na chave '010-003' no campo 'tBand' do XML❔`<br/> 

Aqui lhe responderemos esta e outras dúvidas.

> [!NOTE]  
> A Nota Técnica 2025.001 v.1.0.2 e outras encontram-se publicadas no [Portal Nacional da Nota Fiscal Eletrônica](https://www.nfe.fazenda.gov.br/portal/listaConteudo.aspx?tipoConteudo=04BIflQt1aY=).

## ℹ️ Retornos TEF Hub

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

> Tabela 1
|     Código    |    Bandeira      |
| ------------- | ---------------- |
| 01            |       Visa       |
| 02            |    Mastercard    |
| 03            | American Express |


Via TEFHub, as mesmas bandeiras retornam os códigos abaixo. [Para download clique aqui.](https://github.com/user-attachments/files/22146634/Oficial_Bandeiras.e.codigos.de.bandeiras.TEFHub.pdf)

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

## ℹ️ Aplicando o campo <tBand> no XML NF-e com base no retorno do TEF

Considerando 


