**Olá parceiro TEF Elgin!**<br/>

Via SITEF Cloud (com VPN GSurf) é retornado "Sem conexão Servidor" ao iniciar funções transacionais ou administrativas? Verifique os itens abaixo:

### Importante:

* **Caso necessário, siga este link (https://youtu.be/Rat6eiRinug) para verificar o procedimento de instalação da VPN GSurf no computador.**

# Liberação de portas e URLs

Certifique-se de liberar o IP e portas abaixo. Estas são as utilizadas pela GSurf.<br/><br/>
**IP:** 18.231.194.64/26

**Portas:**<br/>
443/UDP<br/>
443/TCP<br/>
55844/TCP<br/>
55845/TCP<br/>
E DNS local 53/UDP<br/>

Baixe e execute o [RequisitosGSurf.exe](https://github.com/user-attachments/files/18548973/requisitos.zip), envie "3" e verifique se os retornos serão "OK".

# Verificação da conectividade da VPN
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

# Serviço sitef

**Via o GSClient (GSurfRSA Listener), no campo "Serviço" obrigatoriamente informe "sitef", tudo minúsculo.** <br/> Caso não realize desta forma, o Telnet ([clique aqui para verificar o item](https://github.com/ElginDeveloperCommunity/TEF-Elgin/wiki/%5BSITEF%5D-%22Sem-conexao-Servidor%22-utilizando-GSurf#verifica%C3%A7%C3%A3o-da-conectividade-da-vpn)) retornará com a tela preta, porém o erro de conexão via PDV persistirá.

![image](https://github.com/user-attachments/assets/f0fcdf2b-7818-4a10-8927-3d845682abb9)

**Via o vídeo de instalação da VPN GSurf (https://youtu.be/Rat6eiRinug?t=291), é citado no minuto 4:50.**<br/>
Caso tenha instalado de outra forma, reinstale-o.

# Verificação das configurações SITEF via DLL (CliSitef) no PDV

Caso o sistema de vendas utilize DLL TEF (CliSitef) para comunicar-se com a SITEF, certifique-se de informar o `código de empresa`, `IP da VPN` e `número do terminal` no PDV.

* O código de empresa é informado no pedido TEF (https://tefelgin.com.br/), por exemplo:
![image](https://github.com/user-attachments/assets/0f45a65f-8ff9-465f-93b3-f31716f0ccdc)

* O `IP da VPN` por padrão é `127.0.0.1`
* O `número do terminal` varia, sendo por exemplo "000001" para o primeiro PDV, "000002" para o segundo PDV e assim por seguinte.

# Verificação das configurações SITEF via Client Modular no PDV

Caso o sistema de vendas utilize troca de arquivos, via Client Modular, para comunicar-se com a SITEF, certifique-se de informar o `código de empresa`, `IP da VPN` e `número do terminal`.

![image](https://github.com/user-attachments/assets/683a3597-a4f6-4f7a-80d9-b5aac3cd23ce)

# Uso da CliSitef (DLL) e Modular de produção e atualizados

* Caso utilize Client Modular atualizado, via portal do cliente SITEF (https://portaldocliente.softwareexpress.com.br/), selecione a aba "Downloads", busque por "sitef.zip" e realize o download do Client Modular SITEF.

![image](https://github.com/user-attachments/assets/6adf9c29-68cd-4ad3-a5bf-9f73eabc1d7b)

* Para CliSitef, realize busque por "clisitef" e realize o download do pacote com nomenclatura "clisitefwin32.zip".

Caso não tenha acesso ao portal do cliente SITEF, entre em contato com o suporte TEF produção via 11 99851-9559.

# Conflito entre VPNs

Caso o cliente já utilizasse SITEF, porém via outra integradora (não sendo Elgin), certifique-se de que a VPN instalada por essa outra integradora foi desinstalada do computador.<br/>Para teste, pare o serviço GSurfRSA Listener, citado no item 1.2 do tópico [a seguir](https://github.com/ElginDeveloperCommunity/TEF-Elgin/wiki/%5BSITEF%5D-%22Sem-conexao-Servidor%22-utilizando-GSurf/_edit#verifica%C3%A7%C3%A3o-da-conectividade-da-vpn) e assim, envie o comando telnet. O retorno não deve ser OK, ou seja, tela preta.<br/>
Caso seja, significa que outra VPN está utilizando a rota 127.0.0.1 4096. Desinstale-a.

# Contato com o suporte TEF Elgin

Caso os itens acima tenham sido validados, porém o problema persiste, favor:
1. Capturar .dmp e/ou .aud do PDV. [Clique aqui](https://github.com/ElginDeveloperCommunity/TEF-Elgin/wiki/%5BSITEF%5D-Principais-diret%C3%B3rios-e-arquivos) para encontrar os caminhos dos arquivos <br/>
2. Siga até o diretório `C:\GSurfSSL\`, copie os arquivos .txt e entre em contato com o time de suporte TEF via (11) 9 9851-9559

![image](https://github.com/user-attachments/assets/1aacc21d-6eeb-4f2f-af42-4cc9e3d311c1)

Qualquer dúvida, estamos à disposição para ajudar no suporte, clicando [aqui](https://api.whatsapp.com/send/?phone=%2B5511998519559&text&type=phone_number&app_absent=0)

Abraço e até a próxima.<br/>
Equipe TEF Elgin