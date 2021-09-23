## Funções suportadas
|  HEADER  |Descrição das operações                                    |
|----------|-----------------------------------------------------------|
|ADM       |Realiza chamada para as funções administrativas            |
|CRT       |Inicia transação financeira Débito ou crédito              |
|CNC       |Inicia processo de cancelamento de uma venda               |
|CNF       |Realiza a confirmação da venda e impressão do Cupom TEF    |
|NCN       |Não confirma a transação da venda e impressão do cupom TEF |

` As Funções de Cancelamento da venda(CNC), Reimpressão de comprovante e configuração do Ambiente são realizadas usando a função de ADM `

## Arquivos usados na comunicação
|Arquivo    |Diretório       |Tipo                                  |
|-----------|----------------|--------------------------------------|
|IntPos.001 |C:/Cliente/Req  |Arquivo de Solicitação                |
|IntPos.001 |C:/Cliente/Resp |Arquivo de Resposta                   |
|IntPos.STS |C:/Cliente/Resp |Arquivo de confirmação de recebimento |

` A Definição de diretório de trabalho e nome dos arquivos podem ser definidos no arquivo **config_tef.json** `

## Definição do arquivo de solicitação
|Chave  | Descrição da informação                                   |
|-------|-----------------------------------------------------------|
|000-000|Header do arquivo                                          |
|001-000|ID do arquivo                                              |
|002-000|*Documento fiscal vinculado
|003-000|Valor da transação
|004-000|*Moeda
|005-000|*CMC7
|006-000|*Tipo pessoa
|007-000|*CPF ou CNPJ
|008-000|*Data cheque
|009-000|Status da transação
|010-000|Nome da rede autorizadora
|010-001|Código da rede autorizadora
|010-002|Nome da bandeira
|010-003|Código da bandeira
|010-004|Bin 
|010-005|Emboso
|010-007|Código de serviço
|011-000|Código da transação (Usado no cancelamento)
|012-000|NSU Transação
|012-001|NSU da transação cancelada 
|013-000|Código de autorização
|017-000|Tipo parcelamento (1: Administradora – 0: Estabelecimento)
|018-000|Quantidade de parcelas
|022-000|Data da transação
|023-000|Hora da transação
|027-000|Finalização
|028-000|Quantidade de linhas do comprovante
|029-xxx|Linhas do comprovante
|030-000|Texto para operador
|043-000|NSU Host
|043-001|NSU Host da transação cancelada
|047-000|Código de resposta
|050-000|Taxa de serviço
|050-001|Taxa de embarque
|150-000|Código do estabelecimento
|150-001|Código do contrato
|150-003|Código de área
|200-000|Valor de saque
|210-004|Número trilha 2
|210-052|Número do PDV
|210-065|Saldo disponível
|300-001|Data validade de cartão
|504-000|Código da operadora de celular
|600-000|CNPJ Credenciadora
|701-016|Data contábil
|805-000|Número de telefone
|999-999|Registro final do documento

` Campos marcados com * estão contemplados apenas por questões de compatibilidade, mas não são usados nas operações `