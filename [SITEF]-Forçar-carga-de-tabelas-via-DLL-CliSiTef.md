**Olá, parceiro TEF Elgin!**

Para forçar uma carga de tabelas TEF, quando utilizado SITEF Cloud, siga o procedimento abaixo.<br/>
> [!IMPORTANT]
> É um pré-requisito garantir que os produtos, bandeiras e formas de pagamento estão liberados na adquirente. O procedimento abaixo garante que o TEF estará atualizado com base no que a adquirente houver liberado para o estabelecimento.

## [![My Skills](https://skillicons.dev/icons?i=windows&perline=1)](https://skillicons.dev) Windows
Renomeie a pasta `C:\Clisitef\Chavesclisitef` para `C:\Clisitef\Chavesclisitef.old` ou qualquer outro nome. Em seguida, reinicie o sistema de vendas (Automação Comercial).

Exemplo:

![image](https://github.com/user-attachments/assets/c0533acb-6bc5-46f7-a620-5b3f98d07044)

## [![My Skills](https://skillicons.dev/icons?i=linux&perline=1)](https://skillicons.dev) Linux

Apague a pasta `ChavesCliSiTef` presente em `/tmp/`, reinicie o sistema de vendas e teste uma nova venda.

## 📜 Observações 
### 🧰 Carga de tabelas com alteração no sistema de vendas (Automação comercial)

Há a possibilidade de configurar previamente o envio da carga de tabelas via sistema de vendas por meio da função _IniciaFuncaoSiTefInterativo_. Possuem 3 funções que podem ser utilizados:

![image](https://github.com/user-attachments/assets/45605f0d-a36b-4440-abeb-b82312f127d4)

- A função **770** realiza a carga de tabelas no PIN Pad caso seja necessário. Isto é, se os dados do servidor SiTef já
estiverem carregados no PIN Pad, nenhuma carga será feita. <br/>

- A função **771** força a carga de tabelas no PIN Pad de acordo com as tabelas baixadas previamente do servidor
SiTef e que estão armazenadas localmente no PDV.<br/>

- Já a função **772** faz com que a Clisitef apague os dados locais do PDV, baixando do SiTef uma nova fotografia destes parâmetros, e a seguir faz a carga de tabelas no PIN Pad.<br/>

### 💾Carga de tabelas sem alteração no sistema de vendas (Automação comercial)

- Para habilitar a transação de Carga de tabelas no PIN Pad, via `CliSitef.ini` (confira o caminho [clicando aqui](https://github.com/ElginDeveloperCommunity/TEF-Elgin/wiki/%5BSITEF%5D-Principais-diret%C3%B3rios-e-arquivos#arquivo-clisitefini)), é necessário incluir na seção [Geral] a chave `TransacoesAdicionaisHabilitadas` o valor 3624.

- Para habilitar a transação de Carga forcada de tabelas no PIN Pad(Local), via `CliSitef.ini` (confira o caminho [clicando aqui](https://github.com/ElginDeveloperCommunity/TEF-Elgin/wiki/%5BSITEF%5D-Principais-diret%C3%B3rios-e-arquivos#arquivo-clisitefini)), é necessário incluir na seção [Geral] a chave `TransacoesAdicionaisHabilitadas` o valor 3625.

- A transação de Carga forcada de tabelas no pinpad (SiTef) está habilitada de forma padrão, com o valor 3626.

Exemplo:

![image](https://github.com/user-attachments/assets/caea5399-fc2d-469d-9050-d7dc29a996db)

Qualquer dúvida, estamos à disposição para ajudar no suporte, clicando [aqui](https://api.whatsapp.com/send/?phone=%2B5511998519559&text&type=phone_number&app_absent=0)

Abraço e até a próxima.<br/>
Equipe TEF Elgin

