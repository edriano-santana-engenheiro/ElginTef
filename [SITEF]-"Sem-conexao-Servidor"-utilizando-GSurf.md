**Olá parceiro TEF Elgin!**<br/>

No PDV, via SITEF Cloud (com VPN GSurf) é retornado "Sem conexão Servidor" ao iniciar funções transacionais ou administrativas? Verifique os itens abaixo:

## Verificação da conectividade da VPN
**1. Via CMD (Prompt de Comando), envie o comando `telnet 127.0.0.1 4096`<br/>**
![image](https://github.com/user-attachments/assets/aa50de95-7a4c-4228-ba58-3c5d4f1335d2)<br/>
A tela abaixo significa que a comunicação está ocorrendo com sucesso:
![telnet_tela1 1](https://github.com/user-attachments/assets/be75678f-fcd8-4f87-bcde-17a4e6938791)

**1.1 Caso seja retornado "`'telnet' não é reconhecido como um comando interno ou externo, um programa operável ou um arquivo em lotes`":**
<!--![erroTelnet](https://github.com/user-attachments/assets/d10d0007-79b9-45a5-a383-9f3931d5af75)<br/> (print da tela de erro caso as revendas se confundam com o texto retornado-->

Envie o comando `optionalfeatures`, habilite o Cliente Telnet e logo após, reenvie o comando `telnet 127.0.0.1 4096` (item 1):<br/>
![telnet_tela1 2 11](https://github.com/user-attachments/assets/1c7dfe85-5608-4cc0-bced-873c016c2650)

**1.2 Caso seja retornado "`Conectando-se a 127.0.0.1...Não foi possível abrir conexão com host, na porta 4096: conexão falhou`"**:<br/>

Verifique se o Serviço GSurfRSA Listener está sendo executado:<br/>
![image](https://github.com/user-attachments/assets/8870f3b1-941c-4ec6-8431-317ceb5fe6dc)

Caso não possua o serviço instalado, favor verificar o processo de instalação e configuração da VPN GSurf via vídeo: https://youtu.be/Rat6eiRinug

## Verificação das configurações SITEF via DLL (CliSitef) no PDV

Caso o sistema de vendas utilize DLL TEF (CliSitef) para comunicar-se com a SITEF, certifique-se de informar o `código de empresa`, `IP da VPN` e `número do terminal` via o PDV.

* O código de empresa é informado no pedido TEF (https://tefelgin.com.br/), por exemplo:
![image](https://github.com/user-attachments/assets/0f45a65f-8ff9-465f-93b3-f31716f0ccdc)

* O `IP da VPN` por padrão é `127.0.0.1`
* O `número do terminal` varia, sendo por exemplo "000001" para o primeiro PDV, "000002" para o segundo PDV e assim por seguinte.

## Verificação das configurações SITEF via Client Modular no PDV

Caso o sistema de vendas utilize troca de arquivos, via Client Modular, para comunicar-se com a SITEF, certifique-se de informar o `código de empresa`, `IP da VPN` e `número do terminal`.

![image](https://github.com/user-attachments/assets/683a3597-a4f6-4f7a-80d9-b5aac3cd23ce)
