## Olá parceiro de software e revenda TEF Elgin!

Esta Wiki é para você que realiza a comunicação do sistema de vendas com o TEF via DLL E1_TEF. <br/>

📁 Existem dois cenários:

1️⃣ Seu sistema de vendas utiliza a DLL E1 TEF presente no diretório do TEF Hub (`C:/Elgin/TEF/`).<br/>
2️⃣ Seu sistema de vendas utiliza a DLL E1 TEF presente em outro diretório, não sendo do TEF Hub.

### 📁 A DLL E1 TEF utilizada se apresenta no diretório do TEF Hub

Caso seu sistema de vendas se enquadre no **primeiro** cenário, ou seja, utiliza a DLL E1 TEF presente no diretório do TEF Hub, basta atualizar o pacote TEF Hub via executável (.exe).<br/><br/>
Considerando que seu sistema de vendas utiliza a DLL E1_TEF deste diretório (`C:/Elgin/TEF/`), nenhuma outra operação será necessária.<br/><br/>
🎯 [Clique aqui](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/tree/master/ELGIN%20TEF%20HUB/Instaladores%20Windows) para encontrar o pacote TEF Hub (.exe) atualizado.

### 📁 A DLL E1 TEF utilizada se apresenta em outros diretório (não sendo do TEF Hub)

Caso seu sistema de vendas se enquadre no **segundo** cenário, ou seja, utiliza a DLL E1 TEF presente na pasta do próprio sistema de vendas, do System32, da SysWOW64 ou **qualquer outra**, após atualizar o pacote TEF Hub via executável (.exe), será necessário também atualizar o pacote de DLLs TEF Hub no diretório/pasta na qual seu sistema de vendas à instancia.<br/><br/>
📌 Por exemplo:<br/><br/>
Vamos considerar meu sistema de vendas utiliza a DLL E1 TEF presente no diretório `C:/MeuPDV`.<br/>
Após realizar a instalação do pacote TEF Hub via executável (.exe), será necessário realizar a atualização das DLLs TEF Hub também no diretório `C:/MeuPDV`.

Para isso siga o caminho `ELGIN TEF HUB/Instaladores Windows/Bibliotecas`, neste Github, ou [clique aqui](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/tree/master/ELGIN%20TEF%20HUB/Instaladores%20Windows/Bibliotecas).

Você será direcionado a este caminho:
<img width="1006" height="277" alt="image" src="https://github.com/user-attachments/assets/22254877-cfd4-4f5b-a93c-7723845d3e7b" /><br/>
(O pacote de DLLs deste print consta na versão 05.06.02).

Para download, selecione `[E1_Tef-v[versão do arquivo].zip]` e em seguida `View Raw`.<br/><br/>

***

Caso tenha qualquer dúvida, procure a equipe de suporte TEF no WhatsApp: https://linktr.ee/elgin_meios_de_pagamento

Até a próxima!<br/>
Elgin TEF HUB