## Olá parceiro de software e revenda TEF Elgin!

No credenciamento PIX via SITEF, efetuado via o portal de transações SITEF (https://sitefexpress2.softwareexpress.com.br/sitefweb/pages/inicial.zeus), o retorno "Falha no cadastro da Url de Webhook para o PSP [nome do PSP]" ocorre quando a Fiserv/SITEF não encontra as credenciais (chave PIX, ClientID, SecretID e afins...) no PSP definido.

> [!NOTE]  
> Lembrando que PSP significa "Provedor de Serviços de Pagamento", ou seja, a organização responsável pelo processo transacional, resumidamente, o banco.

<img width="1315" height="215" alt="image" src="https://github.com/user-attachments/assets/aa5d8329-8941-449a-b134-e8d4df900c14" />

## 🔍 Importante
Cada PSP gera determinadas credenciais PIX.<br/>
Por exemplo:
* Itaú gera somente a credencial chave PIX.
* Santander gera as credenciais chave PIX, Client ID e Client Secret.
* Sicoob gera as credenciais chave PIX e Client ID.
* Sicredi gera as credencias chave PIX, Client ID e Client Secret.

Sendo assim, consulte com seu PSP PIX quais credenciais PIX para TEF eles geram.

## 📋 Valide as credenciais PIX
📌 Valide as credenciais PIX do cliente, sendo a chave PIX, Client ID e Client Secret. <br/> Se necessário, crie novas credenciais, para confirmar a veracidade das informações.

## 📝 Valide o parceiro/integrador associado sob a credencial PIX
Por vezes, as credenciais PIX são geradas e os dados informados no portal SITEF estão corretos, porém elas não estão associadas à Fiserv/SiTef/Software Express. <br/> Valide este ponto via o portal/site do PSP (banco). <br/> O exemplo abaixo é do portal do PSP Santander S.A:

<img width="929" height="449" alt="image" src="https://github.com/user-attachments/assets/464c0af6-d956-4b80-ae0c-29625e446769" />

## 📋 Valide a aprovação/habilitação das credenciais no PSP
Credenciais PIX como Sicredi, precisam ser validadas e habilitadas pelo PSP após serem criadas pelo cliente. <br/> Valide com o cliente se elas foram habilitadas e aprovadas pelo PSP.

## 🧮 Caso o PSP PIX seja Sicredi

Caso já tenha validado os itens acima e o problema persista, siga o procedimento abaixo:
1. Via o portal SITEF, em "CNPJ Conta Transacional", informe o CNPJ do cliente, porém **Não** selecione "Validar":
<img width="916" height="313" alt="image" src="https://github.com/user-attachments/assets/6ab9f13b-2e07-4145-877b-0729f542df35" />

2. Apague o último dígito do CNPJ do cliente e em seguida selecione "Validar".
<img width="916" height="314" alt="image" src="https://github.com/user-attachments/assets/a9e29b21-ab86-4db2-9553-65c19445386a" />

3. Com isso, serão apresentados os campos "Client ID" e "Client Secret". Informe-os.
<img width="998" height="293" alt="image" src="https://github.com/user-attachments/assets/bb643a35-2501-48e6-bf52-8cdee2988a56" />

Qualquer dúvida, estamos à disposição para ajudar no suporte, clicando [aqui](https://api.whatsapp.com/send/?phone=%2B5511998519559&text&type=phone_number&app_absent=0) 

Até a próxima!<br/>
Elgin TEF HUB