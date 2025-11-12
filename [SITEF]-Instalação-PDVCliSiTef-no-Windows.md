## Olá parceiro de software e revenda TEF Elgin!

Para a automação comercial comunicar-se com TEF, comumente é utilizada integração via biblioteca ou troca de arquivos.<br/>
Casos nos quais a automação comercial utiliza troca de arquivos junto a SITEF (Cloud), era utilizado o Client Modular. **Agora está disponível o PDVCliSiTef❗**A evolução do Modular.

🔹A título de uso (visão do cliente) continua da mesma forma, apresentando uma tela de controle e visualização do status da operação transacional/administrativa.

🔥 Neste tópico focaremos no procedimento de instalação do PDVCliSiTef 👇

## 1️⃣🔌 Instalando o PDVCliSiTef
Realize o download do PDVCliSiTef versão 1.2.1.7P, [clicando aqui](https://github.com/user-attachments/files/23487197/V1.2.1.7P.zip). <br/>
Em seguida, abra a pasta e selecione "Instala_Client.exe"

<img width="526" height="178" alt="image" src="https://github.com/user-attachments/assets/d883b238-849b-470e-8b9f-983c06c7b15a" />

➡️ Esta tela refere-se ao diretório de instalação. O padrão é `C:\PDVCliSiTef`. Para prosseguir selecione "Instalar":

<img width="520" height="139" alt="2" src="https://github.com/user-attachments/assets/283c0536-a5ce-4365-a859-331db8fad5b1" /><br/>

➡️ Selecione "Next":

<img width="450" height="350" alt="3" src="https://github.com/user-attachments/assets/04be0cce-345e-49d6-8763-1b691fcad448" /><br/>

➡️ Selecione "Next":

<img width="450" height="350" alt="4" src="https://github.com/user-attachments/assets/4b2ddcf3-60cf-4adb-a9f9-f519ed900c3d" /> <br/>

➡️ Aguarde o fim da instalação do PDVCliSitef e selecione "Next":

<img width="450" height="350" alt="7" src="https://github.com/user-attachments/assets/83df4e0c-76b7-4ab4-b4dc-08d075a12da5" /><br/>

➡️ Por fim, selecione "Fechar":

<img width="534" height="153" alt="8" src="https://github.com/user-attachments/assets/628c8611-012e-4df1-a419-bd1f1ba9f582" /><br/>

## 2️⃣📁 Conhecendo os diretórios
Após o PDVCliSiTef ser instalado, serão criados os diretórios a seguir: <br/><br/>
**Diretório `C:/Client`:** É o diretório padrão para a troca de arquivos (req/resp).<br/>
**Diretório `C:/PDVCliSiTef`:** É o diretório de instalação padrão do PDVCliSiTef.<br/><br/>

<img width="809" height="373" alt="image" src="https://github.com/user-attachments/assets/47faec8a-9f15-4cdc-8067-204d3f42d806" />

## 3️⃣🖥️ Iniciando o PDVCliSiTef
Em "C:/PDVCliSiTef", abra o aplicativo PDVSitef.exe. Na bandeja do Windows deve ser aberto o ícone quadrado em branco:

<img width="747" height="524" alt="image" src="https://github.com/user-attachments/assets/16ff10c3-44df-4d0c-8ea8-0b57807d8c46" /> <br/>

➡️ Realize o download do `Simulador_PDV.exe` e inicie-o. <br/>
Selecione [aqui](https://github.com/user-attachments/files/23487760/Simulador_PDV.zip) para realizar o download. 

➡️ Selecione "3 - Cliente Sitef":

<img width="447" height="430" alt="18" src="https://github.com/user-attachments/assets/a48b7ac6-a775-46df-9a8d-3865d635267c" />

➡️ Selecione "2 - Multi-Empresa":

<img width="447" height="428" alt="19" src="https://github.com/user-attachments/assets/9865c833-ba84-471a-91c6-88d2ed998cb9" />

➡️ Selecione "Administrativo" e em seguida, "F1 - Processar":

<img width="446" height="426" alt="image" src="https://github.com/user-attachments/assets/38725013-5a56-436b-a215-a78dcbf957ad" /> <br/>

➡️ Será apresenta a tela "1 - Administrativo" e "2 - Configuração". Selecione a opção "2 - Configuração":

<img width="787" height="499" alt="image" src="https://github.com/user-attachments/assets/26ee001e-2a2b-448f-a147-1d6e0b8a9069" /><br/>

## 4️⃣⚙️ Configurando o PDVCliSiTef
Tela inicial das configurações PDVCliSiTef. <br/> Vamos iniciar pela opção "1 - Sistema":

<img width="847" height="467" alt="image" src="https://github.com/user-attachments/assets/6ac02edd-763d-459a-92b9-9193e6ec825b" /> <br/>

### ➡️ Sistema <br/>
Preencha as informações a seguir: <br/><br/>
**Endereço do SiTef:** Informe `127.0.0.1`. É padrão para SITEF Cloud.<br/>
**Código de Empresa SiTef:** Informe o código de empresa SITEF presente no pedido TEF (https://tefelgin.com.br/).<br/>
**Código de Terminal SiTef:** Informe o número do terminal.<br/>
**Porta Serial/USB - Pinpad.:** Informe a porta COM do PINPad ou "AUTO_USB".<br/>
**Mensagem Padrão:** Mensagem que será apresentada no PINPad <br/><br/>

<img width="848" height="526" alt="image" src="https://github.com/user-attachments/assets/a233dddc-b36f-461e-9c6a-40f3b4095224" />

### ➡️ Usuário
Preencha as informações a seguir: <br/><br/>
**Operação:** Selecione "Inclusão".<br/>
**Operador:** No exemplo foi informado "1".<br/>
**Senha:** No exemplo foi informado "1".<br/>
**Nível:** Selecione "Administrador" para esta configuração inicial.<br/>

Em seguida selecione "1 - Confirma".

<img width="677" height="519" alt="image" src="https://github.com/user-attachments/assets/3f6bddde-2bef-408e-a6fc-e74a68ab439f" />

### ➡️ Detalhes IntPos
Nesta opção é configurado o caminho no qual o sistema de vendas envia (req) e recupera (resp) o Intpos. <br/>
Caso o sistema de vendas utilize a troca de arquivos via `C:/TEF_Dial` ou outro, configure o diretório nessa tela.

<img width="884" height="467" alt="15" src="https://github.com/user-attachments/assets/dd11ead3-c804-4f8c-8de8-4e2155e79d38" />

### ➡️ Sistema Operacional
Selecione o Sistema Operacional do terminal do cliente e selecione "1- Confirma":

<img width="885" height="440" alt="image" src="https://github.com/user-attachments/assets/44e21546-488a-4bf5-9d9e-0bb0236ab992" />

### ➡️ Finalização da configuração
Por fim, na tela de configurações, selecione "9 - Encerra":

<img width="459" height="279" alt="image" src="https://github.com/user-attachments/assets/c99c9daf-7413-4158-abf8-15696fb7749a" />

Feito, o PDVCliSiTef está configurado.

O PDVCliSiTef deve constar iniciado na barra de tarefas ou bandeja Windows. <br/> Caso não esteja, inicie-o novamente selecionando o executável `PDVSiTef` presente em `"C:/PDVCliSiTef"`.

Caso tenha qualquer dúvida, procure a equipe de suporte TEF no WhatsApp: https://linktr.ee/elgin_meios_de_pagamento

Até a próxima!<br/>
Elgin TEF HUB