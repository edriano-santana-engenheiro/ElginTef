## Olá parceiro de software e revenda TEF Elgin!


### 🎯 Hoje falaremos sobre a configuração de TLS da Fiserv no PDV Windows/Linux!

✏️ **O que é ?**  
O TLS (Transport Layer Security) é um protocolo projetado para fornecer segurança na comunicação entre dispositivos na internet. No contexto do SiTef, é uma linha direta de conexão entre o PDV e o servidor SiTef.
***

> [!WARNING]
>**Validações Prévias**
> 
>**Para a configuração da conexão via TLS Fiserv, recomendamos a realização de algumas validações prévias no ambiente do cliente para a garantia de que as configurações de conectividade/rede/segurança não causem impacto na comunicação do PDV com os servidores Fiserv.**
>* Garantir que haja Conectividade com internet publica;
>* Garantir, caso o estabelecimento possua firewall local, que nao haja bloqueio tanto da URL quanto dos IPs do sistema TLS Fiserv, através da configuração de regra que permita o tráfego na porta TCP 443 para os IPs/URLs abaixo:
>* URLs: tls-prod.fiservapp.com
>* IP: 66.22.76.37
>* Versão mínima da CliSiTef: 7.0.117.81r1 / Versão mínima do Cliente Modular: 1.2.0.26
*** 

### 🔧 Como configurar no PDV?
**Para facilitar, vamos listar aqui dois métodos de configuração, que são: Via CliSiTef.ini **ou** via CONFITLS.INI:**

### 🔍 **Configurando o Clisitef.ini:**

1️⃣ Inserir no arquivo Clisitef.ini, os parâmetros abaixo:

>     [Sitef]
>     ConfiguracaoEnderecoIP=tls-prod.fiservapp.com

>     [Geral]
>     TipoComunicacaoExterna=TLSGWP
>     GwpArquivoToken=ArqTokenConfiTLS.txt

2️⃣ Criar no bloco de notas um arquivo nomeado como "ArqTokenConfiTLS.txt", contendo o token no formato: "XXXX-XXXX-XXXX-XXXX" e salvar o arquivo no mesmo diretório da biblioteca Clisitef.  
3️⃣ Salvar ambos os arquivos, reiniciar a automação e efetuar uma transação. **Obs: Em alguns casos, pode ser obtido o retorno "Erro de conexão com o servidor - Registre o terminal"**;  
4️⃣ Obtido este retorno **ou** **atualizando tabelas**, basta acionar o canal de suporte para autorização do token de conexão.


> [!TIP]
> Se seu arquivo já possuir os blocos **[Sitef]** e **[Geral]**, basta incluir os parâmetros acima dentro das categorias.
***
>


### 🔍 **Configurando o arquivo CONFITLS.ini:**


1️⃣ Abrir o bloco de notas e inserir no arquivo, os parâmetros abaixo

>     [ConfiguracaoTLS]
>     TipoComunicacaoExterna=TLSGWP
>     URLTLS=tls-prod.fiservapp.com
>     TokenRegistro=XXXX-XXXX-XXXX-XXXX

2️⃣ Clicar em Arquivo, Salvar; nomear o arquivo como "CONFITLS.ini"; clicar em tipo; selecionar **Todos os arquivos(*.*)** e ao final, selecionar o mesmo diretório da dll Clisitef e do arquivo Clisitef.ini.
<img src="https://github.com/user-attachments/assets/e41aca03-a404-40e0-a8d9-ea24d6423b86" />

3️⃣ Reiniciar a automação comercial e realizar uma transação. **Obs: Em alguns casos, pode ser obtido o retorno "Erro de conexão com o servidor - Registre o terminal"**

4️⃣ Obtido este retorno **ou** **atualizando tabelas**, basta acionar o canal de suporte para autorização do token de conexão.

> [!TIP]
> O nome do arquivo deve ser salvo obrigatoriamente em letras maiúsculas.



Qualquer dúvida, estamos à disposição para ajudar no suporte, clicando [aqui](https://api.whatsapp.com/send/?phone=%2B5511998519559&text&type=phone_number&app_absent=0)
<br/>

Abraço e até a próxima.<br/>
Rafael Pessoa <br/>
Equipe TEF Hub