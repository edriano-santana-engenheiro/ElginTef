**Olá parceiro TEF Elgin!**<br/>


## 💥 INSTALAÇÃO DA VPN GSURF NO SISTEMA OPERACIONAL LINUX:

**Segue abaixo o link para baixar os instaladores:**

[Ubuntu x64](https://gsurf.com.br/lib/linux/gsclient_ubuntu_x64.zip)

[Ubuntu x86](https://gsurf.com.br/lib/linux/gsclient_ubuntu_x86.zip)

[Cent Os x64](https://gsurf.com.br/lib/linux/gsclient_centos_x64.zip)  

[Cent Os x86](https://gsurf.com.br/lib/linux/gsclient_centos_x86.zip)
***

### ✏️**REQUISITOS BÁSICOS**    
  **Range de IPs e portas para liberação no firewall da máquina ou da rede, ou validação da rota por parte do provedor de internet;**    
 ➡️IP: 18.231.194.64/26   

 
**PORTAS:**
 | Porta/Protocolo |
 |-----------------|
 |  443/UDP       |
 |  443/TCP       |
 |  55844/TCP     |
 |  55845/TCP     |
 |  53/UDP        |

**Distribuições Homologadas**

S.O | Arquitetura | Versão | Fingerprint | glibc
-- | -- | -- | -- | --
Ubuntu | x86 | 14.04.5 até 21.10 | /var/lib/dbus/machine-id | 2.11.1
Ubuntu | x64 | 14.04.5 até 21.10 | /var/lib/dbus/machine-id | 2.14
CentOS | x86 | 7 | /etc/machine-id | 2.11.1
CentOS | x64 | 7 | /etc/machine-id | 2.14


***


### ❗ <ins>INÍCIO DA INSTALAÇÃO:</ins>

### 1️⃣  - Logar no terminal e alternar para o usuário root:  

* >     sudo su


<img src="https://github.com/user-attachments/assets/a80c81b1-6e63-4acd-b124-4109286ef1d9" />



### 2️⃣  - Criar o diretório gsurf para os arquivos e alterar para ele:

* >     mkdir /gsurf && cd /gsurf
<img src="https://github.com/user-attachments/assets/b3fca47c-85d7-4639-922c-761101654086" />





### 3️⃣  - Instalar a versão do GSClient desejada dentro da pasta gsurf especificando o link:

* >     wget 'LINK DO GSCLIENT' -P /gsurf

### 4️⃣   - Descompactar o arquivo usando o comando:

* >     unzip 'NOME DO ARQUIVO'

<img src="https://github.com/user-attachments/assets/fece764b-273d-4008-8785-4f822306f4f2" />




### 5️⃣    - Copiar a libGSurfRSA.so para as pastas lib do Linux:

* >     cp /gsurf/libGSurfRSA.so /lib && cp /gsurf/libGSurfRSA.so /usr/lib

### 6️⃣     - Conceder permissão de execução nos arquivos:

* >     chmod +x /gsurf/*

<img src="https://github.com/user-attachments/assets/c0289f42-3f17-4122-b706-b23d65e9fe7a" />

***


### ❗ <ins>INSTALAÇÃO DO CERTIFICADO:</ins>

### 1️⃣  - Executar o instalador do certificado:  


* >     /gsurf/instalador

### 2️⃣  - No campo Usuário de acesso digite seu usuário de acesso.

### 3️⃣  - No campo Senha de acesso digite sua senha.

### 4️⃣  - No campo OTP digite o código de 10 números localizado dentro do portal.

### ‼️ No final deverá ocorrer a mensagem Instalação do certificado efetuada com sucesso.


<img src="https://github.com/user-attachments/assets/3b607324-bc47-4d6d-aa65-43f4c3c56de8" />  



Os arquivos do certificado são instalados em /usr/gsurf, sendo eles:

    certificado.pfx = Certificado criptografado.

    gsurfcli.txt = Arquivo de texto com a identificação do terminal na CDP.

    region.txt = Arquivo interno de configuração.

    tk.dat = Arquivo interno de configuração (Criado após a primeira comunicação com sucesso).


***


### ❌ TESTE DE CONEXÃO:

### 1️⃣ Caso não tenha configurado uma das execuções como serviço descritas acima, pode iniciar o serviço manualmente:

* >     /gsurf/serverSSL -s sitef &

### Apertar enter até ele voltar para o terminal normal (mostrando o usuário e etc).

### 2️⃣  Verificar se o serviço está rodando:
* >     ps aux | grep serverSSL

### 3️⃣   Execute um teste de comunicação utilizando telnet ou nc:
* >     telnet 127.0.0.1 4096

* >     nc 127.0.0.1 2046

### Aperte Ctrl e c ou Ctrl e ç, q e enter para fechar a conexão.

***



Qualquer dúvida, estamos à disposição para ajudar no suporte, clicando [aqui](https://api.whatsapp.com/send/?phone=%2B5511998519559&text&type=phone_number&app_absent=0)
<br/>

Abraço e até a próxima.<br/>
Equipe TEF Hub