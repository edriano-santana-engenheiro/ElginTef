## Olá parceiro de software e revenda TEF Elgin!

Está configurando TLS Fiserv no PC Linux, mas ao reiniciá-lo a próxima tentativa de comunicação retorna erro? Vamos demonstrar a solução.

Em terminais Linux, o certificado de comunicação TLS pode ser armazenado em diretórios temporários do sistema operacional.<br/>
Como consequência, ao reiniciar ou desligar o equipamento, esses arquivos são removidos automaticamente, ocasionando perda de comunicação com o serviço.

## Observações importantes
* Garantir que o diretório informado possua permissões adequadas de leitura e escrita
* Recomenda-se validar o funcionamento após reinicialização do equipamento
* Evitar o uso de diretórios temporários para este tipo de armazenamento

## 🤔 Porque acontece?
O diretório padrão utilizado para armazenamento dos certificados não é persistente (ex: /tmp ou similares), fazendo com que os arquivos sejam apagados após reboot.

## ✅ Como soluciono?
Para garantir a persistência dos certificados TLS Fiserv, é necessário configurar um diretório fixo e persistente no sistema de vendas/automação.

1️⃣. Definir um diretório persistente para armazenamento dos certificados, por exemplo: `/home/usuario/chaves`
 
2️⃣. Editar o arquivo de configuração Clisitef.ini.
 
3️⃣. Incluir (ou ajustar) o seguinte parâmetro:<br/><br/>
`[SalvaEstado]`<br/>
`DiretorioBase=/home/usuario/chaves`<br/>

👏 Feito!

### Após a configuração:
* Os certificados TLS serão armazenados em um diretório persistente
* A comunicação não será perdida após reinicialização ou desligamento do terminal
* Redução de falhas operacionais relacionadas à comunicação TLS<br/>

Até a próxima!<br/><br/>
Carlos Calazans,<br/>
Elgin TEF HUB