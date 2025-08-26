**Olá parceiro TEF Elgin!**<br/>  
Abaixo, estão os erros mais comuns ao utilizar a VPN ou TLS da TEFWay com SITEF Cloud:
<br/>   
# 1️⃣ "Sem conexão Servidor"  
Via SITEF Cloud (com VPN ou TLS Tefway) é retornado "Sem conexão Servidor" ao iniciar funções transacionais ou administrativas? Verifique os itens abaixo:

## 👉 Liberação de portas e URLs

Certifique-se de liberar os IPs e portas abaixo. Estas são as utilizadas pela Tefway.<br/><br/>
![portas e ips tefway](https://github.com/user-attachments/assets/041b7542-cc64-4332-8ba8-a057309b4d6f)

## 👉 Verificação da conectividade da VPN
**1. Via CMD (Prompt de Comando), envie o comando `telnet 127.0.0.1 4096`<br/>**
![image](https://github.com/user-attachments/assets/aa50de95-7a4c-4228-ba58-3c5d4f1335d2)<br/>
A tela abaixo significa que a comunicação está ocorrendo com sucesso. <br/> **Caso o problema persista ao testar venda via o sistema de vendas/automação comercial, verifique os próximos itens deste manual.**
![telnet_tela1 1](https://github.com/user-attachments/assets/be75678f-fcd8-4f87-bcde-17a4e6938791)

**1.1 Caso seja retornado "`'telnet' não é reconhecido como um comando interno ou externo, um programa operável ou um arquivo em lotes`":**
<!--![erroTelnet](https://github.com/user-attachments/assets/d10d0007-79b9-45a5-a383-9f3931d5af75)<br/> (print da tela de erro caso as revendas se confundam com o texto retornado-->

Envie o comando `optionalfeatures`, habilite o Cliente Telnet e logo após, reenvie o comando `telnet 127.0.0.1 4096` (item 1):<br/>
![telnet_tela1 2 11](https://github.com/user-attachments/assets/1c7dfe85-5608-4cc0-bced-873c016c2650)

**1.2 Caso seja retornado "`Conectando-se a 127.0.0.1...Não foi possível abrir conexão com host, na porta 4096: conexão falhou`"**:<br/>

Verifique se os serviços TEF Monitor e TEF-TLS Cliente estão sendo executados:<br/>

![image](https://github.com/user-attachments/assets/19b5bf65-88d2-4a13-bfdf-817b905355b3)

Caso não possua os serviços instalados, favor verificar o processo de instalação e configuração da VPN Tefway via Wiki: https://github.com/ElginDeveloperCommunity/TEF-Elgin/wiki/%5BSITEF%5D-Instala%C3%A7%C3%A3o-da-VPN-Tefway

## 👉 Verificação das configurações SITEF via DLL (CliSitef) no PDV

Caso o sistema de vendas utilize DLL TEF (CliSitef) para comunicar-se com a SITEF, certifique-se de informar o `código de empresa`, `IP da VPN` e `número do terminal` no PDV.

* O código de empresa é informado no pedido TEF (https://tefelgin.com.br/), por exemplo:
![image](https://github.com/user-attachments/assets/0f45a65f-8ff9-465f-93b3-f31716f0ccdc)

* O `IP da VPN` por padrão é `127.0.0.1`
* O `número do terminal` varia, sendo por exemplo "000001" para o primeiro PDV, "000002" para o segundo PDV e assim por seguinte.

## 👉 Verificação das configurações SITEF via Client Modular no PDV

Caso o sistema de vendas utilize troca de arquivos, via Client Modular, para comunicar-se com a SITEF, certifique-se de informar o `código de empresa`, `IP da VPN` e `número do terminal`.

![image](https://github.com/user-attachments/assets/683a3597-a4f6-4f7a-80d9-b5aac3cd23ce)

## 👉 Uso da CliSitef (DLL) e Modular de produção e atualizados

* Caso utilize Client Modular atualizado, via portal do cliente SITEF (https://portaldocliente.softwareexpress.com.br/), selecione a aba "Downloads", busque por "sitef.zip" e realize o download do Client Modular SITEF.

![image](https://github.com/user-attachments/assets/6adf9c29-68cd-4ad3-a5bf-9f73eabc1d7b)

* Para CliSitef, realize busque por "clisitef" e realize o download do pacote com nomenclatura "clisitefwin32.zip".

Caso não tenha acesso ao portal do cliente SITEF, entre em contato com o suporte TEF produção via 11 99851-9559.

## 👉 Conflito entre VPNs

Caso o cliente já utilizasse SITEF, porém via outra integradora (não sendo Elgin), certifique-se de que a VPN instalada por essa outra integradora foi desinstalada do computador.<br/>Para teste, pare o serviço GSurfRSA Listener, citado no item 1.2 do tópico [a seguir](https://github.com/ElginDeveloperCommunity/TEF-Elgin/wiki/%5BSITEF%5D-%22Sem-conexao-Servidor%22-utilizando-GSurf/_edit#verifica%C3%A7%C3%A3o-da-conectividade-da-vpn) e assim, envie o comando telnet. O retorno não deve ser OK, ou seja, tela preta.<br/>
Caso seja, significa que outra VPN está utilizando a rota 127.0.0.1 4096. Desinstale-a.
<br/>  
# 2️⃣ Erros "Liberar pelo portal" ou "Duplicado"  

Quando se tratam de conexões TLS, o correto é sempre desinstalar a conexão antiga antes de reativa-la no novo terminal.  
Caso esse passo não seja executado, ocorrerão os erros acima, em virtude do mecanismo de segurança que impede o uso da mesma conexão simultaneamente em dois terminais.

<img width="968" height="88" alt="image" src="https://github.com/user-attachments/assets/b405756d-b9fc-4c64-a675-8a300d5e14c0" />

Para o ajuste, siga a WIKI Github "[SITEF] Como corrigir os erros "DUPLICADO" E "LIBERAR PELO PORTAL" ao instalar a VPN Tefway" ou [clique aqui](https://github.com/ElginDeveloperCommunity/TEF-Elgin/wiki/%5BSITEF%5D-Como-corrigir-os-erros-%22DUPLICADO%22-E-%22LIBERAR-PELO-PORTAL%22-ao-instalar-a-VPN-Tefway)

## Contato com o suporte TEF Elgin

Caso os itens acima tenham sido validados, porém o problema persiste, favor:
1. Capturar .dmp e/ou .aud do PDV. [Clique aqui](https://github.com/ElginDeveloperCommunity/TEF-Elgin/wiki/%5BSITEF%5D-Principais-diret%C3%B3rios-e-arquivos) para encontrar os caminhos dos arquivos <br/>
2. Siga até o diretório `C:\Program Files (x86)\TLS\TLSCLIWL`, copie os arquivos dump.txt, install.exe e entre em contato com o time de suporte TEF via (11) 9 9851-9559

![image](https://github.com/user-attachments/assets/f67ed133-dd99-43f8-848e-23fe10353b08)

Qualquer dúvida, estamos à disposição para ajudar no suporte, clicando [aqui](https://api.whatsapp.com/send/?phone=%2B5511998519559&text&type=phone_number&app_absent=0)

Abraço e até a próxima.<br/>
Equipe TEF Elgin