**Olá, parceiro TEF Hub!**

**Realizou uma transação via TEF Hub as 12:00h, por exemplo, e via portal de transações (https://elgin.aditum.com.br/) ela é apresentada com o horário 130:00h ou mais? Sem problemas, siga o manual abaixo ou [clique aqui](https://github.com/user-attachments/files/18453481/Atualizacao_Horario_transacoes_TEFHUB.pdf) e baixe o manual via .pdf:**

# REALIZANDO DOWNLOAD DO .JAR

Primeiramente realize o download da última versão do tzupdater.jar:
https://www.oracle.com/technetwork/java/javase/downloads/tzupdaterdownload-513681.html

Feito isso, descompacte-o, copie o arquivo “tzupdater.jar” e cole na pasta
“C:/CTF Client/jre/bin”.<br/>
Abra o CMD (`Prompt de Comando`) e siga ao diretório “C:/CTF Client/jre/bin”.

Pode ser realizado via dois modos:<br/>
1. Comando ‘dir’:<br/>
Abra o CMD, siga até o diretório C:/ e após, via comando dir, siga até o
diretório desejado:

![image](https://github.com/user-attachments/assets/a6121ab3-8d81-401d-99ca-959cc118fb31)

2) Via Explorador de arquivos:<br/>
Abra o Explorador de arquivos, siga até o diretório “C:/CTF Client/jre/bin” e na
barra que indica o caminho, adicione “cmd” no início e após, selecione Enter.

![image](https://github.com/user-attachments/assets/96f2f54a-e1a0-4f21-9e37-fb826d209607)

# VERIFICANDO A VERSÃO DO JRE TZDATA
Via o CMD posteriormente iniciado, envie o comando “java -jar tzupdater.jar -V”. Essa operação exibirá a versão que está instalada (JRE tzdata version) e se é necessário atualizar.<br/><br/>
Exemplo de saída:<br/>
**tzupdater version 2.3.0-b01<br/>**
**JRE tzdata version: tzdata2015a<br/>**
**tzupdater tool would update with tzdata version: tzdata2019c<br/>**

Perceba que o sistema possui a versão tzdata2015a e a última atualização é a tzdata2019c.<br/>
Caso seja necessário atualizar, execute o comando: java -jar tzupdater.jar -f -v<br/>

# ATUALIZANDO A VERSÃO DO JRE TZDATA
Via CMD, direcionado no caminho “C:\CTF Client\jre\bin”, teste os comandos abaixo:<br/>

Exemplo de envio:<br/>
![image](https://github.com/user-attachments/assets/2bbed534-a536-4e67-8934-1bd36ba76a4e)<br/>
**Envie “echo %JAVA_HOME%”. Retorna valor?<br/>**
**• Caso sim, continue.<br/>**
**Envie o comando “%JAVA_HOME%\bin\java.exe -version”<br/>**
**Envie o comando “java -version”<br/>**
**• As versões são diferentes? Caso sim, continue.<br/>**
**Envie os comandos:<br/>**
**• set PATH=%JAVA_HOME%\bin;%PATH%<br/>**
**• java -jar tzupdater.jar -f -v -l https://data.iana.org/timezones/releases/tzcode2019c.tar.gz<br/><br/>**
Caso não se enquadre em alguns dos passos acima, executar no CMD:<br/><br/>
**java -jar tzupdater.jar -f -v -l https://data.iana.org/timezones/releases/tzcode2024a.tar.gz<br/><br/>**
Feito isso, envie “java -jar tzupdater.jar -V” e verifique se a versão do JRE TZDATA foi atualizada para a desejada.<br/><br/>
Reinicie o computador, realize uma nova venda e verifique se a venda apresenta-se no portal de transações TEF Hub (https://elgin.aditum.com.br/) com a
data/hora corretas.

Até a próxima!  
Elgin TEF HUB
