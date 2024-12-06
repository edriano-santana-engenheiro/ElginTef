Olá parceiro TEF Elgin!

Neste tópico são apresentados os principais arquivos e diretórios SITEF.

**[Arquivo .dmp]**<br/>
É o arquivo log gerado pela DLL SITEF (CliSitef). Por padrão é criada no diretório "C:\CliSitef".<br/>
No Windows, o arquivo é gravado no padrão `C:\CliSiTef\CliSiTef.<AAAAMMDD>.dmp`.<br/>
No Linux, o arquivo é gravado na pasta local, no padrão `CliSiTef.<AAAAMMDD>.dmp`.
<br/>

**[Arquivo .aud]**<br/>
É o arquivo log gerado pelo Modular SITEF (troca de arquivos). <br/>Por padrão é criada no diretório "C:\Client\Audit". Pode variar de acordo com a automação comercial. Caso a automação comercial crie o arquivo de requisição (intpos.001) em TEF_Dial, é possível que o .aud encontra-se em "C:\TEF_Dial\Audit".<br/>
**Exemplo:** `[DataDoArquivo].aud`. O arquivo "20241205.aud" é o log da data 05/12/2024.
<br/>

**[Arquivo CliSitef.ini]**<br/>
É o arquivo no qual diversos pontos, relacionados a SITEF, podem ser configurados no ambiente do cliente.<br/> Este arquivo é gerado após a primeira execução da DLL no PDV.<br/>
Por exemplo, a tag `HabilitaTrace`, sob `[CliSiTef]` e `[CliSiTefl]`, está relacionada ao registro das informações no .dmp. Caso sejam incluídas as tags abaixo no CliSitef.ini, o .dmp registrará as informações: <br/><br/>
[CliSiTef]<br/>
HabilitaTrace=1<br/>
<br/>
[CliSiTefI]<br/>
HabilitaTrace=1<br/>

Caso seja aplicado `HabilitaTrace=0`, o .dmp não registrará informações.

No Windows, o arquivo é gravado no padrão C:\CliSiTef\CliSiTef.<AAAAMMDD>.dmp.






 