Olá, parceiro TEF Hub!

Este tópico apresenta os principais arquivos e diretórios SITEF.

## ![image](https://github.com/user-attachments/assets/1af28a5b-0332-4491-8272-4525673c4d10) Logs e arquivos TEF <br/>
![image](https://github.com/user-attachments/assets/9a506269-d409-46db-b75a-f784f86074a5)
### Log E1
* É gravado no padrão `C:\Elgin\TEF\log\e1.log`. <br/> Este arquivo possui o registro das operações realizadas pela DLL TEF, sendo esta executada pelo Gerenciador Padrão TEF ou pelo sistema de vendas.<br/>
### Log Updater E1<br/>
* É gravado no padrão `C:\Elgin\TEF\updater.log`.<br/> Este arquivo possui o registro da verificação automática de atualização do pacote TEF Hub.<br/>
### Arquivo E1 Tef Configs<br/>
* É gravado no padrão `‪C:\Elgin\TEF\Dats\e1_tef_configs.json`.<br/> Este arquivo possui as configurações TEF do PDV. O texto apresentado no PIN-Pad, por exemplo, pode ser alterado via o parâmetro "textoPinpad".<br/>
### Arquivo Config Tef<br/>
* É gravado no padrão `‪C:\Elgin\TEF\config_tef.json`.<br/> Este arquivo possui as configurações do Gerenciador Padrão TEF Hub. Via ele, customizações relacionadas a fontes, cores e icone do mesmo podem ser alteradas. Via os parâmetros "path_in" e "path_out", o caminho de requisição e resposta do Intpos podem ser configurados.

## ![image](https://github.com/user-attachments/assets/1af28a5b-0332-4491-8272-4525673c4d10) Logs e arquivos E1 Connect<br/>
![image](https://github.com/user-attachments/assets/1696607e-ad9c-4ec2-847e-60024bcdd7fe)
### Log E1 Connect Main<br/>
* É gravado no padrão `‪C:\Elgin\E1_Connect\e1_connect_main.log`<br/>
### Log E1 Connect Configs<br/>
* É gravado no padrão `‪C:\Elgin\E1_Connect\e1_connect_configs.json`.<br/> Este arquivo possui as Request e Returns HTTP enviadas do sistema de vendas ao E1_Connect e vice-versa.
### Log E1 Connect API<br/>
* É gravado no padrão `‪‪C:\Elgin\E1_Connect\e1_connect_api.log`<br/>

## ![image](https://github.com/user-attachments/assets/e7e40db3-07bf-4fc5-b567-fa47549fdc8d) Logs e arquivos V$Pague (VBI)<br/>
![image](https://github.com/user-attachments/assets/da718e82-2279-46ea-82f0-b6e289fdb04f)
### Log V$Pague<br/>
* O log da data atual é gravado no padrão `C:\VBI\V$Pague\Client\logs\vspague-client.log`<br/>
* Para logs de datas anteriores, siga `C:\VBI\V$Pague\Client\logs\archived`. É gravado no padrão `vspague-client<-AAAA-,MM-DD.0.gz>`.

![image](https://github.com/user-attachments/assets/8335260a-b8da-4ccd-8cb5-43264a72c045)

### Arquivo .conf
* É gravado no padrão `C:\VBI\V$Pague\Client\V$PagueClient_<CNPJ do cliente>_Loja001_<ID do terminal>.conf`.
Este arquivo é criado após a carga de tabelas ser realizada no PIN-Pad. Para forçar uma carga de tabelas, feche o V$Pague, apague este arquivo e em seguida, inicie o V$Pague.

![image](https://github.com/user-attachments/assets/1bc83606-e43e-4aac-9238-2e064168d2f7)

### Pasta .config
* É gravado no padrão `‪C:\VBI\V$Pague\Client\.config`.
Este arquivo é criado após o V$Pague ser ativado com base no CNPJ do estabelecimento do cliente + código de assinatura.

![image](https://github.com/user-attachments/assets/4f021bf3-5b25-4601-89f3-93c433ab25a3)


## ![image](https://github.com/user-attachments/assets/0b281fec-a3c4-4152-b701-376ee4e5cc86) Log Auttar<br/>
Possuem dois arquivos logs: LogCTFClient e biblioteca.

![image](https://github.com/user-attachments/assets/971004f7-e9e7-404e-a089-7c20e7f74369)
### Caso o pacote TEF Hub instalado no computador seja superior a versão 02.25.00:
No Windows, o LogCTFClient é gravado no padrão `C:\Elgin\TEF\Provider3\bin\logs\LogCTFClient.log` para registros da data atual.<br/>
O log da biblioteca é gravado no padrão `C:\Elgin\TEF\Provider3\bin\logs\biblioteca_<AAAAMMDD>.log`.

Para encontrar o LogCTFClient registrado em datas anteriores, siga `C:\Elgin\TEF\Provider3\bin\logs\<pasta MM-AAAA>`.<br/>Os logs são gravados no padrão `LogCTFClient-DD-MM-AAAA-1.log.gz`. Vide exemplo do mês de fevereiro de 2025:

![image](https://github.com/user-attachments/assets/b44a455e-1da7-469e-aa54-f66aced52cdf)

### Caso o pacote TEF Hub instalado no computador seja inferior a versão 02.25.00:
No Windows, o LogCTFClient é gravado no padrão `C:\CTFClient\bin\logs\LogCTFClient.log` para registros da data atual.<br/>
O log da biblioteca é gravado no padrão `C:\CTFClient\bin\logs\biblioteca_<AAAAMMDD>.log`.

Para encontrar o LogCTFClient registrado em datas anteriores, siga `C:\CTFClient\bin\logs<pasta MM-AAAA>`.<br/>Os logs são gravados no padrão `LogCTFClient-DD-MM-AAAA-1.log.gz`. Vide exemplo do mês de janeiro de 2025:

![image](https://github.com/user-attachments/assets/e70c2b79-490d-4d8d-a423-7da6cf4af7ec)

## ![image](https://github.com/user-attachments/assets/f6641d6c-c2e4-40b2-a4c8-3f75776c4cff) Log Aditum

### **DICA:**
Para abrir a pasta que virá a ser citada, pressione as teclas Win + R:

![image](https://github.com/user-attachments/assets/58611b30-6a29-47f7-a8db-ab178a81c2c5)

Digite `%LocalAppData%\Logs\` e selecione OK.

![image](https://github.com/user-attachments/assets/5a9c92d0-e9f6-4e74-8356-b66048ff03dd)

### Log API Service
* É gravado no padrão `‪C:\Users\<Usuário Windows>\AppData\Local\Logs\AditumAPIService_NONE_<AAAA-MM-DD_x>.log`

![image](https://github.com/user-attachments/assets/ebeaa5bb-1494-4eaa-bdde-6c5e35db99f9)

### Log API Service Loader
* É gravado no padrão `‪C:\Users\<Usuário Windows>\AppData\Local\Logs\AditumServiceLoader_NONE_<AAAA-MM-DD_ID da operação>.log`

![image](https://github.com/user-attachments/assets/7b2dceaf-1e12-4b9d-b7c5-0a2d8b5881f9) <br/><br/><br/>
Qualquer dúvida, estamos à disposição para ajudar no suporte, clicando [aqui](https://api.whatsapp.com/send/?phone=%2B5511998519559&text&type=phone_number&app_absent=0)

Abraço e até a próxima.<br/>
Equipe TEF Hub

***
