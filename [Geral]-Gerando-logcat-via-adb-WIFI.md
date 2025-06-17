## Olá parceiro de software e revenda TEF Elgin!

Precisa gerar logcat mas não sabe como? Verifiquei abaixo.

## ✅ Pré-requisitos:
* O dispositivo Android e o computador devem estar na mesma rede Wi-Fi.
* O dispositivo deve ter a Depuração USB e Depuração via Wi-Fi ativadas.

> [!NOTE]  
> Os procedimentos para configuração do terminal Android e Windows serão demonstrados a seguir.


## 📱Procedimento via Android

### Encontrando o IP do terminal
Verifique o endereço IP aplicado no terminal Android. Varia do modelo do equipamento. <br/> Por exemplo, no M10 a informação encontra-se nas Configurações > Sobre o telefone > Status > Endereço IP. O IP do exemplo a seguir é: 192.168.18.20

![image](https://github.com/user-attachments/assets/c8f1bc67-e922-4991-9f76-17f6296255b0)

### Habilite as Opções do desenvolvedor
Habilite as opções do desenvolvedor do terminal. <br/> Por exemplo, no M10 via as Configurações > Sobre o telefone > Número da versão, selecione 5 vezes e assim, será habilitada.

![image](https://github.com/user-attachments/assets/0593f347-c077-41cf-a22b-02514632e830)

### Habilite a Depuração via Wi-Fi nas Opções do desenvolvedor

Nas opções do desenvolvedor, habilite itens relacionados a depuração como "Depuração USB" e "Ativar registro extenso de Wi-Fi".
![image](https://github.com/user-attachments/assets/26936dff-9fe0-4804-b561-a856bdf1b995)
![image](https://github.com/user-attachments/assets/b4ec4fc5-a437-4e76-9dda-d5cbe6270c05)


## 🖥 Procedimento via Windows

1- Realize o download do pacote Platform-tools, presente neste link: 
[platform-tools.zip](https://github.com/user-attachments/files/20778327/platform-tools.zip)

2 - Na máquina Windows, abra o CMD (Prompt de Comando) e entre na pasta Platform-tools, citado no item 1.

É possível realizar o procedimento via o comando 'cd', como demonstrado abaixo:

![image](https://github.com/user-attachments/assets/2480a2ac-e27f-4f3a-96a3-213f9e3579fa)

Ou então via Explorador de Arquivos, seguindo até a pasta Platform-tools e no endereçamento, digite "cmd " no início e em seguida, Enter via teclado.

![image](https://github.com/user-attachments/assets/b782b5d2-f9bb-4852-b748-55b9b0799c02)

### Enviando os comandos adb via o Prompt de Comando (CMD)

Digite: adb devices

![image](https://github.com/user-attachments/assets/fa65cac3-514c-4a20-aa72-da7c2adcf101)

Digite: `adb connect <IP do terminal Android>:5555`
Por exemplo, meu terminal Android possui o IP 192.168.18.20, assim, enviarei o comando: `adb connect 192.168.18.20:5555`

Caso seja conectado com sucesso, retornará `"connected to <IP do terminal>:5555"`
![image](https://github.com/user-attachments/assets/49642324-5ef6-46d1-be1c-438beb2b9b4c)

Com isso feito, o terminal Windows já está conectado ao terminal Android.

Para gerar o logcat, via o mesmo CMD, envie: adb logcat > logcat_wifi.txt
Assim que selecionar Enter, o logcat começará a ser registrado no arquivo 'logcat_wifi.txt'; na pasta Platform-tools.





