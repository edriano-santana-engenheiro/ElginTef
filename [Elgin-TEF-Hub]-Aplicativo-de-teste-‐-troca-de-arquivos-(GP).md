## Olá parceiro de software e revenda TEF Elgin!

**Deseja realizar administrativo ou transacional via troca de arquivos por meio do TEFHub❓** <br/>
Confira abaixo como realizar 👇

## 💾 Instalação

Ao realizar a instalação do pacote TEFHub selecione a opção "Instala Gerenciador Padrão". <br/> Caso contrário, o Gerenciador Padrão TEFHub (E1_TEFPay_Passivo.exe) e aplicativo de testes via troca de arquivos (projeto_teste_tefpay.exe) não serão instalados.

<img width="679" height="482" alt="image" src="https://github.com/user-attachments/assets/a9db9fa7-7c54-4b13-89b7-b08738e51b38" />

### 💬 Não encontrei o aplicativo de teste

Caso os dois executáveis não apresentam-se no diretório `C:\Elgin\TEF`, reinstale o pacote TEF Hub selecionando a primeira opção ("Instala Gerenciador Padrão").

## 🖥 Aplicativo teste - troca de arquivos (GP)

Siga até o diretório `C:\Elgin\TEF`, verifique se o Gerenciador Padrão TEF (E1_TEFPay_Passivo.exe) está iniciado e caso sim, abra o aplicativo nomeado como 'projeto_teste_tefpay.exe':

> [!NOTE]  
> As operações seguem a documentação e headers presentes no manual a seguir: [Manual E1 TEF - Troca de arquivos](https://elgindevelopercommunity.github.io/group__t03.html)

<img width="458" height="493" alt="image" src="https://github.com/user-attachments/assets/7b2d17d6-0063-4484-805e-ef976fd3acd0" />

🔹**Caminho de escrita para arquivo**: Refere-se ao caminho no qual o Intpos.001 da requisição será criado. <br/>
🔸**Valor para venda e cancelamento**: Refere-se ao valor da venda ou cancelamento a ser informado após selecionar `Funções > Venda` ou `Funções > "Cancelamento venda".`

## ✏️ Exemplo de uso

> [!IMPORTANT]  
> Certifique-se do caminho configurado no Gerenciador Padrão TEF seja o mesmo aplicado no aplicativo de teste (exemplo) aqui utilizado.

Selecionando a opção "Venda", o Intpos com cabeçalho/header 'CRT' será enviado à pasta de requisição configurada em "Caminho de escrita para arquivo" e assim, após o Gerenciador Padrão TEF reconhecer o Intpos.001, iniciará a solicitação.

### ℹ️ Tela do aplicativo de teste

<img width="451" height="496" alt="image" src="https://github.com/user-attachments/assets/47b5ce62-a30d-4807-98a9-e365a18bb8e7" />

### ℹ️ Tela do Gerenciador Padrão TEF

<img width="844" height="615" alt="image" src="https://github.com/user-attachments/assets/3fd8b434-2d6a-4ebc-957e-f1111087ad6b" />

<br/><br/>
Caso tenha qualquer dúvida, procure a equipe de suporte TEF no WhatsApp: https://linktr.ee/elgin_meios_de_pagamento 

Até a próxima!<br/>
Elgin TEF HUB