Olá parceiro TEF Elgin!

Neste tópico são apresentados os principais arquivos e diretórios SITEF.

## Arquivo .dmp<br/>
É o arquivo log gerado pela DLL SITEF (CliSitef).<br/>
No Windows, o arquivo é gravado no padrão `C:\CliSiTef\CliSiTef.<AAAAMMDD>.dmp`.<br/>
No Linux, o arquivo é gravado na pasta local, no padrão `CliSiTef.<AAAAMMDD>.dmp`.
<br/>

## Arquivo .aud<br/>
É o arquivo log gerado pelo Modular SITEF (troca de arquivos). <br/>
O arquivo é gravado no padrão `C:\Client\Audit\<AAAAMMDD>.aud`.<br/>
Pode variar de acordo com a automação comercial. Caso a automação comercial crie o arquivo de requisição (IntPos.001) em TEF_Dial, é possível que o .aud encontra-se em "C:\TEF_Dial\Audit".<br/>

## Arquivo CliSitef.ini<br/>
É o arquivo no qual determinadas configurações são previamente definidas no PDV. O arquivo deve estar no mesmo diretório da DLL CliSitef utilizada pelo sistema de vendas.<br/>
A tag `HabilitaTrace`, sob `[CliSiTef]` e `[CliSiTefl]`, está relacionada ao registro das informações executadas pela DLL CliSitef no [arquivo .dmp](https://github.com/ElginDeveloperCommunity/TEF-Elgin/wiki/%5BSITEF%5D-Principais-diret%C3%B3rios-e-arquivos/_edit#arquivo-dmp). Caso as tags abaixo sejam incluídas no CliSitef.ini, o .dmp registrará as informações: <br/><br/>
[CliSiTef]<br/>
HabilitaTrace=1<br/>
[CliSiTefI]<br/>
HabilitaTrace=1<br/>

Caso seja aplicado `HabilitaTrace=0`, o .dmp não registrará as informações executadas pela DLL CliSitef.

Itens como aplicação da porta do PIN-Pad, posteriormente configurada no computador, podem ser indicadas via o arquivo .ini via `[PinPadCompartilhado]` e `Porta=`. <br/> Segue exemplo:

![image](https://github.com/user-attachments/assets/b9d69860-25cb-4b1f-9d9c-622716669582)<br/>

## Arquivo ClienteTrn.ini<br/>
O arquivo é gravado no padrão `C:\Client\Audit\ClienteTrn.ini`.<br/>
Pode variar de acordo com a automação comercial. Caso a automação comercial crie o arquivo de requisição (IntPos.001) em TEF_Dial, é possível que o arquivo ClienteTrn.ini encontra-se em "C:\TEF_Dial\Audit".<br/>

## Arquivo Cliente.ini<br/>
O arquivo é gravado no padrão `C:\Client\Audit\Cliente.ini`.<br/>
Pode variar de acordo com a automação comercial. Caso a automação comercial crie o arquivo de requisição (IntPos.001) em TEF_Dial, é possível que o arquivo Cliente.ini encontra-se em "C:\TEF_Dial\Audit".<br/>

Qualquer dúvida, estamos à disposição para ajudar no suporte, clicando [aqui](https://api.whatsapp.com/send/?phone=%2B5511998519559&text&type=phone_number&app_absent=0)

Abraço e até a próxima.<br/>
Equipe TEF Elgin