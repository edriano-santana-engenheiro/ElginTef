## Olá parceiro de software e revenda TEF Elgin!

Em alguns cartões é permitido seu uso apenas via Tarja Magnética, ou seja, a aproximação e/ou inserção não estão disponíveis por uma especificação do cartão em si. <br/>
Para estes casos, é de extrema importância que o sistema de vendas trate as opções de coleta retornadas (Output) do TEF ao PDV.

### 🔹Por exemplo
Após a cliente passar o cartão no PINPad via Tarja Magnética, o TEF "questiona" (Output), via `automacao_coleta_opcao`, o sistema de vendas se o cartão trata-se de um **Débito**, transacionado via módulo TEF Bin, ou se é um **Refeisul**, transacionado via módulo TEF VERO.

📝 O bin do cartão (6 primeiros dígitos do cartão) utilizado neste caso foi `608718`.

![23ad7b36-8323-4524-a2d0-aafceee74e0e](https://github.com/user-attachments/assets/28f90795-488f-4897-a9cf-47e8ecaffdfc)

Caso o sistema de vendas "responda" (Input), via `RealizarPagamentoTEF -> automacao_coleta_retorno`, ao TEF valores diferentes dos "questionados" pelo TEF, a operação não será prosseguida com sucesso.

ℹ️ No exemplo em questão, o sistema de vendas informou "0" (zero) ao TEF, assim sendo uma opção inválida.