A configuração do log é feita usando o arquivo `config_tef.json` gerado na pasta da aplicação!

Para ativar o log altere o valor de `log` para `1`, para desativar o valor deve ser `0`.

Ao realizar a ativação será gerado um arquivo chamado `E1_TEFPAY.log`

Exemplo do arquivo com o log ativado:

    {
    	"file_req": "IntPos.001",
    	"file_resp": "IntPos.Sts",
    	"log": 1,
    	"path_in": "C:/Cliente/Req",
    	"path_out": "C:/Cliente/Resp"
    }

Exemplo do arquivo com o log desativado:

    {
    	"file_req": "IntPos.001",
    	"file_resp": "IntPos.Sts",
    	"log": 0,
    	"path_in": "C:/Cliente/Req",
    	"path_out": "C:/Cliente/Resp"
    }