Realize a instalação do executável APITEFElgin.v-1.2.4 1204212248.exe, ele é responsável por carregar as bibliotecas necessárias para realizar as transações, configuras as variáveis de ambiente e carregar arquivos com configurações do ambiente, como as portas e dados da empresa a ser utilizado no ponto de venda. \n
O local de instalação padrão da API é C:\APITEFElgin\BIN e a biblioteca a ser usada pela automação chama-se APITEFElgin.dll.
Após a instalação será necessário configurar os dados do PDV no configurador instalado em: C:\APITEFElgin\BIN\Configurador
A primeira sessão será referente a configuração da VPN, preencha com o IP onde foi feita a instalação e a porta configurada para realizar as transações, podendo ser 2046 para produção e 44003 para homologação.
A segunda sessão é para configuração dos dados da empresa, esses dados serão enviados pela Elgin. Aconselha-se que na abertura do chamado para ativação da VPN o parceiro já solicite o código da empresa, número da filial e número do PDV a ser usado na loja.
A terceira sessão configura a autenticação da API. Até o momento esse dados já vem como default e não devem ser alterados.
Feita a configuração de todos os dados salve e feche o configurador. 
Caso precise alterar os dados abra o configurador que esta instalado na pasta C:\APITEFElgin\BIN\Configurador\ApiTefElginConfig.App.exe 
